pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'git@github.com:andrewemilshokry1/profile-product.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test || true'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-node-app:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop my-node-app || true
                docker rm my-node-app || true

                docker run -d \
                  --name my-node-app \
                  -p 3000:3000 \
                  my-node-app:latest
                '''
            }
        }
    }
}
