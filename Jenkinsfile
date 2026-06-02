pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t profile-product:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop profile-product || true
                docker rm profile-product || true

                docker run -d \
                  --name profile-product \
                  -p 3000:3000 \
                  profile-product:latest
                '''
            }
        }
    }
}
