pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                checkout scm
            }
        }
        stage('Deploy to Dev'){
            when{
                branch 'dev'
            }
            steps{
                sh '''
                        mkdir -p /var/www/html/dev.com
                        cp index.html /var/www/html/dev.com/
                        cp style.css /var/www/html/dev.com/
                '''
                echo 'Application deployed to Dev environment'
            }

        }

        stage('Deploy to Production'){
            when{
                branch 'master'
            }
            steps{
                sh '''
                cp index.html /var/www/html/
                cp style.css /var/www/html/
                '''
                echo 'Application deployed to Production'
            }
        }

    }
    post{
        always{
            cleanWs()
        }
    }
}