pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "weather-app"
        CONTAINER_NAME = "weather-app-container"
    }

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/weather-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true
                docker run -d --name $CONTAINER_NAME -p 3000:3000 -e WEATHER_API_KEY=your_api_key_here $DOCKER_IMAGE
                '''
            }
        }

        stage('Post-Build') {
            steps {
                echo "Weather App deployed successfully!"
            }
        }
    }
}
