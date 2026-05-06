pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build') {
      steps {
        echo 'Building application'
      }
    }
    stage('Docker Build') {
      steps {
        echo 'Building docker images'
      }
    }
    stage('Terraform Plan') {
      steps {
        echo 'terraform plan'
      }
    }
    stage('Deploy') {
      steps {
        echo 'Deploying infrastructure'
      }
    }
  }
}