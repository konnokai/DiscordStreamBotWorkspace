---
name: Grafana production query access
description: PowerShell access to production Prometheus and Loki through Grafana
---

# Grafana production query access

- When Grafana MCP falls back to `localhost:3000`, it may not have the current Grafana environment variables. A new PowerShell process successfully read the user-scope `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN` values and used Grafana's HTTP API instead.
- Discover data source UIDs with `GET {GRAFANA_URL}/api/datasources`. Query Prometheus and Loki through `/api/datasources/proxy/uid/{uid}/...` with a Bearer header. Do not print or store the token value.
- The verified data source types were Prometheus and Loki. Re-discover UIDs before relying on old values. Related: [[grafana-loki-log-dashboard]], [[grafana-coordinator-dashboard]].
