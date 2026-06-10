pipeline {
    agent any

    environment {
        APP_NAME = "profile-product"
        NEXUS_URL = "192.168.1.12:8082"
        IMAGE_REPO = "192.168.1.12:8082/profile-product"
        CONTAINER_NAME = "profile-product"

        GITOPS_REPO = "https://github.com/andrewemilshokry1/nodejs-app-gitops.git"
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

        // 🔥 NEW GITOPS STAGE (THIS IS THE IMPORTANT PART)
        stage('Update GitOps Repo') {
            steps {
                withCredentials([string(credentialsId: 'github-token', variable: 'TOKEN')]) {
                    sh """
                        rm -rf gitops
                        git clone https://${TOKEN}@github.com/andrewemilshokry1/nodejs-app-gitops.git gitops

                        cd gitops

                        sed -i "s|image:.*|image: ${IMAGE_REPO}:${BUILD_NUMBER}|" deployment.yaml

                        git config user.email "jenkins@local"
                        git config user.name "jenkins"

                        git add deployment.yaml
                        git commit -m "deploy: version ${BUILD_NUMBER}"
                        git push
                    """
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Version ${BUILD_NUMBER} deployed via GitOps"
        }

        failure {
            echo "FAILED pipeline"
        }
    }
}
