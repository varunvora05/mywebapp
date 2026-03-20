pipeline {
    agent any

    environment {
        IMAGE_NAME = 'varunvora05/mywebapp'
        DOCKER_CREDS = credentials('dockerhub') // Docker Hub credentials in Jenkins
        GIT_CRED = 'github'                     // GitHub credentials ID in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                // Clone the private repo using Jenkins credentials
                git branch: 'main',
                    credentialsId: env.GIT_CRED,   // must match the ID you added in Jenkins
                    url: 'https://github.com/varunvora05/mywebapp.git'
            }
        }

        stage('Build Maven') {
            steps {
                // Build the Maven project and generate .war file
                bat 'mvn clean package'
            }
        }

        stage('Docker Login') {
            steps {
                // Login to Docker Hub using credentials stored in Jenkins
                bat 'echo %DOCKER_CREDS_PSW% | docker login -u %DOCKER_CREDS_USR% --password-stdin'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Build Docker image from Dockerfile
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Push Docker Image') {
            steps {
                // Push the image to Docker Hub
                bat 'docker push %IMAGE_NAME%'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed! Check the logs for details.'
        }
    }
}