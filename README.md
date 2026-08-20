# Telemetry-Driven Observability Dashboard

A FastAPI service instrumented with Prometheus metrics, Grafana dashboards, and alerting thresholds to drive operational excellence through structured telemetry.

## Features

- **Structured Metrics**: Request latency, error rate, throughput per endpoint
- **Grafana Dashboard**: Trend and anomaly views for on-call review
- **Alert Thresholds**: Metric drift detection preventing customer-facing incidents
- **Docker Deployment**: Full stack in containers

## Quick Start

```bash
# Clone and run
git clone https://github.com/YOUR_USERNAME/telemetry-observability-dashboard.git
cd telemetry-observability-dashboard

# Start services (FastAPI, Prometheus, Grafana)
docker-compose up -d

# FastAPI: http://localhost:8000
# Prometheus: http://localhost:9090
# Grafana: http://localhost:3000
```

## Architecture

```
FastAPI Service
    ↓ (exports metrics)
Prometheus (scrapes /metrics endpoint)
    ↓ (queries)
Grafana (visualizes + alerts)
```

## Metrics Instrumented

| Metric | Type | Purpose |
|--------|------|---------|
| `http_request_duration_seconds` | Histogram | Request latency per endpoint |
| `http_requests_total` | Counter | Throughput + error rate |
| `service_error_rate` | Gauge | Tracks anomalies for alerting |

## Observability Demonstration

- **Telemetry Layer**: Structured metrics collection via Prometheus client library
- **Anomaly Detection**: Alert thresholds flag metric drift before SLA impact
- **On-Call Readiness**: Grafana dashboard enables fast incident diagnosis
- **Operational Excellence**: Data-driven decisions backed by observable metrics

## Stack

- **Backend**: FastAPI + Prometheus Python client
- **Monitoring**: Prometheus + Grafana
- **Deployment**: Docker Compose

## Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally (without Docker)
python main.py
```

## License

MIT
