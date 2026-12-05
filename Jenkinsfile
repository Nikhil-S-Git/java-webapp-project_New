pipeline {
    agent {
        label "Agent1"
    }

    options {
        buildDiscarder logRotator(artifactDaysToKeepStr: '', artifactNumToKeepStr: '', daysToKeepStr: '10', numToKeepStr: '7')
        disableResume()
        retry(2)
        timeout(time: 29, unit: 'MINUTES')
        timestamps()
    }

    parameters {
        choice choices: ['DEPLOY', 'ROLLBACK'], description: 'Select whether to deploy new code or rollback PROD.', name: 'ACTION'
        choice choices: ['QA', 'PROD'], description: 'Select the target environment.', name: 'ENVIRONMENT'
        string defaultValue: 'master', description: 'Git branch to pull from.', name: 'GIT_BRANCH'
    }

    environment {
        JAVA_HOME        = "/usr/lib/jvm/java-17-openjdk-amd64"
        PATH             = "${JAVA_HOME}/bin:${env.PATH}"
        APPLICATION_NAME = "java-webapp-project"
        TOMCAT_QA_URL    = "http://54.164.52.130:8080/java-webapp-project/"
        TOMCAT_PROD_URL  = "http://184.73.23.111:8080/java-webapp-project/"
        NOTIFY_MAIL      = "nikhils922002@gmail.com"
    }

    stages {
        stage("Checkout Code") {
            when { expression { params.ACTION == 'DEPLOY' } }
            steps {
                echo "Checking out the code from git repository"
                git branch: params.GIT_BRANCH, url: 'https://github.com/vinodkumarpokala/java-webapp-project.git'
            }
        }

        stage("Compile Code") {
            when { expression { params.ACTION == 'DEPLOY' } }
            steps {
                echo "Compiling the code using maven"
                sh "mvn clean compile"
            }
        }

        stage("Run Unit Tests") {
            when { expression { params.ACTION == 'DEPLOY' } }
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                        }
                    }
                }
                stage("Dependency Check") {
                    steps {
                        echo "Running dependency check"
                        sh "mvn dependency:tree"
                    }
                }
            }
        }

        stage("Package Code & Archive Artifacts") {
            when { expression { params.ACTION == 'DEPLOY' } }
            steps {
                echo "Packaging the code using maven"
                sh "mvn package -DskipTests"
                archiveArtifacts artifacts: 'target/*.war', fingerprint: true, followSymlinks: false
            }
        }

        stage("Deploy to Tomcat QA") {
            when { expression { params.ACTION == 'DEPLOY' } }
            steps {
                echo "Deploying the code to QA tomcat server"
                sshPublisher(publishers: [sshPublisherDesc(configName: 'Tomcat-QA-Server', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: '', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '.', remoteDirectorySDF: false, removePrefix: 'target/', sourceFiles: 'target/*.war')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: true)])
                sh '''
                    echo "Waiting 15s for QA Tomcat to unpack WAR..."
                    sleep 15
                    STATUS=$(curl -s -o /dev/null -w "%{http_code}" $TOMCAT_QA_URL)
                    echo "QA Smoke Test HTTP Status: $STATUS"
                    if [ "$STATUS" -ne 200 ]; then
                        echo "QA Smoke Test FAILED!"
                        exit 1
                    fi
                '''
            }
        }

        stage("Prod Approval Gate") {
            when { expression { params.ENVIRONMENT == 'PROD' } }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Approve ${params.ACTION} to PRODUCTION?", ok: 'Yes, Proceed'
                }
            }
        }

        stage("Deploy to Tomcat Production") {
            when { expression { params.ENVIRONMENT == 'PROD' } }
            steps {
                script {
                    if (params.ACTION == 'DEPLOY') {
                        echo "Deploying the code to Production tomcat server"
                        sshPublisher(publishers: [sshPublisherDesc(configName: 'Tomcat Prod Server', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: '''mkdir -p /opt/tomcat/backups
                        cp /opt/tomcat/webapps/*.war /opt/tomcat/backups/last_known_good.war 2>/dev/null || true
                        cp /opt/tomcat/staging/*.war /opt/tomcat/webapps/''', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '/staging', remoteDirectorySDF: false, removePrefix: 'target/', sourceFiles: 'target/*.war')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: true)])
                    } else if (params.ACTION == 'ROLLBACK') {
                        echo "Rolling back Production tomcat server"
                        sshPublisher(publishers: [sshPublisherDesc(configName: 'Tomcat Prod Server', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: '''if [ ! -f /opt/tomcat/backups/last_known_good.war ]; then
                        echo "ERROR: No backup WAR found!"
                        exit 1
                        fi
                        cp /opt/tomcat/backups/last_known_good.war /opt/tomcat/webapps/java-webapp-project.war''', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '', remoteDirectorySDF: false, removePrefix: '', sourceFiles: '')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: true)])
                    }
                }

                sh '''
                    echo "Waiting 15s for PROD Tomcat..."
                    sleep 15
                    STATUS=$(curl -s -o /dev/null -w "%{http_code}" $TOMCAT_PROD_URL)
                    echo "PROD Smoke Test HTTP Status: $STATUS"
                    if [ "$STATUS" -ne 200 ]; then
                        echo "CRITICAL: PROD Health Check FAILED!"
                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace on Agent1...'
            cleanWs()
        }
        success {
            mail to: "${env.NOTIFY_MAIL}",
                 subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${params.ACTION} -> ${params.ENVIRONMENT})",
                 body: "Pipeline succeeded!\nAction: ${params.ACTION}\nTarget: ${params.ENVIRONMENT}\nBuild URL: ${env.BUILD_URL}"
        }
        failure {
            mail to: "${env.NOTIFY_MAIL}",
                 subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${params.ACTION} -> ${params.ENVIRONMENT})",
                 body: "Pipeline FAILED!\nCheck console logs immediately: ${env.BUILD_URL}console"
        }
        aborted {
            mail to: "${env.NOTIFY_MAIL}",
                 subject: "ABORTED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Pipeline was aborted (manual cancel or approval timeout): ${env.BUILD_URL}"
        }
    }
}
