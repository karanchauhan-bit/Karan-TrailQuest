# Email Notifications

## Jenkins

- Build success.
- Build failure.

SMTP authentication uses Jenkins credentials.
Recipients are configured separately from Jenkinsfile.

Build URLs use the permanent Jenkins HTTPS hostname.

## Argo CD

| Trigger | Purpose |
|---|---|
| on-deployed | Successful deployment |
| on-sync-failed | Failed synchronization |
| on-health-degraded | Degraded application |
| on-health-healthy | Healthy application |

Deployment notifications use Git revision-based deduplication.

Healthy notifications can be sent without a new Git revision.

Notification configuration is persisted in Helm values.

SMTP credentials remain in a Kubernetes Secret.

## Verification

```bash
kubectl exec -n argocd deployment/argocd-notifications-controller -- argocd admin notifications trigger get
```

## Tested scenarios

- Jenkins success and failure emails.
- Argo CD deployment success.
- Argo CD synchronization failure.
- Degraded condition notification.
- Healthy recovery email without changing Git revision.

Failure and recovery tests used isolated temporary resources.

Never publish SMTP passwords, private recipients or
unredacted notification logs.
