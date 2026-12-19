Day 12 - Scaling Applications and Automation
# Ansible - Setup Auto-Scaling Group (ASG)

---
- name: Setup AWS Auto Scaling Group
  hosts: localhost
  connection: local
  gather_facts: false

  tasks:
    - name: Create Auto Scaling Group
      amazon.aws.autoscaling_group:
        name: pathnex-asg
        region: us-east-1
        launch_template:
          launch_template_name: pathnex-launch-template
          version: "$Latest"
        min_size: 1
        max_size: 3
        desired_capacity: 2
        vpc_zone_identifier:
          - subnet-12345678
        health_check_type: EC2
        health_check_period: 300
        wait_for_instances: true
        state: present


# Terraform - Create a Load Balancer with EC2 Instances

# Application Load Balancer
resource "aws_lb" "pathnex_lb" {
  name               = "pathnex-lb"
  internal           = false
  load_balancer_type = "application"

  security_groups = [
    aws_security_group.allow_ssh_http.id
  ]

  subnets = [
    aws_subnet.public_1.id,
    aws_subnet.public_2.id
  ]

  tags = {
    Name = "Pathnex-LB"
  }
}

# EC2 Instance
resource "aws_instance" "pathnex_ec2" {
  ami           = "ami-0abcd1234abcd1234"
  instance_type = "t2.micro"

  subnet_id = aws_subnet.public_1.id

  vpc_security_group_ids = [
    aws_security_group.allow_ssh_http.id
  ]

  tags = {
    Name = "Pathnex-EC2"
  }
}

# Target Group
resource "aws_lb_target_group" "pathnex_tg" {
  name     = "pathnex-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    path                = "/"
    protocol            = "HTTP"
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

# Attach EC2 to Target Group
resource "aws_lb_target_group_attachment" "pathnex_attachment" {
  target_group_arn = aws_lb_target_group.pathnex_tg.arn
  target_id        = aws_instance.pathnex_ec2.id
  port             = 80
}

# ALB Listener
resource "aws_lb_listener" "pathnex_listener" {
  load_balancer_arn = aws_lb.pathnex_lb.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.pathnex_tg.arn
  }
}


# Kubernetes - Horizontal Pod Autoscaler (HPA) with Load Balancer

apiVersion: apps/v1
kind: Deployment

metadata:
  name: pathnex-web-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: pathnex-web-app

  template:
    metadata:
      labels:
        app: pathnex-web-app

    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: pathnex-web-app-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pathnex-web-app

  minReplicas: 1
  maxReplicas: 5

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80


# Jenkinsfile - Implement Parallel Stages

pipeline {
    agent any

    environment {
        APP_NAME = 'pathnex-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pathnex/sample-repo.git'
            }
        }

        stage('Build & Test') {
            parallel {

                stage('Build') {
                    steps {
                        sh 'mvn clean package -DskipTests'
                    }
                }

                stage('Unit Test') {
                    steps {
                        sh 'mvn test'
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    kubectl apply -f kubernetes/deployment.yaml
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console logs.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}


# GitLab CI/CD - Parallel Jobs for Build & Test

stages:
  - build
  - test
  - deploy

variables:
  IMAGE_NAME: "$CI_REGISTRY_IMAGE"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

# Stage 1: Build and push Docker image
build:
  stage: build
  script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
    - docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
    - docker push "$IMAGE_NAME:$IMAGE_TAG"

# Stage 2: Run application tests
test:
  stage: test
  script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
    - docker pull "$IMAGE_NAME:$IMAGE_TAG"
    - docker run --rm "$IMAGE_NAME:$IMAGE_TAG" npm test

# Stage 3: Deploy to Kubernetes
deploy:
  stage: deploy
  script:
    - kubectl set image deployment/pathnex-web-app web="$IMAGE_NAME:$IMAGE_TAG"
    - kubectl rollout status deployment/pathnex-web-app --timeout=180s
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'


# Docker
# Docker Volumes
FROM ubuntu
VOLUME ["/opt/pathnex/data"]
CMD ["sleep", "1000"]

# Real Path
/opt/pathnex/data

# Bash command
docker volume create pathnex-volume
