pipeline {
    agent any

    environment {
        IMAGE_NAME = "demosite"
    }

    stages {
        stage("Build Docker Image") {
            steps {
                sh "docker build --no-cache -t ${IMAGE_NAME}:${env.BUILD_NUMBER} ."
            }
        }

        stage("Deploy Website") {
            steps {
                sh """
                    docker stop demosite || true
                    docker rm demosite || true
                    docker run -d --name demosite --restart=always -p 80:80 ${IMAGE_NAME}:${env.BUILD_NUMBER}
                    docker image prune -f
                """
            }
        }
    }
}