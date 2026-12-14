pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t python-demo:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                docker rm -f python-app || true
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker run -d \
                --name python-app \
                -p 80:80 \
                python-demo:${BUILD_NUMBER}
                '''
            }
        }

    }
}
