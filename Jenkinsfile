pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Source Code') {
            steps {
                sh 'echo "Martian Bank source code downloaded successfully"'
                sh 'ls -la'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker compose version'
                sh 'docker compose build'
            }
        }
    }
}
