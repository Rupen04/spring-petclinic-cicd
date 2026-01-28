# End-to-End CI/CD DevOps Project (Jenkins + Kubernetes)

## Overview
This project demonstrates a complete CI/CD pipeline using Jenkins, Docker, Kubernetes, and monitoring tools.
A Spring Boot PetClinic application is used as a sample workload to showcase real-world DevOps practices.

## Tools & Technologies
- Jenkins (CI/CD automation)
- Maven
- SonarQube (code quality – non-blocking)
- Docker & Docker Hub
- Kubernetes (Minikube)
- Prometheus & Grafana
- AWS EC2 (Jenkins controller & agent)

## CI Pipeline
- Source code checkout
- Maven build
- JAR verification
- SonarQube scan

## CD Pipeline
- Docker image build with immutable tagging
- Push image to Docker Hub
- Kubernetes deployment
- Rolling updates with rollback support

## Monitoring
- Node Exporter
- Prometheus
- Grafana dashboards for CPU, memory, disk, and network metrics
