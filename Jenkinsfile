pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Jenkins automatically pulls the code from the Git repository defined in the job configuration.
                echo 'Code checked out successfully.'
            }
        }
        
        stage('Deploy to S3') {
            steps {
                // The IAM role on the EC2 instance provides credentials for this command.
                sh 'aws s3 sync . s3://static-website-jenkins-909972289357-us-east-1 --acl public-read --delete'
                echo "Deployment to S3 complete."
            }
        }
    }
}
