pipeline {
    agent any

    tools {
        maven 'Maven 3.8.5' // Change this to match your Jenkins tool name
        jdk 'JDK 11'        // Change this to match your Jenkins JDK config
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/my-java-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                // Add real deployment commands here if needed
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}

