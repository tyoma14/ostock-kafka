node {
    stage('Preparation') {
        checkout scm
    }
    stage('Kubernetes deploy') {
        withKubeConfig([credentialsId: 'minikube-jenkins-robot', serverUrl: 'https://minikube:8443']) {
            sh 'kubectl apply -f kafkaserver-deployment.yaml,kafkaserver-service.yaml'
        }
    }
}
