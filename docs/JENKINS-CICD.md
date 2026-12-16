# Jenkins Continuous Integration

Jenkins runs as a systemd service on the EC2 host.

## Pipeline stages

1. Checkout source code.
2. Validate Python syntax.
3. Install dependencies.
4. Execute unit tests.
5. Build the Docker image.
6. Push the image to Docker Hub.
7. Update the GitOps Deployment image.
8. Commit and push the GitOps change.

## Image tagging

    git-<source-commit>-<build-number>

## Automatic builds

SCM polling monitors the main branch.
Jenkins-generated GitOps commits are excluded from repeat builds.

Source revision checks help prevent conflicting Git updates.

Jenkins does not directly deploy to Kubernetes.

## Credentials

Docker Hub, GitHub and SMTP authentication use Jenkins credentials.

Never hardcode passwords or tokens in Jenkinsfile.

## Verification

```bash
systemctl is-active jenkins
sudo journalctl -u jenkins --since today -n 30
```

Both success and failure email delivery were verified.

Documentation-only build exclusion was successfully verified on 15 December 2026.
