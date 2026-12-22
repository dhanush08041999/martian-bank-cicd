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
    }
}
