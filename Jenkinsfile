
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                deleteDir()

                git branch: 'main',
                    url: 'https://github.com/tholushivakumar7/jenkins-practice.git'
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f Dockerfile
                    echo "All project files verified"
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    mkdir -p build
                    cp index.html style.css build/
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build/**',
                    fingerprint: true
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t devops-website:latest .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f devops-website || true

                    docker run -d \
                        --name devops-website \
                        --restart unless-stopped \
                        -p 8081:80 \
                        devops-website:latest
                '''
            }
        }
    }
}
