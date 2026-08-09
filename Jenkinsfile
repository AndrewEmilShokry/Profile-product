pipeline {
    agent any

    environment {
        APP_NAME = "profile-product"
        IMAGE_REPO = "ghcr.io/andrewemilshokry1/profile-product"
        CONTAINER_NAME = "profile-product"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh """
                    echo "Building version: ${BUILD_NUMBER}"

                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .

                    docker tag ${APP_NAME}:${BUILD_NUMBER} \
                        ${IMAGE_REPO}:${BUILD_NUMBER}

                    docker tag ${APP_NAME}:${BUILD_NUMBER} \
                        ${IMAGE_REPO}:latest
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
                            -u "andrewemilshokry1" \
                            --password-stdin
                    """
                }
            }
        }

        stage('Push Image to GHCR') {
            steps {
                sh """
                    docker push ${IMAGE_REPO}:${BUILD_NUMBER}
                    docker push ${IMAGE_REPO}:latest
                """
            }
        }

        stage('Deploy Locally') {
            steps {
                sh """
                    echo "Deploying version ${BUILD_NUMBER} locally"

                    docker pull ${IMAGE_REPO}:${BUILD_NUMBER}

                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p 3000:3000 \
                        ${IMAGE_REPO}:${BUILD_NUMBER}

                    echo "Application deployed successfully"
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Version ${BUILD_NUMBER} deployed successfully"
        }

        failure {
            echo "FAILED pipeline"
        }
    }
}
