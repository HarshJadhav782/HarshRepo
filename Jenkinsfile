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

}
