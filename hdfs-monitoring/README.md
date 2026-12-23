# HDFS Monitoring Stack (Draft for Sign-off)

Prometheus + Alertmanager + Grafana + **HDFS Log Exporter** monitoring stack for `mtlrtox-tech/cmp04`.

Whiteboard architecture diagram: https://miro.com/app/board/uXjVE_gGXg0=/

## Stack Contents
- `exporter/hdfs_log_exporter.py` (stdlib-only Python 3.11) to parse `../HDFS_2k.log` out of the box in `snapshot` or `stream` replay mode.
- `config/prometheus/alerts/hdfs-logs.yml` covering issue #2 (`DataXceiver` WARN ratio > 3%, truncated stack traces ending at `:`, self-serving DN==Client exceptions, exception rate spikes, and ERROR/FATAL detection).
- `hdfs-log-exporter` scrape job in `config/prometheus/prometheus.yml` and Alertmanager `dataxceiver-triage` route in `config/alertmanager/alertmanager.yml`.
- `config/grafana/dashboards/hdfs-overview.json` with log/DataXceiver panels alongside JMX cluster health panels.
- `sample/HDFS_2k_sample.log` (25 verbatim lines from `HDFS_2k.log`) and automated checks in `scripts/validate.py`.

## Quick Start
```bash
cp .env.example .env
# Edit GRAFANA_ADMIN_PASSWORD in .env
docker compose up -d
```
- Grafana: `http://127.0.0.1:3000`
- Prometheus: `http://127.0.0.1:9090`
- Alertmanager: `http://127.0.0.1:9093`
- Log Exporter: `http://127.0.0.1:9108/metrics`
