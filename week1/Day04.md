# Day 04 - Basic CI/CD Concepts CI Pipeline

# Jenkinsfile - Basic CI Pipeline
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building project'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}

# Real Time Jenkinsfile

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Pathnex/sample-java-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t pathnex-app:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins logs'
        }
    }
}


# GitLab CI/CD - Basic Pipeline
stages:
    - build
    - test
    - deploy

build:
    stage: build
    script:
        - echo "Building project"
test:
    stage: test
    script:
        - echo "Running tests"
deploy:
    stage: deploy
    script:
        - echo "Deploying applicstion"

# Real GitLab Pipeline

stages:
  - build
  - test
  - security
  - docker
  - deploy

variables:
  IMAGE_NAME: "$CI_REGISTRY_IMAGE"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

build:
  stage: build
  image: maven:3.8.1-eclipse-temurin-17
  script:
    - mvn clean package -DskipTests
  artifacts:
    paths:
      - target/*.jar

test:
  stage: test
  image: maven:3.8.1-eclipse-temurin-17
  script:
    - mvn test

security_scan:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy fs --exit-code 1 --severity HIGH,CRITICAL .

docker_build:
  stage: docker
  image: docker:cli
  services:
    - name: docker:dind
  script:
    - docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
    - docker push "$IMAGE_NAME:$IMAGE_TAG"

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/java-app java-app="$IMAGE_NAME:$IMAGE_TAG"
    - kubectl rollout status deployment/java-app
  only:
    - main

# Ansible - Install and Configure Nginx
- name: Install and configure Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      yum:
        name: nginx
        state: present
    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
    - name: Start nginx service
      service:
        name: nginx
        state: started
        enabled: yes

# Terraform - EC2 with Security Group
resource "aws_security_group" "example" {
    name = "example_security_group"
    description = "Allow SSH and HTTP"
    ingress {
        from_port = 22
        to_port = 22
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
    }

    ingress {
        from_port = 80
        to_port = 80
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
    }

    egress {
        from_port = 0
        to_port = 0
        protocol = "-1"
        cidr_blocks = ["0.0.0.0/0"]
    }
}

## Docker
# Apache Container
FROM ubuntu:22.04
RUN apt update && apt install apache2 -y
RUN echo "Hello Pathnex" > /va/www/html/index.html
CMD ["apachectl", "-D", "FOREGROUND"]

# Bash Real Path
/var/www/html

