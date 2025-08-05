pipeline {
    agent any

    environment {
        KUBECONFIG = "/var/lib/jenkins/.kube/config"  // If Jenkins has kubeconfig
    }

    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/your-repo/ansible-k8s-deployment.git'
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                ansiblePlaybook(
                    playbook: 'deploy-app.yml',      // Your Ansible playbook
                    inventory: 'inventory.ini',      // Inventory file (can be localhost)
                    extras: '-vvv'
                )
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                echo "Deploying application to Kubernetes..."
                kubectl apply -f k8s-deployment.yaml
                kubectl rollout status deployment/my-app
                '''
            }
        }
    }
}

