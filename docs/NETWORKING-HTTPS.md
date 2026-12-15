# Networking and HTTPS

## Traffic path

Browser -> DuckDNS -> EC2 -> HAProxy -> Envoy Gateway
-> HTTPRoute -> Kubernetes Service -> Application.

HAProxy forwards TCP traffic on ports 80 and 443.

TLS termination is handled by Envoy Gateway.

The Jenkins route forwards traffic to host-based Jenkins.

## Components

- Gateway API.
- Envoy Gateway.
- HAProxy.
- DuckDNS.
- cert-manager.
- Let's Encrypt.

## Automation

- duckdns-update.timer updates public IP records.
- trailquest-haproxy-refresh.timer refreshes Gateway backends.

Five permanent DNS names serve the application, Argo CD,
Grafana, Prometheus and Jenkins.

## Verification

```bash
kubectl get gateway,httproute -A
kubectl get certificates -A
kubectl get clusterissuers
systemctl is-active haproxy
systemctl list-timers --all
```

## Certificate renewal

Certificate readiness and renewal schedules were verified.

Actual scheduled automatic renewal remains a future verification.

## Security

Public application metrics are restricted.

Administration and monitoring interfaces require authentication.

Existing AWS network rules were deliberately left unchanged.
Direct management-port exposure requires production hardening.
