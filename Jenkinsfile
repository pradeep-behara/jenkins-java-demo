pipeline {
    agent any

    tools {
        maven 'Maven-3'
        jdk 'JDK24'
    }

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                echo "=== Checkout code ==="
                checkout scm
            }
        }

        stage('Build & Test (Maven)') {
            steps {
                echo "=== Maven clean test ==="
                sh 'mvn -version'
                sh 'mvn clean test'
            }
        }
    }

    post {
        success {
            echo "Pipeline SUCCESS: Java build + tests passed."
        }
        failure {
            echo "Pipeline FAILED."
        }
    }
}

