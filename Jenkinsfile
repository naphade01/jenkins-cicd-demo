
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'naphade01/mywebapp'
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
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" --version'
            }
        }

        stage('Docker Build') {
            steps {
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t mywebapp:1.0 .'
            }
        }

        stage('Docker Tag') {
            steps {
                bat '"C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" tag mywebapp:1.0 %DOCKER_IMAGE%:1.0'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                    @echo off
                    echo %DOCKER_PASS% | "C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" login -u "%DOCKER_USER%" --password-stdin
                    "C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" push %DOCKER_IMAGE%:1.0
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Docker image pushed successfully'
            }
        }
    }
}
