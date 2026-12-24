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
                        $ErrorActionPreference = "Stop"

                        New-Item -ItemType Directory -Force -Path $env:DOCKER_CONFIG | Out-Null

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

                        $bytes = [System.Text.Encoding]::UTF8.GetBytes($env:DOCKER_PASS + "`n")

                        $process.StandardInput.BaseStream.Write($bytes, 0, $bytes.Length)
                        $process.StandardInput.Close()

                        $output = $process.StandardOutput.ReadToEnd()
                        $errorOutput = $process.StandardError.ReadToEnd()

                        $process.WaitForExit()

                        Write-Host $output

                        if ($process.ExitCode -ne 0) {
                            Write-Host $errorOutput
                            throw "Docker login failed"
                        }

                        Write-Host "Docker login successful"
                    '''
                }
            }
        }
    }
}
