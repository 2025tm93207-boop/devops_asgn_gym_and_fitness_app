pipeline {
    agent any

    environment {
        DOCKERHUB_USER = '2025tm93207'
        IMAGE_NAME = "${DOCKERHUB_USER}/aceest-fitness"
        SONAR_HOST_URL = 'http://10.3.16.136:9000'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'feature/assignment-2-cicd', url: 'https://github.com/2025tm93207-boop/devops_asgn_gym_and_fitness_app.git'
            }
        }
        
        stage('Setup Environment') {
            steps {
                sh 'python3 --version'
                sh 'python3 -m venv .venv'
                sh '. .venv/bin/activate && pip install -r requirements-dev.txt'
            }
        }

        stage('Lint') {
            steps {
                sh '. .venv/bin/activate && flake8 .'
            }
        }

        stage('Unit Tests & Coverage Gate') {
            steps {
                sh '. .venv/bin/activate && pytest -v --junitxml=reports/junit.xml --cov=aceest --cov-report=xml:reports/coverage.xml --cov-fail-under=90'
            }
            post {
                always {
                    junit 'reports/junit.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '. .venv/bin/activate && sonar-scanner'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build --target runtime -t aceest-fitness:${BUILD_NUMBER} -t aceest-fitness:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                script {
                    docker.withRegistry('', 'dockerhub-creds') {
                        sh 'docker tag aceest-fitness:${BUILD_NUMBER} ${IMAGE_NAME}:${BUILD_NUMBER}'
                        sh 'docker tag aceest-fitness:latest ${IMAGE_NAME}:latest'
                        sh 'docker push ${IMAGE_NAME}:${BUILD_NUMBER}'
                        sh 'docker push ${IMAGE_NAME}:latest'
                    }
                }
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh 'kubectl set image deployment/aceest-app aceest=${IMAGE_NAME}:${BUILD_NUMBER}'
                sh 'kubectl rollout status deployment/aceest-app'
            }
        }
    }
}
