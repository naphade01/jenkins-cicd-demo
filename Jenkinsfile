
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
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" --version'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
        stage('Docker Build') {
            steps {
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t mywebapp:1.0 .'
            }
        }
    }
}
