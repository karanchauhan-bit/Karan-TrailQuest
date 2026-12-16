# EC2 Restart Recovery Runbook

## Before stopping

Ensure no Jenkins build is running.

Stop the EC2 instance normally. Never terminate it.

## After starting

1. Obtain the current EC2 public IP.
2. Add the new IP to MongoDB Atlas Network Access.
3. Confirm the allowlist entry is active.
4. Connect using the authorized SSH method.
5. Verify automatic service recovery.

## Verification

```bash
systemctl is-active docker jenkins haproxy
systemctl is-active duckdns-update.timer
systemctl is-active trailquest-haproxy-refresh.timer
kubectl get nodes
kubectl get pods -A
kubectl get applications -n argocd
kubectl get hpa -n karan-trailquest
```

Database readiness:

```bash
curl -fsS -H "Host: trailquest.ec2" http://127.0.0.1:18080/ready
```

Expected response:

```json
{"database":"connected","status":"ready"}
```

Verify all five DNS records and HTTPS endpoints.

## Tested result

EC2 stop/start recovery passed on 15 and 16 December 2026.

DNS records updated automatically.

Application health recovered successfully.

Temporary startup probe and metrics failures were observed.

The exact cause of initial probe timeouts was not conclusively
established.

MongoDB Atlas IP allowlisting remains manual.
