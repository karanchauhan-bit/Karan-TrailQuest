# Operational Command Reference

## Git repository

```bash
cd /home/ubuntu/gitops-tools/repository
git status
git diff --check
git log -5 --oneline
```

## Kubernetes

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -A
kubectl get namespaces
kubectl get deployment,svc,hpa -n karan-trailquest
kubectl top pods -n karan-trailquest
```

## Helm

```bash
helm list -A
helm history argocd -n argocd
```

## Argo CD

```bash
kubectl get applications -n argocd
kubectl get appprojects -n argocd
```

## Networking

```bash
kubectl get gateway,httproute -A
kubectl get certificates -A
kubectl get clusterissuers
```

## Host services

```bash
systemctl is-active docker jenkins haproxy
systemctl list-timers --all
df -h /
docker system df
```

## Application health

```bash
curl -fsS -H "Host: trailquest.ec2" http://127.0.0.1:18080/health
curl -fsS -H "Host: trailquest.ec2" http://127.0.0.1:18080/ready
```

## Terraform

Run from the authorized local Terraform environment.

```bash
terraform validate
terraform state list
terraform plan
```

Do not apply unexpected infrastructure changes.

These commands are intended for operational inspection.
