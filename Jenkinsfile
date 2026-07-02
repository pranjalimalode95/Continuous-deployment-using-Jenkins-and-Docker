pipeline {
    agent any

    stages {

        stage('Checkout Source') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-project7 .'
            }
        }

        stage('Deploy Container') {
            steps {
                bat 'docker stop project7 || exit /b 0'
                bat 'docker rm project7 || exit /b 0'
                bat 'docker run -d --name project7 -p 8080:80 devops-project7'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}