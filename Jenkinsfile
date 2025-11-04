pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning repository...'
                git 'https://github.com/jemmiii/jenkins-python-ci-cd.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies...'
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Run App') {
            steps {
                echo 'Running Flask app...'
                sh 'nohup python app.py &'
            }
        }
    }
}
