pipeline {
    agent any

    environment {
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                withCredentials([string(credentialsId: 'db-root-password', variable: 'DB_ROOT_PASSWORD')]) {
                    sh '''
                        cat > .env << EOF2
DB_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
DB_USER=root
DB_NAME=testdb
EOF2
                    '''
                }
                sh 'docker compose down || true'
                sh 'COMPOSE_BAKE=false docker compose build'
                sh 'docker tag two-tier-app-web:${IMAGE_TAG} two-tier-app-web:latest'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mysql-db flask-app || true'
                sh 'docker compose up -d'
            }
        }

        stage('Health Check') {
            steps {
                sh 'sleep 10'
                sh 'curl -f http://localhost:5000/health || exit 1'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            mail to: 'rupeshnaidu0411@gmail.com',
                 subject: "SUCCESS: Jenkins Build #${env.BUILD_NUMBER} - ${env.JOB_NAME}",
                 body: "Good news! Build #${env.BUILD_NUMBER} for ${env.JOB_NAME} completed successfully.\n\nImage tag: two-tier-app-web:${env.BUILD_NUMBER}\n\nCheck it out: ${env.BUILD_URL}"
        }
        failure {
            echo 'Pipeline failed!'
            mail to: 'rupeshnaidu0411@gmail.com',
                 subject: "FAILURE: Jenkins Build #${env.BUILD_NUMBER} - ${env.JOB_NAME}",
                 body: "Build #${env.BUILD_NUMBER} for ${env.JOB_NAME} failed.\n\nCheck the console output: ${env.BUILD_URL}console"
        }
    }
}
