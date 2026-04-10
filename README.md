# 🔭 monitoring-stack — Kubernetes Monitoring Stack (Prometheus Edition)

A production-grade Helm chart for full-stack observability deployed in a dedicated namespace. Built on **kube-prometheus-stack** (Prometheus + Alertmanager), **Loki** for syslog ingestion, and **Grafana** for dashboards — with alerting at 30-second and 1-minute intervals covering syslogs, SSH/RDP logins, logouts, CPU, memory, and storage.

---

## 📋 Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Stack Components](#stack-components)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Alert Rules](#alert-rules)
- [Accessing Dashboards](#accessing-dashboards)
- [Upgrading](#upgrading)
- [Rollback & Cleanup](#rollback--cleanup)
- [Troubleshooting](#troubleshooting)
- [Scrape & Alert Intervals](#scrape--alert-intervals)

---

## Architecture

```
Nodes
  └── node-exporter        →  CPU, Memory, Disk metrics    (scrape: 30s)
  └── auth-exporter        →  SSH/RDP logins & logouts     (scrape: 30s)
  └── promtail             →  Syslogs + auth.log        →  Loki  (1m)

Prometheus                 →  Scrapes all exporters
                           →  Evaluates alert rules         (30s / 1m)
Alertmanager               →  Routes alerts             →  Slack / Email
Grafana                    →  Dashboards (Prometheus + Loki datasources)
```

---

## Features

| Feature | Detail |
|---|---|
| **CPU Monitoring** | Usage per node with warning (>85%) and critical (>95%) alerts |
| **Memory Monitoring** | Available vs total with warning (>85%) and critical (>95%) alerts |
| **Storage Monitoring** | Disk usage with low (<15%) and critical (<5%) alerts + fill prediction |
| **SSH Login Tracking** | Successful logins, failed attempts, brute-force detection |
| **RDP / Auth Login Tracking** | Login events parsed from `/var/log/auth.log` |
| **Logout Tracking** | Session disconnects and logout time recording |
| **Syslog Ingestion** | Full syslog stream via Promtail → Loki with level labelling |
| **Kernel Log Monitoring** | Kernel panic and OOM kill detection |
| **Off-Hours Login Alerts** | Alerts on logins outside 06:00–22:00 |
| **Root Login Alerts** | Instant alert on any root SSH login |
| **Alerting** | Routed to Slack with separate critical and warning channels |
| **Scrape Intervals** | 30 seconds (resources & auth) / 1 minute (syslogs) |

---

## Stack Components

| Component | Role | Version |
|---|---|---|
| `kube-prometheus-stack` | Prometheus, Alertmanager, kube-state-metrics | 58.x.x |
| `loki-stack` | Syslog and auth log ingestion | 2.10.2 |
| `prometheus-node-exporter` | CPU, memory, disk, process metrics | Bundled |
| `auth-exporter` | Custom DaemonSet — SSH/RDP login parser | Custom |
| `grafana` | Dashboards and visualisation | Bundled with kube-prometheus-stack |
| `alertmanager` | Alert routing and notification | Bundled |
| `promtail` | Log shipping agent | Bundled with Loki stack |

---

## Prerequisites

| Requirement | Version |
|---|---|
| Kubernetes cluster | 1.24+ |
| Helm | 3.x |
| kubectl | Configured and connected to your cluster |

### Check Prerequisites

```bash
kubectl cluster-info
helm version --short
kubectl describe nodes | grep -A 5 "Allocated resources"
kubectl get namespaces
```

---

## Repository Structure

```
monitoring-stack/
├── Chart.yaml                          # Chart metadata and dependencies
├── values.yaml                         # All configuration values
├── charts/                             # Downloaded chart dependencies
│   ├── kube-prometheus-stack-*.tgz
│   └── loki-stack-*.tgz
└── templates/
    ├── prometheus/
    │   └── configmap.yaml              # Prometheus alert rules ConfigMap
    ├── alertmanager/
    │   └── (managed via values.yaml)
    └── auth-exporter/
        └── daemonset.yaml              # SSH/RDP login metrics DaemonSet + Service
```

---

## Installation

### Step 1 — Add Helm Repos & Create Namespace

```bash
# Add required Helm repos
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Verify repos
helm repo list

# Create the dedicated namespace
kubectl create namespace monitoring

# Verify
kubectl get namespace monitoring
```

### Step 2 — Clone and Prepare the Chart

```bash
# Clone the repo
git clone <your-repo-url>
cd monitoring-stack

# Download chart dependencies
helm dependency update

# Verify dependencies downloaded
ls charts/
# Expected:
# kube-prometheus-stack-*.tgz
# loki-stack-*.tgz
```

### Step 3 — Configure Secrets

Before installing, update the Slack webhook in `values.yaml`:

```yaml
kube-prometheus-stack:
  alertmanager:
    config:
      receivers:
        - name: 'default'
          slack_configs:
            - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
```

### Step 4 — Lint & Dry Run

```bash
# Lint — catches YAML and template errors
helm lint . \
  --namespace monitoring \
  --values values.yaml

# Dry run — renders templates without deploying
helm install monitoring . \
  --namespace monitoring \
  --values values.yaml \
  --dry-run \
  --debug 2>&1 | grep -E "^(Error|WARNING)" | head -30
```

> ✅ No output from the dry run means you are clear to install.

### Step 5 — Install

```bash
helm install monitoring . \
  --namespace monitoring \
  --values values.yaml \
  --timeout 10m
```

### Step 6 — Verify the Rollout

```bash
# Watch pods come up in real time
kubectl get pods -n monitoring --watch

# Confirm all pods are Running
kubectl get pods -n monitoring

# Check Helm release status
helm status monitoring --namespace monitoring
```

---

## Configuration

All configuration is managed through `values.yaml`. Key sections to update before deploying:

### Grafana Admin Password

```yaml
kube-prometheus-stack:
  grafana:
    adminPassword: "YourSecurePass"   # ← Change this
```

### Slack Alerting

```yaml
kube-prometheus-stack:
  alertmanager:
    config:
      receivers:
        - name: 'default'
          slack_configs:
            - api_url: 'https://hooks.slack.com/services/REPLACE/WITH/YOURWEBHOOK'
              channel: '#alerts'
              send_resolved: true
```

### Scrape Intervals

```yaml
kube-prometheus-stack:
  prometheus:
    prometheusSpec:
      scrapeInterval: 30s          # Global default scrape interval
      evaluationInterval: 30s      # Global alert evaluation interval
```

Per-job overrides in `additionalScrapeConfigs`:

```yaml
additionalScrapeConfigs:
  - job_name: node-metrics
    scrape_interval: 30s           # Resources at 30s
  - job_name: syslog-metrics
    scrape_interval: 1m            # Syslogs at 1m
```

### Retention Period

```yaml
kube-prometheus-stack:
  prometheus:
    prometheusSpec:
      retention: 15d               # Increase for longer metric retention
```

### Resource Limits (for small or local clusters)

```yaml
kube-prometheus-stack:
  prometheus:
    prometheusSpec:
      resources:
        requests:
          cpu: 200m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
  grafana:
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 200m
        memory: 256Mi
```

---

## Alert Rules

All rules are defined in `templates/prometheus/configmap.yaml`.

> ⚠️ **Important — Helm Template Escaping**
> All Prometheus template expressions (`{{ $labels.instance }}`) inside the ConfigMap
> must be wrapped in backtick raw string blocks to prevent Helm from interpreting them:
> ```yaml
> summary: "High CPU on {{` {{ $labels.instance }} `}}"
> ```

### Resource Rules — evaluated every 30s

| Alert | Condition | Severity | Fires After |
|---|---|---|---|
| `HighCPUUsage` | CPU > 85% | warning | 1 minute |
| `CriticalCPUUsage` | CPU > 95% | critical | 30 seconds |
| `HighMemoryUsage` | Memory > 85% | warning | 1 minute |
| `CriticalMemoryUsage` | Memory > 95% | critical | 30 seconds |
| `LowDiskSpace` | Disk < 15% free | warning | 1 minute |
| `CriticalDiskSpace` | Disk < 5% free | critical | 30 seconds |
| `DiskWillFillIn4Hours` | Predictive linear fill model | critical | 30 seconds |

### Auth / Login Rules — evaluated every 30s

| Alert | Condition | Severity | Fires After |
|---|---|---|---|
| `SSHBruteForce` | > 10 failed logins in 5m | critical | 30 seconds |
| `RootSSHLogin` | Any root SSH login detected | critical | Instant (0s) |
| `OffHoursLogin` | Login before 6am or after 10pm | warning | 30 seconds |
| `MultipleLogouts` | > 5 logouts in 5m | warning | 30 seconds |

### Syslog Rules — evaluated every 1m

| Alert | Condition | Severity | Fires After |
|---|---|---|---|
| `SyslogErrorSpike` | > 50 syslog errors in 5m | warning | 1 minute |
| `KernelPanic` | Kernel panic detected | critical | Instant (0s) |
| `OOMKill` | OOM kill event | critical | Instant (0s) |

---

## Auth Exporter

The `auth-exporter` is a custom DaemonSet that runs on every node. It contains two containers:

| Container | Role |
|---|---|
| `auth-exporter` | Runs `node-exporter` in textfile mode, exposes `/metrics` on port `9102` |
| `auth-parser` | Shell script that parses `/var/log/auth.log` every 30 seconds and writes `.prom` metrics |

### Metrics Exposed

| Metric | Description |
|---|---|
| `ssh_successful_logins_total` | Total successful SSH logins |
| `ssh_failed_logins_total` | Total failed SSH login attempts |
| `ssh_logouts_total` | Total SSH session logouts |
| `auth_root_logins_total` | Total root SSH login events |
| `auth_last_scrape_timestamp` | Unix timestamp of last auth.log parse |

---

## Syslog Ingestion

Promtail is configured to ingest logs from three sources:

| Source | Path / Method | Labels Applied |
|---|---|---|
| Syslog UDP | `0.0.0.0:1514` | `job=syslog`, `level` |
| Auth log | `/var/log/auth.log` | `job=auth`, `event`, `user`, `src_ip` |
| Syslog file | `/var/log/syslog` | `job=syslog-file`, `level` |

Configure rsyslog on each node to forward to Promtail:

```bash
# /etc/rsyslog.d/99-promtail.conf
*.* @127.0.0.1:1514;RSYSLOG_SyslogProtocol23Format
```

```bash
sudo systemctl restart rsyslog
```

---

## Accessing Dashboards

```bash
# Grafana — Main dashboards
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# http://localhost:3000  |  admin / YourSecurePass

# Prometheus — Query and explore metrics
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
# http://localhost:9090

# Alertmanager — View alert routing and silences
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring
# http://localhost:9093
```

### Pre-loaded Grafana Dashboards

| Dashboard | Grafana ID | Covers |
|---|---|---|
| Node Exporter Full | 1860 | CPU, memory, disk, network per node |
| Loki Logs | 13639 | Syslog viewer and search |
| Auth Log Analysis | 13766 | Login, logout, failed auth events |
| Alertmanager Overview | 9578 | Active alerts and routing status |

---

## Upgrading

```bash
# After making changes to values.yaml or templates
helm upgrade monitoring . \
  --namespace monitoring \
  --values values.yaml \
  --timeout 10m

# View release history
helm history monitoring --namespace monitoring
```

---

## Rollback & Cleanup

### Roll Back to a Previous Release

```bash
# View history
helm history monitoring --namespace monitoring

# Roll back to revision 1
helm rollback monitoring 1 --namespace monitoring
```

### Full Cleanup

```bash
# Uninstall the monitoring stack
helm uninstall monitoring --namespace monitoring

# Delete the namespace entirely (removes all resources)
kubectl delete namespace monitoring

# Confirm cleanup
helm list -A
kubectl get namespaces | grep monitoring
```

---

## Troubleshooting

| Symptom | Command |
|---|---|
| Pod stuck `Pending` | `kubectl describe pod <name> -n monitoring` |
| Pod `CrashLoopBackOff` | `kubectl logs <name> -n monitoring --previous` |
| Install timeout | `kubectl get pods -n monitoring` then describe stuck pods |
| Template parse error | `helm lint . --values values.yaml` |
| No metrics in Grafana | Check Prometheus targets at `http://localhost:9090/targets` |
| Alerts not firing | Check rules at `http://localhost:9090/rules` |
| `$labels` parse error | Wrap all `{{ }}` expressions in backtick raw string blocks |
| `context deadline exceeded` | Re-run install without `--wait`, monitor pods manually |

### Useful Debug Commands

```bash
# Check all events in namespace sorted by time
kubectl get events -n monitoring --sort-by='.lastTimestamp' | tail -20

# Check Prometheus scrape targets
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
# Then visit: http://localhost:9090/targets

# Validate YAML syntax before installing
python3 -c "import yaml; yaml.safe_load(open('values.yaml'))" && echo "YAML valid"

# Check auth-exporter is producing metrics
kubectl exec -n monitoring <auth-exporter-pod> -- cat /metrics/auth.prom

# View promtail logs for syslog ingestion issues
kubectl logs -n monitoring <promtail-pod> --tail=50
```

### Common Errors and Fixes

| Error | Fix |
|---|---|
| `parse error: undefined variable "$labels"` | Wrap `{{ $labels.* }}` in backtick blocks: `{{` ` {{ $labels.instance }} ` `}}` |
| `path "./monitoring-stack" not found` | Run `helm install` from inside the chart directory using `.` not `./monitoring-stack` |
| `mkdir /monitoring-stack: permission denied` | Run `cd ~` first, never run helm commands from `/` |
| `context deadline exceeded` | Remove `--wait` flag, monitor pods manually with `kubectl get pods --watch` |

---

## Scrape & Alert Intervals Summary

| Metric Group | Scrape Interval | Evaluation Interval |
|---|---|---|
| CPU, Memory, Disk | 30s | 30s |
| SSH / Auth events | 30s | 30s |
| Syslog metrics | 1m | 1m |
| Kubernetes state metrics | 30s | 30s |

---

## Why Prometheus vs VictoriaMetrics

This chart uses the standard **kube-prometheus-stack**. If your cluster has limited resources or you need longer retention without extra tooling, consider the [VictoriaMetrics edition](./README-victoriametrics.md) of this chart which offers lower memory usage, faster queries, and built-in long-term storage.

| | Prometheus | VictoriaMetrics |
|---|---|---|
| Memory usage | Higher | 5–10x lower |
| Storage | Standard | Up to 70% less |
| PromQL support | Native | Full compatibility |
| Setup complexity | Single phase | Two phase (operator first) |
| Long-term storage | Needs Thanos | Built-in |

---

## Author

**Jimmi Nganga**
Namespace: `monitoring`
Stack: Prometheus · Alertmanager · Loki · Grafana · Promtail · Node Exporter

---

## License

MIT — free to use, modify, and distribute.
