# GitOps and Argo CD

## Application configuration

| Setting | Value |
|---|---|
| Application | karan-trailquest |
| AppProject | trailquest |
| Branch | main |
| Source path | gitops/trailquest |
| Namespace | karan-trailquest |
| Auto-sync | Enabled |
| Self-healing | Enabled |
| Pruning | Enabled |

## HPA integration

Argo CD ignores Deployment changes to /spec/replicas.

Synchronization options:

- RespectIgnoreDifferences=true
- FailOnSharedResource=true

## Verification

```bash
kubectl get applications -n argocd
kubectl get appprojects -n argocd
kubectl get deployment -n karan-trailquest
```

Expected application status: Synced and Healthy.

## Rollback

Restore the intended container image using a reviewed GitOps commit.

Coordinate rollback with Jenkins to avoid unwanted image replacement.

Database rollback is a separate operation.

## Verified scenarios

- Automatic synchronization.
- Self-healing.
- Automatic pruning.
- Git-based rollback.
- Isolated synchronization failure.
- Application health recovery.
