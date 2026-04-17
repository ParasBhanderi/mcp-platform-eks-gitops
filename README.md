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

---

## ✅ Verification

- All pods are running in `mcp-platform`
- Frontend accessible via HTTPS
- API endpoints return `200`
- IRSA works (control-plane can call AWS APIs)
- TLS certificate issued successfully

---

## 📌 Resume Highlights

- Deployed **10-service AI microservices platform** on AWS EKS using GitOps  
- Implemented **IRSA for secure AWS access (no static credentials)**  
- Built **GitOps pipeline with ArgoCD (7-wave deployment strategy)**  
- Integrated **LLM-based AI services using OpenAI APIs**  
- Designed scalable system with **HPA, ingress routing, and observability**

---

## 🎯 Interview Explanation

> This was a guided project where I worked on implementing and understanding a production-grade cloud-native AI platform. I focused on Kubernetes deployment, GitOps workflows, AWS integration, and system architecture. I am continuing to extend it further with additional improvements.

---

## 🚀 Future Improvements

- Add CI/CD pipeline (GitHub Actions)
- Add Trivy security scanning
- Add Grafana dashboards
- Add Terraform for full infra automation
- Add load testing & performance metrics

---

## 📌 Final Note

This project reflects my **hands-on experience in DevOps, SRE, and AI platform engineering**, combining real-world tools and production-level architecture patterns.