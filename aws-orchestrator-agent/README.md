# aws-orchestrator-agent

A Helm chart for deploying the aws-orchestrator-agent Python backend application on Kubernetes.

## Installation

```bash
helm install my-release .
```

## Features
- Scalable stateless microservice
- Ingress support via Traefik IngressRoute
- Horizontal Pod Autoscaler (HPA) and PodDisruptionBudget (PDB)
- NetworkPolicy security restrictions
- Environment variable injection via ConfigMap and Secret

## Configuration
See `values.yaml` for default configuration values.