pipeline{
  agent any
  tools{
    powershell 'DefaultWindows'
  }
  stages{
    
    stage('Show abc.txt'){
      steps{
        powershell 'get-Content abc.txt'
      }
    }
  }
}
