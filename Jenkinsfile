pipeline {
    agent any
  tools{
      jdk 'jdk17'
      maven 'maven3'
  }
 environment {
  SCANNER_HOME = tool 'sonar-scanner'
}
    stages {
        stage('Git Checkout') {
            steps {
               git branch: 'main', url: 'https://github.com/anilkumartumkur/Ekart1.git'
            }
        }
        stage('OWSAP FS scan') {
            steps {
               dependencyCheck additionalArguments: ' --scan ./ ' , odcInstallation: 'DC'
                 dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('sonarqube Anaylsis') {
            steps {
                withSonarQubeEnv('sonar') {
               sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=EKART \
               -Dsonar.java.binaries=. \
               -Dsonar.projectKey=EKART '''
            }
            }
        }
        
        stage('Comlpie') {
            steps {
               sh "mvn compile"
            }
        }
        stage('trivy FS Scan') {
            steps {
               sh "trivy fs ."
            }
        }
        stage('Build') {
            steps {
               sh "mvn package -DskipTests=true"
            }
        }
        stage('deploy') {
            steps {
                withMaven(globalMavenSettingsConfig: 'nexus', traceability: true) {
               sh "mvn deploy -DskipTests=true"
            }
        }
        }
        stage('Docker Image & Tag') {
            steps {
                script{
                    withDockerRegistry(credentialsId: 'docker-hub', toolName: 'docker') {
                 
                        sh "docker build -t shopping-cart:dev -f docker/Dockerfile ."
                        sh "docker tag shopping-cart:dev anilkumar1146/shopping-cart:dev"
                    }
                }
               
            }
        }
        stage('Docker push') {
            steps {
                script{
                    withDockerRegistry(credentialsId: 'docker-hub', toolName: 'docker') {
                 
                        sh "docker push anilkumar1146/shopping-cart:dev"
                    }
                }
               
            }
        }
        stage('Deploy as container') {
            steps {
                script{
                    withDockerRegistry(credentialsId: 'docker-hub', toolName: 'docker') {
                 
                        sh "docker run -d --name shopping -p 8070:8070 anilkumar1146/shopping-cart:dev"
                    }
                }
               
            }
        }
        
    }
}
