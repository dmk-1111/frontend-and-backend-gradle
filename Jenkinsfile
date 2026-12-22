pipeline {
    agent any

    tools {
        gradle 'Gradle-9.10-milestone-2'
    }

    stages {
        stage("run frontend") {
            steps {
                echo 'executing yarn...'
                nodejs('Node-22.21') {
                    bat 'yarn --version'
                    bat 'yarn install'
                }
            }
        }
        stage("run backend") {
            steps {
                echo 'executing gradle...'
                withGradle() {
                    bat 'gradlew.bat -v'
                }
            }
        }
    }
}