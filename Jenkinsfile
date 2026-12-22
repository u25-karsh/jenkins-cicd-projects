pipeline {
agent any

stages {

    stage('Checkout') {
        steps {
            checkout scm
        }
    }

    stage('Build Docker Image') {
        steps {
            sh 'sudo docker build -t devops-webapp:latest .'
        }
    }

    stage('Deploy Container') {
        steps {
            sh '''
            sudo docker stop devops-webapp || true
            sudo docker rm devops-webapp || true
            sudo docker run -d --name devops-webapp -p 80:80 devops-webapp:latest
            '''
        }
    }

    stage('Verify Deployment') {
        steps {
            sh 'sudo docker ps'
            sh 'curl -I http://localhost'
        }
    }
}

}
