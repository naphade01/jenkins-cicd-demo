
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

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Kubernetes'

                sh '''
                    kubectl --kubeconfig=/var/lib/jenkins/.kube/config rollout restart deployment/jenkins-cicd-demo

                    kubectl --kubeconfig=/var/lib/jenkins/.kube/config rollout status deployment/jenkins-cicd-demo
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}

