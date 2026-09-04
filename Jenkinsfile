pipeline {
    agent any

    environment {
        DOCKER_USER   = "akash290698"
        IMAGE_NAME    = "${DOCKER_USER}/healthcare-frontend"
        APP_SERVER_IP = "13.207.23.158"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    credentialsId: 'GIT-Cred',
                    url: 'https://github.com/AKASH-GIT-2998/HealthCare-App.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"
                    sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                    sh "docker push ${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Deploy to App Server') {
            steps {
                sshagent(['app-server-ssh']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@${APP_SERVER_IP} '
                        cd /opt/healthcare
                        docker compose pull
                        docker compose up -d
                        docker ps
                    '
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Build #${BUILD_NUMBER} deployed successfully"
        }
        failure {
            echo "Build #${BUILD_NUMBER} failed"
        }
    }
}
