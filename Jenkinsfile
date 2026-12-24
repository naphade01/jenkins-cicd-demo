pipeline {
    agent any

    environment {
        DOCKER = 'C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {
        stage('Check Jenkins Environment') {
            steps {
                powershell '''
                    Write-Host "===== Jenkins Windows User ====="
                    whoami

                    Write-Host "===== Docker Version ====="
                    & $env:DOCKER --version

                    Write-Host "===== Docker Context ====="
                    & $env:DOCKER context show

                    Write-Host "===== Docker Config ====="
                    Write-Host "DOCKER_CONFIG: $env:DOCKER_CONFIG"
                '''
            }
        }
    }
}
