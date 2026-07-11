pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }


	stage('Build') {
        steps {
        sh 'docker compose down || true'
        sh 'COMPOSE_BAKE=false docker compose build'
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
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}



