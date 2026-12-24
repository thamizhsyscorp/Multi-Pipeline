pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                sh '''
                    echo "================================"
                    echo "Building branch: $BRANCH_NAME"
                    echo "================================"

                    node -v
                    npm -v
                '''
            }
        }

        stage('Configure Environment') {
            steps {
                script {
                    def branch = env.BRANCH_NAME

                    switch (branch) {
                        case 'production':
                            env.DEPLOYMENT_ENV = 'production'
                            break
                        case 'staging':
                            env.DEPLOYMENT_ENV = 'staging'
                            break
                        case 'dev':
                            env.DEPLOYMENT_ENV = 'dev'
                            break
                        default:
                            error "Unsupported branch '${branch}'. Allowed branches: production, staging, dev."
                    }

                    env.APP_DIR = 'Multi-Branch/Multi-Pipeline'
                    if (!fileExists("${env.APP_DIR}/package.json") ||
                        !fileExists("${env.APP_DIR}/vite.config.js") ||
                        !fileExists("${env.APP_DIR}/package-lock.json")) {
                        error "React application files not found in '${env.APP_DIR}'."
                    }
                }

                echo "Source branch: ${env.BRANCH_NAME}"
                echo "Deployment environment: ${env.DEPLOYMENT_ENV}"
            }
        }

        stage('Install Dependencies') {
            steps {
                dir(env.APP_DIR) {
                    sh 'npm ci'
                }
            }
        }

        stage('Build React') {
            steps {
                dir(env.APP_DIR) {
                    sh '''
                        echo "Building React application..."
                        npm run build
                    '''
                }
            }
        }

        stage('Deploy Static Site') {
            when {
                branch 'production'
            }
            steps {
                dir(env.APP_DIR) {
                    sh '''
                        set -e

                        DEPLOY_DIR=/home/thamizh/multi-branch.in

                        if [ ! -s dist/index.html ]; then
                            echo "Build output missing: dist/index.html"
                            exit 1
                        fi

                        if [ -d "$DEPLOY_DIR" ]; then
                            if [ ! -w "$DEPLOY_DIR" ]; then
                                echo "Jenkins cannot write to $DEPLOY_DIR"
                                exit 1
                            fi
                        elif [ ! -w "$(dirname "$DEPLOY_DIR")" ]; then
                            echo "Jenkins cannot create $DEPLOY_DIR"
                            exit 1
                        else
                            mkdir -p "$DEPLOY_DIR"
                        fi

                        if [ ! -w "$DEPLOY_DIR" ]; then
                            echo "Jenkins cannot write to $DEPLOY_DIR"
                            exit 1
                        fi

                        cp -a dist/. "$DEPLOY_DIR"/

                        if [ ! -s "$DEPLOY_DIR/index.html" ]; then
                            echo "Deployment failed: index.html missing from $DEPLOY_DIR"
                            exit 1
                        fi

                        echo "Static site deployed to $DEPLOY_DIR"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo """
                ====================================
                BUILD SUCCESSFUL
                Source branch: ${env.BRANCH_NAME}
                Deployment environment: ${env.DEPLOYMENT_ENV}
                ${env.DEPLOYMENT_ENV == 'production' ? 'Deployed to /home/thamizh/multi-branch.in' : 'Build only; non-production branches are not deployed'}
                ====================================
            """
        }

        failure {
            echo "Pipeline failed for branch: ${env.BRANCH_NAME}"
        }
    }
}
