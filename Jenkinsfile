pipeline {
    agent
    {
        label 'docker'
    }
    parameters {  
        booleanParam(name: 'FORCE_ALL', defaultValue: false, description: 'Force the execution of every step as if there was a change')  
        booleanParam(name: 'FORCE_FRONTEND', defaultValue: false, description: 'Force the execution of every step related to Frontend as if there was a change')  
        booleanParam(name: 'FORCE_ARCHIVER', defaultValue: false, description: 'Force the execution of every step related to Archiver as if there was a change')  
        booleanParam(name: 'FORCE_MONITOR', defaultValue: false, description: 'Force the execution of every step related to Monitor as if there was a change')  
        booleanParam(name: 'FORCE_API', defaultValue: false, description: 'Force the execution of every step related to API as if there was a change')
    }  
    environment {
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        REGISTRY_URL = "192.168.56.12:5000"
    }
    stages {
        stage('Test the API') {
            when { 
                anyOf {
                    changeset "services/api/**" 
                    expression { return params.FORCE_ALL || params.FORCE_API }
                }
            }
            agent {
                docker {
                    image 'python:3.12-slim'
                    // This ensures the container runs as the same user as Jenkins 
                    // to avoid permission issues with the workspace
                    // small change to test
                    args '-u root' 
                }
            }
            steps {
                sh '''
                # We are now INSIDE the python container
                # The workspace is automatically mounted at /home/jenkins/agent/workspace/...
                cd services/api
                pip install flask redis pytest
                python3 -m pytest tests/
                '''
            }
        }
        stage('Build the API') {
            when { 
                anyOf {
                    changeset "services/api/**" 
                    expression { return params.FORCE_ALL || params.FORCE_API }
                }
            }
            steps {
                sh '''
				cd services/api
				docker build -t ${REGISTRY_URL}/task-manager-api:${IMAGE_TAG} .
				docker push ${REGISTRY_URL}/task-manager-api:${IMAGE_TAG}
				'''
            }
        }
        stage('Build the Archiver') {
            when { 
                anyOf {
                    changeset "services/archiver/**" 
                    expression { return params.FORCE_ALL || params.FORCE_ARCHIVER }
                }
            }

            steps {
                sh '''
				cd services/archiver
				docker build -t ${REGISTRY_URL}/task-manager-archiver:${IMAGE_TAG} .
				docker push ${REGISTRY_URL}/task-manager-archiver:${IMAGE_TAG}
				'''
            }
        }
        stage('Build the Frontend') {
            when { 
                anyOf {
                    changeset "services/frontend/**" 
                    expression { return params.FORCE_ALL || params.FORCE_FRONTEND }
                }
            }

            steps {
                sh '''
				cd services/frontend
				docker build -t ${REGISTRY_URL}/task-manager-frontend:${IMAGE_TAG} .
				docker push ${REGISTRY_URL}/task-manager-frontend:${IMAGE_TAG}
				'''
            }
        }
        stage('Build the Monitor') {
            when { 
                anyOf {
                    changeset "services/monitor/**" 
                    expression { return params.FORCE_ALL || params.FORCE_MONITOR}
                }
            }

            steps {
                sh '''
				cd services/monitor
				docker build -t ${REGISTRY_URL}/task-manager-monitor:${IMAGE_TAG} .
				docker push ${REGISTRY_URL}/task-manager-monitor:${IMAGE_TAG}
				'''
            }
        }

        stage('Deploy the Frontend') {
            when { 
                anyOf {
                    changeset "services/frontend/**" 
                    expression { return params.FORCE_ALL || params.FORCE_FRONTEND }
                }
            }

           
            steps {
                sh '''
                MSG="Depl. #${BUILD_NUMBER} - Commit: ${GIT_COMMIT} - ${BUILD_TAG}"
                kubectl set image deployment/task-manager-frontend frontend=${REGISTRY_URL}/task-manager-frontend:${IMAGE_TAG}
                kubectl annotate deployment/task-manager-frontend kubernetes.io/change-cause="$MSG" --overwrite
                kubectl rollout status deployment/task-manager-frontend --timeout=60s
                '''
            }

        }

        stage('Clean')
        {
            steps
            {
                cleanWs()
            }
        }
    }
}
