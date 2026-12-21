
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'vinogokul/kanban-dashboard'
        CONTAINER_NAME = 'kanban-container'
        APP_PORT = '8081'
        CONTAINER_PORT = '8080'
        CREDENTIALS_ID = 'dockerhub-creds'

        // Docker Resource Limits
        MEMORY_LIMIT = '512m'
        CPU_LIMIT = '0.5'
    }

    stages {
        stage('Checkout Source') {
            steps {
                checkout scm
                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${GIT_SHA}"
                    env.FULL_IMAGE = "${DOCKER_IMAGE}:${IMAGE_TAG}"

                    echo "Building image: ${env.FULL_IMAGE}"
                }
            }
        }

        stage('Docker Build and Tag') {
            steps {
                sh '''
                    docker build \
                      -t "$FULL_IMAGE" \
                      -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        stage('Registry Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push "$FULL_IMAGE"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                script {
                    env.PREVIOUS_IMAGE = sh(
                        script: """
                            docker inspect \
                              --format='{{.Config.Image}}' \
                              ${CONTAINER_NAME} 2>/dev/null || true
                        """,
                        returnStdout: true
                    ).trim()

                    if (env.PREVIOUS_IMAGE) {
                        echo "Previous image saved: ${env.PREVIOUS_IMAGE}"
                        sh 'docker image inspect "$PREVIOUS_IMAGE" >/dev/null'
                        sh 'docker pull "$PREVIOUS_IMAGE"'
                    } else {
                        echo 'First deployment: no previous image exists.'
                    }
                }

                sh '''
                    docker pull "$FULL_IMAGE"

                    docker stop "$CONTAINER_NAME" || true
                    docker rm "$CONTAINER_NAME" || true

                    docker run -d \
                      --name "$CONTAINER_NAME" \
                      --restart unless-stopped \
                      --memory="$MEMORY_LIMIT" \
                      --cpus="$CPU_LIMIT" \
                      -p "$APP_PORT:$CONTAINER_PORT" \
                      "$FULL_IMAGE"
                '''
            }
        }

        stage('Health Check') {
            steps {
                script {
                    timeout(time: 2, unit: 'MINUTES') {
                        waitUntil {
                            def running = sh(
                                script: """
                                    docker inspect \
                                      --format='{{.State.Running}}' \
                                      ${CONTAINER_NAME} 2>/dev/null || true
                                """,
                                returnStdout: true
                            ).trim()

                            def health = sh(
                                script: """
                                    docker inspect \
                                      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}no-healthcheck{{end}}' \
                                      ${CONTAINER_NAME} 2>/dev/null || true
                                """,
                                returnStdout: true
                            ).trim()

                            def http = sh(
                                script: """
                                    curl -s -o /dev/null \
                                      -w '%{http_code}' \
                                      http://127.0.0.1:${APP_PORT}/ || true
                                """,
                                returnStdout: true
                            ).trim()

                            echo "Container running: ${running}"
                            echo "Docker health: ${health}"
                            echo "HTTP response: ${http}"

                            return running == 'true' &&
                                   health == 'healthy' &&
                                   http == '200'
                        }
                    }

                    echo 'All health checks passed!'
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD PIPELINE COMPLETED SUCCESSFULLY'
            echo "Deployed image: ${env.FULL_IMAGE}"
        }

        unsuccessful {
            echo 'PIPELINE FAILED OR ABORTED - CHECKING ROLLBACK'

            script {
                if (env.PREVIOUS_IMAGE?.trim()) {
                    sh '''
                        docker stop "$CONTAINER_NAME" || true
                        docker rm "$CONTAINER_NAME" || true

                        docker run -d \
                          --name "$CONTAINER_NAME" \
                          --restart unless-stopped \
                          --memory="$MEMORY_LIMIT" \
                          --cpus="$CPU_LIMIT" \
                          -p "$APP_PORT:$CONTAINER_PORT" \
                          "$PREVIOUS_IMAGE"

                        for i in $(seq 1 30); do
                            RUNNING=$(docker inspect \
                              --format='{{.State.Running}}' \
                              "$CONTAINER_NAME" 2>/dev/null || true)

                            HTTP=$(curl -s -o /dev/null \
                              -w '%{http_code}' \
                              http://127.0.0.1:$APP_PORT/ || true)

                            if [ "$RUNNING" = "true" ] && [ "$HTTP" = "200" ]; then
                                echo "ROLLBACK SUCCESSFUL"
                                exit 0
                            fi

                            sleep 2
                        done

                        echo "ROLLBACK VERIFICATION FAILED"
                        exit 1
                    '''

                    echo "Previous image restoration verified: ${env.PREVIOUS_IMAGE}"
                } else {
                    echo 'No previous image available for rollback.'
                }
            }
        }

        always {
            echo "Final pipeline result: ${currentBuild.currentResult}"
        }
    }
}
