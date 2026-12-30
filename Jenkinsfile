pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    triggers { pollSCM('H/5 * * * *') }

    environment {
        DH = credentials('dockerhub-creds')   // fournit DH_USR et DH_PSW
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('MySQL de test') {
            steps {
                sh '''
                    docker start mysql-db || true
                    for i in $(seq 1 20); do
                      docker exec mysql-db mysqladmin ping -h localhost -uroot -proot --silent && exit 0
                      sleep 3
                    done
                    exit 1
                '''
            }
        }
        stage('Build') {
            steps { dir('backend') { sh 'mvn -B clean compile' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh 'mvn -B test' } }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''mvn -B clean verify \
                          org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                          -Dsonar.projectKey=Gestion-Projets-Backend \
                          -Dsonar.projectName="Gestion Projets Backend"'''
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Package') {
            steps { dir('backend') { sh 'mvn -B package -DskipTests' } }
        }
        stage('Build images') {
            steps {
                sh '''
                    docker build -t $DH_USR/backend:$BUILD_NUMBER  -t $DH_USR/backend:latest  backend
                    docker build -t $DH_USR/frontend:$BUILD_NUMBER -t $DH_USR/frontend:latest frontend
                '''
            }
        }
        stage('Push Docker Hub') {
            steps {
                sh '''
                    echo "$DH_PSW" | docker login -u "$DH_USR" --password-stdin
                    docker push $DH_USR/backend:$BUILD_NUMBER
                    docker push $DH_USR/backend:latest
                    docker push $DH_USR/frontend:$BUILD_NUMBER
                    docker push $DH_USR/frontend:latest
                '''
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
    }
}
