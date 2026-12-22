# Spring Boot – Docker – CI/CD Pipeline

## Project Overview

This project demonstrates the implementation of a CI/CD pipeline for a Spring Boot application using GitHub Actions, Maven, SonarQube, and Docker.

The objective is to automate the build, testing, code quality analysis, Docker image creation, and publication to Docker Hub.

## Technologies Used

- **Java 17** – Application development
- **Spring Boot** – Backend framework
- **Maven** – Dependency management and build automation
- **JUnit** – Unit testing
- **SonarQube** – Code quality analysis
- **Docker** – Application containerization
- **Docker Hub** – Docker image registry
- **GitHub Actions** – CI/CD automation

## CI/CD Pipeline Architecture

The pipeline consists of four main jobs:

### 1. Build and Test
- Checkout the source code.
- Configure Java 17.
- Compile the Spring Boot application.
- Execute unit tests using Maven.

### 2. SonarQube Analysis
- Execute code quality analysis.
- Detect bugs, vulnerabilities, and code smells.
- Verify the Quality Gate.
- Stop the pipeline if the Quality Gate fails.

### 3. Docker Image Build
- Configure Docker Buildx.
- Build the Docker image.
- Generate two image tags:
  - `myapp:latest`
  - `myapp:<commit-sha>`

### 4. Push to Docker Hub
- Authenticate with Docker Hub.
- Build and publish the Docker image.
- Push two tags:
  - `username/myapp:latest`
  - `username/myapp:<commit-sha>`

This job runs only when code is pushed to the `main` branch.

## Pipeline Execution Flow

```text
       GitHub Push
            |
            v
     Build and Test
            |
            v
      SonarQube
      Quality Gate
            |
            v
     Docker Build
            |
            v
      Docker Hub
       Push Image
```

Each stage depends on the successful completion of the previous required stages.

## GitHub Secrets Configuration

The following secrets must be configured in:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret | Description |
|---|---|
| `SONAR_TOKEN` | SonarQube authentication token |
| `SONAR_HOST_URL` | SonarQube server URL |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token or password |

## Local Requirements

- Java JDK 17
- Maven
- Docker Desktop
- Git
- A SonarQube server
- A configured GitHub self-hosted runner for the SonarQube job

## Running the Application Locally

Compile the project:

```bash
mvn clean compile
```

Run unit tests:

```bash
mvn test
```

Build the application:

```bash
mvn clean package
```

Build the Docker image:

```bash
docker build -t myapp:latest .
```

Run the Docker container:

```bash
docker run -p 8080:8080 myapp:latest
```

Access the application:

```text
http://localhost:8080
```

## Expected Results

- Successful Maven compilation.
- Passing unit tests.
- Successful SonarQube analysis and Quality Gate.
- Successful Docker image creation.
- Successful publication of Docker images to Docker Hub.

If the SonarQube Quality Gate fails, the Docker build and publication jobs are skipped.

## Learning Objectives

Through this lab, the following concepts are demonstrated:

- Continuous Integration (CI).
- Continuous Delivery and Deployment (CD).
- Automated testing.
- Static code analysis.
- Quality Gate validation.
- Docker image creation and publication.
- GitHub Actions workflow orchestration.
- Secure management of CI/CD secrets.

