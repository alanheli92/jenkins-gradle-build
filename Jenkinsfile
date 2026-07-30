pipeline {
    agent any
    triggers {
        bitbucketPush()
    }

    stages {
        stage ('static analysis') {
            steps {
                sh 'echo "this a static analysis run"'
                sh ('chmod +x gradlew')
                sh ('./gradlew clean; ./gradlew sonarqube')
            }
        }
        stage ('build the app') {
            steps {
                sh 'echo "my super android build"'
                sh 'echo change'
                sh ('./gradlew clean; ./gradlew assembleRelease')
            }
        }
        stage ('upload to artifact repo') {
            steps {
                sh 'echo "uploading"'
            }
        }
        stage ('upload to artifact') {
            steps {
                sh 'echo "uploading"'         
            }
        }
    }
}
