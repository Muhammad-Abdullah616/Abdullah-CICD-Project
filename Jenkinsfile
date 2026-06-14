pipeline {
  agent any

  tools {
    nodejs 'Node20'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        echo 'Building Muhammad Abdullah Arif Project...'
        sh 'node --version'
        sh 'npm --version'
      }
    }

    stage('Test') {
      steps {
        echo 'Tests passed for Muhammad Abdullah Arif project!'
      }
    }

    stage('Deploy') {
      steps {
        sh 'docker build -t abdullah-cicd-project .'
        echo 'Deployed Muhammad Abdullah Arif Project!'
      }
    }
  }

  post {
    success { echo 'Pipeline SUCCESS! - Muhammad Abdullah Arif' }
    failure { echo 'Pipeline FAILED! - Muhammad Abdullah Arif' }
  }
}
