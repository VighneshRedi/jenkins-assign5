pipeline {
    agent any

    environment {
        IMAGE_NAME = "vighnesh50/jenkins-assign5"
        IMAGE_TAG  = "v${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/VighneshRedi/jenkins-assign5.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker push ${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Deploy to Minikube') {
            steps {
                sh "kubectl set image deployment/assign5-web jenkins-assign5=${IMAGE_NAME}:${IMAGE_TAG} || kubectl set image deployment/assign5-web *=${IMAGE_NAME}:${IMAGE_TAG}"
                sh "kubectl rollout status deployment/assign5-web"
            }
        }
    }
}
