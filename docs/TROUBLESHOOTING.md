# Troubleshooting Guide

| Symptom | Investigation |
|---|---|
| Terraform proposes changes | Compare imported state and configuration |
| Pods Running but not Ready | Check probes and database connectivity |
| Argo CD Degraded | Check Deployment conditions and events |
| HPA CPU unknown | Check Metrics Server |
| DNS points to old IP | Check DuckDNS timer |
| Gateway unavailable | Check Gateway and HAProxy backend |
| HTTPS failure | Check TLS certificates |
| Jenkins email contains old IP | Check Jenkins system URL |
| Repeated Jenkins builds | Check SCM polling exclusions |
| Grafana booking panel No data | Check matching metric series |
| Git not a repository | Enter the repository directory |

## Application diagnostics

```bash
kubectl get events -n karan-trailquest --sort-by=.lastTimestamp
kubectl describe deployment karan-trailquest-app -n karan-trailquest
kubectl get applications -n argocd
```

## Host diagnostics

```bash
systemctl status haproxy
systemctl status duckdns-update.timer
systemctl status trailquest-haproxy-refresh.timer
df -h /
```

## Notification diagnostics

Argo CD trigger status FAILED may indicate a false trigger condition,
rather than an SMTP delivery failure.

Inspect delivery errors separately.

Diagnose before restarting or modifying components.

Never expose credentials in diagnostic output.

## SCM polling configuration changes

Jenkins Pipeline polling uses SCM configuration recorded
by the previous build.

After adding documentation path exclusions, the first
documentation commit triggered Build #14 because the
previous build retained the older polling configuration.

Build #14 recorded the updated exclusion settings.
Subsequent documentation-only changes were successfully ignored by Jenkins. Both SCM workspaces reported no changes.
