pipeline {
agent any

```
environment {
    IMAGE_NAME = "profile-product"
    NEXUS_REPO = "192.168.1.12:8082/profile-product"
    CONTAINER_NAME = "profile-product"
}

stages {

    stage('Build Docker Image') {
        steps {
            sh """
                echo "Building version: ${BUILD_NUMBER}"

                docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .

                docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${NEXUS_REPO}:${BUILD_NUMBER}
                docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${NEXUS_REPO}:latest
            """
        }
    }

    stage('Login to Nexus') {
        steps {
            withCredentials([usernamePassword(credentialsId: 'nexus-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                sh """
                    echo $PASS | docker login 192.168.1.12:8082 -u $USER --password-stdin
                """
            }
        }
    }

    stage('Push Versioned Image') {
        steps {
            sh """
                echo "Pushing version: ${BUILD_NUMBER}"
                docker push ${NEXUS_REPO}:${BUILD_NUMBER}
            """
        }
    }

    stage('Push Latest Tag') {
        steps {
            sh """
                docker push ${NEXUS_REPO}:latest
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
                    ${NEXUS_REPO}:${BUILD_NUMBER}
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
```

}
