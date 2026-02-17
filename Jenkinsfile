pipeline {
    agent any

    stages {

        stage('Build Backend Image') {
            steps {
                sh '''
                docker rmi -f backend-app || true
                docker build -t backend-app backend
                '''
            }
        }

        stage('Deploy Backend Containers') {
            steps {
                sh '''
                docker rm -f backend1 backend2 || true

                docker run -d --name backend1 backend-app
                sleep 2

                docker run -d --name backend2 backend-app
                sleep 2
                '''
            }
        }

        stage('Build & Deploy NGINX Load Balancer') {
            steps {
                sh '''
                docker rm -f nginx-lb || true
                docker rmi -f custom-nginx || true

                docker build -t custom-nginx nginx

                docker run -d -p 80:80 \
                --name nginx-lb \
                --link backend1 \
                --link backend2 \
                custom-nginx
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check console logs for errors.'
        }
    }
}
