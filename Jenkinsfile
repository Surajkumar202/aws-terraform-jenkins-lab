pipeline {
    agent {
        label 'docker-host'
    }

    options {
        // Avoid two builds modifying the same local Terraform workspace at once.
        disableConcurrentBuilds()
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Surajkumar202/aws-terraform-jenkins-lab.git'
            }
        }

        stage('Configure Terraform Variables') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'ssh-allowed-cidr',
                        variable: 'SSH_ALLOWED_CIDR'
                    )
                ]) {
                    sh '''
                        printf 'ssh_allowed_cidr = "%s"\\n' \
                        "$SSH_ALLOWED_CIDR" > terraform.tfvars
                    '''
                }
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init -input=false'
            }
        }

        stage('Terraform Format') {
            steps {
                sh 'terraform fmt -check -recursive'
            }
        }

        stage('Terraform Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Terraform Plan') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh 'terraform plan -input=false -no-color -out=tfplan'
                }
            }
        }

        stage('Approval') {
            steps {
                input(
                    message: 'Review the Terraform plan in the build log. Do you approve this deployment?',
                    ok: 'Approve and Apply'
                )
            }
        }

        stage('Terraform Apply') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh 'terraform apply -input=false -auto-approve tfplan'
                }
            }
        }
    }

    post {
        always {
            // Never retain a saved plan in the agent workspace after the build.
            sh 'rm -f tfplan'
        }
    }
}
