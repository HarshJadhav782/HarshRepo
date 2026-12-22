pipeline {
    agent { label 'agent-shared-1' }

   stages {
    stage('Terraform Init & Plan') {
        steps {
           sh '''
             terraform init 
             terraform plan 
             '''
         }
     }
    stage('Terraform Apply') {
        steps {
            sh '''
            terraform apply -auto-approve
            '''
        }
    }
}
    

    tools {
        jdk 'jdk-27'
    }



    parameters {
        string(name: 'TARGET', defaultValue: 'dev', description: 'Environment value')
        choice(name: 'LEVEL', choices: ['quick', 'full'], description: 'How much to run')
        booleanParam(name: 'Fail_on_purpose', defaultValue: false, description: 'Fail the build')
    }

    environment {
        APP_NAME = 'sre-lab'
        greetings = "building ${env.JOB_NAME}"
        AWS_DEFAULT_REGION = 'us-east-1'
       AWS_ACCESS_KEY_ID  = credentials('user4-accesskey')
        AWS_SECRET_ACCESS_KEY = credentials('user4-secretkey')
    }

    stages {
        stage('Always run') {
            steps {
                echo "Target is ${params.TARGET}, level is ${params.LEVEL}"
            }
        }

        stage('when full') {
            when {
                expression { params.LEVEL == 'full' }
            }
            steps {
                echo "Running the full set"
            }
        }

        stage('printing hostname') {
            steps {
                sh 'hostname'
            }
        }

<<<<<<< HEAD
        stage('info') {
            steps {
                echo "${greetings}, build number ${env.BUILD_NUMBER}"
            }
        }

        stage('Tools') {
            steps {
                sh '''
                export PATH="$JAVA_HOME/bin:$PATH"
                git --version
                docker --version
                terraform --version
                python3 --version
                java --version
                '''
            }
        }

        stage('Check Purposeful Fail') {
            when {
                expression { params.Fail_on_purpose == true }
            }
            steps {
                error('Failing build on purpose as requested!')
            }
        }
    }
}
=======
    //     stage('Check Purposeful Fail') {
    //         when {
    //             expression { params.Fail_on_purpose == true }
    //         }
    //         steps {
    //             error('Failing build on purpose as requested!')
    //         }
    //     }
    // }
}
>>>>>>> f2fe7e7d7847ec6ade854e45bd8159b346f659a3
