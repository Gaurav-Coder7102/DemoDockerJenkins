
pipeline {

    agent any

    stages {

        stage('Check Environment') {
            steps {
                bat 'java -version'
                bat 'javac -version'
                bat 'git --version'
                bat 'docker --version'
            }
        }

        stage('Compile') {
            steps {
                bat '''
                    if not exist build mkdir build
                    if not exist build\\classes mkdir build\\classes

                    javac -d build\\classes src\\Main.java
                '''
            }
        }

        stage('Package') {
            steps {
                bat '''
                    jar --create --file build\\app.jar --main-class Main -C build\\classes .
                '''
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    docker build -t java-backend:latest .
                '''
            }
        }

        stage('Run Container Test') {
            steps {
                bat '''
                    docker run --rm java-backend:latest
                '''
            }
        }

    }

    post {
        success {
            echo 'Java application built and Docker test completed successfully!'
        }

        failure {
            echo 'Build failed. Please check the console output.'
        }
    }
}
