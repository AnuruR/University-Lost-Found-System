
pipeline {
    agent {
        label 'rootless-docker'
    }

    options {
        timestamps()
    }

    environment {
        DOCKERHUB_USER = 'eg235833'

        BACKEND_IMAGE = 'eg235833/ulfs-backend'
        FRONTEND_IMAGE = 'eg235833/ulfs-frontend'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out ULFS source code...'
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                echo 'Building ULFS Backend Docker Image...'

                sh '''
                    docker build \
                        -t ${BACKEND_IMAGE}:latest \
                        -t ${BACKEND_IMAGE}:${BUILD_NUMBER} \
                        ./backend
                '''
            }
        }

        stage('Build Frontend') {
            steps {
                echo 'Building ULFS Frontend Docker Image...'

                sh '''
                    docker build \
                        -t ${FRONTEND_IMAGE}:latest \
                        -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                        ./frontend
                '''
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin

                        docker push ${BACKEND_IMAGE}:latest
                        docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}

                        docker push ${FRONTEND_IMAGE}:latest
                        docker push ${FRONTEND_IMAGE}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'ULFS images successfully pushed to Docker Hub!'
        }

        failure {
            echo 'ULFS pipeline failed. Check Console Output.'
        }
    }
}
