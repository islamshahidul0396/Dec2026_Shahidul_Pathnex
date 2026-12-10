# Day 06 - Introduction to CloudFormation and Kubernetes Advanced Concepts
## Ansible - Install Docker
---
- name: Install and Configure Docker
  hosts: all
  become: yes

  tasks:
    - name: Install Docker
      yum:
        name: docker
        state: present
        update_cache: yes

    - name: Start and Enable Docker
      service:
        name: docker
        state: started
        enabled: yes

    - name: Verify Docker Installation
      command: docker --version
      register: docker_version
      changed_when: false

    - name: Display Docker Version
      debug:
        msg: "{{ docker_version.stdout }}"

# Terraform - Provisioning EC2 with VPC

provider "aws" {
  region = "us-east-1"
}

# Create VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "Pathnex-VPC"
  }
}

# Create Subnet
resource "aws_subnet" "main" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "Pathnex-Subnet"
  }
}

# Create EC2 Instance
resource "aws_instance" "pathnex_EC2" {
  ami           = "ami-0123abcdbcda1234"
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.main.id

  tags = {
    Name = "Pathnex-EC2"
  }
}


# Kubernetes - Pod with Volume Mount
apiVersion: v1
kind: Pod
metadata:
    name: pathnex-pod
spec:
    containers:
        - name: web
          image: nginx
          volumeMounts:
            - mountPath: /usr/share/nginx/html/
              name: html-volume
    volumes:
        - name: html-volume
          hostPath:
            path: /data
            type: Directory

# Shell Script - Check for Running Services

#!/bin/bash

services=("nginx" "docker" "httpd")

running=0
stopped=0

echo "Checking Linux Services..."

for service in "${services[@]}"
do
    if systemctl is-active --quiet "$service"; then
        echo "[OK] $service is running"
        ((running++))
    else
        echo "[WARNING] $service is not running"
        ((stopped++))
    fi
done

echo "-----------------------------"
echo "Service Check Summary"
echo "Running services: $running"
echo "Stopped services: $stopped"
echo "-----------------------------"


# Docker
# Node.js Application (JavaScript)
console.log("Hello Pathnex");

# Docker File
FROM node:18
WORKDIR /opt/pathnex/node-app
COPY app.js /opt/pathnex/node-app/
CMD ["node", "/opt/pathnex/node-app/app.js"]

# Real Path
/opt/pathnex/node-app