i
pipeline {

    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/username/insured-assurance-project.git'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sh 'cp target/*.war /var/lib/tomcat9/webapps/'
            }
        }

    }
    post {
        success {
            echo 'Application deployed successfully to Tomcat'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
