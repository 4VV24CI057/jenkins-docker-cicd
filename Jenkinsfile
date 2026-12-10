pipeline {
    agent any
    environment {
        IMAGE_NAME = 'devops-web'
        CONTAINER_NAME = 'devops-web'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Docker Image') {
            steps { sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .' }
        }
        stage('Run Container') {
            steps {
                sh 'docker rm -f ${CONTAINER_NAME} || true'
                sh 'docker run -d --name ${CONTAINER_NAME} -p 8081:80 ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }
        stage('Verify') {
            steps {
                sh 'docker image ls ${IMAGE_NAME}'
                sh 'docker ps --filter name=${CONTAINER_NAME}'
                sh 'docker logs ${CONTAINER_NAME}'
            }
        }
    }
    post {
        always { echo 'Check the application at http://localhost:8081 on the Mac.' }
    }
}
