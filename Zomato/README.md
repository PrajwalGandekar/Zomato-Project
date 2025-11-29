# Zomato Clone - DevOps Deployment Project

A comprehensive DevOps project demonstrating the deployment and monitoring of a Zomato Clone application using modern cloud-native technologies and best practices.

## 📋 Project Overview

This project showcases a complete DevOps pipeline for deploying a Zomato Clone application across multiple environments using containerization, orchestration, and monitoring tools. The pipeline includes automated builds, security scanning, code quality checks, and production deployment.

## 🛠️ Technologies & Tools

| Category | Tools |
|----------|-------|
| **Source Control** | GitHub |
| **CI/CD Pipeline** | Jenkins |
| **Code Quality** | SonarQube, OWASP Dependency Check |
| **Containerization** | Docker, Docker Scout |
| **Container Registry** | Docker Hub |
| **Orchestration** | Kubernetes (EKS) |
| **Security Scanning** | Trivy |
| **GitOps** | ArgoCD |
| **Monitoring** | Prometheus |
| **Visualization** | Grafana |

## 🚀 Project Architecture

### Stage 1: Container Deployment
- Git checkout and code analysis
- Security and code quality scanning
- Docker image creation and registry push
- Container deployment with port mapping

### Stage 2: Kubernetes Deployment
- EKS cluster creation and configuration
- Node group setup with auto-scaling
- Application deployment via ArgoCD
- Service exposure and load balancing

### Stage 3: Monitoring & Observability
- Prometheus metrics collection
- Grafana dashboards for visualization
- Application and infrastructure monitoring
- Alert configuration and management

## 📁 Project Structure

```
Zomato/
├── Dockerfile              # Container image definition
├── jenkinsfile             # CI/CD pipeline configuration
├── package.json            # Node.js dependencies
├── public/                 # Static assets
├── src/                    # Application source code
├── Kubernetes/             # K8s manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── node-service.yaml
└── DevOps Project - Zomato - Kastro.txt  # Detailed setup guide
```

## 🔄 CI/CD Pipeline Flow

1. **Code Checkout** → Pull source from GitHub
2. **Code Analysis** → SonarQube analysis
3. **Dependency Scan** → OWASP vulnerability detection
4. **Security Scan** → Trivy file scanning
5. **Build** → Docker image creation
6. **Registry Push** → Push to Docker Hub
7. **Image Scan** → Docker Scout analysis
8. **Deployment** → Deploy to container/K8s
9. **Notifications** → Email build status

## 📦 Prerequisites

- AWS Account with EC2 and EKS access
- Docker and Docker Hub account
- kubectl and eksctl CLI tools
- Node.js and npm
- Jenkins server running on Ubuntu 24.04
- Docker, Trivy, and SonarQube installed

## 🎯 Key Features

- **Automated CI/CD Pipeline** - Fully automated build and deployment process
- **Security First** - Multiple layers of security scanning and analysis
- **High Availability** - Kubernetes-based orchestration with auto-scaling
- **Comprehensive Monitoring** - Real-time metrics and alerting
- **GitOps Workflow** - ArgoCD for declarative deployment
- **Production Ready** - Industry-standard tools and practices

## 📊 Monitoring & Observability

The project includes complete monitoring setup with:
- **Prometheus** - Metrics collection from application and infrastructure
- **Grafana** - Visual dashboards for monitoring
- **Node Exporter** - System-level metrics collection
- **Custom Alerts** - Configured alert rules for anomalies

## 🔐 Security Measures

- Source code analysis with SonarQube
- Dependency vulnerability scanning with OWASP
- Container image scanning with Trivy
- Docker Scout image analysis
- IAM roles and policies for AWS access
- Network security groups and VPC configuration

## 📝 Documentation

Refer to `DevOps Project - Zomato - Kastro.txt` for:
- Step-by-step installation instructions
- Jenkins pipeline configuration
- Kubernetes cluster setup
- Monitoring stack deployment
- Troubleshooting guide

## 💡 Learning Outcomes

This project demonstrates:
- End-to-end DevOps pipeline implementation
- Container orchestration with Kubernetes
- Monitoring and observability best practices
- Infrastructure as Code principles
- CI/CD automation and best practices
- Security scanning in DevOps workflows

