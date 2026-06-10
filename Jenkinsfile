pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Parinitha2983/mywebapp.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sh '''
                  cp target/mywebapp.war /opt/tomcat10/webapps/
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployed successfully!"
        }
        failure {
            echo "❌ Build failed!"
        }
    }
}
