pipeline {
    agent any

    stages {
        stage('Obtener código') {
            steps {
                checkout scm
            }
        }

        stage('Verificar archivos') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Validar aplicación') {
            steps {
                sh '''
                    test -f index.html
                    echo "El archivo index.html existe"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado correctamente'
        }

        failure {
            echo 'El pipeline presentó un error'
        }
    }
}