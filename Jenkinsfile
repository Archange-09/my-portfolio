pipeline {
    agent any

    environment {
        AZ_ACCOUNT = 'seanstorage1act'
        AZ_SHARE = 'sean-cfs'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy Content') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'azure-storage-key',
                        variable: 'AZ_KEY'
                    )
                ]) {
                    sh '''
                    az storage file upload-batch \
                      --account-name "$AZ_ACCOUNT" \
                      --account-key "$AZ_KEY" \
                      --destination "$AZ_SHARE" \
                      --source . \
                      --pattern "*.html" \
                      --no-progress
                    '''
                }
            }
        }
    }
}
