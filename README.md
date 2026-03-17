# 📊 Monitoring Stack — Prometheus + Grafana + Alertmanager

Production-ready monitoring stack that runs with a single command. Collects host metrics, visualizes them in Grafana, and fires alerts when thresholds are breached.

## Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| Prometheus | 2.51 | Metrics collection & storage |
| Grafana | 10.3 | Visualization & dashboards |
| Node Exporter | 1.7 | Host metrics (CPU, RAM, disk, network) |
| Alertmanager | 0.27 | Alert routing & notifications |

## Quick Start

```bash
git clone https://github.com/PHPAnton/monitoring-stack
cd monitoring-stack

docker compose up -d

# Check all services are healthy
docker compose ps
```

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | — |
| Alertmanager | http://localhost:9093 | — |
| Node Exporter | http://localhost:9100/metrics | — |

## Architecture

```
Node Exporter (host metrics)
        ↓ scrape every 15s
   Prometheus (storage, rules)
        ↓                 ↓
     Grafana           Alertmanager
  (dashboards)     (email/slack/webhook)
```

## Alert Rules

Preconfigured alerts in `prometheus/alert.rules.yml`:

| Alert | Condition | Severity |
|-------|-----------|----------|
| `HighCpuUsage` | CPU > 85% for 5m | warning |
| `HighMemoryUsage` | RAM > 90% for 2m | critical |
| `DiskSpaceRunningOut` | Disk > 85% for 5m | warning |
| `InstanceDown` | Target unreachable for 1m | critical |

## Adding Notifications

Edit `prometheus/alertmanager.yml` to add your channel:

```yaml
# Slack example
receivers:
  - name: "default"
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
        channel: '#alerts'
```

## Useful Commands

```bash
# View logs
docker compose logs -f prometheus
docker compose logs -f grafana

# Reload Prometheus config without restart
curl -X POST http://localhost:9090/-/reload

# Stop stack
docker compose down

# Stop and remove volumes (wipes all data)
docker compose down -v
```

## Project Structure

```
.
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml       # Scrape config, targets
│   ├── alert.rules.yml      # Alert thresholds
│   └── alertmanager.yml     # Notification routing
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml   # Auto-connects to Prometheus
        └── dashboards/
            └── dashboard.yml    # Dashboard loader config
```
