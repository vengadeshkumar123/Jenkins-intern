pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '113056210430'
        ECR_REPOSITORY = 'gocart'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_URI = "${ECR_REGISTRY}/${ECR_REPOSITORY}"
        GITHUB_CREDENTIALS_ID = 'passwd'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHORT_SHA = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()
                    env.LAST_COMMIT_MESSAGE = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"
                    env.SKIP_PIPELINE = env.LAST_COMMIT_MESSAGE.contains('[skip ci]') ? 'true' : 'false'
                }
            }
        }

        stage('Build Docker Image') {
            when { expression { env.SKIP_PIPELINE != 'true' } }
            steps {
                sh '''
                    set -eu
                    docker build --pull -t "${IMAGE_URI}:${IMAGE_TAG}" -t "${IMAGE_URI}:latest" .
                '''
            }
        }

        stage('Login to Amazon ECR') {
            when { expression { env.SKIP_PIPELINE != 'true' } }
            steps {
                sh '''
                    set -eu
                    aws ecr get-login-password --region "${AWS_REGION}" |
                      docker login --username AWS --password-stdin "${ECR_REGISTRY}"
                '''
            }
        }

        stage('Push Image to ECR') {
            when { expression { env.SKIP_PIPELINE != 'true' } }
            steps {
                sh '''
                    set -eu
                    docker push "${IMAGE_URI}:${IMAGE_TAG}"
                    docker push "${IMAGE_URI}:latest"
                '''
            }
        }

        stage('Update GitOps Manifest') {
            when { expression { env.SKIP_PIPELINE != 'true' } }
            steps {
                sh '''
                    set -eu
                    sed -i -E "s#(^[[:space:]]*image:[[:space:]]*).+#\\1${IMAGE_URI}:${IMAGE_TAG}#" k8s-files/deployment.yaml
                    grep -n 'image:' k8s-files/deployment.yaml
                '''
                withCredentials([gitUsernamePassword(
                    credentialsId: "${GITHUB_CREDENTIALS_ID}",
                    gitToolName: 'Default'
                )]) {
                    sh '''
                        set -eu
                        git config user.name "Jenkins CI"
                        git config user.email "jenkins-ci@users.noreply.github.com"
                        git add k8s-files/deployment.yaml
                        if ! git diff --cached --quiet; then
                            git commit -m "Update GoCart image to ${IMAGE_TAG} [skip ci]"
                            git push origin HEAD:main
                        else
                            echo "No manifest changes to push."
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI completed. Argo CD will detect the GitOps manifest update and sync the cluster.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
        always {
            sh 'docker logout "${ECR_REGISTRY}" >/dev/null 2>&1 || true'
        }
    }
}
