pipeline {
    agent any   // puede correr en cualquier agente disponible

    stages {
        stage('Checkout') {
            steps {
                echo 'Haciendo checkout del código...'
            }
        }

        stage('Build') {
            steps {
                echo 'Construyendo la aplicación...'
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando tests...'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Empaquetando artefactos...'
            }
        }
    }

    post {
        always {
            echo 'Pipeline terminado (success o failure).'
        }
        success {
            echo '✅ Éxito!'
        }
        failure {
            echo '❌ Falló el pipeline.'
        }
    }
}
