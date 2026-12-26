# DevOps Capstone Project

## Project Overview

This project demonstrates an end-to-end DevOps CI/CD pipeline for a Java Spring Boot application.

The project automates source code checkout, Maven build, unit testing, code quality analysis, Docker image creation, and deployment on AWS EC2.

Prometheus and Grafana are used to monitor application performance and metrics.

## Technologies Used

- Git and GitHub
- Java 17
- Spring Boot
- Maven
- Jenkins
- SonarQube
- Docker
- Docker Hub
- AWS EC2
- Prometheus
- Grafana

## CI/CD Pipeline Workflow

The Jenkins pipeline automates the following stages:

1. **Checkout:** Pulls source code from GitHub.
2. **Maven Build:** Compiles the Spring Boot application.
3. **Unit Testing:** Executes unit tests using Maven.
4. **SonarQube Analysis:** Performs code quality analysis.
5. **Quality Gate:** Checks the SonarQube quality gate result.
6. **Docker Build:** Builds the Docker image.
7. **Docker Push:** Pushes the Docker image to Docker Hub.

## Deployment

The Docker image is deployed on an AWS EC2 instance.

Docker Hub Image:

`anuaadhi/devops-capstone:latest`

The Spring Boot application is accessible on port `8081`.

## Monitoring

Application monitoring is implemented using Prometheus and Grafana.

### Prometheus
- Collects application metrics from the Spring Boot Actuator endpoint.
- Scrapes metrics from the application EC2 instance.
- Monitors JVM, CPU, HTTP requests, and application performance.

Metrics endpoint:

`/actuator/prometheus`

### Grafana
Grafana is integrated with Prometheus as the data source.

The dashboard includes:
- Application CPU Usage
- JVM Heap Memory Usage
- HTTP Requests Per Second
- Application Uptime
- JVM Live Threads
- Application Disk Free Space
- Spring Boot Application Health Status

## Project Architecture of devops-capstone

The project follows an automated CI/CD workflow:

1. Developer pushes source code to GitHub.
2. GitHub webhook triggers Jenkins.
3. Jenkins builds the application using Maven.
4. SonarQube performs code quality analysis.
5. Jenkins builds the Docker image.
6. Docker image is pushed to Docker Hub.
7. AWS EC2 pulls and runs the Docker image.
8. Prometheus collects application metrics.
9. Grafana displays monitoring dashboards.

## Project Repository

GitHub: https://github.com/anu-shan/devops-capstone.git

Docker Hub: https://hub.docker.com/r/anuaadhi/devops-capstone

## Prerequisites

The following tools are required:

- Java 17
- Maven
- Git
- Jenkins
- Docker
- AWS EC2
- SonarQube
- Prometheus
- Grafana

## Deployment Instructions

1. Clone the GitHub repository:

   ```bash
   git clone https://github.com/anu-shan/devops-capstone.git
   ```

2. Navigate to the project directory:

   ```bash
   cd devops-capstone
   ```

3. Build the application:

   ```bash
   mvn clean package
   ```

4. Build the Docker image:

   ```bash
   docker build -t devops-capstone:latest .
   ```

5. Run the Docker container:

   ```bash
   docker run -d --name devops-capstone-container -p 8081:8080 devops-capstone:latest
   ```

## Application Endpoints

- Home: `/`
- Health: `/health`
- Actuator Health: `/actuator/health`
- Prometheus Metrics: `/actuator/prometheus`

## Project Outcome

This project successfully demonstrates an end-to-end DevOps implementation.

- Automated CI/CD pipeline using Jenkins.
- Code quality analysis using SonarQube.
- Docker image creation and publishing.
- Application deployment on AWS EC2.
- Application monitoring using Prometheus.
- Performance visualization using Grafana.

## Conclusion

The project demonstrates how DevOps tools can be integrated to automate software build, testing, code analysis, deployment, and monitoring.

## Author

DevOps Capstone Project