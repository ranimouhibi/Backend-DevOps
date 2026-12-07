
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ranimouhibi/Backend-DevOps.git'
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            echo 'Le build a réussi !'
        }

        failure {
            emailext(
                subject: "ECHEC Jenkins: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """Le build du projet ${env.JOB_NAME} a échoué.

Numéro du build : ${env.BUILD_NUMBER}

Consultez les détails :
${env.BUILD_URL}
""",
                to: 'ranimouihibi@gmail.com'
            )
        }
    }
}

