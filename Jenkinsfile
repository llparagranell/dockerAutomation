pipeline {
    agent any

    environment {
        DOCKER_HUB_REPO = 'llparagranell/node-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/llparagranell/dockerAutomation.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t $DOCKER_HUB_REPO:latest .'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $DOCKER_HUB_REPO:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    sh '''
                    docker stop node-app || true
                    docker rm node-app || true
                    docker pull $DOCKER_HUB_REPO:latest
                    docker run -d --name node-app -p 3000:3000 $DOCKER_HUB_REPO:latest
                    '''
                }
            }
        }
    }
}
