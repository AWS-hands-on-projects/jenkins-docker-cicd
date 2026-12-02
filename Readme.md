
---

# **AUTOMATIC BUILDING, TESTING, AND DEPLOYMENT OF A MICROSERVICE-BASED APPLICATION USING JENKINS (CI/CD)**

## **Step 1: Project Structure**

Organize your project like this:

```
myapp/
│
├── app.py or main.py         # Flask or FastAPI entry point
├── requirements.txt          # Python dependencies
├── tests/                    # Automated test files
│   └── test_app.py
├── Dockerfile                # Container configuration
├── Jenkinsfile               # CI/CD pipeline definition
└── README.md
```

---

## **Step 2: Write a Dockerfile**

You only need **one Dockerfile**, which works for Flask or FastAPI by adjusting the CMD:
See 'Dockerfile'

> Tip: You can toggle CMD based on the framework you use.

---

## **Step 3: Write a Jenkinsfile**

This Jenkinsfile handles **build → test → Docker build → deploy**:

* See Jenkinsfile

---

## **Step 4: Key Points**

1. **Virtual Environment**

   * Keeps Python dependencies isolated:

     ```bash
     python3 -m venv venv
     . venv/bin/activate
     ```

2. **Testing**

   * Run tests with `pytest`
   * Save results for Jenkins UI: `--junitxml=test-results.xml`

3. **Docker Build & Push**
# Automated CI/CD Pipeline for a Python Flask Application Using Jenkins

## 1. Project Overview

This project implements an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins, GitHub, Docker Hub and Amazon EC2**.

The pipeline automates the application delivery lifecycle, from source code changes to deployment on an AWS EC2 instance.

Whenever a developer pushes changes to the GitHub repository, a GitHub webhook triggers Jenkins. Jenkins checks out the latest source code, prepares the Python environment, executes automated tests, builds a Docker image, publishes it to Docker Hub and deploys the updated application to an EC2 instance.

The project demonstrates how to integrate source control, automation, containerisation and AWS infrastructure to establish a repeatable application deployment workflow.

## 2. Business Scenario

A development team maintains a Python Flask application that requires regular updates and bug fixes.

Initially, application updates involve manual testing, packaging and deployment. This process is time-consuming and increases the risk of deployment errors.

The team wants to introduce an automated CI/CD solution that:

- Automatically detects source code changes.
- Executes automated tests before deployment.
- Packages the application into a Docker image.
- Publishes versioned images to a container registry.
- Deploys the updated application to AWS EC2.

Jenkins is introduced as the central automation server to coordinate these activities.

## 3. Project Objectives

The main objectives are:

- Implement a Jenkins Declarative Pipeline.
- Integrate GitHub with Jenkins using webhooks.
- Configure webhook connectivity to a locally hosted Jenkins server.
- Automate Python application testing using pytest.
- Build and publish Docker images to Docker Hub.
- Configure secure credential management in Jenkins.
- Automate remote deployment to Amazon EC2 using SSH.
- Validate the complete workflow through an end-to-end deployment test.

## 4. Architecture Overview

The solution consists of four main components:

- **GitHub:** Source code repository and webhook event source.
- **Jenkins:** CI/CD orchestration server running on a local Linux machine.
- **Docker Hub:** Container image registry.
- **AWS EC2:** Remote application hosting environment.

### 4.1 Architecture Diagram

```text
                    Developer
                        |
                        |
                     git push
                        |
                        v
                 GitHub Repository
                        |
                        |
                  Webhook Event
                        |
                        v
                 ngrok HTTPS Tunnel
                        |
                        |
                  Forward Request
                        |
                        v
                Jenkins (Local Linux)
                        |
              -----------------------
              |                     |
              v                     |
        Checkout Source             |
              |                     |
              v                     |
       Setup Python Environment     |
              |                     |
              v                     |
          Run pytest                |
              |                     |
              v                     |
        Build Docker Image          |
              |                     |
              v                     |
         Docker Hub                 |
              |                     |
              |                     |
              v                     |
       Published Image              |
              |                     |
              |                     |
              v                     |
          AWS EC2 <-----------------|
              |
              | SSH Deployment
              |
              v
       Pull Docker Image
              |
              v
       Stop Old Container
              |
              v
       Start New Container
              |
              v
       Flask Application
              |
              |
         Port 5000
```

### 4.2 Application Deployment Flow

1. A developer pushes application changes to GitHub.
2. GitHub sends a webhook event to the Jenkins public ngrok endpoint.
3. ngrok forwards the HTTPS request to the locally running Jenkins server.
4. Jenkins checks out the latest repository revision.
5. The pipeline prepares the Python environment and installs dependencies.
6. Automated tests are executed using pytest.
7. Jenkins builds the Docker image.
8. The image is published to Docker Hub using versioned and `latest` tags.
9. Jenkins connects to the AWS EC2 instance using SSH.
10. EC2 pulls the updated image and replaces the running application container.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Application development |
| Flask | Python web application framework |
| pytest | Automated application testing |
| Git | Version control |
| GitHub | Source code hosting and webhook integration |
| Jenkins | CI/CD automation |
| ngrok | Public HTTPS tunnel to local Jenkins |
| Docker | Application containerisation |
| Docker Hub | Container image registry |
| AWS EC2 | Remote application hosting |
| SSH | Secure remote deployment |
| Linux | Jenkins and application execution environments |

## 6. Repository Structure

```text
jenkins-docker-cicd/
│
├── app/
│   └── app.py                  # Flask application
│
├── tests/
│   └── test_app.py             # Automated application tests
│
├── docs/
│   └── Project_Report.md       # Detailed project documentation
│
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker image configuration
├── Jenkinsfile                 # Jenkins Declarative Pipeline
└── README.md                   # Project overview and setup
```

## 7. Application Containerisation

The Flask application is packaged into a Docker image using the official Python 3.11 Slim base image.

The Dockerfile:

- Defines the Python runtime environment.
- Installs the application dependencies.
- Copies the application source code.
- Exposes application port 5000.
- Starts the Flask application.

The resulting image is published to Docker Hub and deployed to the EC2 instance.

### 7.1 Build Docker Image

```bash
docker build -t egamor/jenkins-flask-app:3 .
```

### 7.2 Run Locally

```bash
docker run -d \
  --name flask-app \
  -p 5000:5000 \
  egamor/jenkins-flask-app:3
```

Verify the running container:

```bash
docker ps
```

## 8. Jenkins CI/CD Pipeline

The CI/CD workflow is defined in the `Jenkinsfile` using Jenkins Declarative Pipeline syntax.

### 8.1 Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves application source code from GitHub |
| Setup & Build | Creates a Python virtual environment and installs dependencies |
| Run Tests | Executes automated tests using pytest |
| Debug Branch | Displays the current branch information |
| Build Docker Image | Builds the application Docker image |
| Push Docker Image | Authenticates with Docker Hub and publishes the image |
| Deploy | Connects to EC2 using SSH and deploys the updated container |

### 8.2 Docker Image Versioning

The pipeline publishes two image tags:

- A version-specific tag to identify the application image.
- A `latest` tag to identify the most recently published image.

Example:

```text
egamor/jenkins-flask-app:3
egamor/jenkins-flask-app:latest
```

### 8.3 Jenkins Credentials

The following credentials are configured in Jenkins Credentials Manager:

| Credential ID | Purpose |
|---|---|
| `dockerhub-creds` | Docker Hub username and password |
| `server-ssh-key` | SSH private key for EC2 access |

Credentials are injected into pipeline execution using Jenkins credential management mechanisms rather than being hardcoded into the pipeline.

## 9. GitHub Webhook Integration

### 9.1 Networking Challenge

Jenkins was initially installed on a local Linux machine within a private network.

GitHub is a public cloud service and cannot directly send webhook requests to a Jenkins instance that is only accessible through a private IP address.

The challenge was to establish secure external connectivity without exposing the local Jenkins server directly to the internet.

### 9.2 Initial Attempt: Router Port Forwarding

Port forwarding was initially configured on the home router to forward incoming traffic to the Jenkins host.

However, Jenkins remained unreachable from the internet.

Further investigation indicated that the ISP restricted inbound connections on ports other than 80 and 443.

Reconfiguring Jenkins to use these ports was not selected because of potential conflicts with existing services and additional security considerations.

### 9.3 Final Solution: ngrok Tunnel

ngrok was introduced to establish a public HTTPS tunnel to the locally hosted Jenkins service.

Setup:

1. Register on the ngrok platform.
2. Obtain an authentication token.
3. Install ngrok on the local Linux machine.
4. Configure the authentication token.
5. Start the tunnel.

```bash
ngrok http 8080
```

ngrok generates a public HTTPS endpoint that forwards incoming requests to Jenkins on local port 8080.

### 9.4 GitHub Webhook Configuration

The generated ngrok HTTPS endpoint was configured as the GitHub webhook payload URL.

Example:

```text
https://<ngrok-id>.ngrok.io/github-webhook/
```

Webhook configuration:

| Setting | Value |
|---|---|
| Content type | application/json |
| Event | Push events |
| Payload URL | ngrok HTTPS endpoint |
| Endpoint | `/github-webhook/` |

**Note:** With a temporary ngrok URL, the tunnel must be restarted after a reboot, and the GitHub webhook URL must be updated if the endpoint changes.

### 9.5 Webhook Validation

The integration was tested by committing and pushing a change to GitHub.

```bash
git add .
git commit -m "test webhook"
git push origin master
```

Successful integration was verified through:

- GitHub webhook delivery logs.
- Jenkins build history.
- Jenkins pipeline execution logs.

## 10. Deployment to AWS EC2

The application is deployed to a remote Amazon EC2 instance running Linux.

Jenkins uses SSH authentication to execute deployment commands remotely.

### 10.1 SSH Authentication

An AWS EC2 SSH key pair was created for the instance.

The private key was stored securely in Jenkins Credentials Manager under the credential ID:

```text
server-ssh-key
```

The Jenkins SSH Agent plugin makes the private key available during the deployment stage.

### 10.2 Deployment Workflow

The deployment process consists of the following operations:

1. Establish an SSH connection to EC2.
2. Pull the latest Docker image from Docker Hub.
3. Stop the existing Flask container.
4. Remove the previous container.
5. Start a new container using the updated image.

Example deployment commands:

```bash
docker pull egamor/jenkins-flask-app:latest

docker stop flask-app || true

docker rm flask-app || true

docker run -d \
  --name flask-app \
  -p 5000:5000 \
  egamor/jenkins-flask-app:latest
```

The EC2 instance must have Docker installed and running.

The EC2 security group must also allow inbound traffic on the application port from the intended client networks.

## 11. End-to-End Testing and Validation

The complete CI/CD workflow was validated through a GitHub push event.

### 11.1 Test Procedure

1. Modify the Flask application or its test files.
2. Commit and push the changes to GitHub.
3. Verify that GitHub sends the webhook event.
4. Confirm that Jenkins automatically starts a new pipeline execution.
5. Verify successful dependency installation and automated testing.
6. Confirm that Jenkins builds and publishes the Docker image.
7. Verify that Jenkins connects to the EC2 instance and deploys the updated container.
8. Access the application through the EC2 public address.

### 11.2 Validation Commands

**Check the Docker container on EC2:**

```bash
docker ps -a
```

**Check container logs:**

```bash
docker logs flask-app
```

**Verify the application endpoint:**

```text
http://<EC2-PUBLIC-IP>:5000
```

### 11.3 Expected Results

| Component | Expected Result |
|---|---|
| GitHub webhook | Push event successfully delivered |
| Jenkins | Pipeline automatically triggered |
| Python environment | Dependencies installed |
| pytest | Automated tests executed |
| Docker build | Image successfully created |
| Docker Hub | Image successfully published |
| SSH deployment | EC2 connection established |
| EC2 container | Updated Flask container running |
| Application | Accessible through the EC2 public address |

## 12. Security Considerations

The project implements several security-related practices:

- Jenkins credentials are stored in Credentials Manager.
- Docker Hub authentication uses `--password-stdin`.
- SSH private keys are managed through Jenkins credentials.
- The application is packaged in an isolated Docker container.
- GitHub communicates with Jenkins through an HTTPS tunnel.

For a production deployment, additional improvements are recommended:

- Enable SSH host key verification instead of disabling it.
- Restrict EC2 security group rules to trusted source IP addresses.
- Avoid exposing the Jenkins management interface publicly.
- Run the application container as a non-root user.
- Use AWS Systems Manager Session Manager instead of direct SSH where appropriate.
- Implement container health checks and deployment rollback procedures.

## 13. Skills Demonstrated

This project demonstrates practical experience in:

- Jenkins Declarative Pipeline development.
- Continuous Integration and Continuous Deployment.
- GitHub webhook integration.
- ngrok tunnelling for local development environments.
- Python application testing with pytest.
- Docker image creation and lifecycle management.
- Docker Hub image publishing.
- Jenkins credential management.
- SSH-based remote deployment.
- AWS EC2 provisioning and application hosting.
- End-to-end CI/CD workflow automation.

## 14. Future Improvements

Potential improvements to the current implementation include:

- Replace fixed Docker image tags with dynamic Jenkins build numbers.
- Restrict production deployment to the main branch.
- Prevent deployment when automated tests fail.
- Implement secure SSH host key verification.
- Introduce Docker image vulnerability scanning.
- Replace direct SSH deployment with AWS Systems Manager.
- Integrate Amazon Elastic Container Registry (ECR).
- Implement application health checks and deployment rollback.
- Explore blue-green or rolling deployment strategies.
- Move Jenkins from a local machine to a dedicated cloud-hosted environment.

## 15. Project Report

For additional implementation details, architecture decisions, configuration steps and validation evidence, see:

[Project Report](docs/Project_Report.md)

---

**Author:** Eric Gamor  
**Role:** AI / ML | DevOps | Cloud Engineer

**Project:** Automated CI/CD Pipeline Using Jenkins, Docker and AWS EC2
   * Build a Docker image for the app
   * Tag it with the build number for traceability
   * Push to Docker Hub only from the main branch

4. **Deploy**

   * Pull latest Docker image and restart container on server or orchestrator (Kubernetes, ECS, etc.)

---

## **Step 5: Best Practices**

* Archive test results with `junit` for historical reporting
* Use `archiveArtifacts` for Python build artifacts if needed
* Branch-based deploy ensures only main pushes trigger production
* Keep secrets (DockerHub credentials, API keys) in Jenkins credentials store

---

