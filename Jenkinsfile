pipeline {
    agent any

    environment {
        APP_NAME = "profile-product"
        IMAGE_REPO = "ghcr.io/andrewemilshokry1/profile-product"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh """
                    echo "Building version: ${BUILD_NUMBER}"

                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .

                    docker tag ${APP_NAME}:${BUILD_NUMBER} ${IMAGE_REPO}:${BUILD_NUMBER}
                    docker tag ${APP_NAME}:${BUILD_NUMBER} ${IMAGE_REPO}:latest
                """
            }
        }

        stage('Login to GHCR') {
            steps {
                withCredentials([string(
                    credentialsId: 'github-token',
                    variable: 'GITHUB_TOKEN'
                )]) {
                    sh """
                        echo "\$GITHUB_TOKEN" | docker login ghcr.io \
                            -u andrewemilshokry1 \
                            --password-stdin
                    """
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh """
                    docker push ${IMAGE_REPO}:${BUILD_NUMBER}
                    docker push ${IMAGE_REPO}:latest
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${IMAGE_REPO}:${BUILD_NUMBER} pushed to GHCR"
        }

        failure {
            echo "FAILED pipeline"
        }
    }
}
