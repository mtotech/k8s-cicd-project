
Complete DevOps Project: CI/CD Pipeline with Jenkins + Docker + Kubernetes

Project Overview
This project demonstrates a complete CI/CD Pipeline using:
•	GitHub 
•	Jenkins 
•	Docker 
•	Kubernetes 
•	DockerHub 
•	AWS EC2 
•	Flask Application 
The pipeline automatically:
✅ Pulls source code from GitHub
✅ Builds Docker image
✅ Pushes image to DockerHub
✅ Deploys application to Kubernetes
✅ Performs rolling updates automatically
________________________________________
 Architecture
Developer
    ↓
GitHub Push
    ↓
GitHub Webhook
    ↓
Jenkins Pipeline
    ↓
Docker Build
    ↓
DockerHub Push
    ↓
Kubernetes Deployment
    ↓
Pods Updated on Worker Nodes
________________________________________
Infrastructure Used
Server	Purpose
Master Node	Jenkins + Kubernetes Control Plane
Worker Node 1	Application Pods
Worker Node 2	Application Pods
________________________________________
Technologies Used
Tool	Purpose
Jenkins	CI/CD Automation
Docker	Containerization
Kubernetes	Container Orchestration
GitHub	Source Code Management
DockerHub	Docker Image Registry
Flask	Python Web Application
AWS EC2	Infrastructure
Linux	Operating System
________________________________________
Project Structure
k8s-cicd-project/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── Jenkinsfile
│
└── README.md
________________________________________
 Flask Application
app/app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "CI/CD Pipeline using Jenkins Docker Kubernetes"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
________________________________________
Docker Configuration
app/Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
________________________________________
Kubernetes Deployment
deployment.yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: flask-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: flask-app

  template:
    metadata:
      labels:
        app: flask-app

    spec:
      containers:
      - name: flask-app

        image: YOUR_DOCKERHUB_USERNAME/flask-app:latest

        ports:
        - containerPort: 5000
________________________________________
Kubernetes Service
service.yaml
apiVersion: v1
kind: Service

metadata:
  name: flask-service

spec:
  selector:
    app: flask-app

  ports:
    - protocol: TCP
      port: 80
      targetPort: 5000
      nodePort: 30007

  type: NodePort
________________________________________
Jenkins Pipeline
Jenkinsfile
pipeline {

    agent any

    environment {
        DOCKER_IMAGE = "YOUR_DOCKERHUB_USERNAME/flask-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/USERNAME/k8s-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:$IMAGE_TAG ./app'
            }
        }

        stage('Push Docker Image') {
            steps {

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin

                    docker push $DOCKER_IMAGE:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {

                sh '''
                sed -i "s|image:.*|image: $DOCKER_IMAGE:$IMAGE_TAG|g" kubernetes/deployment.yaml

                kubectl apply -f kubernetes/deployment.yaml

                kubectl apply -f kubernetes/service.yaml
                '''
            }
        }
    }
}
________________________________________
Deployment Steps
1️⃣ Clone Repository
git clone https://github.com/mtotech/k8s-cicd-project.git
________________________________________
2️⃣ Build Docker Image
docker build -t flask-app:v1 ./app
________________________________________
3️⃣ Push Image to DockerHub
docker push chauhanneru877/flask-app:latest
________________________________________
4️⃣ Deploy to Kubernetes
kubectl apply -f kubernetes/deployment.yaml

kubectl apply -f kubernetes/service.yaml
________________________________________
Verification Commands
Check Pods
kubectl get pods -o wide
________________________________________
Check Services
kubectl get svc
________________________________________
Check Deployments
kubectl get deployment
________________________________________
 Application Access
http://<worker-node-public-ip>:30007
________________________________________
 Project Screenshots
________________________________________
Kubernetes Pods
 
________________________________________
Application Output
 
________________________________________
🎯 DevOps Concepts Used
Concept	Status
CI/CD Pipeline	✅
Jenkins Automation	✅
Docker Containerization	✅
Kubernetes Deployment	✅
Rolling Updates	✅
GitHub Webhooks	✅
NodePort Service	✅
Infrastructure Automation	


