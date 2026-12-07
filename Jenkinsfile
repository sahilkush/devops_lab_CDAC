pipeline {
    agent any
    environment {
        IMAGE = "sahilkush/labapp"
        TAG   = "${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Python Validation') {
            steps { sh 'python3 -m py_compile app.py' }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .' }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo $DH_PASS | docker login -u $DH_USER --password-stdin
                      docker push $IMAGE:$TAG
                      docker push $IMAGE:latest
                    '''
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                  docker rm -f labapp-deploy || true
                  docker run -d --name labapp-deploy -p 5001:5000 $IMAGE:latest
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                  sleep 5
                  docker ps | grep labapp-deploy
                  docker exec labapp-deploy python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000').read())"
                '''
            }
        }
    }
}