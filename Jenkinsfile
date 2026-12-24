pipeline {
    agent any

    stages {
        stage('Docker Login Test') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        $env:DOCKER_PASS | & "C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" login --username naphade01 --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        Write-Host "Docker login successful"
                    '''
                }
            }
        }
    }
}
