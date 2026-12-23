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

        stage('Docker Image Validation') {
            steps {
                sh '''
                    for image in \
                        martian-bank-ui \
                        martian-bank-nginx \
                        martian-bank-customer-auth \
                        martian-bank-atm-locator \
                        martian-bank-dashboard \
                        martian-bank-accounts \
                        martian-bank-transactions \
                        martian-bank-loan \
                        martian-bank-locust
                    do
                        docker image inspect "$image" > /dev/null
                        echo "$image - verified"
                    done
                '''
            }
        }
    }
}
