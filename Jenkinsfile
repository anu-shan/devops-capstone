pipeline{
    // Testing GitHub webhook automatic trigger
    agent any
        stages{
            stage('Checkout'){
                steps{
                    git branch: 'main', url: 'https://github.com/anu-shan/devops-capstone.git'
                }
            }
            stage('Maven Build'){
                steps{
                    bat 'mvn clean package'
                }
            }
            stage('unit test'){
                steps{
                    bat 'mvn test'
                }
            }
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv('sonarqube') {
                        bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
            stage('Quality Gate'){
                steps{
                    timeout(time: 1, unit: 'HOURS') {
                        waitForQualityGate abortPipeline: true
                    }
                }
            }
            stage('Docker Build'){
                steps{
                    bat 'docker build -t devops-capstone:latest .'
                }
            }
            stage('Docker Push'){
                steps{
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-token',
                         passwordVariable: 'DOCKER_HUB_PASSWORD', 
                         usernameVariable: 'DOCKER_HUB_USERNAME'
                         )]) {
                        bat '''
                @echo off
                echo %DOCKER_HUB_PASSWORD% | docker login -u %DOCKER_HUB_USERNAME% --password-stdin
                docker tag devops-capstone:latest %DOCKER_HUB_USERNAME%/devops-capstone:latest
                docker push %DOCKER_HUB_USERNAME%/devops-capstone:latest
            '''
                    }
         }
       }
         }
 }

