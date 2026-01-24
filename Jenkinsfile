pipeline{
  agent any
  
  stages{
    
    stage('Show abc.txt'){
      steps{
        powershell 'Get-Content abc.txt'
      }
    }
  }

  post{
    success{
      emailext(
        subject: "BUILD SUCCESS: ${env.JOB_NAME}",
          body: "Build ${env.BUILD_NUMBER} succeeded",
          to: "manavvora16@gmail.com"
      )
    }

    failure{
      emailext(
        subject: "BUILD FAILED: ${env.JOB_NAME}",
          body: "Build ${env.BUILD_NUMBER} failed",
          to: "manavvora16@gmail.com"
      )
    }
  }
}
