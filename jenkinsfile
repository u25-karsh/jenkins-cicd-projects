pipeline {
agent any

stages {

    stage('Checkout') {
        steps {
            echo 'Checking source code...'
            checkout scm
        }
    }

    stage('Build') {
        steps {
            echo 'Building application...'
            sh 'echo Build successful'
        }
    }

    stage('Docker Check') {
        steps {
            sh 'docker --version'
        }
    }

    stage('Deployment') {
        steps {
            echo 'CI/CD pipeline completed successfully!'
        }
    }
}

}
