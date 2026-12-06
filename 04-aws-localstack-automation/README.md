# ☁️ AWS Cloud Architecture & LocalStack Automation

Modular cloud engineering block focused on local AWS infrastructure emulation using **Docker Compose** and **LocalStack**, combining automated lifecycle provisioning scripts (`automation/`) with hands-on architectural laboratories (`labs/`).

---

### 📂 Hands-On Cloud Labs (`/labs`)

| ID | Lab | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [EC2 Compute & Networking Simulation](./labs/01-ec2-simulation) | Provisioning virtual compute instances, custom VPC/Security Groups, key-pair injection, and web service bootstrapping in LocalStack | AWS CLI v2, EC2, VPC, Security Groups, LocalStack | ✅ Completed |

---

### ⚙️ Cloud Provisioning & IAM Automations (`/automation`)

| ID | Automation | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **04-A** | [Core IAM Lifecycle & Policy Engine](./automation/core-iam-setup) | Automated provisioning, auditing, and teardown of IAM users, groups, and least-privilege policies via LocalStack `ready.d` / `shutdown.d` lifecycle hooks | AWS CLI v2, IAM, Docker Compose, LocalStack, Bash | Active |

---

### 🗂️ Module Structure

```text
04-aws-localstack-automation/
├── README.md                  # Module index and architecture overview
├── automation/                # Reusable provisioning engines & lifecycle hooks
│   └── core-iam-setup/
└── labs/                      # Reproducible AWS architectural simulations
    └── 01-ec2-simulation/
