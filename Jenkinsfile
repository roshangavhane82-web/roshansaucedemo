pipeline { 
    agent any 
    stage 
    {
        stage ('checkout')
        steps { git 'https://github.com/roshangavhane82-web/roshansaucedemo.git'}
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
