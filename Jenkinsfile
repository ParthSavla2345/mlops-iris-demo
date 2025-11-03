pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/ParthSavla2345/mlops-iris-demo.git'
      }
    }
    stage('Install Dependencies') {
      steps {
        sh 'pip3 install -r requirements.txt'
      }
    }
    stage('Retrain Model') {
      steps {
        sh 'python3 retrain.py'
      }
    }
    stage('Deploy Model') {
      steps {
        sh 'cp iris_model.pkl /home/$USER/app/ || true'
      }
    }
  }
}
