# oddball-code-challenge-repo-1756157086986

# Coding Challenge

## Problem Description
Hello, [User's Name]! As an applicant for the DevOps Engineer position at Oddball, you are tasked with demonstrating your skills in CI/CD, infrastructure as code, and automation. The challenge is to create a simplified CI/CD pipeline that automates the deployment of a sample application using GitHub Actions, Terraform, and Ansible. You will also be required to debug existing starter files that contain some intentional bugs.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds a Docker image for a sample application.
   - Pushes the Docker image to a container registry.
   - Deploys the application to an AWS ECS service using Terraform.

2. **Infrastructure as Code**: Use Terraform to:
   - Define an ECS cluster.
   - Define a task definition for the application.
   - Create necessary IAM roles and permissions.

3. **Configuration Management**: Write an Ansible playbook that:
   - Configures the application environment on the ECS instances.
   - Deploys the application from the Docker image.

4. **Debugging**: Review the provided starter code files for bugs and fix them.

## Technical Specifications
- **Languages**: Python, YAML, Terraform, Ansible
- **Tools**: GitHub Actions, Docker, Terraform, Ansible, AWS
- **Sample Application**: A simple "Hello World" web application built using Flask (Python).
- **Environment**: You may assume you have access to an AWS account for deploying the application.

## Evaluation Criteria
- Correctness: The CI/CD pipeline should work end-to-end, from building the image to deploying the application.
- Code Quality: The code should be well-organized, readable, and follow best practices for DevOps.
- Debugging: Successful identification and resolution of bugs in the starter files.
- Documentation: Clear documentation of the setup and instructions for running the pipeline.

## Submission Instructions
1. Fork the provided GitHub repository containing the starter code files.
2. Implement your solution, ensuring to fix any bugs found in the starter code.
3. Push your changes to your forked repository.
4. Submit a pull request to the original repository with a description of your changes and any additional notes.

## Starter Code Files

### `Dockerfile`
```dockerfile
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py .

CMD ["python", "app.py"]
```

### `app.py`
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, World!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
```

### `requirements.txt`
```
Flask==1.1.2
```

### `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                = "my-task"
  container_definitions = jsonencode([{
    name      = "my-container"
    image     = "<YOUR_DOCKER_IMAGE>"
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1

  launch_type = "EC2"
}
```

### `playbook.yml`
```yaml
- hosts: all
  tasks:
    - name: Install Docker
      yum:
        name: docker
        state: present

    - name: Start Docker Service
      service:
        name: docker
        state: started

    - name: Pull Docker Image
      docker_image:
        name: <YOUR_DOCKER_IMAGE>
        pull: yes

    - name: Run Docker Container
      docker_container:
        name: my_container
        image: <YOUR_DOCKER_IMAGE>
        state: started
        exposed_ports:
          - "80"
```

Good luck, [User's Name]! We look forward to seeing your solution to this coding challenge.