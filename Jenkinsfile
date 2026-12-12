pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'mkdir -p build'
                sh 'cp app.sh build/app.sh'
                sh 'chmod +x build/app.sh'
            }
        }
        stage('Test') {
            steps {
                echo 'Running automated tests...'
                sh './build/app.sh'
            }
        }
        stage('Archive Artifact') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: 'build/**', fingerprint: true
            }
        }
    }
}
