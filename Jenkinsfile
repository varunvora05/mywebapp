pipeline {
    agent any

    environment {
        IMAGE_NAME = 'varunvora05/mywebapp'
        DOCKER_CREDS = credentials('dockerhub') // Docker Hub credentials ID
        GIT_CRED = 'github' // GitHub credentials ID (PAT)
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: env.GIT_CRED, // use environment variable
                    url: 'https://github.com/varunvora05/mywebapp.git'
            }
        }

        stage('Build Maven') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Login') {
            steps {
                bat 'echo %DOCKER_CREDS_PSW% | docker login -u %DOCKER_CREDS_USR% --password-stdin'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push %IMAGE_NAME%'
            }
        }
    }
}