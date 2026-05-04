pipeline {
    agent any

    environment {
        KUBECONFIG = credentials('kubeconfig-cred')   // Jenkins credential containing your kubeconfig
        SPRING_IMAGE = "mylandmarktech/spring-boot-mongo"    // Your Docker Hub image
        NAMESPACE = "dev"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Verify Spring Image Exists') {
            steps {
                sh """
                    echo "Checking if Spring image exists in Docker Hub..."
                    docker pull ${SPRING_IMAGE}
                """
            }
        }

        stage('Apply MongoDB PV & PVC') {
            steps {
                sh """
                    echo "Applying MongoDB PV and PVC..."
                    kubectl apply -f mongo-nfs-pv.yaml
                    kubectl apply -f mongo-nfs-pvc.yaml -n ${NAMESPACE}
                """
            }
        }

        stage('Deploy MongoDB') {
            steps {
                sh """
                    echo "Deploying MongoDB..."
                    kubectl apply -f mongodb.yaml -n ${NAMESPACE}
                """
            }
        }

        stage('Deploy Spring App') {
            steps {
                sh """
                    echo "Deploying Spring App..."
                    kubectl apply -f springapp.yaml -n ${NAMESPACE}
                """
            }
        }

        stage('Update Spring Deployment Image') {
            steps {
                sh """
                    echo "Updating Spring deployment image..."
                    kubectl set image deployment/springapp springapp=${SPRING_IMAGE} -n ${NAMESPACE}
                """
            }
        }

        stage('Verify MongoDB Rollout') {
            steps {
                sh """
                    echo "Checking MongoDB rollout..."
                    kubectl rollout status deployment/mongodb -n ${NAMESPACE}
                """
            }
        }

        stage('Verify Spring Rollout') {
            steps {
                sh """
                    echo "Checking Spring rollout..."
                    kubectl rollout status deployment/springapp -n ${NAMESPACE}
                """
            }
        }
    }

    post {
        success {
            echo "CD Pipeline completed successfully."
        }
        failure {
            echo "CD Pipeline failed."
        }
    }
}
