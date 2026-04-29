# Monitoring

SLIM includes a read-only monitoring view powered by Prometheus and Loki. It is intended for homelab visibility, not a full Grafana replacement, and focuses on quick operational checks directly inside the inventory app.

## Navigation

- **Overview → Monitoring** opens the dedicated monitoring page at `/monitoring`
- Additional routes expose `/monitoring/alerts`, `/monitoring/capacity`, `/monitoring/hosts`, `/monitoring/services`, and `/monitoring/logs`
- The home dashboard at `/` also includes a compact monitoring summary

## Data sources

SLIM reads from:

- **Prometheus** for target health and node metrics
- **Loki** for recent logs and per-service log volume

The current implementation assumes Grafana Alloy or another collector is already sending metrics and logs to those backends.

## What the page shows

- Prometheus reachability and version
- Loki reachability, readiness, and version
- Total monitored targets, healthy targets, and unhealthy targets
- Health grouped by Prometheus job
- Derived alerts for host outages, high resource usage, unhealthy jobs, and elevated service errors
- Suggested runbooks for alerts, including whether an alert has an AI-enabled remediation tool and which agents can use it
- Per-host CPU, memory, and root filesystem usage when `node_exporter_os` metrics are available
- Loki log volume by `service_name` over the last hour
- Recent Loki log lines, optionally filtered by `service_name`
- Optional filtering by a host selected from the SLIM inventory
- Noise filtering for common collector chatter in the log explorer

## Configuration

Set these environment variables in `.env`:

| Variable | Description | Default |
|----------|-------------|---------|
| `MONITORING_PROMETHEUS_URL` | Base URL for Prometheus | unset |
| `MONITORING_LOKI_URL` | Base URL for Loki | unset |
| `MONITORING_TIMEOUT_SECONDS` | Timeout for outbound monitoring API calls | `10` |

## API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/monitoring/overview` | Combined monitoring summary |
| `GET` | `/api/monitoring/alerts` | Derived alerts with suggested runbooks |
| `GET` | `/api/monitoring/logs` | Recent logs, optionally filtered by `service_name` |

All monitoring endpoints accept an optional `host_id` query parameter to scope results to a host from the SLIM inventory. The logs endpoint also accepts `service_name` and `limit`.

## Notes

- Monitoring access follows normal authenticated read access. No extra admin permission is required.
- Admins can run suggested job templates from the Alert Center when the template is executable and has a playbook configured.
- Suggested runbooks can also advertise AI availability when a matching job template has been exposed as an enabled AI tool.
- Loki may still return useful query results even when `/ready` reports not-ready. SLIM surfaces both reachability and readiness so the UI reflects that distinction.
- AI Ops may use sanitized monitoring summaries as context, but it does not receive unrestricted access to raw monitoring backends.
