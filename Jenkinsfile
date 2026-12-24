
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

        stage('Docker Login and Push') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"

                        $env:DOCKER_PASS | & $env:DOCKER login `
                            --username naphade01 `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        Write-Host "Docker login successful"

                        & $env:DOCKER push "$env:DOCKER_IMAGE`:1.0"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker push failed"
                        }

                        Write-Host "Docker image pushed successfully"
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
