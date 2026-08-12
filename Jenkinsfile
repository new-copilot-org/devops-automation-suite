def manifest_build_number = ""
def arxml_build_number = ""
def code_build_number = ""
def comm_diag_build_number = ""

pipeline {
  agent { label 'agentX.2||agentX.1' }
  stages {
    stage('Get the build user information and setup workspace') {
      steps {
        script{
          deleteDir()

          echo "getting buid environment"
          wrap([$class: 'BuildUser']) {
              env.COMMIT_AUTHOR = env.BUILD_USER
              env.COMMIT_AUTHOR_EMAIL = env.BUILD_USER_EMAIL
          }
          env.last_started = "${env.STAGE_NAME}"
          
          // The base64 file parameters convert the uploaded files into a base64 string
          // Base64 file parameters are used here because it's not possible to use file parameters with pipelines
          // When jenkins calls a shell or bash it provides all paramters as environment variables
          // The maximum length an environment variable can be on most systems is ~1MB
          // Because the input file parameters can be larger than 1MB calling shell will throw an error
          // Overwrite the file parameters in the environment variables so shell doesn't error out
          // The base64 file parameters can be stashed/unstashed avoiding this issue
          // But it requires source-controlled pipelines
          echo "writing files to disk"
          writeFile(file: "SDA_input", text: "${SDA_input}")
          writeFile(file: "SSM_DTC_map_system", text: "${SSM_DTC_map_system}")
          
          echo "decoding files"
          withEnv(['SDA_input=""', 'SSM_DTC_map_system=""']) {
            sh label: '', script: '''
              base64 --decode SDA_input > SDA_input.xlsx
              base64 --decode SSM_DTC_map_system > SSM_DTC_map_system.xlsx
            '''
          }

          echo "archiving files"
          fingerprint "*.xlsx"
          archiveArtifacts "*.xlsx"
        }
      }
    }
    stage("CommDiag App Generation Stage") {
        steps{
            script {
                env.last_started = "${env.STAGE_NAME}"
                build_result = build job: 'ACPx/CommDiagApp_ARXML_Generation', parameters: [string(name: 'AutoSAR_build_number', value: "${env.BUILD_NUMBER}"), string(name: 'Adaptive_ARXML_Gen_build_number', value: "3967"), string(name: 'Vector_CodeGen_build_number', value: "3099")]
                comm_diag_build_number = "${build_result.number}"
            }
        }
    }
  }
  post {
    success {
      emailext (
        subject: "Finished Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'",
        body: """SUCCESS: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]':
        Build Info: ${env.BUILD_URL}
        Build parameters:
        TARGET = ${TARGET}
        TARGET_NAME = ${TARGET_NAME}
        STREAM = ${STREAM}
        RTC = ${RTC}
        """, recipientProviders: [[$class: 'RequesterRecipientProvider']], to: "${env.COMMIT_AUTHOR_EMAIL}"
      )
    }
    failure {
      emailext (
        subject: "Finished Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'; Failed at : ${env.last_started} ",
        body: """FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]':
        Build Info: ${env.BUILD_URL}
        Failed at: ${env.last_started} 
        Build parameters:
        TARGET = ${TARGET}
        TARGET_NAME = ${TARGET_NAME}
        STREAM = ${STREAM}
        RTC = ${RTC}
        """, recipientProviders: [[$class: 'RequesterRecipientProvider']], to: "${env.COMMIT_AUTHOR_EMAIL}"
      )
    }
  }
}