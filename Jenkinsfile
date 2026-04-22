pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                git branch:'main', url:'https://github.com/Ciatel/jenkins.git'
            }
        }

        stage('Build'){
            steps{
                bat 'javac app.java'
            }
        }

        stage('Run'){
            steps{
                bat 'java app'
            }
        }

    }
}
