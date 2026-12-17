# Day 10 - Advanced Kubernetes, Jenkins, and GitLab CI
## Ansible - Create Docker Containers for Multiple Applications


---
- name: Deploy Web and Database Containers
  hosts: all
  become: yes

  tasks:

    - name: Create Docker Network
      community.docker.docker_network:
        name: app-network
        state: present

    - name: Pull Web Application Image
      community.docker.docker_image:
        name: my-web-app:1.0
        source: pull

    - name: Pull Database Image
      community.docker.docker_image:
        name: mysql:8.0
        source: pull

    - name: Create Database Volume
      community.docker.docker_volume:
        name: mysql-data
        state: present

    - name: Run Database Container
      community.docker.docker_container:
        name: database-app
        image: mysql:8.0
        state: started
        restart_policy: always
        networks:
          - name: app-network
        volumes:
          - mysql-data:/var/lib/mysql
        env:
          MYSQL_ROOT_PASSWORD: "{{ mysql_root_password }}"
          MYSQL_DATABASE: appdb

    - name: Run Web Application Container
      community.docker.docker_container:
        name: web-app
        image: my-web-app:1.0
        state: started
        restart_policy: always
        networks:
          - name: app-network
        published_ports:
          - "8080:80"


# Terraform - VPC with Private and Public Subnets

provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "private-subnet"
  }
}


# Kubernetes - Deploying StatefulSet

apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: pathnex-db

spec:
  serviceName: "pathnex-db"
  replicas: 3

  selector:
    matchLabels:
      app: pathnex-db

  template:
    metadata:
      labels:
        app: pathnex-db

    spec:
      containers:
        - name: db
          image: mysql:5.7

          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: mysql-root-password

          ports:
            - containerPort: 3306

          volumeMounts:
            - mountPath: /var/lib/mysql
              name: mysql-storage

  volumeClaimTemplates:
    - metadata:
        name: mysql-storage
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi


# Jenkinsfile - Build and Deploy to Kubrnetes

pipeline {
    agent any

    environment {
        IMAGE_NAME = 'your-dockerhub-username/pathnex-web-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(
                        "${IMAGE_NAME}:${IMAGE_TAG}"
                    )
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'docker-credentials'
                    ) {
                        docker.image(
                            "${IMAGE_NAME}:${IMAGE_TAG}"
                        ).push()
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh """
                    kubectl set image deployment/pathnex-web-app \
                    web-app=${IMAGE_NAME}:${IMAGE_TAG}

                    kubectl rollout status deployment/pathnex-web-app
                """
            }
        }
    }
}


# GitLab CI/CD - Build, Push, and Deploy

stages:
  - build
  - push
  - deploy

variables:
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

build:
  stage: build
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$IMAGE_TAG" .
    - docker save "$CI_REGISTRY_IMAGE:$IMAGE_TAG" -o image.tar
  artifacts:
    paths:
      - image.tar
    expire_in: 1 hour

push:
  stage: push
  needs:
    - job: build
      artifacts: true
  script:
    - docker load -i image.tar
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker push "$CI_REGISTRY_IMAGE:$IMAGE_TAG"

deploy:
  stage: deploy
  script:
    - kubectl set image deployment/pathnex-web-app web-app="$CI_REGISTRY_IMAGE:$IMAGE_TAG"
    - kubectl rollout status deployment/pathnex-web-app
  needs:
    - push


# Docker
# Working Directory & COPY
FROM ubuntu:22.04
WORKDIR /opt/pathnex/devops-project
COPY . /opt/pathnex/devops-project/
CMD ["ls", "-l", "/opt/pathnex/devops-project"]

# Real Path
/opt/pathnex/devops-project