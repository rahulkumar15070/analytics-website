pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        K8S_MASTER = '10.0.1.11'
        IMAGE_REPO = 'rahulkumar15070/analytics-webapp'
        RELEASE_ALLOWED = 'false'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm

                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()
                }

                echo "Application image tag: ${env.IMAGE_TAG}"
            }
        }

        stage('Validate Kubernetes Configuration') {
            steps {
                sh '''
                    test -f kubernetes/deployment.yaml
                    test -f kubernetes/service.yaml
                    echo "Kubernetes configuration files available"
                '''
            }
        }

        stage('Verify Kubernetes Connectivity') {
            steps {
                sshagent(credentials: ['analytics-k8s-ssh']) {
                    sh '''
                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            ubuntu@$K8S_MASTER \
                            "kubectl get nodes"
                    '''
                }
            }
        }

        stage('Validate Release Date') {
            steps {
                script {
                    def releaseDay = sh(
                        script: 'TZ=Asia/Kolkata date +%d',
                        returnStdout: true
                    ).trim()

                    if (releaseDay == '25') {
                        env.RELEASE_ALLOWED = 'true'
                        echo 'Production release is permitted.'
                    } else {
                        echo 'Production deployment skipped. Releases are permitted only on the 25th.'
                    }
                }
            }
        }

        stage('Verify Docker Image') {
            when {
                expression {
                    env.RELEASE_ALLOWED == 'true'
                }
            }

            steps {
                sh '''
                    curl --fail --silent --show-error \
                    "https://hub.docker.com/v2/repositories/$IMAGE_REPO/tags/$IMAGE_TAG/" \
                    > /dev/null

                    echo "Required Docker image is available"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            when {
                expression {
                    env.RELEASE_ALLOWED == 'true'
                }
            }

            steps {
                sshagent(credentials: ['analytics-k8s-ssh']) {
                    sh '''
                        sed "s|image: .*|image: $IMAGE_REPO:$IMAGE_TAG|" \
                            kubernetes/deployment.yaml |
                        ssh -o StrictHostKeyChecking=yes \
                            ubuntu@$K8S_MASTER \
                            "kubectl apply -f -"

                        ssh -o StrictHostKeyChecking=yes \
                            ubuntu@$K8S_MASTER \
                            "kubectl apply -f -" \
                            < kubernetes/service.yaml
                    '''
                }
            }
        }

        stage('Verify Production Deployment') {
            when {
                expression {
                    env.RELEASE_ALLOWED == 'true'
                }
            }

            steps {
                sshagent(credentials: ['analytics-k8s-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=yes \
                            ubuntu@$K8S_MASTER \
                            "kubectl rollout status deployment/analytics-webapp --timeout=300s &&
                             kubectl get deployments &&
                             kubectl get pods -o wide &&
                             kubectl get services"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Jenkins pipeline completed successfully.'
        }

        failure {
            echo 'Jenkins pipeline failed. Review the console output.'
        }
    }
}
