Day 13 - Advanced Automation with CloudFormation and CI/CD
# Ansible - Multi-Node Nginx Setup
---
- name: Setup Nginx on multiple nodes
  hosts: webservers
  become: yes

  tasks:
    - name: Install nginx
      package:
        name: nginx
        state: present

    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Verify nginx is responding
      uri:
        url: http://localhost
        status_code: 200

# Terraform - Create IAM Users and Policies
provider "aws" {
  region = "ap-south-1"
}

resource "aws_iam_user" "example_user" {
  name = "pathnex_user"
}

resource "aws_iam_policy" "example_policy" {
  name        = "pathnex-policy"
  description = "Policy for Pathnex application"

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Action   = ["s3:ListBucket"]
        Effect   = "Allow"
        Resource = "arn:aws:s3:::pathnex-bucket"
      }
    ]
  })
}

resource "aws_iam_user_policy_attachment" "attach_policy" {
  user       = aws_iam_user.example_user.name
  policy_arn = aws_iam_policy.example_policy.arn
}

# Kubernetes - Deploy Nginx with ConfigMap and Secrets
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    events {}

    http {
      server {
        listen 80;
        server_name localhost;

        location / {
          root /usr/share/nginx/html;
          index index.html index.htm;
        }
      }
    }

---
apiVersion: v1
kind: Secret
metadata:
  name: nginx-secret
type: Opaque
data:
  password: cGF0aG5leHBhc3M=

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pathnex-nginx
spec:
  replicas: 2

  selector:
    matchLabels:
      app: pathnex-nginx

  template:
    metadata:
      labels:
        app: pathnex-nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest

          ports:
            - containerPort: 80

          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/nginx.conf
              subPath: nginx.conf
              readOnly: true

            - name: nginx-secret
              mountPath: /etc/nginx/secrets
              readOnly: true

      volumes:
        - name: nginx-config
          configMap:
            name: nginx-config

        - name: nginx-secret
          secret:
            secretName: nginx-secret

# Jenkinsfile - Mult-Branch Pipeline with Docker Build
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'your-dockerhub-username/pathnex-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pathnex/sample-repo.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Running application tests"'
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    kubectl set image deployment/pathnex-nginx \
                      nginx=$IMAGE_NAME:$IMAGE_TAG

                    kubectl rollout status deployment/pathnex-nginx
                '''
            }
        }
    }
}

# GitLab CI/CD - Advanced Deployment with Helm
stages:
  - build
  - push
  - deploy

variables:
  IMAGE_NAME: "$CI_REGISTRY_IMAGE/pathnex-web-app"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

build:
  stage: build
  image: docker:cli
  services:
    - name: docker:dind
      command: ["--tls=false"]
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
    - docker save "$IMAGE_NAME:$IMAGE_TAG" -o image.tar
  artifacts:
    paths:
      - image.tar
    expire_in: 1 hour

push:
  stage: push
  image: docker:cli
  services:
    - name: docker:dind
      command: ["--tls=false"]
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  needs:
    - job: build
      artifacts: true
  script:
    - docker load -i image.tar
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker push "$IMAGE_NAME:$IMAGE_TAG"

deploy:
  stage: deploy
  image: alpine/helm:3.16.4
  needs:
    - push
  script:
    - helm upgrade --install pathnex-web-app ./helm/pathnex-web-app
        --set image.repository="$IMAGE_NAME"
        --set image.tag="$IMAGE_TAG"
        --wait
        --atomic

# Docker
## COPY vs ADD
FROM ubuntu:24.04

WORKDIR /opt/pathnex

RUN mkdir -p /opt/pathnex/files \
    /opt/pathnex/extracted

COPY pathnex-file.txt /opt/pathnex/files/

ADD pathnex.tar.gz /opt/pathnex/extracted/