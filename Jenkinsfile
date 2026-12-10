
pipeline {
    agent any

    environment {
        IMAGE_NAME = "vvce-python-app"
        DOCKER_IMAGE = "vvce-python-app:latest"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                script {
                    bat '''
                        echo Checking Python installation...
                        where python
                        python --version

                        echo Installing dependencies...
                        if exist requirements.txt (
                            python -m pip install -r requirements.txt
                        )

                        echo Running application tests...
                        if exist test_app.py (
                            python -m pytest test_app.py
                        )
                    '''
                }
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                    docker --version
                    docker build -t %DOCKER_IMAGE% .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                script {
                    echo 'Docker image built successfully.'

                    // Add Docker Hub login and push
                    // after configuring Jenkins credentials.
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
