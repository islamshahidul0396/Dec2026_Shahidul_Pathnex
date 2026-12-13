Day 08 - Introduction to Docker and CI/CD Pipelines
# Ansible - Install Docker Compose
- name: Install Docker Compose
  hosts: all
  become: yes
  tasks:
    - name: Install dependencies
      yum:
        name: "python3-pip"
        state: present
    - name: Install docker-compose
      pip:
        name: docker-compose

# Terraform - EC2 with Security Group and EBS Volume
resource "aws_security_group" "allow_ssh_http" {
  name        = "allow_ssh_http"
  description = "Allow SSH and HTTP access"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "pathnex_ec2" {
  ami           = "YOUR_VALID_AMI_ID"
  instance_type = "t3.medium"

  vpc_security_group_ids = [
    aws_security_group.allow_ssh_http.id
  ]

  ebs_block_device {
    device_name           = "/dev/sdh"
    volume_size           = 30
    volume_type           = "gp3"
    delete_on_termination = true
  }

  tags = {
    Name = "Pathnex-EC2"
  }
}

# Kubernetest - Service with NodePort
apiVersion: v1
kind: Service
metadata:
    name: pathnex-service
spec:
    type: NodePort
    selector:
        app: pathnex-app
    ports:
        - protocol: TCP
          port: 80
          nodePort: 30007

# Jenkinsfile - Docker Build and Push
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'your-dockerhub-username/pathnex-app'
        DOCKER_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Pathnex/sample-java-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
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
                            "${DOCKER_IMAGE}:${DOCKER_TAG}"
                        ).push()

                        docker.image(
                            "${DOCKER_IMAGE}:${DOCKER_TAG}"
                        ).push('latest')
                    }
                }
            }
        }
    }
}

# GitLab CI/CD - Build & Push Docker Image
stages:
  - build
  - push

variables:
  IMAGE_NAME: "$CI_REGISTRY_IMAGE"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

build:
  stage: build
  script:
    - docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
    - docker save "$IMAGE_NAME:$IMAGE_TAG" -o image.tar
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
    - docker push "$IMAGE_NAME:$IMAGE_TAG"

# Docker
# ALpine Linux
FROM alpine:latest
WORKDIR /opt/pathnex/alpine-app
CMD["echo", "Hello Pathnex"]