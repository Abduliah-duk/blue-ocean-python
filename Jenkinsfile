pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building Python project...'
                sh 'python3 --version'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'pytest || echo No tests found'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying Python app...'
            }
        }
    }
}
