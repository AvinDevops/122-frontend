appVersion = ''

pipeline {
    agent {
        label 'AGENT-1'
    }
    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        ansiColor('Xterm')
    }
    environment {
        nexusUrl = 'nexus.avinexpense.shop:8081'
    }
    stages {
        stage('test') {
            steps {
                sh """
                 echo "this is test"
                 ls -ltr
                """
            }
        }
        stage('read the version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    // echo "Parsed package.json: ${packageJson}"
                    env.appVersion = packageJson.version
                    echo "application version : ${env.appVersion}"
                }
                
            }
        }
        stage('Build') {
            steps {
                sh """
                 zip -q -r frontend-${env.appVersion}.zip * -x Jenkinsfile -x frontend-${env.appVersion}.zip
                 ls -ltr
                """
            }
        }
        stage('Nexus Artifact Upload') {
            steps {
                // sh 'ls -la'
                script {
                      nexusArtifactUploader(
                        nexusVersion: 'nexus3',
                        protocol: 'http',
                        nexusUrl: "${nexusUrl}",
                        groupId: 'com.expense',
                        version: "${env.appVersion}",
                        repository: 'frontend',
                        credentialsId: 'nexus-auth',
                        artifacts: [
                        [artifactId: "frontend",
                        classifier: '',
                        file: 'frontend-' + "${env.appVersion}" + '.zip',
                        type: 'zip']
                        ]
                    )
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    def params = [
                        string(name: 'appVersion', value: "${env.appVersion}")
                    ]
                    build job: 'frontend-deploy', parameters: params, wait: false
                }
            }
        }
    }
    post {
        always {
            echo 'I will always run'
            deleteDir()
        }
        success {
            echo 'I will run, when it is success'
        }
        failure {
            echo 'I will run, when it is failed'
        }
    }
}