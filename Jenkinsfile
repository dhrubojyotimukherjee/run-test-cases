pipeline {
    agent { label 'slave' }

    environment {
        GIT_CREDENTIALS = 'tech'
        BRANCH = 'Final_backup'
        REPO_URL = 'https://000000/bitbucket/scm/project/automation.git'
        JAVA_HOME = '/usr/lib/jvm/jdk-17-oracle-x64'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
    }

    stages {
        stage('Checkout Automation Code') {
            steps {
                git branch: "${BRANCH}",
                    url: "${REPO_URL}",
                    credentialsId: "${GIT_CREDENTIALS}"
            }
        }

        stage('Run TestNG Tests') {
            steps {
                sh '''
                  java -version
                  javac -version

                  mvn clean test \
                      -Denv=qa \
                      -Dteam=FS \
                      -DsuiteXmlFiles=testng.xml || true
                      -Dhttp.proxyHost=0 \
                      -Dhttp.proxyPort=0 \
                      -Dhttp.proxyUser=0 \
                      -Dhttp.proxyPassword=0 \
                      -Dhttps.proxyHost=0 \
                      -Dhttps.proxyPort=0 \
                      -Dhttp.proxyUser=0 \
                      -Dhttp.proxyPassword=0 \
                '''
            }
        }

        stage('Publish Allure Report') {
            steps {
                allure([
                    includeProperties: false,
                    jdk: '',
                    properties: [],
                    reportBuildPolicy: 'ALWAYS',
                    results: [[path: 'allure-results']]
                ])
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'target/surefire-reports/**', allowEmptyArchive: true
            archiveArtifacts artifacts: 'allure-results/**', allowEmptyArchive: true
            cleanWs()
        }
    }
}
