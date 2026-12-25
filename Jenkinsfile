pipeline {
    agent any

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev'], description: 'Target environment (prd reserved for Phase 2)')
    }

    environment {
        SSH_USER = 'ubuntu'
        REMOTE_WEB_ROOT = '/var/www/cms-frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies & Lint') {
            steps {
                sh 'npm ci || npm install'
                sh 'npm run lint || true'
            }
        }

        stage('Build Frontend') {
            steps {
                withCredentials([string(credentialsId: 'backend-api-url', variable: 'VITE_API_URL')]) {
                    sh 'npm run build'
                }
            }
        }

        stage('Deploy to Frontend EC2') {
            steps {
                withCredentials([
                    string(credentialsId: 'frontend-ec2-host', variable: 'FRONTEND_HOST'),
                    sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY')
                ]) {
                    sh '''
                        set -e
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${SSH_USER}@${FRONTEND_HOST} \
                            "sudo apt-get update -y && sudo apt-get install -y nginx && sudo mkdir -p ${REMOTE_WEB_ROOT} && sudo chown -R ${SSH_USER}:${SSH_USER} ${REMOTE_WEB_ROOT}"
                        rsync -az --delete -e "ssh -i $SSH_KEY -o StrictHostKeyChecking=no" dist/ ${SSH_USER}@${FRONTEND_HOST}:${REMOTE_WEB_ROOT}/
                        scp -i "$SSH_KEY" -o StrictHostKeyChecking=no nginx.conf ${SSH_USER}@${FRONTEND_HOST}:/tmp/cms-frontend.nginx.conf
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${SSH_USER}@${FRONTEND_HOST} \
                            "sudo sed -i 's|/usr/share/nginx/html|${REMOTE_WEB_ROOT}|g' /tmp/cms-frontend.nginx.conf && sudo mv /tmp/cms-frontend.nginx.conf /etc/nginx/sites-available/cms-frontend && sudo ln -sf /etc/nginx/sites-available/cms-frontend /etc/nginx/sites-enabled/cms-frontend && sudo rm -f /etc/nginx/sites-enabled/default && sudo nginx -t && sudo systemctl enable nginx && sudo systemctl reload nginx"
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                withCredentials([string(credentialsId: 'frontend-ec2-host', variable: 'FRONTEND_HOST')]) {
                    sh '''
                        set -e
                        HTTP_CODE=$(curl -sS -o /dev/null -w "%{http_code}" "http://${FRONTEND_HOST}/")
                        echo "Frontend HTTP status: ${HTTP_CODE}"
                        test "${HTTP_CODE}" -eq 200
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Frontend pipeline (${params.ENVIRONMENT}) SUCCEEDED."
        }
        failure {
            echo "Frontend pipeline (${params.ENVIRONMENT}) FAILED."
        }
    }
}

