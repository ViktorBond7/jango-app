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
          withCredentials([usernamePassword(
            credentialsId: 'github-token',
            usernameVariable: 'GIT_USER',
            passwordVariable: 'GIT_PASS'
          )]) {
            withEnv(["NEW_TAG=${IMAGE_TAG}", "VALUES_FILE=charts/django-app/values.yaml", "BRANCH=lesson-8-9"]) {
              sh '''
                set -e
                git config --global user.name "Jenkins CI"
                git config --global user.email "jenkins@example.com"

                rm -rf gitops-repo
                git clone -b "${BRANCH}" "https://${GIT_USER}:${GIT_PASS}@github.com/ViktorBond7/dev-ops-hm-3.git" gitops-repo
                cd gitops-repo

                cat << 'EOF' > /tmp/update_tag.py
import os, pathlib, re

path = pathlib.Path(os.environ["VALUES_FILE"])
new_tag = os.environ["NEW_TAG"]
text = path.read_text(encoding="utf-8")

q = f'[{chr(34)}{chr(39)}]'
regex = re.compile(f'(tag:\\s*){q}?[^{chr(34)}{chr(39)}\\r\\n]+{q}?', re.MULTILINE)

def repl(match):
    return f'{match.group(1)}{chr(34)}{new_tag}{chr(34)}'

updated, count = regex.subn(repl, text, count=1)
assert count == 1, f"Expected 1 'tag:' match in {path}, found {count}"
path.write_text(updated, encoding="utf-8")
EOF

                python3 /tmp/update_tag.py
                rm -f /tmp/update_tag.py

                git add "$VALUES_FILE"
                if ! git diff --staged --quiet; then
                  git commit -m "Update image tag to ${NEW_TAG}"
                  git push origin "${BRANCH}"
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
}
