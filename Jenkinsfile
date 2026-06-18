pipeline {
    agent any

    tools {
        maven 'MyMaven'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/vikas-1421/MyMavenImmutableApp1.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Run') {
            steps {
                sh 'java -jar target/MyMavenImmutableApp1-1.0-SNAPSHOT.jar'
            }
        }
    }
}
