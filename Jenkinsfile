
pipeline {
    agent {
        label 'rootless-docker'
    }

    options {
        timestamps()
    }

    environment {
        BACKEND_IMAGE = 'eg235833/ulfs-backend'
        FRONTEND_IMAGE = 'eg235833/ulfs-frontend'

        DEPLOY_DIR = '/home/user/University-Lost-Found-System'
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
                sh '''
                    docker build \
                        -t ${FRONTEND_IMAGE}:latest \
                        -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                        ./frontend
                '''
            }
        }

        stage('Push Images to Docker Hub') {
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

        stage('Deploy to Machine A') {
            steps {
                sh '''
                    echo "Deploying ULFS on Machine A..."

                    cd "$DEPLOY_DIR"

                    echo "Pulling updated images..."
                    docker compose pull

                    echo "Updating application..."
                    docker compose up -d --remove-orphans

                    echo "Checking deployment..."
                    docker compose ps
                '''
            }
        }
	
	stage('Deploy to Azure') {
    		steps {
        		sh '''
            		echo "Deploying ULFS to Azure..."
            		ansible-playbook \
                	-i /home/user/ulfs-infrastructure/inventory.ini \
                	/home/user/ulfs-infrastructure/deploy-azure.yml
        	'''
    		}
	}

        stage('Verify Deployment') {
            steps {
                sh '''
                    cd "$DEPLOY_DIR"

                    echo "Checking container health..."

                    for service in backend frontend mongodb; do
                        container_id=$(docker compose ps -q "$service")

                        if [ -z "$container_id" ]; then
                            echo "ERROR: $service container not found"
                            exit 1
                        fi

                        status=$(docker inspect \
                            --format='{{.State.Status}}' \
                            "$container_id")

                        if [ "$status" != "running" ]; then
                            echo "ERROR: $service is not running"
                            exit 1
                        fi

                        echo "$service: $status"
                    done

                    echo "ULFS deployment verification completed!"
                '''
            }
        }
    }

    post {
        success {
            echo 'ULFS CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'ULFS CI/CD Pipeline failed. Check Console Output.'
        }
    }
}
