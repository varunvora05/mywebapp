pipeline {
    agent any

    environment {
        IMAGE_NAME = 'varunvora05/mywebapp'
        DOCKER_CREDS = credentials('dockerhub')
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/varunvora05'
            }
        }

        stage('Build Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Login') {
            steps {
                sh 'echo $DOCKER_CREDS_PSW | docker login -u $DOCKER_CREDS_USR --password-stdin'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $IMAGE_NAME'
            }
        }
    }
}