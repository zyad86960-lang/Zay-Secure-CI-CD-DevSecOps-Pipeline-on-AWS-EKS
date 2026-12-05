pipeline {
    agent {label 'docker-maven-trivy'}
    environment {
        SONAR_IP = '172.31.3.3'
        ECR_REG = '851904647738.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE_REPO = "${ECR_REG}/zay-devsecops-demo"
    }   
    tools {
        maven 'maven3'
    }
    stages {
        stage('Trivy FS Scan') {
            steps {
                sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL .'
            }
        }
        stage('build & sonar') {
            steps {
                withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
                     sh '''
                        mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                        -Dsonar.projectKey=devsecops-demo \
                        -Dsonar.host.url="http://${SONAR_IP}:9000" \
                        -Dsonar.token="${SONAR_TOKEN}" \
                        -Dsonar.qualitygate.wait=true
                        '''
                }

            }
        }
        stage('Ecr-login') {
            steps {
                sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${ECR_REG}'
            }
        }
        stage('image build') {
             steps {
                 sh '''
                    docker build --platform linux/amd64 \
                    -t "${IMAGE_REPO}:${BUILD_NUMBER}" \
                    -t "${IMAGE_REPO}:latest" .
                    '''
                }
            }
        stage('trivy image scan') {
            steps {
                sh '''
                    mkdir -p "$HOME/trivy-tmp" "$HOME/.cache/trivy"
                    export TMPDIR="$HOME/trivy-tmp"
                    trivy image \
                      --cache-dir "$HOME/.cache/trivy" \
                      --scanners vuln \
                      --exit-code 1 \
                      --severity HIGH,CRITICAL \
                      "${IMAGE_REPO}:${BUILD_NUMBER}"
                '''
            }
        }
        stage('Push to ECR') {
            steps {
                sh 'docker push "$IMAGE_REPO:$BUILD_NUMBER"'
                sh 'docker push "$IMAGE_REPO:latest"'
             }
        }
            stage('Update Deployment') {
            steps {
                sh 'sed -i "s|image:.*|image: $IMAGE_REPO:$BUILD_NUMBER|g" deploy-svc.yaml'
             }
        }
        stage('Deploy to Kubernetes') {
             steps {
                 sh '''#!/bin/bash -l
                    aws eks update-kubeconfig \
                    --region us-east-1 \
                    --name zay-devsecops-eks \
                    --kubeconfig /home/jenkins/.kube/config

                    kubectl create ns zay-devsecops
                    kubectl apply -f deploy-svc.yaml

                    kubectl rollout status -n zay-devsecops deployment/zay-devsecops-demo --timeout=60s || {
                    kubectl rollout undo -n zay-devsecops deployment/zay-devsecops-demo || true
                    exit 1
                    }
                    '''
                 }
        }

    }
    post {
        success { echo "Build ${env.BUILD_NUMBER} succeeded" }
        failure { echo "Build ${env.BUILD_NUMBER} failed" }
        always  { echo "Build ${env.BUILD_NUMBER} finished" }
}

}