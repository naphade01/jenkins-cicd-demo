
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out application code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t naphade01/jenkins-cicd-demo:latest .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker installation'
                sh 'docker --version'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u naphade01 --password-stdin
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push naphade01/jenkins-cicd-demo:latest'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}
