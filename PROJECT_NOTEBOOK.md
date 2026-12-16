# Karan TrailQuest — Project Notebook

> **Documentation updated: 15 December 2026**
>
> Phases 1–26 describe the original application and DevOps setup.
> Docker Compose, NGINX Ingress, direct Jenkins Kubernetes deployment,
> manual hostname updates and monitoring port-forwarding are historical.
> Do not execute the historical deployment commands against the current
> GitOps cluster.
>
> Phases 27 onward document the infrastructure practice, architecture
> migrations and current GitOps implementation.
> See README.md for the current architecture.


This notebook documents the complete local-to-EC2 DevOps workflow for the Karan TrailQuest application.

The project uses:

- Flask
- MongoDB Atlas
- Docker
- Docker Compose
- Jenkins CI/CD
- Kubernetes with kind
- NGINX Ingress
- Metrics Server
- Horizontal Pod Autoscaler
- Prometheus
- Grafana
- Prometheus ServiceMonitor

---

## Phase 1 — Pull and inspect

Clone or update the project repository:

```bash
git pull origin main
git status
tree -a -L 3
```

Repository:

```text
https://github.com/karanchauhan-bit/Karan-TrailQuest.git
```

Main project structure:

```text
Dockerfile
Jenkinsfile
PROJECT_NOTEBOOK.md
README.md
app.py
compose.yaml
requirements.txt

k8s/
  namespace.yaml
  configmap.yaml
  secret.example.yml
  secret.yml
  app-deployment.yaml
  app-service.yaml
  ingress.yaml
  hpa.yaml
  servicemonitor.yaml

scripts/
  deploy.sh
  health_check.sh

static/
templates/
tests/
```

---

## Phase 2 — Local environment checks

Verify required tools:

```bash
python3 --version
git --version
docker --version
docker compose version
kubectl version --client
kind version
```

Check Git status:

```bash
git status
```

---

## Phase 3 — Python virtual environment

Create the virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run tests:

```bash
python -m unittest discover -s tests -v
```

All tests should pass before continuing.

---

## Phase 4 — MongoDB Atlas

Create a MongoDB Atlas cluster, database user and network access rule.

Copy the environment template:

```bash
cp .env.example .env
```

Edit `.env` and configure the real MongoDB Atlas URI.

Never commit the real URI.

Database:

```text
karan_trailquest
```

Collection:

```text
bookings
```

The real MongoDB connection string must remain private.

---

## Phase 5 — Run Flask locally

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Start Flask:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

Health endpoint:

```text
http://127.0.0.1:5000/health
```

Metrics endpoint:

```text
http://127.0.0.1:5000/metrics
```

Submit a booking and verify it in MongoDB Atlas Data Explorer:

```text
karan_trailquest -> bookings
```

---

## Phase 6 — Docker Compose

Build and run:

```bash
docker compose up --build
```

Check containers:

```bash
docker compose ps
```

Health check:

```bash
curl http://127.0.0.1:5000/health
```

Metrics check:

```bash
curl http://127.0.0.1:5000/metrics
```

Stop:

```bash
docker compose down
```

---

## Phase 7 — Local Kubernetes checks

Check the kind cluster:

```bash
kind get clusters
kubectl get nodes
```

Check ingress:

```bash
kubectl get ingressclass
kubectl get pods -n ingress-nginx
```

Check Metrics Server:

```bash
kubectl top nodes
```

NGINX Ingress Controller and Metrics Server must be working before testing HPA.

---

## Phase 8 — Kubernetes secret

Create the local secret file:

```bash
cp k8s/secret.example.yml k8s/secret.yml
```

Edit:

```text
k8s/secret.yml
```

Replace the placeholder with the real MongoDB Atlas URI.

The secret must use:

```text
namespace: karan-trailquest
secret name: karan-trailquest-secret
key: MONGO_URI
```

Never commit:

```text
k8s/secret.yml
```

Verify that Git ignores it:

```bash
git status --short
```

---

## Phase 9 — Build and deploy to local Kubernetes

Build the Docker image according to the local kind workflow.

Deploy using:

```bash
IMAGE_REPO=karan1989/karan-trailquest \
IMAGE_TAG=latest \
bash scripts/deploy.sh
```

Verify:

```bash
kubectl get all -n karan-trailquest
kubectl get ingress -n karan-trailquest
kubectl get hpa -n karan-trailquest
kubectl top pods -n karan-trailquest
```

---

## Phase 10 — Local friendly URL

For local Kubernetes testing, add a hosts entry that resolves:

```text
trailquest.local
```

to the address used by the local NGINX Ingress setup.

Then open:

```text
http://trailquest.local
```

---

## Phase 11 — EC2 environment checks

Before deploying to EC2, verify all dependencies.

Run:

```bash
git --version
python3 --version
docker --version
docker compose version
kubectl version --client
kind version
kind get clusters
kubectl get nodes
sudo systemctl status jenkins
kubectl get ingressclass
kubectl get pods -A | grep ingress
kubectl top nodes
```

Verify Jenkins can access Kubernetes:

```bash
sudo -u jenkins kubectl get nodes
```

Do not deploy until the required components are healthy.

---

## Phase 12 — EC2 prerequisites

Required components:

- Docker
- kind Kubernetes cluster
- kubectl
- Jenkins
- Jenkins access to kubeconfig
- NGINX Ingress Controller
- Metrics Server
- Docker Hub credentials in Jenkins
- Jenkins Secret File credential for MongoDB
- Prometheus
- Grafana
- Prometheus Operator
- EC2 Security Group allowing required traffic

The Kubernetes namespace used by the application is:

```text
karan-trailquest
```

The monitoring namespace is:

```text
monitoring
```

---

## Phase 13 — Jenkins credentials

Docker Hub Jenkins credential:

```text
dockerhub-credentials
```

MongoDB Kubernetes secret credential:

```text
mongodb-k8s-secret
```

The Jenkins credential `mongodb-k8s-secret` must be a Secret File containing the real Kubernetes Secret manifest.

It must use:

```text
namespace: karan-trailquest
secret name: karan-trailquest-secret
key: MONGO_URI
```

Never paste real credentials into the Jenkinsfile or Git repository.

---

## Phase 14 — Jenkins CI/CD deployment

The Jenkins pipeline performs:

1. Git checkout
2. Python syntax check
3. Dependency installation
4. Unit tests
5. Docker image build
6. Docker Hub push
7. Kubernetes deployment
8. ServiceMonitor deployment when the CRD exists
9. Rollout verification
10. Health check

Docker image repository:

```text
karan1989/karan-trailquest
```

Each Jenkins build uses the Jenkins build number as the Docker image tag.

Example:

```text
karan1989/karan-trailquest:<BUILD_NUMBER>
```

After Jenkins completes successfully, verify:

```bash
kubectl get pods -n karan-trailquest
kubectl get svc -n karan-trailquest
kubectl get ingress -n karan-trailquest
kubectl get hpa -n karan-trailquest
kubectl top pods -n karan-trailquest
```

The application is exposed using NGINX Ingress on standard HTTP rather than an application port such as `:5000`.

EC2 application hostname:

```text
trailquest.ec2
```

Application URL:

```text
http://trailquest.ec2
```

---

## Phase 15 — Horizontal Pod Autoscaler

Final HPA configuration:

```text
Minimum replicas: 2
Maximum replicas: 5
CPU target: 10%
```

Verify:

```bash
kubectl get hpa -n karan-trailquest
```

Expected pattern:

```text
cpu: <current>%/10%
MINPODS: 2
MAXPODS: 5
```

Check current pod CPU:

```bash
kubectl top pods -n karan-trailquest
```

### HPA load test

Generate HTTP traffic:

```bash
kubectl run load-generator -n karan-trailquest \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh -c 'for i in 1 2 3 4 5; do while true; do wget -q -O- http://karan-trailquest-service/ >/dev/null; done & done; wait'
```

Monitor scaling:

```bash
kubectl get hpa -n karan-trailquest -w
```

Check pods:

```bash
kubectl get pods -n karan-trailquest
```

Delete the load generator:

```bash
kubectl delete pod load-generator -n karan-trailquest
```

After load decreases, HPA should eventually scale back toward the minimum replica count.

---

## Phase 16 — Application Prometheus metrics

The Flask application exposes:

```text
/metrics
```

Prometheus Python client dependency:

```text
prometheus-client
```

Custom metrics include:

```text
trailquest_http_requests_total
trailquest_http_request_duration_seconds
```

Request counter labels:

```text
method
route
status_code
```

The application intentionally uses:

```text
1 Gunicorn worker per Kubernetes pod
```

This keeps the Prometheus application counters consistent within each pod.

Kubernetes performs horizontal scaling across multiple pods.

---

## Phase 17 — ServiceMonitor

ServiceMonitor manifest:

```text
k8s/servicemonitor.yaml
```

Verify the ServiceMonitor:

```bash
kubectl get servicemonitor -n karan-trailquest
```

Detailed view:

```bash
kubectl describe servicemonitor karan-trailquest -n karan-trailquest
```

The ServiceMonitor tells Prometheus to scrape:

```text
/metrics
```

from the Karan TrailQuest Kubernetes Service.

Scrape configuration:

```text
interval: 15s
scrapeTimeout: 5s
```

The ServiceMonitor uses:

```text
release: monitoring
```

so that it is discovered by the kube-prometheus-stack Prometheus instance.

---

## Phase 18 — Prometheus monitoring

Prometheus runs inside:

```text
monitoring
```

Check monitoring pods:

```bash
kubectl get pods -n monitoring
```

Check application scrape targets using Prometheus.

### EC2 Prometheus port-forward

Run on EC2:

```bash
kubectl port-forward \
  -n monitoring \
  service/monitoring-kube-prometheus-prometheus \
  9090:9090
```

Keep this terminal running.

### Local SSH tunnel

Run from the local machine:

```bash
ssh -i "ec2-project-key.pem" \
  -L 9090:127.0.0.1:9090 \
  ubuntu@<EC2_PUBLIC_IP>
```

Open:

```text
http://127.0.0.1:9090
```

### Verify application targets

PromQL:

```promql
up{namespace="karan-trailquest"}
```

Expected value:

```text
1
```

for every current application target.

### Verify application metrics

```promql
trailquest_http_requests_total
```

Example route labels:

```text
route="health"
route="ready"
route="create_booking"
```

---

## Phase 19 — Grafana monitoring

Grafana runs inside the Kubernetes monitoring namespace.

### EC2 Grafana port-forward

Run on EC2:

```bash
kubectl port-forward \
  -n monitoring \
  service/monitoring-grafana \
  3000:80
```

Keep this terminal running.

### Local SSH tunnel

Run from the local machine:

```bash
ssh -i "ec2-project-key.pem" \
  -L 3000:127.0.0.1:3000 \
  ubuntu@<EC2_PUBLIC_IP>
```

Open:

```text
http://127.0.0.1:3000
```

Prometheus and Grafana remain private and are not directly exposed publicly.

---

## Phase 20 — Grafana HPA dashboard

Dashboard:

```text
Karan TrailQuest HPA Monitoring
```

Panels:

- Current Replicas
- Desired Replicas
- Minimum Replicas
- Maximum Replicas
- Current CPU %
- Target CPU %

### Current replicas

```promql
kube_horizontalpodautoscaler_status_current_replicas{
  namespace="karan-trailquest",
  horizontalpodautoscaler="karan-trailquest-hpa"
}
```

### Desired replicas

```promql
kube_horizontalpodautoscaler_status_desired_replicas{
  namespace="karan-trailquest",
  horizontalpodautoscaler="karan-trailquest-hpa"
}
```

### Minimum replicas

```promql
kube_horizontalpodautoscaler_spec_min_replicas{
  namespace="karan-trailquest",
  horizontalpodautoscaler="karan-trailquest-hpa"
}
```

### Maximum replicas

```promql
kube_horizontalpodautoscaler_spec_max_replicas{
  namespace="karan-trailquest",
  horizontalpodautoscaler="karan-trailquest-hpa"
}
```

### Current CPU %

```promql
100 *
sum(
  rate(container_cpu_usage_seconds_total{
    namespace="karan-trailquest",
    container="karan-trailquest"
  }[2m])
)
/
sum(
  kube_pod_container_resource_requests{
    namespace="karan-trailquest",
    container="karan-trailquest",
    resource="cpu",
    unit="core"
  }
)
```

### Target CPU %

```promql
kube_horizontalpodautoscaler_spec_target_metric{
  namespace="karan-trailquest",
  horizontalpodautoscaler="karan-trailquest-hpa",
  metric_name="cpu",
  metric_target_type="utilization"
}
```

Final target should show:

```text
10
```

---

## Phase 21 — Grafana application dashboard

Dashboard:

```text
Karan TrailQuest Application Monitoring
```

Panels:

- Request Rate
- HTTP Status Codes
- Average Response Time
- P95 Response Time
- Booking Requests
- App Availability

### Request Rate

```promql
sum by (route, method) (
  rate(trailquest_http_requests_total[5m])
)
```

### HTTP Status Codes

```promql
sum by (status_code) (
  rate(trailquest_http_requests_total[5m])
)
```

### Average Response Time

Milliseconds:

```promql
1000 *
sum(
  rate(trailquest_http_request_duration_seconds_sum[5m])
)
/
sum(
  rate(trailquest_http_request_duration_seconds_count[5m])
)
```

### P95 Response Time

Milliseconds:

```promql
1000 *
histogram_quantile(
  0.95,
  sum by (le) (
    rate(trailquest_http_request_duration_seconds_bucket[5m])
  )
)
```

### Successful Booking Requests

```promql
sum(
  trailquest_http_requests_total{
    route="create_booking",
    status_code="201"
  }
)
```

### App Availability

```promql
min(
  up{
    namespace="karan-trailquest",
    job="karan-trailquest-service"
  }
)
```

Interpretation:

```text
1 = healthy
0 = at least one target is unavailable
```

---

## Phase 22 — Final application verification

Check Kubernetes nodes:

```bash
kubectl get nodes
```

Check app pods:

```bash
kubectl get pods -n karan-trailquest
```

Check service:

```bash
kubectl get svc -n karan-trailquest
```

Check ingress:

```bash
kubectl get ingress -n karan-trailquest
```

Check HPA:

```bash
kubectl get hpa -n karan-trailquest
```

Check resource usage:

```bash
kubectl top pods -n karan-trailquest
```

Check ServiceMonitor:

```bash
kubectl get servicemonitor -n karan-trailquest
```

Check monitoring stack:

```bash
kubectl get pods -n monitoring
```

Test health endpoint:

```bash
curl http://trailquest.ec2/health
```

Test application:

```text
http://trailquest.ec2
```

Submit a booking and verify:

1. Browser receives a successful booking reference.
2. MongoDB Atlas contains the booking.
3. Prometheus receives the new application metric.
4. Grafana Booking Requests panel updates.

---

## Phase 23 — EC2 stop/start checklist

EC2 Public IPv4 may change after an instance stop/start.

After starting EC2 again, first check the new Public IPv4 address.

### Update local hosts file

Check:

```bash
grep trailquest.ec2 /etc/hosts
```

The entry should be:

```text
<EC2_PUBLIC_IP> trailquest.ec2
```

Update the old IP when required.

### Update MongoDB Atlas

MongoDB Atlas Network Access must contain:

```text
<EC2_PUBLIC_IP>/32
```

Wait until the entry shows:

```text
Active
```

### SSH to EC2

```bash
ssh -i "ec2-project-key.pem" ubuntu@<EC2_PUBLIC_IP>
```

### Check Kubernetes

```bash
kubectl get nodes
kubectl get pods -n karan-trailquest
kubectl get hpa -n karan-trailquest
kubectl get pods -n monitoring
kubectl get servicemonitor -n karan-trailquest
```

### Recreate monitoring access

Prometheus and Grafana port-forward processes do not survive an EC2 stop/start.

Restart their Kubernetes port-forwards and local SSH tunnels when required.

---

## Phase 24 — Networking notes

The TrailQuest application is accessed directly through Kubernetes NGINX Ingress:

```text
http://trailquest.ec2
```

No application port-forward is required for normal access.

Prometheus and Grafana remain private and use:

```text
kubectl port-forward
+
SSH local tunnel
```

for access.

### Office network filtering

Some office networks using FortiGuard or similar filtering may block:

```text
http://trailquest.ec2
```

because it is a custom local hostname.

The application has been verified to work using a mobile hotspot.

This type of block is a network policy issue, not a Kubernetes or application failure.

---

## Phase 25 — Security rules

Never commit:

```text
.env
k8s/secret.yml
```

Never store the MongoDB URI directly inside:

- GitHub
- Jenkinsfile
- Dockerfile
- Kubernetes Deployment YAML

Never place GitHub Personal Access Tokens directly inside the Git remote URL.

Use normal credential handling instead.

Prometheus and Grafana should remain private unless authentication and secure exposure are configured.

---

## Phase 26 — Final project architecture

```text
User Browser
     |
     v
EC2 Public IP
     |
     v
NGINX Ingress
     |
     v
Kubernetes Service
     |
     v
Flask Application Pods
     |
     v
MongoDB Atlas
```

CI/CD:

```text
GitHub
   |
   v
Jenkins
   |
   +--> Run Tests
   |
   +--> Build Docker Image
   |
   +--> Push to Docker Hub
   |
   +--> Deploy to Kubernetes
   |
   +--> Health Check
```

Monitoring:

```text
Flask /metrics
      |
      v
ServiceMonitor
      |
      v
Prometheus
      |
      v
Grafana
```

Autoscaling:

```text
Metrics Server
      |
      v
HPA
      |
      v
Karan TrailQuest Deployment
      |
      v
2 to 5 Pods
```

---

## Final Project Status

The Karan TrailQuest DevOps project includes:

- Flask application
- MongoDB Atlas database
- Input validation
- Automated unit tests
- Docker containerization
- Docker Compose
- Docker Hub image publishing
- Jenkins CI/CD
- Kubernetes Deployment
- Kubernetes Service
- NGINX Ingress
- Kubernetes Secrets
- Readiness and liveness probes
- Metrics Server
- Horizontal Pod Autoscaling
- Prometheus monitoring
- Flask custom Prometheus metrics
- Prometheus ServiceMonitor
- Grafana HPA dashboard
- Grafana application dashboard
- EC2 deployment
- End-to-end booking verification
- Monitoring and autoscaling verification

Main application URL:

```text
http://trailquest.ec2
```

Final HPA configuration:

```text
Minimum replicas: 2
Maximum replicas: 5
CPU target: 10%
```

The main DevOps project is complete.

---

# Part II — Infrastructure Management and GitOps Migration

## Phase 27 — Terraform Infrastructure Management

The project was extended to include Infrastructure as Code practice.

Instead of creating replacement infrastructure, existing AWS resources
were discovered and imported into Terraform.

Implemented:

- AWS provider configuration.
- Terraform variables and outputs.
- Existing VPC and subnet data sources.
- Existing EC2 instance import.
- Existing Security Group import.
- Individual Security Group ingress rule imports.
- Terraform state inspection.
- Configuration and state reconciliation.
- Destruction protection for managed resources.
- No-change Terraform plan verification.

Existing AWS infrastructure was protected throughout the exercise.

### Infrastructure safety policy

- Never destroy the existing live environment.
- Do not apply plans that modify, replace or delete live resources.
- Correct configuration or state mismatches before proceeding.
- Use a separate sandbox for infrastructure creation and destruction.
- Never commit Terraform state or credentials.

Result: Existing infrastructure successfully brought under Terraform
management with no-change plans verified.

## Phase 28 — Kubernetes Cluster Migration

Previous cluster: krn-cluster

Current cluster: krn-gitops

A dedicated kind cluster was prepared for the GitOps implementation.

Implemented:

- Separate Kubernetes configuration.
- Kubernetes node and component verification.
- Application configuration backup.
- Monitoring configuration backup.
- Application migration.
- Metrics Server configuration.
- Application readiness verification.
- Retirement of the previous cluster after migration.

A Linux inotify resource limitation was diagnosed and corrected
using persistent sysctl configuration.

The current environment uses a single-node Kubernetes cluster
on AWS EC2.

## Phase 29 — Migration from NGINX Ingress to Gateway API

Previous architecture:

    Browser -> EC2 -> NGINX Ingress -> Service -> Application

Current architecture:

    Browser -> DuckDNS -> HAProxy -> Envoy Gateway
            -> HTTPRoute -> Service -> Application

The migration introduced:

- Kubernetes Gateway API CRDs.
- GatewayClass.
- Envoy Gateway controller.
- Gateway listeners.
- HTTPRoute resources.
- Hostname-based routing.
- Application-specific routing.
- Centralized HTTPS termination.

Application routing was verified before retiring the previous
NGINX-based environment.

NGINX Ingress is not part of the current running architecture.

## Phase 30 — HAProxy Implementation

HAProxy was introduced on the EC2 host to forward incoming
HTTP and HTTPS traffic to Envoy Gateway.

Implemented:

- TCP forwarding for ports 80 and 443.
- Envoy Gateway NodePort backend configuration.
- Local application health and readiness access.
- HAProxy configuration validation.
- Automatic backend refresh.
- Configuration rollback protection.

Automation files:

    /usr/local/sbin/trailquest-haproxy-refresh

Systemd timer:

    trailquest-haproxy-refresh.timer

The refresh mechanism discovers the current kind node address
and Gateway NodePorts.

Result: Manual HAProxy backend changes are no longer required
during normal restart recovery.

## Phase 31 — DuckDNS Dynamic DNS Automation

Previously, changing EC2 public IP addresses required manual
hostname or URL updates.

DuckDNS was introduced to provide stable domain names.

Implemented:

- Application DNS.
- Argo CD DNS.
- Grafana DNS.
- Prometheus DNS.
- Jenkins DNS.
- EC2 public IP discovery using IMDSv2.
- Secure DuckDNS token configuration.
- Periodic systemd-based DNS updates.

Automation files:

    /usr/local/sbin/duckdns-update.sh
    /etc/duckdns/duckdns.conf

Systemd timer:

    duckdns-update.timer

The DuckDNS configuration contains private credentials and must
never be committed to Git.

Result: All five domains automatically update after EC2 stop/start.

## Phase 32 — HTTPS and Certificate Management

The networking architecture was extended with HTTPS.

Implemented:

- cert-manager installation.
- Let's Encrypt staging ClusterIssuer.
- Let's Encrypt production ClusterIssuer.
- Production certificates.
- Gateway TLS certificate references.
- HTTPS routing.
- HTTP-to-HTTPS redirects for the application and Jenkins.

All five HTTPS endpoints were verified successfully.

The certificate renewal schedules are configured and issuers are
Ready. Actual scheduled automatic renewal remains a future
verification item.

## Phase 33 — Argo CD Installation and GitOps

Argo CD was installed using Helm.

A dedicated AppProject and Application were configured.

Application:

    karan-trailquest

AppProject:

    trailquest

Git branch:

    main

GitOps configuration:

    gitops/trailquest/

Kustomize organizes the application resources.

Implemented GitOps resources:

- ConfigMap.
- Deployment.
- Service.
- HorizontalPodAutoscaler.
- HTTPRoute resources.
- ServiceMonitor.

The real MongoDB Kubernetes Secret remains outside Git.

Argo CD became responsible for application delivery and
reconciliation.

## Phase 34 — Jenkins Pipeline Migration

Previous pipeline:

    GitHub -> Jenkins -> Docker Hub -> Kubernetes deployment

Current pipeline:

    GitHub -> Jenkins -> Docker Hub -> GitOps commit
           -> Argo CD -> Kubernetes deployment

Jenkins responsibilities:

1. Checkout application source.
2. Validate Python syntax.
3. Install dependencies.
4. Execute unit tests.
5. Build the Docker image.
6. Push the image to Docker Hub.
7. Update the GitOps Deployment image.
8. Commit and push the GitOps change.

Image tagging was improved from build-number-only tags to:

    git-<source-commit>-<build-number>

The pipeline also checks for conflicting source changes before
updating the GitOps manifest.

Jenkins no longer directly deploys application manifests to
the current Kubernetes cluster.

## Phase 35 — Automatic CI/CD and Build Loop Prevention

Jenkins SCM polling was configured for automatic source builds.

Automatic GitOps commits initially required additional handling
to prevent Jenkins from triggering unnecessary builds on its
own deployment updates.

Implemented:

- Jenkins CI commit identity.
- SCM polling exclusions.
- Workspace-based polling.
- Concurrent build protection.
- GitOps commit identification.
- Source revision consistency checks.

Result: Application source changes trigger CI, while Jenkins-generated
GitOps image updates are excluded from unnecessary repeat builds.

Documentation-only change exclusion is a separate verification item.

## Phase 36 — Automatic Sync, Self-Healing and Pruning

Argo CD was initially operated using manual synchronization.

Automatic synchronization was subsequently enabled with:

    prune: true
    selfHeal: true

Implemented and verified:

- Automatic deployment after Git changes.
- Automatic correction of configuration drift.
- Automatic pruning of resources removed from Git.
- Shared resource protection.
- Restricted AppProject deployment permissions.

A temporary ConfigMap was used to verify automatic pruning.

The temporary resource was removed from Git and Argo CD
automatically removed it from Kubernetes.

## Phase 37 — HPA and Argo CD Integration

A potential conflict was identified between GitOps reconciliation
and Kubernetes autoscaling.

Argo CD was configured to ignore the Deployment replica count:

    /spec/replicas

Synchronization option:

    RespectIgnoreDifferences=true

The Horizontal Pod Autoscaler controls the actual replica count.

Configuration:

- Minimum replicas: 2.
- Maximum replicas: 5.
- CPU utilization target: 10%.

The low CPU target is intentional for this learning environment.

Scaling and reconciliation were verified without Argo CD repeatedly
overwriting the HPA-managed replica count.

## Phase 38 — GitOps Rollback Testing

Application rollback was tested through Git history.

A previous container image was restored using a GitOps commit.

Argo CD automatically reconciled the Deployment to the earlier
image, and application readiness was verified.

The current application version was subsequently restored.

Result: Git-based rollback successfully verified.

Application rollback does not automatically roll back database
data or database schema changes.

## Phase 39 — Monitoring Migration

Prometheus and Grafana were configured in the new GitOps cluster
using kube-prometheus-stack.

Implemented:

- Prometheus Operator.
- Prometheus.
- Grafana.
- Node Exporter.
- Kube State Metrics.
- Application ServiceMonitor.
- Dashboard ConfigMap.
- Application monitoring dashboard.
- HPA monitoring dashboard.

The custom dashboards were restored in the new cluster.

Previous monitoring access relied on Kubernetes port-forwarding
and SSH tunnels.

Current monitoring access uses protected HTTPS routes.

Application metric scraping was verified for both running Pods.

Historical Prometheus data was not migrated. The current
monitoring stack does not use persistent monitoring volumes.

## Phase 40 — Jenkins Email Notifications

Jenkins email notifications were configured using SMTP and the
Extended Email Notification plugin.

Implemented:

- Successful build email.
- Failed build email.
- Default recipient configuration.
- Secure Jenkins SMTP credentials.
- Source commit and image information.
- Build URL in notification messages.

The personal recipient address was removed from the current
Jenkinsfile and replaced by the configured default recipients.

Success and intentional failure email tests were completed.

Failure testing used an isolated Jenkins job rather than
intentionally failing the main application pipeline.

## Phase 41 — Argo CD Email Notifications

The Argo CD notifications controller was configured with:

- Deployment success notifications.
- Synchronization failure notifications.
- Application Degraded notifications.
- Application Healthy notifications.

SMTP credentials are stored in a Kubernetes Secret.

Notification templates, triggers and the Argo CD context URL
were persisted through Helm values.

Existing SMTP credentials were compared before and after Helm
configuration upgrades without displaying their values.

Duplicate deployment email prevention uses revision-based
notification tracking.

Healthy notifications are independent of Git revision changes.

## Phase 42 — Jenkins Permanent HTTPS URL

Jenkins previously used an IP-based build URL.

When EC2 public IP changed, previously generated email links
could point to the old address.

Implemented:

- Permanent Jenkins DuckDNS hostname.
- Separate Jenkins TLS certificate.
- Gateway HTTPS route.
- HTTP-to-HTTPS redirect.
- Selectorless Kubernetes Service and EndpointSlice
  connecting the Gateway to host-based Jenkins.
- Permanent Jenkins system URL.

Jenkins remained installed directly on the EC2 host.

Email build links were verified using the permanent HTTPS URL.

## Phase 43 — Security and Configuration Review

Implemented security practices:

- Real application Secrets excluded from Git.
- SMTP credentials excluded from Git.
- Repository-scoped GitHub authentication.
- HTTPS access.
- Protected administration and monitoring interfaces.
- Public application metrics restriction.
- Non-root application container.
- Disabled privilege escalation.
- Dropped container capabilities.
- CPU and memory requests and limits.
- Restricted Argo CD AppProject permissions.
- Terraform destruction protection.

Existing AWS network rules were deliberately left unchanged.

This is a single-node learning environment, not a hardened
production infrastructure.

Additional network hardening, persistent monitoring storage,
high availability and disaster recovery design remain future
production improvements.

## Phase 44 — Automatic EC2 Restart Recovery

A normal EC2 stop/start cycle was tested.

Automatically recovered:

- Docker.
- Kubernetes.
- Jenkins.
- HAProxy.
- DuckDNS automation.
- HAProxy backend refresh.
- Argo CD.
- Prometheus.
- Grafana.
- HTTPS routing.

All five DNS records automatically updated to the new
EC2 public IP.

MongoDB Atlas IP allowlisting remains manual by design.

Startup probe failures and temporary Metrics Server
unavailability were observed during recovery.

The application subsequently became Synced and Healthy.
Database readiness returned HTTP 200.

The exact cause of the initial probe timeouts was not
conclusively established.

## Phase 45 — Isolated Failure and Health Recovery Testing

Additional notification tests were performed before
finalizing project documentation.

### Jenkins failure testing

An isolated Jenkins job intentionally failed.

Result: Failure email successfully received.

### Argo CD synchronization failure testing

A temporary test branch, namespace, AppProject and
Application were created.

A ResourceQuota intentionally prevented Deployment creation.

Result: Argo CD synchronization failure email received.

### Application health recovery testing

The test Deployment was allowed to synchronize with an
intentionally unsuccessful readiness probe.

After the Deployment exceeded its progress deadline,
Argo CD reported Degraded.

Readiness was then restored without changing the Git revision.

Results:

- Degraded condition observed.
- Degraded notification triggered.
- Healthy condition recovered.
- Healthy email successfully received.

The main TrailQuest application remained Synced and Healthy.

Temporary Kubernetes resources, Git branches and Git worktree
were removed after testing.

## Phase 46 — Final Monitoring Verification

Prometheus successfully scraped both application Pods.

The Grafana Booking Requests panel displayed No data.

Investigation confirmed:

- Application metrics were available.
- Both Prometheus targets were UP.
- No matching booking request metric existed in the current
  application processes.

Prometheus application counters are not historical database totals.

No dummy booking was created and no MongoDB data was modified
during this investigation.

The booking metric will be verified after a genuine new booking.

---

# Architecture Migration Summary

| Historical implementation | Current implementation |
|---|---|
| Docker Compose runtime | Kubernetes application runtime |
| Original kind cluster | Dedicated GitOps kind cluster |
| NGINX Ingress | Gateway API and Envoy Gateway |
| Manual hostname updates | DuckDNS automation |
| HTTP access | HTTPS access |
| Manual proxy backend updates | Automated HAProxy refresh |
| Jenkins direct deployment | Jenkins CI and Argo CD delivery |
| Build-number-only image tags | Source commit and build number |
| Manual Argo CD sync | Automatic synchronization |
| Manual drift correction | Self-healing |
| Manual resource removal | Automatic pruning |
| Monitoring port-forwarding | Protected HTTPS routes |
| IP-based Jenkins URL | Permanent Jenkins HTTPS URL |
| Manual health inspection | Automated email notifications |

# Current Verified Platform

Snapshot: 15 December 2026.

| Component | Version or configuration |
|---|---|
| Kubernetes | v1.36.4 |
| Helm | v4.3.3 |
| Argo CD | v3.6.4 |
| Argo CD Helm chart | 10.20.6 |
| Envoy Gateway | v1.10.0 |
| cert-manager | v1.21.3 |
| kube-prometheus-stack | 94.5.0 |
| Prometheus Operator | v0.95.2 |
| Application replicas | 2 |
| HPA range | 2–5 |
| HPA CPU target | 10% |
| Jenkins verified application build | 13 |

# Current Project Status

Completed and verified:

- Terraform import and no-change plans.
- Container build and registry publishing.
- Kubernetes deployment and readiness.
- GitOps automation.
- Self-healing and pruning.
- Git-based rollback.
- Monitoring and autoscaling.
- HTTPS and dynamic DNS.
- Jenkins success and failure notifications.
- Argo CD deployment and failure notifications.
- Application health recovery notifications.
- Automatic EC2 restart recovery.

Remaining verification:

- Actual scheduled TLS certificate renewal.
- Booking metric after a genuine new booking.
- Documentation-only CI exclusion.
- Final cleanup and post-cleanup verification.

Intentionally skipped:

- MongoDB Atlas IP automation.
- Changes to the existing AWS Security Group.
- Live infrastructure creation or destruction.

Current architecture documentation is maintained in README.md.

Detailed technical references will be maintained in docs/.

## Phase 47 - Final Cleanup and End-to-End Verification

Completed on 16 December 2026.

- Created private configuration recovery backups on EC2 and the local VM.
- Created a Git pre-cleanup recovery tag.
- Removed obsolete configuration files, images and legacy manifests.
- Removed the temporary Jenkins notification test job.
- Verified automatic CI/CD through Jenkins Build 15.
- Verified documentation and Jenkins-generated commit exclusions.
- Retained Terraform management on the local Ubuntu VM.
- Consolidated application management on EC2.
- Verified restart recovery and all five HTTPS websites.
- Submitted one actual test booking successfully.
- Verified the MongoDB record, Prometheus counter and Grafana panel.
- Verified automatic HPA scaling.

See [Final Verification and Recovery Guide](docs/FINAL-VERIFICATION.md).
