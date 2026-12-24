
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
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    powershell '''
                        Write-Host "Docker username: $env:DOCKER_USER"
                        Write-Host "Token length: $($env:DOCKER_PASS.Length)"

                        $psi = New-Object System.Diagnostics.ProcessStartInfo
                        $psi.FileName = $env:DOCKER
                        $psi.Arguments = "login --username $env:DOCKER_USER --password-stdin"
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
                            throw "Docker login failed"
                        }

                        Write-Host "Docker login successful"

                        & $env:DOCKER push "$env:DOCKER_IMAGE`:1.0"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker push failed"
                        }
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Docker image pushed successfully_'
            }
        }
    }
}
