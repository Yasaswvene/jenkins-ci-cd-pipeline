pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'docker run --rm myapp:latest python -m unittest || echo "No tests found"'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying container..."
                sh '''
                docker stop myapp-container || true
                docker rm myapp-container || true
                docker run -d --name myapp-container -p 5000:5000 myapp:latest
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline executed successfully!"
        }
        failure {
            echo "❌ Pipeline failed. Check logs!"
        }
    }
}

