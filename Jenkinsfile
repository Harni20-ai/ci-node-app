pipeline{
    agent any
    stages{
        stage('Clone'){
            steps{
                git'https://github.com/Harni20-ai/ci-node-app.git'
            }
        }
        stage('Install'){
            steps{
                bat'npm install'
            }
        }
        stage('Test'){
            steps{
                bat'npm test'
            }
        }
    }
}