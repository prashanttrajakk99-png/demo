pipeline {
  agent any
  environment {
    REGISTRY = credentials('acr-login-server')
    ACR_USER = credentials('acr-username')
    ACR_PASS = credentials('acr-password')
    IMAGE = "sample"
    TAG = "${env.BUILD_NUMBER}"
    KUBE_CONFIG = credentials('aks-kubeconfig')
  }
  triggers {
    pollSCM('* * * * *')
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps { sh 'docker build -t ${REGISTRY}/${IMAGE}:${TAG} .' }
    }
    stage('Login ACR') {
      steps { sh 'echo ${ACR_PASS} | docker login ${REGISTRY} -u ${ACR_USER} --password-stdin' }
    }
    stage('Push') {
      steps { sh 'docker push ${REGISTRY}/${IMAGE}:${TAG}' }
    }
    stage('Deploy') {
      steps {
        withEnv(["KUBECONFIG=${WORKSPACE}/kubeconfig"]) {
          writeFile file: 'kubeconfig', text: KUBE_CONFIG
          sh 'sed -i "s#<ACR_LOGIN_SERVER>#$REGISTRY#g" k8s/deployment.yaml'
          sh 'kubectl apply -f k8s/deployment.yaml'
          sh 'kubectl apply -f k8s/service.yaml'
          sh 'kubectl set image deployment/sample-app sample-app=${REGISTRY}/${IMAGE}:${TAG}'
        }
      }
    }
  }
  post {
    always { sh 'docker logout ${REGISTRY} || true' }
  }
}
