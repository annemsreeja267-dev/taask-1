pipeline {
  agent none

  stages {
    stage('Linux amd64') {
      agent { label 'linux && amd64' }
      steps {
        sh 'echo "Running on $(uname -s)/$(uname -m)"'
        sh 'java -version'
      }
    }

    stage('Linux arm64') {
      agent { label 'linux && arm64' }
      steps {
        sh 'echo "Running on $(uname -s)/$(uname -m)"'
        sh 'java -version'
      }
    }
  }
}

