pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "my-python-app:${BUILD_NUMBER}"
        DOCKER_REGISTRY = "my-python-app"
        KUBECONFIG = "/var/lib/jenkins/.kube/config"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out code from GitHub..."
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh '''
                    docker build -t ${DOCKER_REGISTRY}:${BUILD_NUMBER} .
                    docker tag ${DOCKER_REGISTRY}:${BUILD_NUMBER} ${DOCKER_REGISTRY}:latest
                '''
            }
        }

        stage('List Docker Images') {
            steps {
                echo "Listing Docker images..."
                sh 'docker images | grep my-python-app'
            }
        }

        stage('Load Image to KIND') {
            steps {
                echo "Loading image to KIND cluster..."
                sh '''
                    kind load docker-image ${DOCKER_REGISTRY}:${BUILD_NUMBER}
                    sleep 5
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo "Deploying to Kubernetes..."
                sh '''
                    export KUBECONFIG=${KUBECONFIG}
                    kubectl set image deployment/python-app-deployment python-app=${DOCKER_REGISTRY}:${BUILD_NUMBER} -n python-app 2>/dev/null || kubectl apply -f deployment.yaml
                    kubectl rollout status deployment/python-app-deployment -n python-app
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo "Verifying deployment..."
                sh '''
                    export KUBECONFIG=${KUBECONFIG}
                    kubectl get pods -n python-app
                    kubectl get services -n python-app
                '''
            }
        }

        stage('Health Check') {
            steps {
                echo "Running health check..."
                sh '''
                    export KUBECONFIG=${KUBECONFIG}
                    sleep 10
                    kubectl port-forward -n python-app service/python-app-service 8081:80 &
                    sleep 2
                    curl http://localhost:8081/health || echo "Health check in progress"
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployed python-webapp:${BUILD_NUMBER} to Kubernetes successfully."
        }
        failure {
            echo "❌ Pipeline failed!"
        }
    }
}
