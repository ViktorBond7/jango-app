pipeline {
  agent {
    kubernetes {
      yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    some-label: jenkins-kaniko
spec:
  serviceAccountName: jenkins-sa
  containers:
    - name: kaniko
      image: gcr.io/kaniko-project/executor:v1.16.0-debug
      imagePullPolicy: Always
      command:
        - sleep
      args:
        - 99d
"""
    }
  }

  environment {
    ECR_REGISTRY = "099731417120.dkr.ecr.us-west-2.amazonaws.com"
    IMAGE_NAME = "lesson-5-ecr"
    IMAGE_TAG = "v1"
  }

  stages {
    stage('Build & Push Docker Image') {
      steps {
        container('kaniko') {
          sh '''
            /kaniko/executor \\
              --context "$(pwd)/app" \\
              --dockerfile "$(pwd)"/app/Dockerfile \\
              --destination="${ECR_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}" \\
              --cache=true \\
              --insecure \\
              --skip-tls-verify
          '''
        }
      }
    }
    stage('Update values.yaml in GitOps repo') {
      steps {
        container('jnlp') {
          withCredentials([string(credentialsId: 'github-token', variable: 'GITHUB_TOKEN')]) {
            withEnv(["NEW_TAG=${IMAGE_TAG}", "VALUES_FILE=charts/django-app/values.yaml"]) {
              sh '''
                set -e
                git config --global user.name "Jenkins CI"
                git config --global user.email "jenkins@example.com"

                rm -rf gitops-repo
                git clone -b main "https://ViktorBond7:${GITHUB_TOKEN}@github.com/ViktorBond7/dev-ops-hm-3.git" gitops-repo
                cd gitops-repo

                python3 - << 'EOF'
import os, pathlib, re

path = pathlib.Path(os.environ["VALUES_FILE"])
new_tag = os.environ["NEW_TAG"]
text = path.read_text(encoding="utf-8")

pattern = re.compile(r"(tag:\s*)[\"']?[^\"'\r\n]+[\"']?", re.MULTILINE)
updated, count = pattern.subn(lambda m: f'{m.group(1)}"{new_tag}"', text, count=1)
assert count == 1, f"Expected 1 'tag:' match in {path}, found {count}"

path.write_text(updated, encoding="utf-8")
EOF

                git add "$VALUES_FILE"
                if ! git diff --staged --quiet; then
                  git commit -m "Update image tag to ${NEW_TAG}"
                  git push origin main
                else
                  echo "Tag is already ${NEW_TAG}, nothing to push"
                fi
              '''
            }
          }
        }
      }
    }
}
