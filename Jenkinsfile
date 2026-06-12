pipeline {

    agent none

    stages {

        stage('Deploy To Test') {

            agent { label 'test' }

            steps {

                checkout scm

                sh '''
                mkdir -p /home/ubuntu/test-app

                cp -r * /home/ubuntu/test-app/

                echo "Files copied to TEST node"

                ls -la /home/ubuntu/test-app
                '''
            }
        }

        stage('Deploy To Prod') {

            agent { label 'prod' }

            steps {

                checkout scm

                sh '''
                mkdir -p /home/ubuntu/prod-app

                cp -r * /home/ubuntu/prod-app/

                echo "Files copied to PROD node"

                ls -la /home/ubuntu/prod-app
                '''
            }
        }
    }
}
