pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Application is building - webhook test_'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }
        stage('Docker Check') {
            steps {
                bat 'docker --version'
            }
            
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
