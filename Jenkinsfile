pipeline { 
    agent any 
    stage 
    {
        stage ('checkout')
        steps { git 'http://github.com/repo/app'}
    }
     {
        stage ('build')
        steps { git sh 'mvn clean install'}
    }
    
 {
        stage ('Test')
        steps { sh 'mvn test'}
    }
}
post {
    always {junit 'target/surefire-reports/*.xml'}
}
}
