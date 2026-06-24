pipeline {
agent any

```
stages {

    stage('Checkout') {
        steps {
            git branch: 'master',
                url: 'https://github.com/<username>/gameoflife.git'
        }
    }

    stage('Build') {
        steps {
            sh 'mvn clean package'
        }
    }

    stage('Deploy to Slave') {
        steps {
            sshagent(['slave-ssh-key']) {
                sh '''
                scp target/*.war jenkins@<slave-ip>:/opt/tomcat/webapps/gameoflife.war
                '''
            }
        }
    }
}

post {
    success {
        echo 'Deployment Successful'
    }
}
```

}

