
pipeline {
    agent any

    stages {

        // Stage 1: Download code from GitHub
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nishtha1125/student-crud-fastapi'
            }
        }

        // Stage 2: Install Python dependencies
        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        // Stage 3: Test the application
        stage('Build and Test') {
            steps {
                bat 'python -m compileall -q .'
                bat 'python -c "from student_crud import app; print(\'FastAPI application loaded successfully\')"'
            }
        }

        // Stage 4: Deploy to Render
        stage('Deploy to Render') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'render-practice-hook',
                        variable: 'RENDER_DEPLOY_HOOK'
                    )
                ]) {
                    bat '''
                        echo Deploying to Render...
                        curl.exe --fail --show-error -X POST "%RENDER_DEPLOY_HOOK%"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CRUD application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
