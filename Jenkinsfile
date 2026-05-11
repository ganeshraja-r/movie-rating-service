pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "Building Movie Rating Service"
            }
        }

        stage('Test') {
            steps {
                echo "Testing Movie Rating Service"
            }
        }

        stage('Deploy to Development') {
            when {
                branch 'develop'
            }

            steps {
                echo "Deploying to Development Environment"
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }

            steps {
                echo "Deploying to Production Environment"
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully"
        }
    }
}
