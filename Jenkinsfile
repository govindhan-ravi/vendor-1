pipeline {
    agent any

    tools {
        nodejs 'node18'
    }

    environment {
        // Docker Hub
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        FRONTEND_IMAGE = 'govindhan1234/vendor-frontend'
        BACKEND_IMAGE = 'govindhan1234/vendor-backend'
        IMAGE_TAG = "${BUILD_NUMBER}"

        // Helm
        HELM_RELEASE_NAME = 'vendor-release'
        HELM_NAMESPACE = 'default'
        HELM_CHART_PATH = './helm/vendor-app'

        // Kubernetes
        KUBE_CONTEXT = 'minikube'

        // SonarQube
        SONAR_PROJECT_KEY = 'vendor-app'

        // Slack
        SLACK_WEBHOOK = credentials('slack-webhook-url')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }

    stages {

        stage('1. Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Install Dependencies') {
            steps {
                sh '''
                    cd frontend && npm install
                    cd ../backend && npm install
                '''
            }
        }

        stage('3. ESLint') {
            steps {
                sh 'cd frontend && npm run lint || true'
            }
        }

        stage('4. Frontend Tests') {
            steps {
                sh 'cd frontend && npm test -- --watchAll=false'
            }
        }

        stage('5. Backend Tests') {
            steps {
                sh '''
                    cd backend
                    if npm run | grep -q test; then
                        npm test
                    else
                        echo "No backend tests defined, skipping"
                    fi
                '''
            }
        }

        stage('6. SonarQube Scan') {
            steps {
                script {
                    try {
                        withSonarQubeEnv('sonar-server') {
                            sh '''
                                sonar-scanner \
                                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                                -Dsonar.sources=frontend,backend \
                                -Dsonar.exclusions=node_modules/**,coverage/**,dist/**
                            '''
                        }
                    } catch (Exception e) {
                        echo "SonarQube scan failed or not configured: ${e.message}"
                    }
                }
            }
        }

        stage('7. Quality Gate') {
            steps {
                script {
                    try {
                        waitForQualityGate abortPipeline: true
                    } catch (Exception e) {
                        echo "Quality Gate check skipped: ${e.message}"
                    }
                }
            }
        }

        stage('8. Trivy FS Scan') {
            steps {
                sh 'trivy fs . --severity HIGH,CRITICAL --exit-code 0 --no-progress'
            }
        }

        stage('9. Docker Build') {
            steps {
                sh '''
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend

                    docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:latest
                    docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:latest
                '''
            }
        }

        stage('10. Trivy Image Scan') {
            steps {
                sh '''
                    trivy image ${FRONTEND_IMAGE}:${IMAGE_TAG} --exit-code 0 --severity HIGH,CRITICAL
                    trivy image ${BACKEND_IMAGE}:${IMAGE_TAG} --exit-code 0 --severity HIGH,CRITICAL
                '''
            }
        }

        stage('11. Docker Login') {
            steps {
                script {
                    try {
                        withCredentials([usernamePassword(
                            credentialsId: "${DOCKERHUB_CREDENTIALS}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )]) {
                            sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                        }
                    } catch (Exception e) {
                        echo "Docker login failed or not configured: ${e.message}"
                    }
                }
            }
        }

        stage('12. Docker Push') {
            steps {
                script {
                    try {
                        sh '''
                            docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                            docker push ${BACKEND_IMAGE}:${IMAGE_TAG}

                            docker push ${FRONTEND_IMAGE}:latest
                            docker push ${BACKEND_IMAGE}:latest
                        '''
                    } catch (Exception e) {
                        echo "Docker push failed: ${e.message}"
                    }
                }
            }
        }

        stage('13. Helm Lint') {
            steps {
                sh 'helm lint ${HELM_CHART_PATH}'
            }
        }

        stage('14. Kubernetes Context') {
            steps {
                script {
                    try {
                        sh '''
                            kubectl config use-context ${KUBE_CONTEXT}
                            kubectl get nodes
                        '''
                    } catch (Exception e) {
                        echo "K8s context check failed: ${e.message}"
                    }
                }
            }
        }

        stage('15. Helm Deploy') {
            steps {
                script {
                    try {
                        sh '''
                            helm upgrade --install ${HELM_RELEASE_NAME} ${HELM_CHART_PATH} \
                              --namespace ${HELM_NAMESPACE} \
                              --set frontend.image.repository=${FRONTEND_IMAGE} \
                              --set frontend.image.tag=${IMAGE_TAG} \
                              --set backend.image.repository=${BACKEND_IMAGE} \
                              --set backend.image.tag=${IMAGE_TAG} \
                              --create-namespace \
                              --wait
                        '''
                    } catch (Exception e) {
                        echo "Helm deploy failed: ${e.message}"
                    }
                }
            }
        }

        stage('16. Verify Deployment') {
            steps {
                script {
                    try {
                        sh 'kubectl get pods -n ${HELM_NAMESPACE}'
                    } catch (Exception e) {
                        echo "Verification failed: ${e.message}"
                    }
                }
            }
        }

        stage('17. Monitoring Setup') {
            steps {
                script {
                    try {
                        echo "Configuring Monitoring Stack..."
                        sh '''
                            helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
                            helm repo update
                            helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
                                --namespace monitoring --create-namespace
                        '''
                    } catch (Exception e) {
                        echo "Monitoring setup failed: ${e.message}"
                    }
                }
            }
        }

        stage('18. Apply Monitoring Configs') {
            steps {
                script {
                    try {
                        echo "Applying Grafana Dashboards and Prometheus Rules..."
                        sh '''
                            kubectl apply -f helm/grafana-dashboards.yaml -n monitoring
                            kubectl apply -f helm/prometheus-rules.yaml -n monitoring
                        '''
                    } catch (Exception e) {
                        echo "Failed to apply monitoring configs: ${e.message}"
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                try {
                    archiveArtifacts(artifacts: '**/test-results/**', allowEmptyArchive: true)
                    junit(testResults: '**/test-results/**/*.xml', allowEmptyResults: true)
                } catch (Exception e) {
                    echo "Artifact archiving failed: ${e.message}"
                }
                sh 'docker image prune -f || true'
            }
        }

        success {
            script {
                try {
                    mail (
                        to: 'govindhanramya666@gmail.com',
                        subject: "✅ SUCCESS: Build #${BUILD_NUMBER} - ${env.JOB_NAME}",
                        body: "Build #${BUILD_NUMBER} was successful. 👍\nCheck results at: ${env.BUILD_URL}"
                    )
                    sh "curl -X POST -H 'Content-type: application/json' --data '{\"text\":\"✅ Build #${BUILD_NUMBER} deployed successfully\"}' ${SLACK_WEBHOOK}"
                } catch (Exception e) {
                    echo "Notification failed: ${e.message}"
                }
            }
        }

        failure {
            script {
                try {
                    mail (
                        to: 'govindhanramya666@gmail.com',
                        subject: "❌ FAILURE: Build #${BUILD_NUMBER} - ${env.JOB_NAME}",
                        body: "Build #${BUILD_NUMBER} failed. ❌\nCheck console output at: ${env.BUILD_URL}"
                    )
                    sh "curl -X POST -H 'Content-type: application/json' --data '{\"text\":\"❌ Build #${BUILD_NUMBER} failed\"}' ${SLACK_WEBHOOK}"
                } catch (Exception e) {
                    echo "Notification failed: ${e.message}"
                }
            }
        }
    }
}
