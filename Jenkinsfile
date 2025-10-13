pipeline
{
    agent any
    stages
    {
        stage('ContinuousDownload')
        {
            steps
            {
                git 'https://github.com/IntelliqDevops/maven.git'
            }
        }
    stage('ContinuousBuild')
    {
        steps
        {
            sh 'mvn package'
        }
    }
    stage('ContinuousDeployment')
    {
        steps
        {
            deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'f402f2a8-42ae-477c-89b1-e7d1dd703f43', path: '', url: 'http://172.31.30.134:8080')], contextPath: 'test1', war: '**/*.war'
        }
    }
    stage('ContinuousTesting')
    {
        steps
        {
            git 'https://github.com/IntelliqDevops/FunctionalTesting.git'
            sh 'java -jar /var/lib/jenkins/workspace/DeclarativePipeline/testing.jar'
        }
    }
    stage('ContinuousDelivery')
    {
        steps
        {
            deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'f402f2a8-42ae-477c-89b1-e7d1dd703f43', path: '', url: 'http://172.31.29.110:8080')], contextPath: 'prodapp1', war: '**/*.war'
        }
    }
    }
}
