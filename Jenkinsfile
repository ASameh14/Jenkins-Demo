pipeline {
    agent any

    stages {
        stage('step 1 NTI') {
            steps {
                sh 'chmod +x ./script1.sh'
                sh './script1.sh'
            }
        }
        
        stage('step 2 NTI') {
            steps {
                sh 'chmod +x ./script2.sh'
                sh './script2.sh'
            }
        }
    }
}
