# Jenkins CI/CD – Automated Docker Build, Testing and Deployment on AWS EC2

## 1. Project Overview

This project implements an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Python Flask application using **Jenkins, GitHub, Docker, Docker Hub, and Amazon EC2**.

Whenever changes are pushed to the GitHub repository, a webhook triggers Jenkins. Jenkins checks out the latest source code, prepares the Python environment, executes automated tests, builds a Docker image, and publishes the image to Docker Hub.

After successfully publishing the image, Jenkins connects to an AWS EC2 instance through SSH, pulls the latest image, and deploys the updated application as a Docker container.

The project demonstrates how to automate the application delivery process from source-code changes to deployment on a cloud-hosted server.

## 2. Business Scenario

A small development team maintains a Python-based web application hosted on an AWS EC2 instance.

Initially, application updates require several manual steps:

- Connecting to the server.
- Updating the application source code.
- Installing dependencies.
- Running tests.
- Building a new Docker image.
- Replacing the running application container.

This process is time-consuming and can lead to inconsistent deployments.

To improve the deployment process, the team introduces a Jenkins-based CI/CD pipeline that automates testing, container image creation, publishing, and deployment.

Developers can now push changes to GitHub and let the pipeline handle the application delivery process.

## 3. Project Objectives

The main objectives of this project are:

- Automate application builds using Jenkins.
- Integrate GitHub with Jenkins through webhooks.
- Execute automated Python tests during the pipeline.
- Containerise the Flask application using Docker.
- Publish Docker images to Docker Hub.
- Automate application deployment to AWS EC2 using SSH.
- Replace existing application containers with updated versions.
- Demonstrate an end-to-end CI/CD workflow.

## 4. Architecture Overview

The architecture consists of a local Jenkins server, GitHub as the source-code repository, Docker Hub as the container image registry, and an AWS EC2 instance hosting the application.

### Architecture Diagram

![Jenkins CI/CD Architecture](https://raw.githubusercontent.com/AWS-hands-on-projects/jenkins-docker-cicd/master/docs/images/1.architecture.png)

### Workflow

1. **Developer pushes code:** A developer pushes application changes to the GitHub repository.
2. **GitHub webhook:** GitHub sends an HTTP POST request to the Jenkins webhook endpoint.
3. **ngrok tunnel:** The webhook request reaches the locally hosted Jenkins server through the public HTTPS tunnel provided by ngrok.
4. **Jenkins pipeline starts:** Jenkins detects the repository event and starts the configured pipeline.
5. **Source checkout:** Jenkins checks out the latest application source code.
6. **Environment setup:** Jenkins creates a Python virtual environment and installs the required dependencies.
7. **Automated testing:** Jenkins executes the application tests using pytest and publishes the test results.
8. **Docker build:** Jenkins builds a Docker image containing the Flask application and its dependencies.
9. **Image publishing:** Jenkins authenticates with Docker Hub and pushes the image using the configured version tag and the `latest` tag.
10. **Remote deployment:** Jenkins connects to the AWS EC2 instance using SSH.
11. **Container update:** The EC2 instance pulls the latest Docker image, replaces the existing application container, and starts the updated container.
12. **Application access:** The deployed Flask application is accessible through the EC2 instance's public address.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web application framework |
| pytest | Automated application testing |
| Jenkins | CI/CD pipeline automation |
| GitHub | Source-code management |
| GitHub Webhooks | Pipeline triggering |
| ngrok | Public HTTPS access to local Jenkins |
| Docker | Application containerisation |
| Docker Hub | Container image registry |
| Amazon EC2 | Application hosting |
| SSH | Remote deployment |
| Linux | Jenkins and application server environments |

## 6. Repository Structure

```text
jenkins-docker-cicd/
│
├── app/
│   └── app.py
│
├── tests/
│   └── test_app.py
│
├── docs/
│   ├── images/
│   │   └── 1.architecture.png
│   │
│   └── Project_Report.md
│
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `app/app.py` | Main Flask application |
| `tests/test_app.py` | Automated application tests |
| `requirements.txt` | Python dependencies |
| `Dockerfile` | Instructions for building the application image |
| `Jenkinsfile` | Defines the Jenkins CI/CD pipeline |
| `docs/Project_Report.md` | Detailed project implementation report |
| `docs/images/1.architecture.png` | CI/CD architecture diagram |

## 7. Application Containerisation

The Flask application is packaged into a Docker image to provide a consistent runtime environment.

The Dockerfile uses the official Python 3.11 slim image as its base.

### Dockerfile

```dockerfile
# Use official Python image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy project files
COPY . .

# Expose port
EXPOSE 5000

# Start the Flask app
CMD ["python", "app/app.py"]
```

### Container Configuration

- **Base image:** `python:3.11-slim`
- **Working directory:** `/app`
- **Application:** Flask
- **Container port:** `5000`
- **Startup command:** `python app/app.py`

The Docker image contains the application source code and its required Python dependencies.

During deployment, the container port is mapped to port `5000` on the EC2 host.

## 8. CI/CD Pipeline – Jenkins

The CI/CD workflow is defined in the `Jenkinsfile` using Jenkins Declarative Pipeline syntax.

The pipeline automates the application delivery process through the following stages.

### 8.1 Checkout

Jenkins checks out the application source code from the configured GitHub repository using the `checkout scm` step.

### 8.2 Setup & Build

Jenkins prepares the Python environment:

- Creates a Python virtual environment.
- Upgrades pip.
- Installs the dependencies listed in `requirements.txt`.

### 8.3 Run Tests

The pipeline executes automated tests using pytest.

Test results are generated in JUnit XML format and published in Jenkins using the JUnit reporting step.

### 8.4 Debug Branch

This stage prints the `BRANCH_NAME` environment variable to the Jenkins console log for debugging purposes.

It does not enforce a branch-specific deployment condition.

### 8.5 Build Docker Image

Jenkins builds the Docker image using the Dockerfile in the repository.

The configured image name is:

```text
egamor/jenkins-flask-app:3
```

The build log is archived as a Jenkins build artifact.

### 8.6 Push Docker Image

Jenkins authenticates with Docker Hub using credentials stored in Jenkins Credentials Manager.

The pipeline publishes two image tags:

```text
egamor/jenkins-flask-app:3
egamor/jenkins-flask-app:latest
```

Docker Hub credentials are accessed through Jenkins' `withCredentials` mechanism rather than being hardcoded into the pipeline.

The push log is archived as a Jenkins build artifact.

### 8.7 Deploy to AWS EC2

After publishing the image, Jenkins connects to the configured EC2 host using SSH.

The deployment process performs the following operations:

1. Pulls the latest Docker image from Docker Hub.
2. Stops the existing container named `flask-app`, if present.
3. Removes the existing container, if present.
4. Starts a new container using the latest image.

The application container is started with the following port mapping:

```bash
docker run -d \
  --name flask-app \
  -p 5000:5000 \
  e gamor/jenkins-flask-app:latest
```

**Note:** The actual image name is `egamor/jenkins-flask-app:latest`.

The EC2 deployment target is configurable through the Jenkins pipeline parameter `ec2_host`.

## 9. GitHub Webhook Integration

GitHub webhooks are used to trigger Jenkins automatically whenever changes are pushed to the repository.

### Webhook Configuration

The Jenkins server runs locally and is not directly accessible from the public internet.

To enable GitHub to communicate with Jenkins, an ngrok HTTPS tunnel is used.

The tunnel forwards external HTTPS requests to the local Jenkins service running on port `8080`.

Example:

```bash
ngrok http 8080
```

ngrok provides a public HTTPS forwarding address.

This address is configured in the GitHub repository under:

**Settings → Webhooks → Add webhook**

The webhook configuration uses:

- **Payload URL:** `<NGROK-HTTPS-URL>/github-webhook/`
- **Content type:** `application/json`
- **Events:** Push events

When a developer pushes changes, GitHub sends a webhook request through ngrok to Jenkins, triggering the pipeline.

**Important:** The ngrok URL may change when the tunnel is restarted, depending on the ngrok plan and configuration. If it changes, the GitHub webhook URL must be updated.

## 10. Deployment to AWS EC2

The application is deployed to an AWS EC2 instance running Docker.

Jenkins connects to the instance using SSH and executes the deployment commands remotely.

### Deployment Requirements

The EC2 instance requires:

- A running Linux operating system.
- Docker installed and available to the SSH user.
- SSH access enabled.
- A security group allowing SSH traffic from the Jenkins host's public IP or network path.
- Inbound access to application port `5000` from the intended clients.

### SSH Authentication

The EC2 SSH private key is stored securely in Jenkins Credentials Manager.

The pipeline references the credential using the ID:

```text
server-ssh-key
```

The Jenkins SSH Agent plugin makes the key available during the deployment stage.

### Container Deployment

The remote deployment commands pull the latest image and replace the running container.

```bash
docker pull egamor/jenkins-flask-app:latest

docker stop flask-app || true
docker rm flask-app || true

docker run -d \
  --name flask-app \
  -p 5000:5000 \
  egamor/jenkins-flask-app:latest
```

The Flask application is then available through the EC2 public address on port `5000`, provided the application listens on `0.0.0.0` and the EC2 security group allows the traffic.

## 11. End-to-End Testing and Validation

The complete CI/CD workflow can be validated by introducing a change to the Flask application and pushing it to GitHub.

### Validation Steps

1. Modify the Flask application or its tests.
2. Commit and push the changes to GitHub.
3. Verify that GitHub successfully delivers the webhook.
4. Confirm that Jenkins starts a new pipeline execution.
5. Check the source checkout and Python environment setup stages.
6. Review the pytest results.
7. Verify that the Docker image is built successfully.
8. Check that the image is published to Docker Hub.
9. Confirm that Jenkins successfully connects to the EC2 instance.
10. Verify that the updated container is running.

### Verify the Container on EC2

Connect to the EC2 instance and execute:

```bash
docker ps
```

To inspect the container logs:

```bash
docker logs flask-app
```

To verify the published image:

```bash
docker images
```

### Application Access

Open the following address in a browser:

```text
http://<EC2-PUBLIC-IP>:5000
```

A successful response confirms that the Flask application is accessible through the deployed Docker container.

## 12. Security Considerations

The project uses several mechanisms to manage access and credentials:

- Docker Hub credentials are stored in Jenkins Credentials Manager.
- The EC2 SSH private key is stored as a Jenkins SSH credential.
- The pipeline uses credential bindings instead of hardcoding registry passwords.
- The EC2 security group controls inbound network access.

The current implementation is a hands-on demonstration. Additional hardening would be recommended before using this architecture in production.

In particular:

- Restrict SSH access to trusted source IP addresses.
- Verify SSH host keys instead of disabling host-key checking.
- Use a dedicated deployment user with minimum required permissions.
- Avoid exposing application ports publicly unless required.
- Use unique image tags for traceable deployments.
- Configure the pipeline to fail when automated tests fail.
- Avoid retaining unnecessary registry credentials on the Jenkins agent.

## 13. Skills Demonstrated

This project demonstrates practical experience with:

- Jenkins installation and pipeline configuration.
- CI/CD automation using Jenkins Declarative Pipelines.
- GitHub repository integration and webhooks.
- Secure credential management in Jenkins.
- Python virtual environments and dependency management.
- Automated testing using pytest.
- Docker image creation and container management.
- Docker Hub authentication and image publishing.
- AWS EC2 provisioning and remote administration.
- SSH-based application deployment.
- Linux command-line operations.
- Troubleshooting CI/CD and deployment workflows.

## 14. Future Improvements

The current implementation provides a working foundation for automated application delivery. Several improvements could make the pipeline more robust and production-ready.

| Area | Potential Improvement |
|---|---|
| Jenkins | Run Jenkins on a dedicated cloud-hosted server |
| Testing | Fail the pipeline automatically when tests fail |
| Docker | Use dynamic image tags based on Jenkins build numbers |
| Security | Replace disabled SSH host-key checking with verified host keys |
| Deployment | Replace SSH-based deployment with AWS Systems Manager |
| Availability | Introduce health checks and deployment rollback |
| Deployment Strategy | Implement blue-green or rolling deployments |
| Infrastructure | Provision AWS resources using Terraform |
| Monitoring | Integrate application and infrastructure monitoring |

## 15. Detailed Project Report

For a more detailed explanation of the implementation, configuration, and troubleshooting process, see:

[Project Report – Jenkins CI/CD](docs/Project_Report.md)

---

**Project:** Automated CI/CD for a Python Flask Application  
**CI/CD Platform:** Jenkins  
**Container Registry:** Docker Hub  
**Deployment Platform:** Amazon EC2
