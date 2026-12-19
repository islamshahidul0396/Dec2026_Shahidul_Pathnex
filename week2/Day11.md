# Day 11 - Kubernetes with Helm, Advanced Terraform and GitLab CI/CD

# Ansible - Install Helm on Server

---
- name: Install Helm
  hosts: all
  become: yes

  tasks:
    - name: Download Helm
      get_url:
        url: https://get.helm.sh/helm-v3.7.0-linux-amd64.tar.gz
        dest: /tmp/helm.tar.gz
        mode: '0644'

    - name: Extract Helm archive
      unarchive:
        src: /tmp/helm.tar.gz
        dest: /tmp/
        remote_src: yes

    - name: Copy Helm binary
      copy:
        src: /tmp/linux-amd64/helm
        dest: /usr/local/bin/helm
        remote_src: yes
        mode: '0755'

    - name: Verify Helm installation
      command: helm version --short
      register: helm_version
      changed_when: false

    - name: Display Helm version
      debug:
        msg: "Installed Helm version: {{ helm_version.stdout }}"


# Terraform - Provision EC2 with Elastic IP

provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "pathnex_ec2" {
  ami           = "ami-0abcd1234abcd1234"
  instance_type = "t3.medium"

  tags = {
    Name = "Pathnex-EC2"
  }
}

resource "aws_eip" "pathnex_eip" {
  instance = aws_instance.pathnex_ec2.id

  tags = {
    Name = "Pathnex-EIP"
  }
}


# Kubernetes - Helm Chart for Nginx
helm repo add stable https://charts.helm.sh/stable
helm install pathnex-nginx stable/nginx-ingress

# Jenkinsfile - Multi-Stage Pipeline

pipeline {
    agent any

    environment {
        IMAGE_NAME = 'your-dockerhub-username/pathnex-web-app'
        DOCKER_CREDENTIALS = 'docker-credentials'
        KUBE_CREDENTIALS = 'kubeconfig-prod'
        K8S_NAMESPACE = 'production'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pathnex/sample-repo.git'
            }
        }

        stage('Set Image Tag') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Building image: ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(
                        "${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                    )
                }
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Run application unit and integration tests here"'
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        "${env.DOCKER_CREDENTIALS}"
                    ) {
                        docker.image(
                            "${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                        ).push()
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: "${env.KUBE_CREDENTIALS}",
                        variable: 'KUBECONFIG_FILE'
                    )
                ]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        kubectl apply -f deployment.yaml \
                            -n "$K8S_NAMESPACE"

                        kubectl set image deployment/pathnex-web-app \
                            pathnex-web-app="$IMAGE_NAME:$IMAGE_TAG" \
                            -n "$K8S_NAMESPACE"

                        kubectl rollout status \
                            deployment/pathnex-web-app \
                            -n "$K8S_NAMESPACE" \
                            --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console logs.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}


# GitLab CI/CD - Build, Push, and Deploy with Helm

stages:
  - build
  - push
  - deploy

variables:
  IMAGE_NAME: "$CI_REGISTRY_IMAGE/pathnex-web-app"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"
  DOCKER_HOST: "tcp://docker:2376"
  DOCKER_TLS_CERTDIR: "/certs"

build:
  stage: build
  image: docker:cli
  services:
    - name: docker:dind
      alias: docker
  script:
    - docker info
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
      alias: docker
  dependencies:
    - build
  script:
    - docker load -i image.tar
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker push "$IMAGE_NAME:$IMAGE_TAG"

deploy:
  stage: deploy
  image:
    name: alpine/helm:3.17.0
    entrypoint: [""]
  script:
    - helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
    - helm repo update
    - helm upgrade --install pathnex-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace --wait --timeout 5m
    - helm upgrade --install pathnex-web-app ./helm/pathnex-web-app --namespace production --create-namespace --set image.repository="$IMAGE_NAME" --set image.tag="$IMAGE_TAG" --wait --timeout 5m
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'


# Docker
# EXPOSE & Port Mapping
FROM nginx
EXPOSE 80
docker run -d -p 8080:80 nginx