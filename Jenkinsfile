pipeline {
    agent any

    environment {
        IMAGE_NAME = "netflix-app"
        DOCKER_HUB_USER = "your-dockerhub-username"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo "📦 Cloning the GitHub repository..."
                git branch: 'main', url: 'git@github.com:VSRLEO/Netflix-Repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "🔨 Building Docker image..."
                sh '''
                docker build -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Tag & Push to Docker Hub') {
            steps {
                echo "🚀 Tagging and pushing image to Docker Hub..."
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKER_HUB_PASS')]) {
                    sh '''
                    echo "$DOCKER_HUB_PASS" | docker login -u ${DOCKER_HUB_USER} --password-stdin
                    docker tag ${IMAGE_NAME}:latest ${DOCKER_HUB_USER}/${IMAGE_NAME}:latest
                    docker push ${DOCKER_HUB_USER}/${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Post-Build Info') {
            steps {
                echo "✅ Build complete: ${DOCKER_HUB_USER}/${IMAGE_NAME}:latest"
            }
        }
    }
}
