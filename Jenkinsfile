pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Hello World') {
            steps {
                bat '''
                @echo on
                cd /d "%WORKSPACE%"
                javac Sample.java
                java Sample
                '''
            }
        }

        stage('Hello Wipro') {
            steps {
                bat '''
                @echo on
                cd /d "%WORKSPACE%"
                javac Sample2.java
                java Sample2
                '''
            }
        }

        stage('Hello Jenkins') {
            steps {
                bat '''
                @echo on
                cd /d "%WORKSPACE%"
                javac Sample3.java
                java Sample3
                '''
            }
        }
    }

    post {
        always {
            echo "Pipeline finished. Check Stage View for stage-by-stage status."
        }
    }
}