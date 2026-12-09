pipeline {
    agent any
    environment {
        DIRECTORY_PATH = "${env.WORKSPACE}"
        TESTING_ENVIRONMENT = "${env.NODE_NAME}"
        PRODUCTION_ENVIRONMENT = 'David'
    }
    stages {
        stage('Build') {
            steps {
                echo "Build the source code"
                echo ""
            }
        }
        stage('Test') {
            steps {
                echo 'Unit Tests'
                echo 'Integration Tests'
            }
        }
        stage('Code Quality Check') {
            steps {
                echo 'Check the quality of the code'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploy the application to ${TESTING_ENVIRONMENT}"
            }
        }
        stage('Approval') {
            steps {
                sleep 10
            }
        }
        stage('Deploy to Production') {
            steps {
                echo "Deploying to ${PRODUCTION_ENVIRONMENT}"
            }
        }
    }
}
