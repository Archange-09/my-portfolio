pipeline {
    agent any

    environment {
        SERVERS = 'ubuntu@100.31.87.52 ubuntu@3.80.62.251'
        DOCROOT = '/var/www/html'
        APP_SRC = './'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['webservers-ssh-key']) {
                    sh '''
                    for SERVER in $SERVERS; do
                        rsync -avz --delete \
                        --rsync-path="sudo rsync" \
                        -e "ssh -o StrictHostKeyChecking=no" \
                        $APP_SRC $SERVER:$DOCROOT/

                        ssh -o StrictHostKeyChecking=no $SERVER \
                        "sudo systemctl reload apache2 || sudo systemctl restart apache2"
                    done
                    '''
                }
            }
        }
    }
}
