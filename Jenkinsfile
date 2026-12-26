pipeline {
   agent any
    environment {
  ENVIRONMENT = "/tmp/config"
}

stages {
  stage('checkout') {
    steps {
      git branch: 'main', changelog: false, poll: false, url: 'https://github.com/Palraj644/jenkins-docker-test.git'
    }
  }


  stage('build') {
    steps {
      sh 'docker build -t palraj644/dockerlearning:$docker_version .'
    }
  }

  stage('push') {
    steps { withCredentials([usernamePassword(credentialsId: 'git_pwd', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
   sh 'docker login -u ${uname} -p ${passwd}'
   sh 'docker push palraj644/dockerlearning:$docker_version'
    }
  }
}

  stage('deploy') {
    steps {
     sh '''kubectl get pods
kubectl set image deployment/dockerlearning dockerlearning=palraj644/dockerlearning:$docker_version'''
         }
       }
    }
 }
