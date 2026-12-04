
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Jenkins is getting the project from GitHub'
                checkout scm
            }
        }

        stage('Validate Website') {
            steps {
                echo 'Checking website files'

                bat 'if exist index.html (echo HTML file found) else (exit /b 1)'

                bat 'if exist style.css (echo CSS file found) else (exit /b 1)'
            }
        }

        stage('Build') {
            steps {
                echo 'Website build completed'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed'
        }

        failure {
            echo 'FAILURE: Check the pipeline logs'
        }
    }
}
