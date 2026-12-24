pipeline {
    agent any

    options {
        timestamps()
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

                    env.PID_FILE = "/tmp/react-${env.DEPLOYMENT_ENV}.pid"
                    env.LOG_FILE = "${env.WORKSPACE}/react-server-${env.DEPLOYMENT_ENV}.log"
                }

                sh '''
                    set -e

                    if [ ! -f ".env.example" ]; then
                        echo "Missing .env.example in workspace!"
                        exit 1
                    fi

                    cp .env.example .env

                    set -a
                    . ./.env
                    set +a

                    if [ -z "$PORT" ]; then
                        echo "PORT is not defined in .env!"
                        exit 1
                    fi
                '''

                script {
                    def envLines = readFile('.env').readLines()
                    def portLine = envLines.find { it ==~ /^\s*PORT\s*=.*/ }
                    if (!portLine) {
                        error "PORT is not defined in .env!"
                    }
                    env.PORT = portLine.split('=', 2)[1].trim().replaceAll(/^['"]|['"]$/, '')
                }

                echo "Source branch: ${env.BRANCH_NAME}"
                echo "Deployment environment: ${env.DEPLOYMENT_ENV}"
                echo "Port from .env: ${env.PORT}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build React') {
            steps {
                sh '''
                    echo "Building React application..."
                    npm run build
                '''
            }
        }

        stage('Stop Previous Application') {
            steps {
                sh '''
                    if [ -f "$PID_FILE" ]; then
                        OLD_PID=$(cat "$PID_FILE")

                        if kill -0 "$OLD_PID" 2>/dev/null; then
                            echo "Stopping previous application: $OLD_PID"
                            pkill -P "$OLD_PID" 2>/dev/null || true
                            kill "$OLD_PID" || true
                            sleep 2
                        fi

                        rm -f "$PID_FILE"
                    fi
                '''
            }
        }

        stage('Run React Application') {
            steps {
                sh '''
                    set -e

                    echo "Starting React application on port $PORT"

                    JENKINS_NODE_COOKIE=dontKillMe nohup npm run preview -- \
                        --host 0.0.0.0 \
                        --port "$PORT" \
                        --strictPort \
                        > "$LOG_FILE" 2>&1 &

                    echo $! > "$PID_FILE"

                    sleep 5

                    if ! curl -fsS "http://127.0.0.1:$PORT" > /dev/null; then
                        echo "Application failed to start!"
                        cat "$LOG_FILE"
                        exit 1
                    fi

                    echo "Application started successfully!"
                    echo "URL: http://SERVER-IP:$PORT"
                '''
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
                Port: ${env.PORT}
                ====================================
            """
        }

        failure {
            echo "Pipeline failed for branch: ${env.BRANCH_NAME}"
        }
    }
}
