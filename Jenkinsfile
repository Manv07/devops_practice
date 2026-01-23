pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        git branch: 'main',
          credentialsId: 'devops-github',
          url: 'https://github.com/Manv07/decops_practice.git'
      }
    }
    stage('Show abc.txt'){
      steps{
        sh 'cat abc.txt'
      }
    }
  }
}
