pipeline {
    agent any
    tools {
        maven 'Maven3' // This must match the name you gave in Jenkins
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ArpitaKadtane/myjavaapp.git'
            }
        }
        stage('Build (Maven)') {
            steps {
                bat 'mvn -B clean package'
            }
        }
        stage('Run Application') {
            steps {
                bat 'java -cp target/myjavaapp-1.0-SNAPSHOT.jar com.example.App'
            }
        }
    }
    post {
        success {
            echo "Pipeline executed successfully!"
        }
        failure {
            echo "Build or run failed. Check console output."
        }
    }
}
