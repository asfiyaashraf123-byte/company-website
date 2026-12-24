
pipeline {
    agent none

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'
        GITHUB_REPOSITORY_URL = 'GITHUB_REPOSITORY_URL'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        CONTAINER_NAME = 'company-website'
    }

    stages {

        stage('Build and Push') {

            agent {
                label 'build-server'
            }

            stages {

                stage('Clone Repository') {
                    steps {
                        git branch: 'main',
                            url: "${GITHUB_REPOSITORY_URL}"
                    }
                }

                stage('Build Docker Image') {
                    steps {
                        sh '''
                            docker build -t \
                            "$DOCKERHUB_USERNAME/$DOCKERHUB_REPOSITORY:$IMAGE_TAG" .
                        '''
                    }
                }

                stage('Login and Push to Docker Hub') {
                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                                usernameVariable: 'HUB_USER',
                                passwordVariable: 'HUB_TOKEN'
                            )
                        ]) {
                            sh '''
                                set +x

                                export DOCKER_CONFIG="$(mktemp -d)"

                                trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                                printf '%s' "$HUB_TOKEN" | docker login \
                                --username "$HUB_USER" \
                                --password-stdin

                                docker push \
                                "$DOCKERHUB_USERNAME/$DOCKERHUB_REPOSITORY:$IMAGE_TAG"
                            '''
                        }
                    }
                }
            }
        }

        stage('Deployment') {

            agent {
                label 'deploy-server'
            }

            stages {

                stage('Pull Docker Image') {
                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                                usernameVariable: 'HUB_USER',
                                passwordVariable: 'HUB_TOKEN'
                            )
                        ]) {
                            sh '''
                                set +x

                                export DOCKER_CONFIG="$(mktemp -d)"

                                trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                                printf '%s' "$HUB_TOKEN" | docker login \
                                --username "$HUB_USER" \
                                --password-stdin

                                docker pull \
                                "$DOCKERHUB_USERNAME/$DOCKERHUB_REPOSITORY:$IMAGE_TAG"
                            '''
                        }
                    }
                }

                stage('Stop Old Container') {
                    steps {
                        sh '''
                            if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                                docker stop "$CONTAINER_NAME"
                                docker rm "$CONTAINER_NAME"
                            fi
                        '''
                    }
                }

                stage('Run New Container') {
                    steps {
                        sh '''
                            docker run -d \
                            --name "$CONTAINER_NAME" \
                            --restart unless-stopped \
                            -p 9090:80 \
                            "$DOCKERHUB_USERNAME/$DOCKERHUB_REPOSITORY:$IMAGE_TAG"
                        '''
                    }
                }

                stage('Verify Deployment') {
                    steps {
                        sh '''
                            docker ps --filter "name=$CONTAINER_NAME"

                            curl --fail --silent --show-error \
                            --retry 10 \
                            --retry-delay 2 \
                            --retry-connrefused \
                            http://localhost:9090/ > /dev/null

                            echo "Application deployed successfully"
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
