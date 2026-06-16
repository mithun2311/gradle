pipeline {
 agent any
 
 tools {
  jdk 'JDK'
  gradle 'Gradle'
 }
 
 stages {
  stage('CheckOut') {
   steps {
    git branch:'master', url: 'https://github.com/mithun2311/gradle'
   }
  }
  
  stage('Build') {
   steps {
    sh 'gradle build'
   }
  }
  
  stage('Test') {
   steps {
    sh 'gradle test'
   }
  }
 
  stage('Run Default Application') {
   steps {
    sh 'gradle run'
   }
  }
  
  stage('Run Custom Task') {
   steps {
    sh 'gradle display'
   }
  }
 }
 post {
  success {
   echo 'Build and Deployment Successful'
  }
  failure {
   echo 'Build failed'
  }
 }
}
 
