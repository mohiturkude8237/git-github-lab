pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                checkout scm
            }
        }
        stage('Update index.html'){
            steps{
                sh 'cp index.html /var/www/html/dev.com'
                echo 'index file created'
                sh 'cp style.css /var/www/html/dev.com'
            }
        }
        
    }
    post{
        always{
            cleanWs()
        }
    }
}