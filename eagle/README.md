# eagle

A Helm chart to deploy the Eagle application — a highly-available, horizontally autoscalable service with built-in metrics and centralized logging. This chart integrates with PostgreSQL for persistent state, includes init containers for readiness and migrations, and provides sidecars for metrics export and log shipping.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [From Helm Repository](#from-helm-repository)
  - [Local / Development Install](#local--development-install)
  - [Uninstall](#uninstall)
- [Configuration](#configuration)
  - [Parameters](#parameters)
  - [Custom values examples](#custom-values-examples)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)
- [Upgrading and Rollback](#upgrading-and-rollback)
- [FAQ](#faq)
- [Support](#support)

## Features

- **Horizontal Pod Autoscaling (HPA)** enabled out-of-the-box
- **High Availability** support via replica configuration and readiness checks
- **Prometheus metrics exporter** sidecar integrated
- **Centralized logging** via logging sidecar
- **Integrated PostgreSQL dependency** with init containers for migration

## Prerequisites

- Kubernetes cluster version **1.20+**
- Helm **3.0+**
- Access to a container registry for the application image
- (Optional) Prometheus server to scrape the provided metrics exporter

Useful references:
- Helm docs: https://helm.sh/docs/
- Bitnami PostgreSQL chart (dependency example): https://github.com/bitnami/charts/tree/master/bitnami/postgresql
- Prometheus exporter best practices: https://prometheus.io/docs/introduction/overview/

## Installation

### From Helm Repository

If a public Helm repository is available for this chart (replace <repo-url> and <chart-repo-name> with real values):

```bash
helm repo add eagle-repo <repo-url>
helm repo update
helm install my-eagle eagle-repo/eagle --namespace eagle --create-namespace
```

### Local / Development Install

To install from a local chart directory (useful for development):

```bash
# From the chart root directory
helm install my-eagle ./chart/eagle --namespace eagle --create-namespace
```

### Uninstall

```bash
helm uninstall my-eagle -n eagle
kubectl delete namespace eagle --ignore-not-found
```

## Configuration

Below are the most commonly used configuration parameters. All configuration values can be set in a YAML file and passed to helm using `-f values.yaml` or via `--set` on the command line.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| replicaCount | int | 3 | Number of application replicas (HA). |
| image.repository | string | myorg/eagle | Application image repository. |
| image.tag | string | latest | Image tag to deploy. |
| service.port | int | 8080 | Port the app listens on. |
| resources | object | See defaults | CPU/Memory requests and limits. |
| hpa.enabled | bool | true | Enable Horizontal Pod Autoscaler. |
| hpa.targetCPUUtilizationPercentage | int | 65 | Target CPU utilization for HPA. |
| postgres.enabled | bool | true | Enable embedded postgres sub-chart (can use external DB). |
| postgres.postgresqlPassword | string | random | Password for Postgres (override for production). |
| logging.enabled | bool | true | Enable log shipping sidecar. |

(There are additional advanced parameters in the chart — use `helm show values` for a complete list.)

### Custom values examples

values-dev.yaml:

```yaml
replicaCount: 1
image:
  repository: myorg/eagle
  tag: dev-1.0.0
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "200m"
    memory: "256Mi"
hpa:
  enabled: false
postgres:
  enabled: true
  postgresqlPassword: devpass
logging:
  enabled: true
metrics:
  enabled: true
```

Install using the custom values:

```bash
helm install my-eagle ./chart/eagle -n eagle -f values-dev.yaml
```

## Usage Examples

Basic installation (default values):

```bash
helm install my-eagle ./chart/eagle -n eagle --create-namespace
```

If you want to use an external PostgreSQL, disable the bundled chart and provide connection info:

```bash
helm install my-eagle ./chart/eagle -n eagle \
  --set postgres.enabled=false \
  --set externalDatabase.host=pg.example.local \
  --set externalDatabase.port=5432 \
  --set externalDatabase.user=eagle_user \
  --set externalDatabase.password=securepassword \
  --set externalDatabase.database=eagledb
```

## Troubleshooting

- Pod CrashLoopBackOff
  - Check init containers (wait-for-postgresql and schema-migrate) logs:

```bash
kubectl -n eagle logs <pod-name> -c wait-for-postgresql
kubectl -n eagle logs <pod-name> -c schema-migrate
```

- Database connection issues
  - Ensure Postgres is ready: `kubectl -n eagle get pods -l app.kubernetes.io/name=postgresql`
  - If using external DB, verify network policies and credentials.

- Metrics not visible in Prometheus
  - Verify metrics exporter sidecar is running and exposing /metrics
  - Confirm Prometheus scrape config points to the pod service/endpoint

- High memory/cpu usage
  - Inspect container metrics: `kubectl top pods -n eagle`
  - Tune resources in values.yaml and adjust HPA targets

## Upgrading and Rollback

Upgrade the release with a new chart or values:

```bash
helm upgrade my-eagle ./chart/eagle -n eagle -f values.yaml
```

If upgrade causes issues, rollback to previous revision:

```bash
helm rollback my-eagle <revision> -n eagle
# List revisions:
helm history my-eagle -n eagle
```

Migration notes:
- If database schema changes are included in the chart, ensure `schema-migrate` init container has completed before allowing traffic.
- For major schema changes, perform backup and a staged rollout (canary/blue-green).

## FAQ

Q: Can I use an external PostgreSQL instance?
A: Yes. Set `postgres.enabled=false` and provide the `externalDatabase` connection values.

Q: How do I disable the logging sidecar?
A: Set `logging.enabled=false` in your values file.

Q: What Prometheus labels does the metrics exporter expose?
A: The exporter exposes standard metrics at `/metrics` and includes pod/instance labels; customize via `metrics.*` values.

## Support

For issues, open an issue on the chart repository or contact the maintainer. For general Helm questions, consult the Helm documentation: https://helm.sh/docs/

## Architecture & Resource Guidelines

Recommended resource tiers (example):
- DEV: CPU 100m/200m, Mem 128Mi/256Mi
- STAGING: CPU 250m/500m, Mem 192Mi/384Mi
- PROD: CPU 400m/800m, Mem 384Mi/768Mi

Scaling strategy: HPA configured by default with environment-specific min/max replicas and CPU targets. Tune `hpa.*` values per environment.

---

For the complete list of values and advanced configuration, run:

```bash
helm show values ./chart/eagle
```
