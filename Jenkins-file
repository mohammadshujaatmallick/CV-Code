pipeline {
    agent any
    
    environment {
        REPO_URL = "https://github.com/mohammadshujaatmallick/CV-Code"
        BRANCH = "main"
        TARGET_DIR = "/var/www/CV-Code"
        GIT_CREDS = "GitHub-Pat"
    }
    
    stages {
        stage('Update Repository') {
            steps {
                script {
                    if (fileExists("${env.TARGET_DIR}/.git")) {
                        echo "Repository exists. Pulling latest changes..."
                        
                        dir(env.TARGET_DIR) {
                            sh 'git pull origin ${env.branch}'
                        }
                    } else {
                        echo "Repository not found. Cloning..."

                        dir(env.TARGET_DIR) {
                            git(
                                branch: env.BRANCH,
                                credentialsId: env.GIT_CREDS,
                                url: env.REPO_URL
                            )
                        }
                    }
                }
            }
        }
    }
}
