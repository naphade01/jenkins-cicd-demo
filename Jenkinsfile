
pipeline {
    agent any

    stages {
        stage('Docker Credential Test') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        Write-Host "Username: naphade01"
                        Write-Host "Token length: $($env:DOCKER_PASS.Length)"

                        if ([string]::IsNullOrWhiteSpace($env:DOCKER_PASS)) {
                            throw "Docker token is empty"
                        }

                        Write-Host "Jenkins credential is available"
                    '''
                }
            }
        }
    }
}
