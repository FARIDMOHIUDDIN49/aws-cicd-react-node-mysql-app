pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'react-node-backend:1.0'
        FRONTEND_IMAGE = 'react-node-frontend:1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                sh 'docker build -t ${BACKEND_IMAGE} ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh '''
                    docker build \
                    --build-arg VITE_API_URL=http://52.66.73.132:3200/api \
                    -t ${FRONTEND_IMAGE} ./frontend
                '''
            }
        }

        stage('Deploy Backend') {
            steps {
                sh '''
                    docker rm -f backend-app || true
                    docker run -d \
                    --name backend-app \
                    --network app-network \
                    --env-file /var/jenkins_home/backend.env \
                    -p 3200:3200 \
                    ${BACKEND_IMAGE}
                '''
            }
        }

        stage('Deploy Frontend') {
            steps {
                sh '''
                    docker rm -f frontend-app || true
                    docker run -d \
                    --name frontend-app \
                    --network app-network \
                    -p 80:80 \
                    ${FRONTEND_IMAGE}
                '''
            }
        }
    }
}
