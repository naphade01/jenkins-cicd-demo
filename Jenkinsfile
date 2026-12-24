
pipeline {
    agent any

    environment {
        DOCKER = 'C:/Users/pmcho/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {
        stage('Docker Credential Test') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        $psi = New-Object System.Diagnostics.ProcessStartInfo
                        $psi.FileName = $env:DOCKER
                        $psi.Arguments = "login --username naphade01 --password-stdin"
                        $psi.UseShellExecute = $false
                        $psi.RedirectStandardInput = $true
                        $psi.RedirectStandardOutput = $true
                        $psi.RedirectStandardError = $true

                        $process = New-Object System.Diagnostics.Process
                        $process.StartInfo = $psi
                        $process.Start() | Out-Null

                        $process.StandardInput.WriteLine($env:DOCKER_PASS)
                        $process.StandardInput.Close()

                        $output = $process.StandardOutput.ReadToEnd()
                        $errorOutput = $process.StandardError.ReadToEnd()

                        $process.WaitForExit()

                        Write-Host $output
                        if ($errorOutput) {
                            Write-Host $errorOutput
                        }

                        if ($process.ExitCode -ne 0) {
                            throw "Docker authentication failed"
                        }

                        Write-Host "Jenkins Docker authentication successful"
                    '''
                }
            }
        }
    }
}
