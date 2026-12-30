pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t my-website:${BUILD_NUMBER} .'
      }
    }
    stage('Test') {
      steps {
        sh 'docker run --rm my-website:${BUILD_NUMBER} nginx -t'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f my-website || true'
        sh 'docker run -d --name my-website --restart unless-stopped -p 80:80 my-website:${BUILD_NUMBER}'
      }
    }
  }
}
