pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'maven-3.9.16'
    }

    environment {
        DOCKER_CMD = 'C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        IMAGE_NAME = 'vamshikpatel/second-ia'
        IMAGE_TAG = 'latest'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java project...'
                bat 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing JUnit test cases...'
                bat 'mvn -B test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging JAR file...'
                bat 'mvn -B package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube code analysis...'
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar -Dsonar.projectKey=Second-IA'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                bat '"%DOCKER_CMD%" build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | "%DOCKER_CMD%" login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1
                        "%DOCKER_CMD%" push %IMAGE_NAME%:%IMAGE_TAG%
                        if errorlevel 1 exit /b 1
                        "%DOCKER_CMD%" logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Second-IA built, analyzed, and pushed to Docker Hub successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins Console Output.'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
