# MCP Platform — Cloud-Native AI Microservices on AWS EKS (GitOps + IRSA + LLM Integration)

## 🚀 Overview
MCP Platform is a **production-grade cloud-native AI microservices system** deployed on **AWS EKS** using **GitOps (Argo CD)**, **secure IAM access via IRSA**, and **automated TLS with cert-manager**.

This project demonstrates **end-to-end platform engineering**, combining:
- Kubernetes + GitOps
- Cloud security (IRSA, IAM, JWT)
- AI/LLM integration (OpenAI GPT models)
- Microservices architecture
- Observability and scalability

---

## 👨‍💻 My Contributions
- Worked on deploying a **10-service AI microservices platform** on Kubernetes
- Implemented **ArgoCD GitOps workflow with sync-wave deployments**
- Configured **AWS EKS + RDS integration**
- Understood and applied **IRSA (IAM Roles for Service Accounts)** for secure AWS access
- Worked with **Kubernetes manifests, ingress, services, and overlays**
- Configure Claude Desktop or the MCP client to use the MCP server
- Validated **end-to-end service connectivity and API routing**
- Tested deployments, debugged issues, and verified platform health

---

## 🧠 Key Features

### ☁️ Cloud & Infrastructure
- AWS EKS (Kubernetes)
- AWS RDS (PostgreSQL)
- Containerized microservices

### ⚙️ GitOps
- ArgoCD deployment with **7-wave sync strategy**
- Self-healing and declarative deployments

### 🔐 Security
- IRSA (no hardcoded AWS credentials)
- JWT-based authentication
- HTTPS via cert-manager + Let’s Encrypt

### 🤖 AI/LLM Integration
- OpenAI GPT-4o / GPT-4o-mini
- Tool-calling AI agent
- AI recommendation engine

### 📊 Observability
- Prometheus-compatible monitoring
- Health checks on all services
- Alert rules (CPU, memory, downtime)

### 📈 Scalability
- Horizontal Pod Autoscaling (HPA)
- Multi-environment deployment (EKS + MicroK8s)
---

## 🧩 MCP Local Server Setup

This project also requires a local MCP server for Claude/Desktop or another MCP-compatible client to interact with platform tools.

### Purpose
The local MCP server exposes tools and capabilities that allow the AI assistant or client to communicate with platform services in a structured way.

### High-Level Setup
1. Install the MCP server dependencies
2. Start the local MCP server on your machine
3. Configure the MCP client (such as Claude Desktop) to point to the local server
4. Confirm the tools are visible and callable from the client
5. Verify end-to-end integration with the deployed platform services

### Verification
- MCP server starts without errors
- Claude/Desktop detects the configured MCP server
- Tools are listed successfully
- Tool calls reach the expected backend services

---

## 🏗️ Architecture

Internet
│
▼ HTTPS (cert-manager + Let’s Encrypt)
[ Nginx Ingress ]
│
├── /          → Frontend (React)
└── /api/*     → MCP API Gateway
│
┌─────────────┼────────────────────┐
│             │                    │
auth-service  model-service       ai-assistant
user-service  recommendation     payment-service
engine             product-service
mcp-control-plane
└─────────────────────┘
│
AWS EKS + RDS

---

## 🧩 Microservices Overview

| Service | Purpose |
|--------|--------|
| API Gateway | Routes traffic to services |
| Auth Service | Login, JWT authentication |
| Model Service | OpenAI inference wrapper |
| AI Assistant | Tool-calling intelligent agent |
| Recommendation Engine | AI-based suggestions |
| Product Service | Product catalog |
| User Service | User profile management |
| Payment Service | Payment simulation |
| Control Plane | Cluster observability + AWS API |
| Frontend | React UI |

---

## 🔐 IRSA (Key Highlight)

IRSA allows Kubernetes pods to securely access AWS APIs without static credentials.

### Flow:
1. Pod → ServiceAccount  
2. ServiceAccount → IAM Role  
3. Token → AWS STS  
4. Temporary credentials generated  

✅ No secrets stored in code  
✅ Least-privilege access  
✅ Auto-rotation of credentials  

---

## 📁 Project Structure

mcp-project/
├── gitops/                # ArgoCD GitOps configs
├── services/              # Microservices source code
├── monitoring/            # Prometheus rules
├── helm/                  # Helm charts
├── infrastructure/        # Terraform (placeholder)
└── k8s/                   # Legacy manifests


---

## ⚙️ Deployment (High-Level)

### Prerequisites
- AWS CLI
- kubectl
- Helm
- ArgoCD

### Steps
1. Create EKS cluster (with OIDC)
2. Configure IRSA (IAM Role + Policy)
3. Install ArgoCD
4. Install ingress-nginx
5. Install cert-manager
6. Create secrets
7. Deploy using ArgoCD
8. Configure Claude Desktop or the MCP client to use the MCP server

---

## ✅ Verification

- All pods are running in `mcp-platform`
- Frontend accessible via HTTPS
- API endpoints return `200`
- IRSA works (control-plane can call AWS APIs)
- TLS certificate issued successfully

---

## 📌 Final Note

This project reflects my **hands-on experience in DevOps, SRE, and AI platform engineering**, combining real-world tools and production-level architecture patterns.
