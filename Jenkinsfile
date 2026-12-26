pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = 'gestion-projets'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build images') {
            steps {
                sh 'docker compose build'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                      curl -sf http://localhost:8081/projet/all && exit 0
                      sleep 5
                    done
                    exit 1
                '''
            }
        }
    }

    post {
        failure {
            sh 'docker compose logs --tail=50 || true'
        }
    }
}
