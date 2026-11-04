pipeline {
  agent any

  environment {
    IMAGE = 'java-calculator'
    CONTAINER = 'calc-ci'
    PORT = '8090'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          docker rm -f $CONTAINER || true
          docker run -d --name $CONTAINER -p $PORT:8080 $IMAGE:latest
        '''
      }
    }

    stage('Health Check') {
      steps {
        sh '''
          for i in $(seq 1 20); do
            if curl -fs http://host.docker.internal:$PORT/ > /dev/null; then
              echo "App is up"
              exit 0
            fi
            echo "Waiting for app... ($i)"
            sleep 3
          done
          echo "Health check failed"
          docker logs $CONTAINER
          exit 1
        '''
      }
    }
  }
}
