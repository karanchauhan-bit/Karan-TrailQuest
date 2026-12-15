# Current Project Architecture

Karan TrailQuest runs on AWS EC2 using a dedicated kind Kubernetes cluster.

## Technology responsibilities

| Component | Responsibility |
|---|---|
| Terraform | Existing AWS infrastructure management |
| Jenkins | Continuous integration |
| Docker Hub | Container image registry |
| GitHub | Source code and desired deployment state |
| Argo CD | Continuous delivery |
| Envoy Gateway | Kubernetes traffic routing |
| HAProxy | Host-level TCP forwarding |
| DuckDNS | Dynamic DNS |
| cert-manager | TLS certificate management |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |
| HPA | Application autoscaling |

## Application traffic

```mermaid
flowchart LR
    U[Browser] --> D[DuckDNS]
    D --> H[HAProxy]
    H --> E[Envoy Gateway]
    E --> R[HTTPRoute]
    R --> S[Service]
    S --> P[Application Pods]
    P --> M[(MongoDB Atlas)]
```

## Delivery workflow

```mermaid
flowchart LR
    G[GitHub] --> J[Jenkins]
    J --> D[Docker Hub]
    J --> C[GitOps Commit]
    C --> A[Argo CD]
    A --> K[Kubernetes]
    D --> K
```

Jenkins runs directly on the EC2 host.
Argo CD and monitoring services run inside Kubernetes.

Docker Compose and NGINX Ingress are historical implementations,
not current runtime components.

This is a single-node learning environment without infrastructure
high availability.

See [Project Notebook](../PROJECT_NOTEBOOK.md) for migration history.
