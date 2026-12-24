pipeline {
    agent any

    stages {
        stage('Verify Credential') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        $sha = [System.Security.Cryptography.SHA256]::Create()
                        $bytes = [System.Text.Encoding]::UTF8.GetBytes($env:DOCKER_PASS)
                        $hash = $sha.ComputeHash($bytes)
                        $result = [BitConverter]::ToString($hash).Replace("-", "")
                        Write-Host "Jenkins token hash: $result"
                        $sha.Dispose()
                    '''
                }
            }
        }
    }
}
