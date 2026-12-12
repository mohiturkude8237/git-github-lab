pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                git branch:'master', url:'https://github.com/mohiturkude8237/git-github-lab.git'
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