pipeline {
    agent any

    options {
        timestamps()
    }

    parameters {
        string(
            name: 'ADMIN_CIDR',
            defaultValue: '',
            description: 'Your public IP with /32, for example x.x.x.x/32'
        )

        string(
            name: 'KEY_NAME',
            defaultValue: '',
            description: 'Existing AWS EC2 key pair name'
        )
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        TF_IN_AUTOMATION   = 'true'
    }

    stages {

        stage('Terraform Version') {
            steps {
                sh 'terraform version'
            }
        }

        stage('AWS Authentication Test') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh 'aws sts get-caller-identity'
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
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    dir('terraform') {
                        sh '''
                            terraform init \
                              -input=false \
                              -backend-config=backend-dev.hcl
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

        stage('Terraform Plan') {
            steps {
                script {
                    if (!params.ADMIN_CIDR || !params.KEY_NAME) {
                        error('ADMIN_CIDR and KEY_NAME parameters are required.')
                    }
                }

                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    dir('terraform') {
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
    }
}

