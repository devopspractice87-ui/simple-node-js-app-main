pipeline {
  agent any
  stages {
    stage('Fetch Code') {
      steps {
        git(url: 'https://github.com/devopspractice87-ui/simple-node-js-app-main.git', branch: 'main')
        tool(name: 'nodejs', type: 'node')
      }
    }

    stage('Install Dep') {
      steps {
        sh 'npm install'
      }
    }

    stage('Run App') {
      steps {
        sh 'npm start'
      }
    }

  }
}