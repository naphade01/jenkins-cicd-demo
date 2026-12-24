pipeline {
    agent any

    environment {
        DOCKER = 'C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
        DOCKER_CONFIG = 'C:/ProgramData/Jenkins/.docker'
    }

    stages {
        stage('Docker Login Test') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        New-Item -ItemType Directory -Force -Path $env:DOCKER_CONFIG | Out-Null

                        $env:DOCKER_PASS | & $env:DOCKER login --username naphade01 --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        Write-Host "Jenkins Docker login successful"
                    '''
                }
            }
        }
    }
}
