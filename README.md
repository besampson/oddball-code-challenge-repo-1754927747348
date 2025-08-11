# oddball-code-challenge-repo-1754927747348

# Coding Challenge: DevOps Automation Challenge

## Problem Description
You are tasked with creating a CI/CD pipeline that automates the deployment of a simple web application to an AWS environment. The application consists of a front-end service running in a Docker container, which will be orchestrated by Kubernetes. Additionally, you will use Terraform to provision the necessary infrastructure on AWS, including an S3 bucket for static assets and an RDS instance for data storage.

Your goal is to ensure that the pipeline is efficient, robust, and adheres to best practices in DevOps. You will also need to write Ansible playbooks to configure the application environment.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds the Docker image for the application.
   - Pushes the image to AWS ECR.
   - Deploys the application to an AWS EKS cluster.
   - Manages database migrations using a predefined script.
   
2. **Infrastructure as Code**: Use Terraform to:
   - Provision an S3 bucket for static assets.
   - Set up an RDS instance for data storage with proper security groups.
   - Create an EKS cluster and node group.

3. **Ansible Playbooks**: Write an Ansible playbook to:
   - Install necessary packages on the EC2 instances.
   - Configure environment variables and settings for the application.
   
4. **Documentation**: Provide clear documentation on how to set up and run the pipeline, including any prerequisites.

## Technical Specifications
- **Languages**: YAML, HCL, Bash, Python (or any language of your choice for the application)
- **Tools**: GitHub Actions, Docker, Kubernetes, Terraform, Ansible
- **AWS Services**: S3, RDS, EKS
- **Containerization**: Ensure that Docker containers are properly configured and optimized for deployment.

## Evaluation Criteria
- **Functionality**: Does the pipeline successfully deploy the application?
- **Code Quality**: Is the code well-organized, modular, and follows best practices?
- **Documentation**: Is the setup and usage clearly documented?
- **Error Handling**: Are there robust error handling and logging mechanisms in place?
- **Security**: Are security best practices followed in the AWS configuration?

## Submission Instructions
1. Fork the provided GitHub repository containing starter code files.
2. Implement your solution according to the requirements and specifications.
3. Ensure that all necessary files are included in the repository.
4. Submit a pull request with your changes and include a brief description of your implementation.

## Starter Code Files
Below are the starter code files that you will use for your implementation. Note that there are some intentional bugs present; part of the challenge is identifying and fixing them.

### `Dockerfile`
```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.8-slim

# Set the working directory in the container
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]
```

### `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "static_assets" {
  bucket = "my-static-assets-bucket"
  acl    = "private"
}

resource "aws_db_instance" "default" {
  engine         = "postgres"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  name           = "mydb"
  username       = "foo"
  password       = "bar"
  skip_final_snapshot = true
}

resource "aws_eks_cluster" "my_cluster" {
  name     = "my-cluster"
  role_arn = aws_iam_role.eks_cluster_role.arn

  vpc_config {
    subnet_ids = [aws_subnet.my_subnet.id]
  }
}
```

### `ansible_playbook.yml`
```yaml
---
- name: Configure Web Application
  hosts: all
  tasks:
    - name: Install necessary packages
      yum:
        name: "{{ item }}"
        state: present
      with_items:
        - git
        - nginx
        - python3

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Configure environment variables
      lineinfile:
        path: /etc/environment
        line: "APP_ENV=production"
```

### `ci-cd.yaml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Build Docker image
      run: docker build -t my-app .

    - name: Push Docker image to ECR
      run: |
        aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
        docker tag my-app:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
        docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

    - name: Deploy to EKS
      run: |
        kubectl apply -f k8s/deployment.yaml
```

Good luck with your challenge! Remember to think critically about the design and implementation of your solution, and don’t hesitate to reach out if you have any questions.