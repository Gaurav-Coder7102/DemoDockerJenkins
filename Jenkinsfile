
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Gaurav-Coder7102/DemoDockerJenkins.git'
            }
        }

        stage('Compile') {
            steps {
                sh '''
                    mkdir -p build/classes
                    javac -d build/classes src/Main.java
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    jar --create \
                    --file build/app.jar \
                    --main-class Main \
                    -C build/classes .
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t my-java-backend:latest .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f java-backend || true

                    docker run -d \
                    --name java-backend \
                    my-java-backend:latest
                '''
            }
        }

    }
}
