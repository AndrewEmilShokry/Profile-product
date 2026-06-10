pipeline {
    agent any

    environment {
        APP_NAME = "profile-product"
        NEXUS_URL = "192.168.1.12:8082"
        IMAGE_REPO = "192.168.1.12:8082/profile-product"
        CONTAINER_NAME = "profile-product"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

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

        stage('Login to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh """
                        echo "$PASS" | docker login ${NEXUS_URL} -u "$USER" --password-stdin
                    """
                }
            }
        }

        stage('Push Versioned Image') {
            steps {
                sh """
                    docker push ${IMAGE_REPO}:${BUILD_NUMBER}
                """
            }
        }

        stage('Push Latest Tag') {
            steps {
                sh """
                    docker push ${IMAGE_REPO}:latest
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
                        ${IMAGE_REPO}:${BUILD_NUMBER}
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${BUILD_NUMBER} deployed"
        }

        failure {
            echo "FAILED pipeline"
        }
    }
}
