pipeline {
    agent any

    tools {
        maven 'MAVEN_HOME'
        nodejs 'NodeJS'
    }

    stages {
        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Run Backend') {
            steps {
                dir('backend') {
                    sh 'nohup java -jar target/*.jar > backend.log 2>&1 &'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Deploy Frontend') {
            steps {
                dir('frontend') {
                    sh 'nohup npm run preview -- --host 0.0.0.0 --port 5173 > frontend.log 2>&1 &'
                }
            }
        }
    }

    post {
        success {
            echo '✅ Hospital Management System deployed successfully!'
        }
        failure {
            echo '❌ Deployment failed. Please check logs.'
        }
    }
}
