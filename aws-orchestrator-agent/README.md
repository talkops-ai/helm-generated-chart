# aws-orchestrator-agent Helm Chart

A Bitnami-standard Helm chart for the stateless python backend application `aws-orchestrator-agent`.

This Helm chart bootstraps a aws-orchestrator-agent deployment on a [Kubernetes](http://kubernetes.io) cluster following Bitnami best practices.

## TL;DR

```bash
helm install my-release .
```

## Prerequisites

- Kubernetes 1.19+
- Helm 3.2.0+
- [Traefik Ingress Controller](https://doc.traefik.io/traefik/) (since Traefik IngressRoute CRD is used when Ingress is enabled)

## Installing the Chart

To install the chart with the release name `my-release`:

```bash
helm install my-release .
```

The command deploys aws-orchestrator-agent on the Kubernetes cluster in the default configuration. The [Parameters](#parameters) section lists the parameters that can be configured during installation.

## Uninstalling the Chart

To uninstall/delete the `my-release` deployment:

```bash
helm uninstall my-release
```

The command removes all the Kubernetes components associated with the chart and deletes the release.

## Parameters

### Generic Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas | `1` |
| `image.repository` | Image repository | `talkopsai/aws-orchestrator-agent` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `image.tag` | Image tag | `0.2.0` |
| `imagePullSecrets` | Specify image pull secrets | `[]` |
| `nameOverride` | String to partially override release name | `""` |
| `fullnameOverride`| String to fully override release name | `""` |

### Security and RBAC

| Parameter | Description | Default |
|-----------|-------------|---------|
| `serviceAccount.create` | Create a dedicated ServiceAccount | `true` |
| `serviceAccount.automountServiceAccountToken` | Automount API token | `false` |
| `podSecurityContext.fsGroup` | Pod fsGroup ID | `1000` |
| `securityContext.runAsNonRoot` | Run container as non-root | `true` |
| `securityContext.runAsUser` | Container runAsUser ID | `1000` |
| `securityContext.runAsGroup` | Container runAsGroup ID | `1000` |
| `securityContext.capabilities.drop` | Capabilities to drop | `["ALL"]` |
| `networkPolicy.enabled` | Enable default-deny NetworkPolicy | `true` |

### Service and Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.type` | Kubernetes Service type | `ClusterIP` |
| `service.port` | Service HTTP port | `80` |
| `service.targetPort` | Container target port | `8080` |
| `ingress.enabled` | Enable Traefik IngressRoute | `true` |
| `ingress.entryPoints` | Traefik entrypoints | `["web", "websecure"]` |
| `ingress.hosts` | Ingress Route hosts | `[{host: "api.talkops.ai", path: "/"}]` |
| `ingress.tls.secretName` | TLS Secret name | `api-talkops-ai-tls` |

### Resources and Scaling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.requests.cpu` | CPU request | `500m` |
| `resources.requests.memory` | Memory request | `512Mi` |
| `resources.limits.cpu` | CPU limit | `750m` |
| `resources.limits.memory` | Memory limit | `768Mi` |
| `autoscaling.enabled` | Enable Horizontal Pod Autoscaler | `true` |
| `autoscaling.minReplicas` | Minimum HPA replicas | `2` |
| `autoscaling.maxReplicas` | Maximum HPA replicas | `10` |
| `autoscaling.targetCPUUtilizationPercentage` | HPA CPU target | `70` |
| `pdb.enabled` | Enable PodDisruptionBudget | `true` |
| `pdb.minAvailable` | PDB minimum available pods | `1` |

### Application Config

| Parameter | Description | Default |
|-----------|-------------|---------|
| `config.env` | Key-value pairs for ConfigMap | `{}` |
| `secrets.data` | Key-value pairs for Secret | `{}` |