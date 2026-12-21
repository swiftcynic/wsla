# Web Server Log Analysis

A real-time streaming pipeline, run in Docker, that turns raw web server access logs into a live dashboard.
It generates realistic Apache access logs, ships them through Kafka, parses and enriches each line with Faust,
stores the results in Apache Pinot, and charts them in Apache Superset. You can switch the generator between
normal traffic and a simulated DDoS attack and watch the difference on the dashboard.

## What it does

The main job of the project is to show how you would watch a web server's traffic in real time, and to make
an attack-like traffic pattern easy to see. The generator has two modes:

| Mode | Status codes it produces |
|---|---|
| `healthy` (default) | About 96% 2xx, 2.5% 5xx, 1% 3xx, 0.4% 4xx |
| `ddos` | About 30% 2xx, 41% 4xx, 21% 5xx, 8% 3xx |

Every log line is split into fields (IP, user, time, method, URL, status, bytes, referer, browser, OS) and
loaded into Pinot within seconds, so Superset can chart error rates, request volume, top URLs and browsers
as traffic arrives.

Note that this is a demo with synthetic data. IPs, users and user agents are random for every line, so a
single-IP flood does not appear in the data. The `country` and `bot` fields are filled in at random by the
parser (a real GeoIP lookup is commented out because it is slow). The "attack" you see is the shift in
status codes and responseType, not a real detector.

## How it works

```
logs_generator.py  ──writes──▶  logs-data/logs_YYYY_MM.log
                                       │
                                  Filebeat (container)
                                       │  routes each line by status code
                    ┌──────────────────┼──────────────────┐
                    ▼                  ▼                  ▼
            Kafka: success      Kafka: redirect     Kafka: error
               (2xx)               (3xx)             (4xx, 5xx)
                    └──────────────────┼──────────────────┘
                                       ▼
                         Faust worker (faust_app.py, on your machine)
                         parses with access_log_parser.py, adds responseType
                                       ▼
                             Kafka: enriched-logs
                                       ▼
                    Apache Pinot real-time table `server_logs`
                                       ▼
                         Apache Superset dashboard (:8088)
```

1. `logs-generator/logs_generator.py` writes Apache "combined" format lines to `logs-data/`. It remembers
   the last timestamp in `latest_time.txt` so that each run carries on where the last one stopped.
2. Filebeat tails `logs-data/*.log` and sends each line to one of three Kafka topics, chosen by a regex on the
   status code (`filebeat-config/filebeat.yml`).
3. Faust (`faust/faust_app.py`) runs one agent per topic. Each parses the line with `AccessLogParser`, adds
   `responseType` (`success`, `redirect` or `error`), and publishes `{"expandedMessage": {...}}` to
   `enriched-logs`.
4. Pinot consumes `enriched-logs` into the `server_logs` real-time table. The JSONPath transforms in
   `pinot-config/table.json` flatten the message into the columns in `schema.json`.
5. Superset connects to Pinot through the Pinot SQLAlchemy driver, which the `apachepinot/pinot-superset`
   image includes.

## Tech stack

| Component | Version | Role |
|---|---|---|
| Python | 3.10+ | Log generator and Faust worker, run on your machine |
| Filebeat | 8.19.0 | Ships log files to Kafka |
| Apache Kafka (Confluent `cp-kafka`) | 8.4.1, KRaft mode, no ZooKeeper | Message broker |
| Faust (`faust-streaming`) | 0.11+ | Stream processing and enrichment |
| Apache Pinot | 1.6.0 | Real-time OLAP store |
| Apache Superset (`apachepinot/pinot-superset`) | latest | Dashboards |
| Docker Compose | v2+ | Runs Kafka, Filebeat, Pinot and Superset |

## Getting started

### Prerequisites

- Docker with Compose v2. Works on Intel/AMD and Apple Silicon.
- Python 3.10 or newer.
- `kcat` and `jq`, used for the check steps (`brew install kcat jq` or `apt install kcat jq`).
- Optional: `ngrok`, to share the dashboard.
- About 4 GB of free RAM for the containers.

All commands below run from the project root unless a step says otherwise.

### 1. Install the Python dependencies

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r faust/requirements.txt
```

This one file covers both the Faust worker and the log generator.

### 2. Start the Docker stack

```bash
docker compose up -d
docker compose ps    # kafka, filebeat, pinot-controller and superset should be "running"
```

Pinot takes about a minute to start. It is ready when http://localhost:9000 loads.

### 3. Create the Pinot table

```bash
docker run --rm -v "$PWD/pinot-config:/config" --network wsla_default \
  apachepinot/pinot:1.6.0 AddTable \
  -schemaFile /config/schema.json \
  -tableConfigFile /config/table.json \
  -controllerHost pinot-controller -exec
```

The table `server_logs` then appears at http://localhost:9000 under Tables. You only need to do this once.

### 4. Start the Faust worker

In a separate terminal:

```bash
cd faust
faust -A faust_app worker -l info
```

Start Faust before the generator. On its first run it reads only new messages (`auto_offset_reset="latest"`),
so it skips anything produced before it started.

### 5. Generate logs

In another terminal:

```bash
cd logs-generator
python logs_generator.py -o LOG                 # healthy traffic, runs until you stop it
python logs_generator.py -o LOG -m ddos         # attack-like traffic
python logs_generator.py -n 20                  # print 20 lines to the console, write nothing
```

| Flag | Meaning | Default |
|---|---|---|
| `-o, --output LOG\|CONSOLE` | Write to `../logs-data/` or print to stdout | `CONSOLE` |
| `-m, --mode healthy\|ddos` | Traffic profile | `healthy` |
| `-n, --num N` | Number of lines, 0 for no limit | `0` |
| `-s, --sleep S` | Seconds added to the log clock per line | `0` |

The included `latest_time.txt` starts the clock at 14 July 2013. While the clock is behind today, each line moves it
forward 30 to 300 seconds, so the data covers years. To start from the current time, delete
`logs-generator/latest_time.txt` before you run the generator.

### 6. Set up Superset (once)

```bash
docker exec -it superset superset db upgrade
docker exec -it superset superset fab create-admin \
  --username admin --firstname Superset --lastname Admin \
  --email admin@superset.com --password admin
docker exec -it superset superset init
```

Open http://localhost:8088 and log in as `admin` / `admin`. Go to **Settings → Database Connections → + Database**,
choose **Other**, and use this SQLAlchemy URI:

```
pinot+http://pinot-controller:8000/query/sql?controller=http://pinot-controller:9000/
```

Then add `server_logs` as a dataset and build charts, for example count by `response.type` over `ts`.
Set the chart's time range to cover your data. With the 2013 start date the default "Last week" range shows nothing.

### 7. Share the dashboard (optional)

```bash
ngrok http 8088
```

Change the admin password first.

## Checking each stage

| Stage | Command |
|---|---|
| Filebeat to Kafka, from the host | `kcat -C -b localhost:9092 -t success -c 5` |
| Filebeat to Kafka, inside the container | `docker exec -it kafka kafka-console-consumer --bootstrap-server kafka:29092 --topic success --from-beginning` |
| Parser on one real message (run in `faust/`) | `kcat -C -b localhost:9092 -t success -c 1 \| jq -r '.message' \| python -c "import sys,json; from access_log_parser import AccessLogParser; print(json.dumps(AccessLogParser().parse(sys.stdin.read().strip())))" \| jq .` |
| Parser self-test and benchmark (run in `faust/`) | `python access_log_parser.py` |
| Faust output | `kcat -C -b localhost:9092 -t enriched-logs -c 1 \| jq '.expandedMessage'` |
| Rows in Pinot | Query console at http://localhost:9000: `SELECT count(*) FROM server_logs` |

## Project structure

```
.
├── docker-compose.yml          # Kafka, Filebeat, Pinot, Superset
├── filebeat-config/
│   └── filebeat.yml            # tails logs-data/, routes by status code
├── logs-generator/
│   ├── logs_generator.py       # synthetic Apache log generator
│   └── latest_time.txt         # resume point for the log clock
├── logs-data/                  # created by the generator, mounted into Filebeat
├── faust/
│   ├── faust_app.py            # stream processor
│   ├── access_log_parser.py    # Apache log parser and enrichment
│   └── requirements.txt
├── pinot-config/
│   ├── schema.json             # server_logs columns
│   └── table.json              # real-time table, Kafka source, JSON transforms
├── superset-config/
│   └── superset_config.py      # port and SECRET_KEY
└── help.txt                    # short command cheat sheet
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `AddTable` fails with `network wsla_default not found` | Run `docker compose up -d` first. Compose sets `name: wsla`, so the network is always `wsla_default`. |
| `import faust` fails with `No module named 'imp'` | You have the old `faust` package. Run `pip uninstall faust` and then `pip install faust-streaming`. |
| Filebeat exits with `unknown shorthand flag` | Its command needs `--strict.perms=false` with two dashes. |
| `docker.elastic.co` can't be reached | Use the Docker Hub mirror `elastic/filebeat:8.19.0`. |
| Kafka topics are empty | Check that the generator ran with `-o LOG`, that `logs-data/*.log` exists, and look at `docker logs filebeat`. |
| `enriched-logs` is empty | Faust only reads new messages on its first run. Generate more logs while Faust is running. |
| Pinot count is 0 | Check that the table exists at :9000 and that Faust is producing. Look at `docker logs pinot-controller` for consumer errors. |
| Charts are empty in Superset | Widen the time range. The generator's timestamps may be years in the past. |
| Generator fails with `time data ... does not match format` | `latest_time.txt` has a stray newline or bad text. Fix it or delete the file. |

## Security note

`superset-config/superset_config.py` contains a hard-coded `SECRET_KEY`, and the admin login is `admin`/`admin`.
That is fine on your own machine. Before you expose Superset through ngrok or anywhere else, set a new key
(`openssl rand -base64 42`) and change the password.

## License

MIT. See [LICENSE](LICENSE).
