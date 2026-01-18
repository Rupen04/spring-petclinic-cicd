pipeline {
    agent { label 'maven-build' }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Rupen04/spring-petclinic.git'
            }
        }
        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Verify JAR') {
            steps {
                sh 'ls -lh target'
            }
        }
        stage('SonarQube Scan') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                    withSonarQubeEnv('sonarqube') {
                        sh 'mvn clean verify sonar:sonar'
                    }
                }
            }
        }
        stage('Prepare Image Tag') {
            steps {
                script {
                    def commit = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    env.IMAGE_TAG = "build-${env.BUILD_NUMBER}-${commit}"
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh "docker build -t petclinic:${env.IMAGE_TAG} ."
            }
        }
        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
            }
        }
        stage('Docker Push') {
            steps {
                sh '''
                docker tag petclinic:${IMAGE_TAG} rupen04/petclinic:${IMAGE_TAG}
                docker push rupen04/petclinic:${IMAGE_TAG}
                '''
            }
        }
        stage('Deploy to Kubernetes') {
            environment {
                KUBECONFIG = credentials('kubeconfig-minikube')
            }
            steps {
                sh '''
                FULL_IMAGE_NAME="rupen04/petclinic:${IMAGE_TAG}"
                echo "Deploying image: $FULL_IMAGE_NAME"
                
                # Check if k8s directory exists, then render and apply
                mkdir -p k8s
                sed "s|IMAGE_PLACEHOLDER|$FULL_IMAGE_NAME|g" k8s/deployment.yaml > k8s/deploy_rendered.yaml
                
                kubectl apply -f k8s/deploy_rendered.yaml
                # Only apply service if it exists to avoid errors
                if [ -f k8s/service.yaml ]; then kubectl apply -f k8s/service.yaml; fi
                
                kubectl rollout status deployment petclinic
                '''
            }
        }
    } // End of stages
    
    post {
        always {
            // Clean up the rendered file so sensitive data doesn't sit on the agent
            sh 'rm -f k8s/deploy_rendered.yaml'
        }
    }
} // End of pipeline

