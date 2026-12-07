# AWS Cloud Deployment Report
## Multi-Tier Deployment of Flask Backend & Express Frontend on AWS
*(Single EC2, Separate EC2, and Docker via ECR/ECS/VPC)*

---

### Project & Submission Metadata
- **Candidate / Student Name:** `[EDIT HERE: e.g. John Doe / Your Name]`
- **GitHub Repository Link:** `[EDIT HERE: https://github.com/your-username/aws-flask-express-deployment]`
- **Primary Deployed URL:** `[EDIT HERE: http://<ec2-public-ip>:3000 or http://<alb-dns>:3000]`
- **AWS Region Used:** `us-east-1` (N. Virginia) *(or your selected region)*
- **Submission Date:** `[EDIT HERE: Date]`

---

## 1. Executive Summary & Architecture Overview

This project implements and evaluates the deployment of a full-stack web application across three distinct AWS cloud architectural patterns:
1. **Single Amazon EC2 Instance:** Monolithic virtual machine hosting both the Express.js frontend and Python Flask API backend.
2. **Separate Amazon EC2 Instances:** Decoupled multi-tier architecture isolating frontend presentation and backend compute within distinct security perimeters.
3. **Containerized Deployment (ECR, ECS & VPC):** Modern microservices architecture utilizing Docker containers, Amazon Elastic Container Registry (ECR), and Amazon Elastic Container Service (ECS Fargate) running inside an Amazon VPC.

### Comparative Architectural Analysis

| Architecture Mode | Compute Specification | Networking & Security | Advantages / Trade-offs |
| :--- | :--- | :--- | :--- |
| **Task 1: Single EC2** | 1x `t2.micro` / `t3.micro` (Ubuntu 22.04 LTS) | Ports 22 (SSH), 3000 (UI), 5000 (API) open to web | Simplest configuration; single point of failure; resource contention. |
| **Task 2: Separate EC2s** | 2x `t2.micro` / `t3.micro` (Frontend & Backend) | Frontend SG: 3000 public. Backend SG: 5000 restricted to Frontend SG. | Tier isolation; independent scaling; requires internal IP configuration. |
| **Task 3: Docker ECS/ECR** | AWS ECS Fargate (Serverless Containers) | VPC Subnets, Task Definition networking, ECR repository | Declarative configuration; zero OS patching; production standard. |

---

## 2. Task 1: Single Amazon EC2 Instance Deployment

### 2.1 Implementation Procedure & Commands
Both services run concurrently on a single Ubuntu instance managed via `PM2`.

```bash
# 1. Update OS packages
sudo apt update && sudo apt upgrade -y

# 2. Install Python 3, pip, and virtual environment tools
sudo apt install -y python3 python3-pip python3-venv

# 3. Install Node.js (v18+) and PM2 process manager
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2

# 4. Clone source code
git clone <YOUR_GITHUB_REPO_URL>
cd <REPO_FOLDER>

# 5. Configure & launch Flask Backend with Gunicorn
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pm2 start "gunicorn --bind 0.0.0.0:5000 app:app" --name "flask-backend"

# 6. Configure & launch Express Frontend
cd ../frontend
npm install
export PORT=3000
export BACKEND_URL=http://localhost:5000
pm2 start server.js --name "express-frontend" -- --port 3000

# 7. Persist PM2 processes across reboots
pm2 save
pm2 startup
pm2 status
```

### 2.2 Security Group Rules
- **SSH (22):** Inbound from administrator IP (`My IP`).
- **Express UI (3000):** Inbound Custom TCP from `0.0.0.0/0`.
- **Flask API (5000):** Inbound Custom TCP from `0.0.0.0/0`.

> **[SCREENSHOT 1: EC2 Instance & Inbound Security Group Rules]**
> *(Insert screenshot showing AWS EC2 console with instance state 'Running', Public IPv4, and Security Group rules).*

> **[SCREENSHOT 2: Terminal PM2 Status Table]**
> *(Insert screenshot of terminal executing `pm2 status` showing both `flask-backend` and `express-frontend` in `online` state).*

> **[SCREENSHOT 3: Live Application in Web Browser]**
> *(Insert screenshot of browser loading `http://<EC2-PUBLIC-IP>:3000` showing "Connected" backend status and items list).*

---

## 3. Task 2: Separate Amazon EC2 Instances Deployment

### 3.1 Tier Decoupling & Networking Configuration
- **Instance 1 (Backend EC2):** Hosts Flask API on port 5000.
  - Security Group (`backend-sg`): Port 22 (SSH) from admin IP; Port 5000 Custom TCP restricted to `frontend-sg` Security Group ID (or Frontend Private IP).
- **Instance 2 (Frontend EC2):** Hosts Express on port 3000.
  - Security Group (`frontend-sg`): Port 22 (SSH) from admin IP; Port 3000 Custom TCP from `0.0.0.0/0`.

### 3.2 Backend Server Deployment Commands
```bash
# Connect to Backend Instance
ssh -i "your-key.pem" ubuntu@<BACKEND-PUBLIC-IP>

sudo apt update && sudo apt install -y python3 python3-pip python3-venv git
git clone <YOUR_GITHUB_REPO_URL>
cd <REPO_FOLDER>/backend

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

sudo npm install -g pm2
pm2 start "gunicorn --bind 0.0.0.0:5000 app:app" --name "flask-backend"
pm2 save
pm2 status
```

### 3.3 Frontend Server Deployment Commands
```bash
# Connect to Frontend Instance
ssh -i "your-key.pem" ubuntu@<FRONTEND-PUBLIC-IP>

sudo apt update
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs git
sudo npm install -g pm2

git clone <YOUR_GITHUB_REPO_URL>
cd <REPO_FOLDER>/frontend
npm install

# Connect Express to Backend Private IP (or Public IP)
export PORT=3000
export BACKEND_URL=http://<BACKEND-PRIVATE-IP>:5000

pm2 start server.js --name "express-frontend" -- --port 3000
pm2 save
pm2 status
```

> **[SCREENSHOT 4: AWS EC2 Management Console - Two Separate Running Instances]**
> *(Insert screenshot showing both 'Backend-Server' and 'Frontend-Server' running concurrently).*

> **[SCREENSHOT 5: Backend Security Group Inbound Rule]**
> *(Insert screenshot showing Port 5000 inbound source locked down to the frontend security group ID).*

> **[SCREENSHOT 6: Frontend Interface Showing Cross-Instance Connectivity]**
> *(Insert screenshot of web browser at `http://<FRONTEND-PUBLIC-IP>:3000` showing active connection and data exchange with the remote backend IP).*

---

## 4. Task 3: Containerized Deployment Using AWS ECR, ECS & VPC

### 4.1 Containerization & Registry Push
Both applications were containerized via multi-stage/optimized Dockerfiles and pushed to Amazon ECR.

```bash
# 1. Log in Docker to AWS ECR
aws ecr get-login-password --region <AWS_REGION> | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com

# 2. Create ECR Repositories
aws ecr create-repository --repository-name flask-backend --region <AWS_REGION>
aws ecr create-repository --repository-name express-frontend --region <AWS_REGION>

# 3. Build, Tag, and Push Backend Image
cd backend
docker build -t flask-backend:latest .
docker tag flask-backend:latest <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/flask-backend:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/flask-backend:latest

# 4. Build, Tag, and Push Frontend Image
cd ../frontend
docker build -t express-frontend:latest .
docker tag express-frontend:latest <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/express-frontend:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/express-frontend:latest
```

### 4.2 ECS Task Definition & VPC Service Setup
1. **ECS Cluster:** Provisioned `app-cluster` using AWS Fargate serverless infrastructure.
2. **Task Definition:** Created task `fullstack-task` allocating 0.5 vCPU and 1 GB memory:
   - Container `flask-backend`: ECR image URI, Port 5000.
   - Container `express-frontend`: ECR image URI, Port 3000, Environment variable `BACKEND_URL=http://localhost:5000`.
3. **VPC Networking:** Deployed task in default VPC with public subnet mapping and public IP enabled.
4. **Security Group:** Allowed inbound TCP on ports 3000 and 5000.

> **[SCREENSHOT 7: Amazon ECR Repositories with Pushed Images]**
> *(Insert screenshot showing both ECR repositories with image tags 'latest' and image digest hashes).*

> **[SCREENSHOT 8: ECS Task Definition Details]**
> *(Insert screenshot of ECS Task Definition showing container definitions, port mappings, and resource allocations).*

> **[SCREENSHOT 9: Amazon ECS Cluster Tasks & Network Interface]**
> *(Insert screenshot showing the running task with 'RUNNING' status, allocated Public IP, and VPC details).*

> **[SCREENSHOT 10: Deployed Containerized Application Live in Browser]**
> *(Insert screenshot of browser loading `http://<ECS-TASK-PUBLIC-IP>:3000` confirming container communication).*

---

## 5. Cost Optimization & Resource Teardown

To prevent billing beyond AWS Free Tier allocations:
- **EC2 Instances:** Stopped immediately after testing and taking screenshots (`aws ec2 stop-instances`).
- **ECS Tasks & Services:** Task count set to 0 and ECS service removed.
- **ECR Images:** Repositories deleted or kept under 500 MB.
- **Elastic IPs & ALBs:** Verified no unused Elastic IPs or idle Load Balancers remained active.
