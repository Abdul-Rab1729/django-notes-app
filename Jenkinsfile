@Library("Shared") _
pipeline {
    agent { label "demoz" }
    
    stages {
        stage("Code") {
            steps {
                script{
                    clone("https://github.com/Abdul-Rab1729/django-notes-app.git", "main")
                }
            }
        }
        stage("Build") {
            steps {
                script{
                    echo "This is building the code"
                    notes_build("notes-app","latest","abdulzianmd")
                }
            }   
        }
        stage("Push to DockerHub"){
            steps{
                echo "This is pushing the image to Docker Hub"
                notes_doc_push("notes-app","latest","abdulzianmd")
            }
        }
        stage("Deploy") {
            steps {
                echo "This is deploying the code"
                sh '''
                    docker compose up -d
                '''
            }
        }
    }
}
