Day 07 - Automating Cloud Infrastructure with Terraform & Ansible
# Ansible - Setup Nginx with Custom Config

---
- name: Setup Nginx with Custom Config
  hosts: all
  become: yes

  tasks:
    - name: Install Nginx
      yum:
        name: nginx
        state: present

    - name: Copy custom nginx configuration
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
        validate: 'nginx -t -c %s'
      notify: Restart Nginx

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted


# Terraform - Provision EC2 with IAM Role

# IAM Role
resource "aws_iam_role" "ec2_role" {
  name = "pathnex_ec2_role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"

      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

# IAM Instance Profile
resource "aws_iam_instance_profile" "ec2_profile" {
  name = "pathnex_ec2_profile"
  role = aws_iam_role.ec2_role.name
}

# EC2 Instance
resource "aws_instance" "pathnex_ec2" {
  ami                  = "ami-0abcd1234abcd"
  instance_type        = "t2.medium"
  iam_instance_profile = aws_iam_instance_profile.ec2_profile.name

  tags = {
    Name = "Pathnex-EC2"
  }
}


# Kubernetes - ConfigMap and Secret Management

apiVersion: apps/v1
kind: Deployment
metadata:
  name: pathnex-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: pathnex-app
  template:
    metadata:
      labels:
        app: pathnex-app
    spec:
      containers:
        - name: app
          image: nginx:latest

          env:
            - name: DB_CONFIG
              valueFrom:
                configMapKeyRef:
                  name: pathnex-config
                  key: app.properties

            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pathnex-secret
                  key: password


# Shell Script - Archive Logs
#!/bin/bash

LOG_DIR="/var/log"
BACKUP_DIR="/var/log/archive"

mkdir -p "$BACKUP_DIR"

DATE=$(date +%Y%m%d_%H%M%S)

ARCHIVE="$BACKUP_DIR/logs_$DATE.tar.gz"

if tar -czf "$ARCHIVE" "$LOG_DIR"/*.log 2>/dev/null; then
    echo "Log backup completed successfully"
    echo "Archive created: $ARCHIVE"
else
    echo "Log backup failed"
    exit 1
fi

# Docker Java Application

FROM openjdk:17

WORKDIR /opt/pathnex/java-app

COPY Hello.java .

RUN javac Hello.java

CMD ["java", "-cp", ".", "Hello"]
