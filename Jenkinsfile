pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
        DOCKER_IMAGE = "thejusnparihar/jenkins-java-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com'
            }
        }

        stage('Build Application') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    app = docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    // Replace 'dockerhub-credentials' with your Docker Hub Credential ID in Jenkins
                    docker.withRegistry('https://docker.com', 'dockerhub-credentials') {
                        app.push()
                    }
                }
            }
        }
    }

    post {
        failure {
            echo 'Pipeline execution failed!'
        }
        success {
            echo 'Pipeline executed successfully!'
        }
    }
}

