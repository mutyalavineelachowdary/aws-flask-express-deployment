# AWS Full-Stack Deployment Project (Flask + Express)

This project contains the complete source code and documentation for deploying a Python Flask API backend and Node.js Express frontend across three AWS configurations:
1. **Task 1:** Single Amazon EC2 instance.
2. **Task 2:** Separate Amazon EC2 instances (multi-tier).
3. **Task 3:** Containerized deployment using AWS ECR, ECS (Fargate), and VPC.

## Directory Structure
```
AWS_YourName/
├── AWS_Deployment_Report.docx  # Editable Microsoft Word submission document
├── AWS_Deployment_Report.md    # Markdown version of submission documentation
├── README.md                   # Project overview & local test guide
├── docker-compose.yml          # Multi-container setup for local testing
├── backend/
│   ├── app.py                  # Flask REST API
│   ├── requirements.txt        # Python dependencies
│   └── Dockerfile              # Container image definition
└── frontend/
    ├── package.json            # Node.js dependencies
    ├── server.js               # Express application & backend proxy
    ├── Dockerfile              # Container image definition
    └── public/
        └── index.html          # Clean dashboard interface
```

## Quick Local Run (Docker Compose)
To test the entire stack locally prior to AWS deployment:
```bash
docker-compose up --build
```
Access the application at `http://localhost:3000`.

## Submission Instructions
1. Replace `YourName` in the folder and zip name with your actual name (e.g. `AWS_JohnDoe`).
2. Open `AWS_Deployment_Report.docx` (or `.md`), replace placeholders (`[EDIT HERE]`), and paste your AWS screenshots.
3. Push this code to your GitHub repository and insert your repo link.
4. Compress the folder into `AWS_YourName.zip` and submit.
