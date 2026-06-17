pipeline {

    agent any

    tools {

        maven 'maven'

    }

    stages {

        stage('Clone') {

            steps {

                git branch: 'main',
                url: 'https://github.com/MohammedSameer63/SeleniumProject.git'

            }

        }

        stage('Build') {

            steps {

                sh 'mvn clean package'

            }

        }

        stage('Execute Test') {

            steps {

                sh ' mvn exec:java -Dexec.mainClass="com.example.App" '

            }

        }

    }

}
