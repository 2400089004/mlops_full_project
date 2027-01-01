
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'smartcare-mlops'
        IMAGE_TAG = 'v1'
        CONTAINER_PORT = '3000'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out SmartCare MLOps project'
                checkout scm
            }
        }

  stage('Python Setup') {
    steps {
        sh '''
            export PATH="$HOME/.local/bin:$PATH"

            uv python install 3.11

            uv venv --clear --python 3.11 venv

            . venv/bin/activate

            python --version

            uv pip install -r requirements.txt
        '''
    }
}
        stage('Run Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    python -m pytest tests/ -v
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Docker Image Verification') {
            steps {
                sh '''
                    docker images ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'SmartCare MLOps CI pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
