
pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
            args '-v maven-repo:/root/.m2'
        }
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                deleteDir()

                git branch: 'SlackPipeLine-MouadBenjelloun',
                    url: 'https://github.com/MouadBjl/java-maven.git'
            }
        }

        stage('Debug Git') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                sh 'git status --short --branch'
            }
        }

        stage('Build & Test') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'nvd-api-key',
                        variable: 'NVD_API_KEY'
                    )
                ]) {
                    dir('maven') {
                        sh '''
                            mvn -B clean verify \
                            -DnvdApiKeyEnvironmentVariable=NVD_API_KEY
                        '''

                        archiveArtifacts(
                            artifacts: 'target/*.jar',
                            fingerprint: true
                        )

                        archiveArtifacts(
                            artifacts: 'target/dependency-check-report/**',
                            allowEmptyArchive: true
                        )
                    }
                }
            }
        }

        stage('Run') {
            steps {
                dir('maven') {
                    sh 'java -jar target/maven-1.1.1-SNAPSHOT.jar'
                }
            }
        }
    }

    post {

        success {
            slackSend(
                channel: '#jenkins-notifications',
                color: 'good',
                botUser: true,
                message: """
                    :white_check_mark: *BUILD SUCCESSFUL!*

                    *Project:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}
                    *Branch:* SlackPipeLine-MouadBenjelloun
                    *Status:* SUCCESS

                    <${env.BUILD_URL}|View Build Details>
                """
            )
        }

        failure {
            slackSend(
                channel: '#jenkins-notifications',
                color: 'danger',
                botUser: true,
                message: """
                    :x: *BUILD FAILED!*

                    *Project:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}
                    *Branch:* SlackPipeLine-MouadBenjelloun
                    *Status:* FAILURE

                    <${env.BUILD_URL}|View Build Details>
                """
            )
        }

        aborted {
            slackSend(
                channel: '#jenkins-notifications',
                color: 'warning',
                botUser: true,
                message: """
                    :warning: *BUILD ABORTED!*

                    *Project:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}

                    <${env.BUILD_URL}|View Build Details>
                """
            )
        }
    }
}
