// DevSecOps pipeline for Wanderlust
// Stages: Code Clone -> SonarQube Quality Checks -> SonarQube Quality Gate
//         -> OWASP Dependency Check -> Trivy FS Scan -> Deploy using docker compose
//
// Jenkins prerequisites (Manage Jenkins):
//   Plugins : Pipeline, Git, GitHub, SonarQube Scanner, OWASP Dependency-Check, Pipeline: Stage View
//   Tools   : SonarQube Scanner installation named 'Sonar'
//             Dependency-Check installation named 'OWASP'
//   System  : SonarQube server named 'Sonar' (with token credential)
//             SonarQube webhook -> http://<jenkins-host>:8080/sonarqube-webhook/
//   Agent   : docker + docker compose plugin and trivy installed; jenkins user in 'docker' group

pipeline {
    agent any

    triggers {
        githubPush()
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        GIT_REPO           = 'https://github.com/Swapnilaher2004/Wanderlust-updated.git'
        GIT_BRANCH         = 'main'
        SONAR_PROJECT_KEY  = 'wanderlust'
        SONAR_PROJECT_NAME = 'wanderlust'
    }

    stages {

        stage('Code Clone from GitHub') {
            steps {
                git url: "${GIT_REPO}", branch: "${GIT_BRANCH}"
            }
        }

        stage('SonarQube Quality Checks') {
            environment {
                SONAR_HOME = tool 'Sonar'
            }
            steps {
                withSonarQubeEnv('Sonar') {
                    sh '''
                        $SONAR_HOME/bin/sonar-scanner \
                          -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                          -Dsonar.projectName=$SONAR_PROJECT_NAME \
                          -Dsonar.sources=. \
                          -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/coverage/**
                    '''
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: false
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                dependencyCheck(
                    odcInstallation: 'OWASP',
                    additionalArguments: '--scan ./ --format XML --format HTML --disableYarnAudit --disableAssembly'
                )
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'dependency-check-report.html', allowEmptyArchive: true
                }
            }
        }

        stage('Trivy FS Scan') {
            steps {
                sh 'trivy fs --format table --scanners vuln,secret,misconfig -o trivy-fs-report.txt .'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-fs-report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Deploy using docker compose') {
            steps {
                sh '''
                    docker compose down --remove-orphans || true
                    docker compose up -d --build
                    docker compose ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Wanderlust deployed successfully. App is available on port 80 of this server.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
