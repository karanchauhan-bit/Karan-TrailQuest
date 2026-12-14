pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        IMAGE_REPO = 'karan1989/karan-trailquest'
        GITOPS_FILE = 'gitops/trailquest/deployment.yaml'
        EMAIL_TO = 'karannu.15@gmail.com'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.SOURCE_COMMIT = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "git-${env.SOURCE_COMMIT.take(12)}-${env.BUILD_NUMBER}"
                }
            }
        }

        stage('Python Syntax Check') {
            steps {
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    rm -rf .venv
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '.venv/bin/python -m unittest discover -s tests -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t "${IMAGE_REPO}:${IMAGE_TAG}" .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_PASSWORD" |
                            docker login -u "$DOCKERHUB_USERNAME" --password-stdin

                        docker push "${IMAGE_REPO}:${IMAGE_TAG}"
                    '''
                }
            }
        }

        stage('Update GitOps Manifest') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'github-gitops-credentials',
                        gitToolName: 'Default'
                    )
                ]) {
                    sh '''
                        set -eu

                        git fetch origin main

                        if [ "$(git rev-parse origin/main)" != "$SOURCE_COMMIT" ]; then
                            echo "ERROR: Main branch changed during build."
                            exit 1
                        fi

                        git checkout -B gitops-update "$SOURCE_COMMIT"

                        python3 - <<'PY'
import os
import re
from pathlib import Path

path = Path(os.environ["GITOPS_FILE"])
repo = os.environ["IMAGE_REPO"]
tag = os.environ["IMAGE_TAG"]

content = path.read_text()
pattern = r"(?m)^([ \\t]*image:[ \\t]*)" + re.escape(repo) + r":[^\\s]+[ \\t]*$"

updated, count = re.subn(
    pattern,
    lambda m: m.group(1) + repo + ":" + tag,
    content
)

if count != 1:
    raise SystemExit("ERROR: Expected exactly one image reference")

path.write_text(updated)
PY

                        git diff --check
                        git diff -- "$GITOPS_FILE"

                        git add "$GITOPS_FILE"

                        git -c user.name="Jenkins CI" \
                            -c user.email="jenkins@trailquest.local" \
                            commit -m "chore(gitops): update image to ${IMAGE_TAG} [skip ci]"

                        git push origin HEAD:main
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -rf .venv'
        }

        success {
            echo "CI successful: ${IMAGE_REPO}:${IMAGE_TAG}"
            echo 'GitOps manifest updated. Argo CD will handle deployment.'

            script {
                try {
                    emailext(
                        to: env.EMAIL_TO,
                        subject: "SUCCESS | TrailQuest | Build #${env.BUILD_NUMBER}",
                        body: """
Project: Karan TrailQuest
Build Number: ${env.BUILD_NUMBER}
Status: SUCCESS

Source Commit: ${env.SOURCE_COMMIT}
Docker Image: ${env.IMAGE_REPO}:${env.IMAGE_TAG}

Application Tests: Passed
Docker Image Push: Successful
GitOps Manifest Update: Successful

Deployment: Managed by Argo CD

Build URL: ${env.BUILD_URL}
"""
                    )
                } catch (Exception e) {
                    echo 'WARNING: Success email notification failed.'
                }
            }
        }

        failure {
            echo 'Pipeline failed. Check stage logs.'

            script {
                try {
                    emailext(
                        to: env.EMAIL_TO,
                        subject: "FAILURE | TrailQuest | Build #${env.BUILD_NUMBER}",
                        body: """
Project: Karan TrailQuest
Build Number: ${env.BUILD_NUMBER}
Status: FAILURE

Source Commit: ${env.SOURCE_COMMIT ?: 'Unavailable'}
Image Tag: ${env.IMAGE_TAG ?: 'Unavailable'}

Please check Jenkins console logs.

Build URL: ${env.BUILD_URL}
"""
                    )
                } catch (Exception e) {
                    echo 'WARNING: Failure email notification failed.'
                }
            }
        }
    }
}
