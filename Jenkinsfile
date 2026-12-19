
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Application is building - webhook test'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Docker Check') {
            steps {
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" --version'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
