pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/DeekshithSN/call-booking-application.git'
            }
        }

        stage('Pull Images') {
            steps {
                sh 'docker pull pcabdur/admin-api'
                sh 'docker pull pcabdur/user-api'
                sh 'docker pull pcabdur/admin-ui'
                sh 'docker pull pcabdur/user-ui'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker-compose down'
                sh 'docker-compose up -d'
            }
        }
    }
}
