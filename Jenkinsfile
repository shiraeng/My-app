pipeline {
    agent any

environment {
        // כאן! החליפי את 'shiraeng' בשם המשתמש המדויק שלך ב-Docker Hub
        DOCKER_HUB_USER = 'shiraeng' 
        
        // כאן את יכולה לתת שם לאפליקציה שלך (אותו שם שנתת ב-GitHub)
        IMAGE_NAME = 'My-app'
    }

    stages {
        stage('Checkout') {
            steps {
                // מוריד את הקוד מהריפוזיטורי
                checkout scm
            }
        }

        stage('Cleanup Old Containers') {
            steps {
                script {
                    // ניקוי קונטיינרים ישנים כדי למנוע התנגשויות
                    sh 'docker-compose down --remove-orphans'
                }
            }
        }

        stage('Build Images') {
            steps {
                script {
                    // בניית האימג'ים לפי ה-docker-compose
                    sh 'docker-compose build'
                }
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    // הרצת בדיקות (בהנחה שיש שירות טסטים ב-compose)
                    sh 'docker-compose up --exit-code-from tests'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    // שימוש ב-Credentials של ג'נקינס (צריך ליצור מזהה בשם docker-hub-creds)
                    withCredentials([usernamePassword(
                        credentialsId: 'docker-hub-creds',
                         passwordVariable: 'DOCKER_PASS', 
                         usernameVariable: 'DOCKER_USER')]) {
                        // התחברות ל-Docker Hub
                        sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                        
                        // תיוג האימג' ודחיפה (Push)
                        sh "docker tag ${IMAGE_NAME}_app ${DOCKER_HUB_USER}/${IMAGE_NAME}:latest"
                        sh "docker push ${DOCKER_HUB_USER}/${IMAGE_NAME}:latest"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    // הרצה סופית של האפליקציה במצב מנותק (Background)
                    sh 'docker-compose up -d app'
                }
            }
        }
    }

    post {
        always {
            // ניקוי סביבת העבודה בסיום
            echo 'Pipeline finished.'
        }
    }
}