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
            sh 'docker build -t devops-webapp:latest .'
        }
    }

    stage('Deploy Container') {
        steps {
            sh '''
            docker stop devops-webapp || true
            docker rm devops-webapp || true
            docker run -d --name devops-webapp -p 80:80 devops-webapp:latest
            '''
        }
    }

    stage('Verify Deployment') {
        steps {
            sh 'docker ps'
            sh 'curl -I http://localhost'
        }
    }
}

}
