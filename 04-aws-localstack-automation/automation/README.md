# ⚙️ AWS Cloud — Infrastructure & Lifecycle Automations

Collection of reusable Infrastructure-as-Code (IaC) bootstrap engines, LocalStack lifecycle hooks (`ready.d` / `shutdown.d`), and automated compliance auditing tools designed to eliminate manual setup and enforce AWS Well-Architected security baselines.

---

### 📂 Automation Index

| ID | Automation | Core Capabilities | Stack & Architecture | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Core IAM Setup & Lifecycle Engine](./core-iam-setup) | Zero-touch IAM user/group/role provisioning on container startup (`ready.d`), temporary role assumption baseline (`sts:AssumeRole`), and automated Credential Report / Access Advisor extraction on teardown (`shutdown.d`) | Docker Compose, LocalStack Hooks, AWS CLI v2, Bash | Active |
| **02** | *Baseline Network & Storage Bootstrap* | Modular `ready.d` hooks for automated VPC, subnet, Security Group, and S3 state bucket initialization across multi-service labs | LocalStack Hooks, AWS CLI v2, Bash | 🚧 Planned |

---

### 🛠️ Engineering Standards

* **Ephemeral-Safe State:** Because LocalStack Community stores state in volatile RAM, startup hooks reconstruct the full identity and policy baseline deterministically on every boot.
* **Credential Hygiene:** Runtime secrets and generated access keys are isolated inside Git-ignored `output/` directories and never hardcoded in scripts.
* **Automated Compliance:** Teardown hooks extract machine-readable audit telemetry (CSV/JSON) prior to container shutdown to verify least-privilege adherence.
