pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java Application'
                bat '"C:\\Program Files\\apache-maven-3.10.3\\bin\\mvn.cmd" clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing JUnit Test Cases'
                bat '"C:\\Program Files\\apache-maven-3.10.3\\bin\\mvn.cmd" test'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating JAR File'
                bat '"C:\\Program Files\\apache-maven-3.10.3\\bin\\mvn.cmd" package'
            }
        }

    }

    post {

        always {
            junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
        }

        success {
            echo 'BUILD AND TEST SUCCESSFUL!'
        }

        failure {
            echo 'BUILD OR TEST FAILED!'
        }

    }
} 
