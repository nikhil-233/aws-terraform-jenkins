pipeline {
    agent any

    options {
        timestamps()
    }

    parameters {
        string(
            name: 'ADMIN_CIDR',
            defaultValue: '',
            description: 'Your public IPv4 address with /32 (example: 203.0.113.10/32)'
        )

        string(
            name: 'KEY_NAME',
            defaultValue: '',
            description: 'Existing AWS EC2 key pair name'
        )

        booleanParam(
            name: 'RUN_TERRAFORM_PLAN',
            defaultValue: false,
            description: 'Run Terraform Plan'
        )

        booleanParam(
            name: 'RUN_TERRAFORM_APPLY',
            defaultValue: false,
            description: 'Deploy AWS resources'
        )

        booleanParam(
            name: 'RUN_TERRAFORM_DESTROY',
            defaultValue: false,
            description: 'Destroy Terraform-managed AWS resources'
        )
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        TF_IN_AUTOMATION = 'true'
    }

    stages {

        stage('Terraform Version') {
            steps {
                sh 'terraform -version'
            }
        }

        stage('AWS Authentication Test') {
            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            aws sts get-caller-identity
                        '''
                    }
                }
            }
        }

        stage('Terraform Format Check') {
            steps {
                dir('terraform') {
                    sh 'terraform fmt -check -recursive'
                }
            }
        }

        stage('Terraform Init') {
            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            terraform init \
                                -input=false \
                                -backend-config=backend-dev.hcl
                        '''
                    }
                }
            }
        }

        stage('Terraform State Check') {
            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            echo "Checking resources recorded in Terraform state..."
                            terraform state list
                        '''
                    }
                }
            }
        }

        stage('Terraform Validate') {
            steps {
                dir('terraform') {
                    sh 'terraform validate'
                }
            }
        }

        stage('Validate Parameters') {
            when {
                expression {
                    params.RUN_TERRAFORM_PLAN ||
                    params.RUN_TERRAFORM_APPLY ||
                    params.RUN_TERRAFORM_DESTROY
                }
            }

            steps {
                script {
                    if (!params.ADMIN_CIDR?.trim()) {
                        error('ADMIN_CIDR is required.')
                    }

                    if (!(params.ADMIN_CIDR ==~
                        /^(?:25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])(?:\.(?:25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])){3}\/32$/)) {
                        error('ADMIN_CIDR must be a valid IPv4 address with /32.')
                    }

                    if (!params.KEY_NAME?.trim()) {
                        error('KEY_NAME is required.')
                    }

                    echo 'Pipeline parameters validated successfully.'
                }
            }
        }

        stage('Terraform Plan') {
            when {
                expression {
                    params.RUN_TERRAFORM_PLAN
                }
            }

            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            terraform plan \
                                -input=false \
                                -var="admin_cidr=$ADMIN_CIDR" \
                                -var="key_name=$KEY_NAME"
                        '''
                    }
                }
            }
        }

        stage('Terraform Apply') {
            when {
                expression {
                    params.RUN_TERRAFORM_APPLY
                }
            }

            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            terraform apply \
                                -auto-approve \
                                -input=false \
                                -var="admin_cidr=$ADMIN_CIDR" \
                                -var="key_name=$KEY_NAME"
                        '''
                    }
                }
            }
        }

        stage('Terraform Destroy') {
            when {
                expression {
                    params.RUN_TERRAFORM_DESTROY
                }
            }

            steps {
                dir('terraform') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'aws-credentials',
                            usernameVariable: 'AWS_ACCESS_KEY_ID',
                            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                    ]) {
                        sh '''
                            terraform destroy \
                                -auto-approve \
                                -input=false \
                                -var="admin_cidr=$ADMIN_CIDR" \
                                -var="key_name=$KEY_NAME"
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'AWS Terraform pipeline completed successfully.'
        }

        failure {
            echo 'AWS Terraform pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
