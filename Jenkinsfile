pipeline {
  agent any

  environment {
    SONARQUBE_SERVER = 'sonarqube'     // must match Manage Jenkins → System → SonarQube servers → Name
    SCANNER_TOOL     = 'SonarScanner'  // must match Manage Jenkins → Tools → SonarQube Scanner → Name
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    // Optional: add your build/test here later

    stage('SonarQube Scan') {
      steps {
        withSonarQubeEnv("${env.SONARQUBE_SERVER}") {
          withEnv(["PATH+SCANNER=${tool env.SCANNER_TOOL}/bin"]) {
            sh 'sonar-scanner'
          }
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          // Requires SonarQube → Administration → Configuration → Webhooks pointing to http://<jenkins>/sonarqube-webhook/
          waitForQualityGate abortPipeline: true
        }
      }
    }
  }
}
