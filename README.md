# cloudguard
Automated AWS Security &amp; FinOps engine: real-time Security Group auto-remediation &amp; idle EBS cleanup via Python (boto3), Lambda, EventBridge, SNS, Slack &amp; Terraform.
# 🛡️ CloudGuard — Event-Driven AWS Security Remediation & FinOps Engine

**CloudGuard** is an automated, serverless Cloud Security Posture Management (CSPM) and FinOps governance engine built on **AWS**. It detects and revokes high-risk Security Group exposures in real time, eliminates idle storage waste, and sends instant alerts to **Slack** and **Email (Amazon SNS)**—all provisioned via **Terraform** and validated through **GitHub Actions CI/CD**.

---

## 🏗️ Architecture Overview

```text
[Security Group Change] ──▶ [CloudTrail / EventBridge] ──▶ [Remediation Lambda (Python/boto3)]
                                                                 │
                                           ┌─────────────────────┴─────────────────────┐
                                           ▼                                           ▼
                                [Revoke 0.0.0.0/0 on 22/3389]          [SNS Email + Slack Alert]

[Scheduled Cron Rule]   ──▶ [EventBridge Scheduler]      ──▶ [FinOps Scanner Lambda (Python/boto3)]
                                                                 │
                                           ┌─────────────────────┴─────────────────────┐
                                           ▼                                           ▼
                                [Clean Unattached EBS / Idle EC2]      [SNS Email + Slack Report]
🛠️ Tech Stack
Cloud Provider: AWS (IAM, EC2, VPC Security Groups, EBS, Lambda, EventBridge, CloudTrail, SNS, CloudWatch, SSM Parameter Store)

Language & SDK: Python 3.12, boto3

Alerting & ChatOps: Amazon SNS (Email), Slack Incoming Webhooks

Infrastructure as Code (IaC): Terraform

Testing & CI/CD: pytest, moto (AWS service mocking), GitHub Actions (pytest + terraform plan)

🚀 Agile Sprint RoadmapSprintFocus AreaStatusKey DeliverablesSprint 1Security Foundation & IAM✅ CompletedRoot MFA, least-privilege IAM user, Zero-Spend Budget, vulnerable test SG (cloudguard-vulnerable-test-sg)Sprint 2Security Auto-Remediation🚧 Up NextEvent-driven Python Lambda (scoped IAM role) revoking 0.0.0.0/0 on Ports 22/3389 + Slack & SNS alertsSprint 3FinOps Cost-Cleanup📋 BacklogScheduled Lambda (separate scoped IAM role) scanning unattached EBS volumes (DRY_RUN mode) + Slack/SNS reportSprint 4IaC, Testing & CI/CD📋 BacklogTerraform modules, pytest + moto unit tests, GitHub Actions (pytest + terraform plan), timestamped demo📋 Engineering & Project Management WorkflowSprint Planning & Tracking: Managed via GitHub Projects (Kanban Board) (Backlog → In Progress → Done) with GitHub Issues structured as User Stories and explicit Acceptance Criteria.Branching & Version Control: Feature-branch workflow (sprint-1-iam-foundation, sprint-2-sg-remediation, sprint-3-finops-scanner, sprint-4-terraform-cicd) merged via Pull Requests.Quality Gates: Unit-tested with pytest and moto AWS mocks, verified with terraform plan in GitHub Actions CI on every push/PR, and validated via a live timestamped demo.🔐 Least-Privilege IAM ArchitectureEach Lambda function operates with its own dedicated, narrowly scoped IAM execution role rather than a shared administrative role:IAM RoleAttached ToScoped Permissionscloudguard-sg-remediator-rolesg_remediator Lambdaec2:DescribeSecurityGroups, ec2:RevokeSecurityGroupIngress, sns:Publish, ssm:GetParameter, CloudWatch Logscloudguard-finops-scanner-rolefinops_scanner Lambdaec2:DescribeVolumes, ec2:DeleteVolume, sns:Publish, ssm:GetParameter, CloudWatch LogsCost Governance: Built and tested under an AWS Zero-Spend Budget alert threshold using isolated, unattached test resources.⚙️ Configuration & Environment VariablesVariableUsed ByExample ValuePurposeSNS_TOPIC_ARNBoth Lambdasarn:aws:sns:ap-south-1:123456789012:cloudguard-alertsTarget Amazon SNS topic for email alertsSLACK_WEBHOOK_PARAMBoth Lambdas/cloudguard/slack-webhook-urlSSM Parameter Store (SecureString) path for Slack alertsTARGET_PORTSsg_remediator22,3389High-risk ingress ports blocked from 0.0.0.0/0DRY_RUNfinops_scannertrueWhen true, logs/reports idle EBS volumes without deleting them📂 Repository StructurePlaintextcloudguard/
├── lambdas/
│   ├── sg_remediator/        # Sprint 2: Real-time Security Group auto-remediation + Slack/SNS alerts
│   └── finops_scanner/       # Sprint 3: Scheduled unattached EBS cleanup (DRY_RUN supported)
├── terraform/                # Sprint 4: IaC for dedicated IAM roles, Lambdas, EventBridge & SNS
├── tests/                    # Sprint 4: Unit tests using pytest & moto AWS mocks
├── .github/workflows/        # Sprint 4: Automated CI pipeline (pytest + terraform plan)
└── requirements.txt          # Python dependencies (boto3, pytest, moto)
⚡ Prerequisites & Local SetupTools Required: AWS CLI v2, Python 3.12+, Terraform >= 1.6, GitAWS Credentials: IAM credentials configured locally (aws configure) with permissions to deploy IAM, Lambda, EventBridge, and SNS resources.Bash# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<Harshini988>/cloudguard.git
cd cloudguard

# 2. Create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Run unit tests locally using moto AWS mocks
pytest -v
🎥 Live Demo (Sprint 4 Deliverable)Scenario: Open TCP Port 22 (0.0.0.0/0) on cloudguard-vulnerable-test-sg → EventBridge triggers sg_remediator → rule automatically revoked within ~60 seconds with CloudWatch timestamps and instant Slack/SNS alert.Demo Recording: (Timestamped demo recording & Slack alert screenshot to be linked upon Sprint 4 completion)
