pipeline {
    // На учебном узле Jenkins уже есть Docker CLI с доступом к jenkins-docker.
    agent any

    options {
        timeout(time: 15, unit: 'MINUTES')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    parameters {
        booleanParam(name: 'RUN_LINT', defaultValue: true, description: 'Запускать линтер ruff')
        string(name: 'IMAGE_VERSION', defaultValue: '1.0.0-dev', trim: true,
               description: 'Необязательный префикс тега, например 1.0.0-dev')
        string(name: 'IMAGE_TAG', defaultValue: '', trim: true,
            description: 'Тег готового образа. Пустое поле запускает обычную сборку.')
    }

    environment {
        REGISTRY_HOST = 'lab-registry:5000'
        NOTIFY_TO = 'me@lab.local'
    }

    stages {
        stage('Python CI') {
            when {
                beforeAgent true
                expression { !params.IMAGE_TAG }
            }
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }

            environment {
                // Кэши лежат в общем workspace, доступном на запись.
                UV_CACHE_DIR = '.uv-cache'
                PIP_CACHE_DIR = '.pip-cache'
                PIP_DISABLE_PIP_VERSION_CHECK = '1'
                UV_PYTHON_DOWNLOADS = 'never'
                UV_VERSION = '0.11.32'
            }

            stages {
                stage('Setup') {
                    steps {
                        sh '''
                            python --version
                            python -m venv .tools
                            .tools/bin/pip install "uv==${UV_VERSION}"
                            .tools/bin/uv sync --locked
                        '''
                    }
                }

                stage('Checks') {
                    parallel {
                        stage('Lint') {
                            when { expression { params.RUN_LINT != false } }
                            steps {
                                sh '.tools/bin/uv run --locked ruff check .'
                            }
                        }
                        stage('Test') {
                            steps {
                                sh '.tools/bin/uv run --locked pytest -v --junitxml=reports/junit.xml'
                            }
                            post {
                                always {
                                    junit testResults: 'reports/junit.xml', allowEmptyResults: true
                                }
                            }
                        }
                    }
                }
            }
        }

        stage('Build and Push') {
            when {
                beforeAgent true
                expression { !params.IMAGE_TAG }
            }
            steps {
                script {
                    def sha = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
                    def buildTag = "${env.BUILD_NUMBER}-${sha}"
                    env.DEPLOY_IMAGE_TAG = params.IMAGE_VERSION ? "${params.IMAGE_VERSION}-${buildTag}" : buildTag
                }
                sh '''
                    image_ref="${REGISTRY_HOST}/demo-service:${DEPLOY_IMAGE_TAG}"
                    docker build -t "$image_ref" .
                    docker push "$image_ref"
                '''
            }
        }

        stage('Deploy') {
            steps {
                script {
                    env.DEPLOY_IMAGE_TAG = params.IMAGE_TAG ?: env.DEPLOY_IMAGE_TAG
                }
                input message: "Развернуть ${env.DEPLOY_IMAGE_TAG} на deploy-lab?", ok: 'Развернуть'

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'deploy-lab-ssh',
                        keyFileVariable: 'SSH_KEY_FILE',
                        usernameVariable: 'SSH_USER'
                    ),
                    file(
                        credentialsId: 'deploy-lab-known-hosts',
                        variable: 'SSH_KNOWN_HOSTS'
                    )
                ]) {
                    sh '''
                        printf '%s\\n' "$DEPLOY_IMAGE_TAG" | ssh -p 54606 -i "$SSH_KEY_FILE" \
                            -o BatchMode=yes \
                            -o IdentitiesOnly=yes \
                            -o StrictHostKeyChecking=yes \
                            -o UserKnownHostsFile="$SSH_KNOWN_HOSTS" \
                            "$SSH_USER@host.docker.internal" '
                                set -eu
                                IFS= read -r IMAGE_TAG
                                export IMAGE_TAG

                                cd "$HOME"
                                docker compose pull
                                docker compose up -d

                                curl -fsS --retry 5 --retry-all-errors --retry-delay 1 \
                                    --max-time 5 http://127.0.0.1:8081/health
                            '
                    '''
                }
            }
}
    }

    post {
        failure {
            mail to: "${env.NOTIFY_TO}",
                 subject: "Упала сборка ${currentBuild.fullDisplayName}",
                 body: "Лог: ${env.BUILD_URL}console"
        }
        fixed {
            mail to: "${env.NOTIFY_TO}",
                 subject: "Сборка снова зелёная: ${currentBuild.fullDisplayName}",
                 body: "${env.BUILD_URL}"
        }
    }
}
