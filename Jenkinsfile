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
            sh '''
              set -e
              git config --global user.name "Jenkins"
              git config --global user.email "jenkins@example.com"

              rm -rf gitops-repo
              git clone -b main "https://ViktorBond7:${GITHUB_TOKEN}@github.com/ViktorBond7/dev-ops-hm-3.git" gitops-repo
              cd gitops-repo

              # Замініть шлях до values.yaml та ключ/формат тегу під ваш файл
              python3 -c '
import pathlib, re
p = pathlib.Path("values.yaml")
text = p.read_text()
new_text, count = re.subn(r"(tag:\s*)[\"'\'']?[^\"'\''\n]+[\"'\'']?", r"\\g<1>\"'"${IMAGE_TAG}"'\"", text, count=1)
assert count == 1, "Tag pattern not found in values.yaml"
p.write_text(new_text)
'

              git add charts/django-app/values.yaml
              if ! git diff --staged --quiet; then
                git commit -m "Update image tag to ${IMAGE_TAG}"
                git push origin lesson-8-9
              else
                echo "Tag is already ${IMAGE_TAG}, nothing to push"
              fi
            '''
          }
        }
      }
    }
  }
}
