# Karan TrailQuest

### End-to-End DevOps, Cloud Infrastructure & GitOps Project

Karan TrailQuest is an adventure travel booking application built
with Flask and MongoDB Atlas, deployed on AWS EC2 using Kubernetes
and an automated GitOps-based CI/CD workflow.

The project demonstrates infrastructure management, containerization,
continuous integration, continuous delivery, Kubernetes orchestration,
secure networking, monitoring, autoscaling, and automated recovery.

## Live Application

- Application: https://karan-trailquest.duckdns.org
- Deployment platform: AWS EC2
- Deployment strategy: GitOps with Argo CD
- Container registry: Docker Hub

The practice environment may be unavailable when the EC2 instance
is stopped.

## Application Features

- Responsive adventure travel interface
- Destination exploration
- Adventure tour booking
- Client-side and server-side validation
- Email and phone number validation
- Custom destination and group size selection
- Travel date validation
- MongoDB Atlas booking storage
- Application health and readiness endpoints
- Prometheus application metrics
- Automated Python unit tests

## Technology Stack

| Category | Technology |
|---|---|
| Application | Python, Flask, Gunicorn |
| Frontend | HTML, CSS, JavaScript |
| Database | MongoDB Atlas |
| Cloud | AWS EC2 |
| Infrastructure as Code | Terraform |
| Version Control | Git, GitHub |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes, kind |
| Continuous Integration | Jenkins |
| Continuous Delivery | Argo CD |
| GitOps Configuration | Kustomize |
| Package Management | Helm |
| Traffic Management | Kubernetes Gateway API |
| Gateway Controller | Envoy Gateway |
| Reverse Proxy | HAProxy |
| Dynamic DNS | DuckDNS |
| Certificate Management | cert-manager |
| TLS Certificates | Let's Encrypt |
| Autoscaling | HPA, Metrics Server |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Notifications | Jenkins and Argo CD Email |
| Automation | Linux, systemd, Bash, Python |

## Project Architecture

```mermaid
flowchart TD
    USER[Application User] --> DNS[DuckDNS]
    DNS --> EC2[AWS EC2]

    TF[Terraform] -. Infrastructure Management .-> EC2

    subgraph HOST[EC2 Host]
        HA[HAProxy]
        JENKINS[Jenkins CI]
        DOCKER[Docker Engine]
        TIMER[Systemd Automation]
    end

    EC2 --> HA

    subgraph K8S[Kubernetes Cluster]
        GW[Gateway API and Envoy Gateway]
        ROUTE[HTTPRoute]
        SVC[Kubernetes Service]
        PODS[TrailQuest Application Pods]
        ARGO[Argo CD]
        HPA[Horizontal Pod Autoscaler]
        MS[Metrics Server]
        PROM[Prometheus]
        GRAFANA[Grafana]
        CERT[cert-manager]
    end

    HA --> GW
    GW --> ROUTE
    ROUTE --> SVC
    SVC --> PODS
    PODS --> DB[(MongoDB Atlas)]

    GW --> ARGO
    GW --> GRAFANA
    GW --> PROM
    GW --> JENKINS

    CERT -. TLS Certificates .-> GW
    TIMER -. DNS Update .-> DNS
    TIMER -. Backend Refresh .-> HA

    DEV[Developer] --> GIT[GitHub]
    GIT --> JENKINS
    JENKINS --> DOCKER
    DOCKER --> HUB[Docker Hub]
    JENKINS --> CONFIG[GitOps Manifests]
    CONFIG --> GIT
    GIT --> ARGO
    ARGO --> PODS
    HUB -. Container Image .-> PODS

    MS --> HPA
    HPA --> PODS
    PODS --> PROM
    PROM --> GRAFANA
```

## CI/CD and GitOps Workflow

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[GitHub]
    B --> C[Jenkins SCM Polling]
    C --> D[Checkout Source Code]
    D --> E[Python Syntax Check]
    E --> F[Install Dependencies]
    F --> G[Run Unit Tests]
    G --> H[Build Docker Image]
    H --> I[Push Image to Docker Hub]
    I --> J[Update GitOps Deployment Manifest]
    J --> K[Commit and Push to GitHub]
    K --> L[Argo CD Detects Change]
    L --> M[Automatic Synchronization]
    M --> N[Kubernetes Rolling Update]
    N --> O[Readiness and Health Verification]
    O --> P[Application Available]
```

### Continuous Integration — Jenkins

Jenkins is responsible for:

- Source code checkout
- Python syntax validation
- Dependency installation
- Automated unit tests
- Docker image build
- Docker Hub image publishing
- GitOps deployment manifest updates
- Git commit and push
- Build success and failure notifications

Container images use traceable tags:

```text
git-<source-commit>-<jenkins-build-number>
```

Jenkins does not directly deploy the application to Kubernetes
in the current GitOps workflow.

### Continuous Delivery — Argo CD

Argo CD continuously reconciles Kubernetes with the desired
configuration stored in GitHub.

Implemented capabilities:

- Automatic synchronization
- Self-healing
- Automatic pruning
- Git-based rollback
- Application health monitoring
- Deployment and health notifications
- HPA-compatible replica management
- Shared resource protection
- Project-based deployment restrictions

GitOps configuration path:

```text
gitops/trailquest/
```

## Infrastructure as Code

Existing AWS infrastructure is managed and inspected using Terraform.

The infrastructure practice includes:

- Existing AWS resource discovery
- Terraform resource import
- EC2 instance state management
- VPC and subnet data sources
- Security Group management
- Security Group rule imports
- Terraform configuration and state comparison
- No-change Terraform plan verification
- Infrastructure protection against accidental destruction

The existing live infrastructure is treated as a protected
practice environment. Infrastructure creation and destruction
exercises are intended for a separate sandbox.

## Kubernetes Deployment

The application runs on a dedicated kind Kubernetes cluster
hosted on AWS EC2.

Implemented Kubernetes resources:

- Namespace
- Deployment
- ReplicaSet
- Pods
- Service
- ConfigMap
- Secret
- HorizontalPodAutoscaler
- HTTPRoute
- ServiceMonitor

### Application Reliability

- Rolling updates
- Readiness probes
- Liveness probes
- CPU and memory resource requests and limits
- Non-root container execution
- Disabled privilege escalation
- Dropped Linux capabilities
- Kubernetes-based application recovery

### Health Endpoints

| Endpoint | Purpose |
|---|---|
| `/health` | Application health |
| `/ready` | Application and database readiness |
| `/metrics` | Internal Prometheus metrics |

The metrics endpoint is restricted from public application access.

## Horizontal Pod Autoscaling

```mermaid
flowchart LR
    PODS[Application Pods] --> MS[Metrics Server]
    MS --> HPA[Horizontal Pod Autoscaler]
    HPA --> DEP[Deployment]
    DEP --> SCALE[2 to 5 Replicas]
    SCALE --> PODS
```

| Configuration | Value |
|---|---|
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| Target CPU utilization | 10% |
| Scaling controller | Kubernetes HPA |

Argo CD ignores changes to the Deployment replica count so that
the Horizontal Pod Autoscaler can manage scaling independently.

The CPU target is intentionally low for autoscaling demonstrations
in this practice environment.

## Networking and HTTPS

```mermaid
flowchart LR
    U[User Browser] --> DNS[DuckDNS]
    DNS --> IP[EC2 Public IP]
    IP --> HA[HAProxy]
    HA --> EG[Envoy Gateway]
    EG --> RT[HTTPRoute]
    RT --> SVC[Kubernetes Service]
    SVC --> APP[Application Pods]
    CM[cert-manager] --> TLS[Let's Encrypt TLS]
    TLS --> EG
```

Networking capabilities:

- Kubernetes Gateway API
- Envoy Gateway
- Hostname-based routing
- HAProxy TCP forwarding
- Dynamic DNS updates
- HTTPS termination
- Automatic certificate management
- HTTP-to-HTTPS redirects for the application and Jenkins
- Authenticated monitoring and administration interfaces

The environment uses permanent DNS names instead of requiring
manual URL changes whenever the EC2 public IP changes.

## Monitoring and Observability

```mermaid
flowchart LR
    APP[Flask Application Metrics] --> SM[ServiceMonitor]
    SM --> PROM[Prometheus]
    NODE[Node Exporter] --> PROM
    KSM[Kube State Metrics] --> PROM
    PROM --> GF[Grafana Dashboards]
```

### Prometheus

Prometheus collects application and Kubernetes metrics,
including:

- HTTP request counters
- HTTP response status codes
- Request duration
- Application availability
- Kubernetes resource metrics
- Node-level metrics
- Autoscaling metrics

### Grafana

Two custom application dashboards are maintained.

#### TrailQuest HPA Monitoring

- Current replicas
- Desired replicas
- Minimum and maximum replicas
- Current CPU utilization
- Target CPU utilization

#### TrailQuest Application Monitoring

- Request rate
- HTTP status codes
- Average response time
- P95 response time
- Successful booking requests
- Application availability

Successful booking metrics appear when the application processes
matching booking requests. These metrics are not a historical
count of all MongoDB bookings.

## Email Notifications

```mermaid
flowchart LR
    J[Jenkins] --> JS[Build Success]
    J --> JF[Build Failure]
    A[Argo CD] --> AS[Deployment Success]
    A --> AF[Sync Failure]
    A --> AD[Health Degraded]
    A --> AH[Health Healthy]
    JS --> EMAIL[Email Notifications]
    JF --> EMAIL
    AS --> EMAIL
    AF --> EMAIL
    AD --> EMAIL
    AH --> EMAIL
```

| Service | Notification |
|---|---|
| Jenkins | Build successful |
| Jenkins | Build failed |
| Argo CD | Deployment successful |
| Argo CD | Synchronization failed |
| Argo CD | Application degraded |
| Argo CD | Application healthy |

Notification credentials are stored separately from application
source code.

Argo CD notification configuration is maintained through Helm
values, with Kubernetes Secrets used for SMTP credentials.

## Automated Restart Recovery

The project supports recovery after a normal EC2 stop/start cycle.

```mermaid
flowchart TD
    A[EC2 Startup] --> B[Docker Starts]
    A --> C[Jenkins Starts]
    A --> D[HAProxy Starts]
    A --> E[Systemd Timers Start]
    B --> F[Kubernetes Recovery]
    E --> G[DuckDNS IP Update]
    E --> H[HAProxy Backend Refresh]
    F --> I[Argo CD Reconciliation]
    F --> J[Monitoring Recovery]
    A --> K[Manual MongoDB IP Allowlist Update]
    K --> L[Database Connectivity]
    I --> M[Application Healthy]
    L --> M
```

Automated recovery includes:

- Docker and Kubernetes startup
- Jenkins startup
- HAProxy startup
- Dynamic DNS refresh
- HAProxy backend refresh
- Argo CD application reconciliation
- Prometheus and Grafana recovery
- HTTPS availability

MongoDB Atlas IP allowlisting remains a manual operation.

## Security Practices

- Kubernetes Secrets for application credentials
- Git-ignored local secrets and environment files
- Jenkins credential management
- Repository-scoped GitHub authentication
- HTTPS access
- Protected application metrics endpoint
- Non-root application containers
- Restricted container privileges
- Argo CD project restrictions
- Terraform destruction protection
- SMTP credentials excluded from Git

This is a single-node DevOps learning environment, not a
production high-availability infrastructure. Additional network
hardening, durable monitoring storage, and disaster recovery
design would be required for production use.

## Repository Structure

```text
Karan-TrailQuest/
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── README.md
├── PROJECT_NOTEBOOK.md
├── static/
├── templates/
├── tests/
├── terraform/
└── gitops/
    └── trailquest/
        ├── configmap.yaml
        ├── deployment.yaml
        ├── service.yaml
        ├── hpa.yaml
        ├── httproute.yaml
        ├── https-route.yaml
        ├── http-redirect.yaml
        ├── servicemonitor.yaml
        └── kustomization.yaml
```

The structure above highlights the current application,
infrastructure and GitOps configuration.

Platform configuration files maintained outside the application
repository are managed separately on the EC2 host.

## Verification and Testing

| Test | Result |
|---|---|
| Terraform import and no-change plan | Passed |
| Python unit tests | Passed |
| Docker image build and push | Passed |
| Kubernetes deployment | Passed |
| Application and database readiness | Passed |
| Horizontal Pod Autoscaling | Passed |
| Gateway API routing | Passed |
| Dynamic DNS updates | Passed |
| HTTPS connectivity | Passed |
| Prometheus scraping | Passed |
| Grafana monitoring | Verified |
| Automatic Jenkins CI | Passed |
| Automatic Argo CD synchronization | Passed |
| Argo CD self-healing | Passed |
| Argo CD automatic pruning | Passed |
| GitOps rollback | Passed |
| Jenkins success and failure emails | Passed |
| Argo CD deployment notification | Passed |
| Argo CD sync failure notification | Passed |
| Argo CD degraded and healthy notifications | Passed |
| Helm notification persistence | Passed |
| EC2 stop/start recovery | Passed |
| TLS renewal configuration | Verified |

Failure and health recovery scenarios were tested using isolated
temporary resources without intentionally disrupting the main
application.

### Future Verification

- Observe actual automatic TLS certificate renewal.
- Verify the booking metric after a new genuine booking.

## Documentation

See [PROJECT_NOTEBOOK.md](PROJECT_NOTEBOOK.md) for the complete
project learning journey, implementation history and architecture
migration details.

### Detailed Technical Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Terraform](docs/TERRAFORM.md)
- [Kubernetes](docs/KUBERNETES.md)
- [Jenkins Cicd](docs/JENKINS-CICD.md)
- [Gitops Argocd](docs/GITOPS-ARGOCD.md)
- [Monitoring](docs/MONITORING.md)
- [Networking Https](docs/NETWORKING-HTTPS.md)
- [Email Notifications](docs/EMAIL-NOTIFICATIONS.md)
- [Restart Recovery](docs/RESTART-RECOVERY.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Commands](docs/COMMANDS.md)

## Author

**Karan Chauhan**

DevOps and Cloud Infrastructure Learning Project

Focus areas:

- AWS Cloud
- Terraform
- Docker
- Kubernetes
- Jenkins
- GitOps
- Argo CD
- Monitoring and Observability
- Infrastructure Automation

## Final End-to-End Verification

Project cleanup and functional testing completed on 16 December 2026.

- Automatic Jenkins CI and GitOps deployment verified.
- Documentation-only CI exclusion verified.
- All five HTTPS websites verified through the browser.
- EC2 restart recovery and automatic DNS updates verified.
- Actual booking submission returned HTTP 201.
- MongoDB stored record independently verified.
- Prometheus booking counter and Grafana dashboard verified.
- HPA automatic scale-up and scale-down verified.
- Configuration recovery backups created and checksums verified.

See [Final Verification and Recovery Guide](docs/FINAL-VERIFICATION.md).

Actual scheduled certificate renewal and full disaster-recovery
restoration remain future verification tasks.
