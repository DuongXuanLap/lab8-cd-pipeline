pipeline {
    agent any

    environment {
        DOCKER_USER     = 'lapduong'
        DOCKER_IMAGE    = "${DOCKER_USER}/devops-lab8-app"
        DOCKER_TAG      = "${env.BUILD_NUMBER}"
        CONTAINER_NAME  = 'lab8-cd-production'
        APP_PORT        = '3002'
    }

    stages {
        // ===== CI STAGES (Kiểm tra mã nguồn & cấu hình) =====
        stage('CI 1: Checkout') {
            steps {
                echo 'CI STEP 1: CHECKOUT SOURCE CODE'
                checkout scm
            }
        }

        stage('CI 2: Syntax & Config Check') {
            steps {
                echo 'CI STEP 2: CHECK SYNTAX (server.js) & VALIDATE package.json'
                sh '''
                    docker run --rm -i node:18-alpine sh -c \
                        'cat > /tmp/server.js && node --check /tmp/server.js' < app/server.js

                    docker run --rm -i node:18-alpine node -e \
                        'const p = JSON.parse(require("fs").readFileSync(0, "utf8"));
                         if (!p.dependencies || !p.dependencies.express) process.exit(1);
                         console.log("Valid package:", p.name, p.version);' < app/package.json
                '''
            }
        }

        // ===== CD STAGES (Đóng gói, Push Registry & Tự động Deploy) =====
        stage('CD 1: Docker Build') {
            steps {
                echo 'CD STEP 1: BUILD DOCKER IMAGE'
                sh '''
                    docker build \
                        -t ${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -t ${DOCKER_IMAGE}:latest \
                        .
                '''
            }
        }

        stage('CD 2: Smoke Test Image') {
            steps {
                echo 'CD STEP 2: VERIFY BUILT IMAGE'
                sh '''
                    docker run --rm ${DOCKER_IMAGE}:${DOCKER_TAG} node --version
                    docker scout quickview ${DOCKER_IMAGE}:${DOCKER_TAG} || echo "Scout not available — skip"
                '''
            }
        }

        stage('CD 3: Push to Docker Hub') {
            steps {
                echo 'CD STEP 3: PUSH IMAGE TO REGISTRY'
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials_1', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_PASS')]) {
                    sh '''
                        echo "$HUB_PASS" | docker login -u "$HUB_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }

        stage('CD 4: Deploy Container') {
            steps {
                echo 'CD STEP 4: DEPLOY PRODUCTION CONTAINER'
                sh '''
                    docker stop ${CONTAINER_NAME} 2>/dev/null || true
                    docker rm ${CONTAINER_NAME} 2>/dev/null || true
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p ${APP_PORT}:3000 \
                        --restart unless-stopped \
                        ${DOCKER_IMAGE}:${DOCKER_TAG}
                '''
            }
        }

        stage('CD 5: Verify Deploy') {
            steps {
                echo 'CD STEP 5: HEALTH CHECK'
                sh '''
                    sleep 3
                    curl -f http://host.docker.internal:3002/health || exit 1
                    echo ""
                    curl http://host.docker.internal:3002/
                '''
            }
        }
    }

    post {
        success {
            echo "CI+CD PIPELINE SUCCESS — Deployed ${DOCKER_IMAGE}:${DOCKER_TAG}"
        }
        failure {
            echo "CI+CD PIPELINE FAILED — Check logs!"
        }
        always {
            cleanWs()
        }
    }
}
