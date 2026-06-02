pipeline {
    agent any

    environment {
        IMAGE_NAME = "profile-product"
        GHCR_REPO = "ghcr.io/andrewemilshokry1/profile-product"
        CONTAINER_NAME = "profile-product"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh """
                    echo "Building version: ${BUILD_NUMBER}"

                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .

                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${GHCR_REPO}:${BUILD_NUMBER}
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${GHCR_REPO}:latest
                """
            }
        }

        stage('Login to GHCR') {
            steps {
                withCredentials([string(credentialsId: 'ghcr-token', variable: 'GHCR_TOKEN')]) {
                    sh """
                        echo $GHCR_TOKEN | docker login ghcr.io -u andrewemilshokry1 --password-stdin
                    """
                }
            }
        }

        stage('Push Versioned Image') {
            steps {
                sh """
                    echo "Pushing version: ${BUILD_NUMBER}"

                    docker push ${GHCR_REPO}:${BUILD_NUMBER}
                """
            }
        }

        stage('Push Latest Tag') {
            steps {
                sh """
                    docker push ${GHCR_REPO}:latest
                """
            }
        }

        stage('Deploy (Docker Run)') {
            steps {
                sh """
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p 3000:3000 \
                        ${GHCR_REPO}:${BUILD_NUMBER}
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Deployed version ${BUILD_NUMBER}"
        }

        failure {
            echo "FAILED pipeline"
        }
    }
}
