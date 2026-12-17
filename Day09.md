Day 09 - Docker Integration with Jenkins & GitLab 
# Ansible - Setup Docker Container for Nginx
- name: Setup Docker Container for Nginx
  hosts: all
  become: yes
  tasks:
    - name: Pull Nginx image
      docker_image:
        name: nginx
        source: pull
    - name: Run Nginx container
      docker_container:
        name: nginx-container
        image: nginx
        state: started
        published_ports:
            - "8080:80"

# Terraform - EC2 with AUto Scaling Group
resource "aws_launch_template" "example" {
  name_prefix   = "example-template"
  image_id      = "ami-0123abcd1234"
  instance_type = "t3.medium"

  tag_specifications {
    resource_type = "instance"

    tags = {
      Name = "example-instance"
    }
  }
}

resource "aws_autoscaling_group" "example" {
  name                = "example-asg"
  desired_capacity    = 2
  max_size            = 3
  min_size            = 1

  vpc_zone_identifier = [
    "subnet-123456"
  ]

  launch_template {
    id      = aws_launch_template.example.id
    version = "$Latest"
  }

  health_check_type = "EC2"
  health_check_grace_period = 300
}

# Kubernetes - Horizontal Pod Autoscaler (HPA)

apiVersion: apps/v1
kind: Deployment
metadata:
  name: pathnex-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pathnex-app
  template:
    metadata:
      labels:
        app: pathnex-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
            limits:
              cpu: "500m"

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pathnex-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pathnex-deployment
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50

# Jenkins - Deploy to Kubernetes

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/example/pathnex.git'
            }
        }

        stage('Validate Kubernetes YAML') {
            steps {
                sh 'kubectl apply --dry-run=client -f deployment.yaml'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/pathnex-deployment \
                      --timeout=180s
                '''
            }
        }
    }
}


# GitLab CI/CD - Deploy to Kubernetes

stages:
  - validate
  - deploy

validate:
  stage: validate
  script:
    - kubectl apply --dry-run=client -f kubernetes/deployment.yaml
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

deploy:
  stage: deploy
  script:
    - kubectl apply -f kubernetes/deployment.yaml
    - kubectl rollout status deployment/pathnex-deployment --timeout=180s
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'


# Docker
# Environment Variables
FROM ubuntu:22.04
ENV INSTITUE=Pathnex
ENV COURSE=DevOps
CMD echo "$INSTITUE - $COURSE"