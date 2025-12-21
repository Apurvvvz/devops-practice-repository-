pipeline {
    agent any

    environment {
        IMAGE_NAME = "nginx-jenkins"
        CONTAINER_NAME = "nginx-container"
        HOST_PORT = "8082"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'instark',
                    url: 'https://github.com/Apurvvvz/devops-practice-repository-.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true

                docker run -d \
                --name $CONTAINER_NAME \
                -p $HOST_PORT:80 \
                $IMAGE_NAME
                '''
            }
        }
    }
}

