
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'naphade01/mywebapp'
        DOCKER = 'C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Application is building'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Docker Check') {
            steps {
                bat '"%DOCKER%" --version'
            }
        }

        stage('Docker Build') {
            steps {
                bat '"%DOCKER%" build -t mywebapp:1.0 .'
            }
        }

        stage('Docker Tag') {
            steps {
                bat '"%DOCKER%" tag mywebapp:1.0 %DOCKER_IMAGE%:1.0'
            }
        }

        stage('Docker Login Test') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                    @echo off
                    "%DOCKER%" logout
                    echo %DOCKER_PASS% | "%DOCKER%" login -u "%DOCKER_USER%" --password-stdin
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                bat '"%DOCKER%" push %DOCKER_IMAGE%:1.0'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Docker image pushed successfully'
            }
        }
    }
}
