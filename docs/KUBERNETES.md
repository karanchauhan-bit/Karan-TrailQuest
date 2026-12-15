# Kubernetes Operations

## Current platform

| Setting | Value |
|---|---|
| Cluster | krn-gitops |
| Kubernetes | v1.36.4 |
| Namespace | karan-trailquest |
| Deployment | karan-trailquest-app |
| Service | karan-trailquest-service |
| HPA | karan-trailquest-hpa |
| Container port | 5000 |
| CPU request | 100m |
| CPU limit | 500m |
| Memory request | 128Mi |
| Memory limit | 512Mi |
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| CPU target | 10% |

## Verification

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -n karan-trailquest
kubectl get deployment,svc,hpa -n karan-trailquest
kubectl top pods -n karan-trailquest
```

## Configuration

Current application manifests are stored in gitops/trailquest/.

The MongoDB Secret is maintained outside Git.

Application health endpoints are /health and /ready.

Containers run as non-root with restricted privileges.

Argo CD manages application configuration.
HPA manages the actual replica count.

Do not execute historical direct deployment scripts against
the current GitOps-managed application.
