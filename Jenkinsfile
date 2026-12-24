
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build React') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Deploy Production') {
            when {
                branch 'main'
            }

            steps {
                sh '''
                    echo "Deploying Production..."

                    mkdir -p /home/thamizh/multi-branch.in

                    rsync -av --delete \
                        dist/ \
                        /home/thamizh/multi-branch.in/

                    echo "Production Deployment Successful"
                '''
            }
        }

        stage('Deploy Staging') {
            when {
                branch 'staging'
            }

            steps {
                sh '''
                    echo "Deploying Staging..."

                    mkdir -p /home/thamizh/staging.multi-branch.in

                    rsync -av --delete \
                        dist/ \
                        /home/thamizh/staging.multi-branch.in/

                    echo "Staging Deployment Successful"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed! Check console output.'
        }
    }
}
