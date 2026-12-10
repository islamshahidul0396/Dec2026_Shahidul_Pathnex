# Day 05 - Advanced CI/CD and Infrastructure Provisioning
## Jenkinsfile - With Git Integration and Testing

```groovy
pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/pathnex/sample-repo.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Building project from Git repository'
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}


stages:
  - build
  - push
  - deploy

variables:
  IMAGE_NAME: pathnex-app
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA
  AWS_DEFAULT_REGION: us-east-1

build:
  stage: build
  script:
    - docker build -t $IMAGE_NAME:$IMAGE_TAG .
    - docker save $IMAGE_NAME:$IMAGE_TAG -o image.tar
  artifacts:
    paths:
      - image.tar
    expire_in: 1 hour

push:
  stage: push
  dependencies:
    - build
  script:
    - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
    - docker load -i image.tar
    - docker tag $IMAGE_NAME:$IMAGE_TAG $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
    - docker push $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG

deploy:
  stage: deploy
  script:
    - aws eks update-kubeconfig --region $AWS_DEFAULT_REGION --name $EKS_CLUSTER
    - kubectl set image deployment/pathnex-app pathnex-app=$ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
    - kubectl rollout status deployment/pathnex-app

# Ansible - Create User and Set Permissions
- name: Create a new user
  hosts: all
  become: yes
  tasks:
    - name: Create user
      user:
        name: pathnex
        state: present
        shell: /bin/bash
    - name: Set permissions for the user
      file:
        path: /home/pathnex
        owner: pathnex
        group: pathnex
        mode: '0755'

# Terraform - EC2 with Tags and Volume
resource "aws_instance" "PathnexEC2" {
    ami = "ami-0123abcd1234cdsa"
    instance_type   = "t2.medium"

    tags = {
        Name = "Pathnex-Server"
    }
    ebs_block_device {
        device_name = "/dev/sdh"
        volume_size = 50
    }
}

# Docker
# Python Application
print("Hello Pathnex")

# Docker File
FROM python:3.11
WORKDIR /opt/pathnex/python-app
COPY app.py /opt/pathnex/python-app/
CMD ["python", "/opt/pathnex/python-app/app.py"]

# Real Path
/opt/pathnex/python-app