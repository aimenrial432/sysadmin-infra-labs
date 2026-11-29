# ☁️ AWS Cloud Architecture — Hands-On Labs

Collection of reproducible cloud engineering laboratories executed on a local **LocalStack** environment, focused on AWS core services, network perimeter isolation, compute provisioning, and least-privilege IAM role consumption.

All laboratories in this directory run on top of the shared local runtime provisioned by `../automation/core-iam-setup` (`http://localhost:4566`).

---

### 📂 Laboratory Index

| ID | Laboratory | Key Objectives | AWS Services & Tools | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [EC2 Compute & Networking Simulation](./01-ec2-simulation) | Provision virtual compute instances, configure custom VPC/Security Groups, inject SSH key pairs, and bootstrap web services via User Data | EC2, VPC, Security Groups, AWS CLI v2, LocalStack | In Progress |
| **02** | *S3 Storage, Versioning & Bucket Policies* | Enforce bucket-level access policies, server-side encryption, lifecycle rules, and cross-role access validation | S3, IAM Policies, AWS CLI v2, LocalStack | 🚧 Planned |

---

### 🛠️ Lab Prerequisites & Standards

* **Shared Core Runtime:** Start the base LocalStack container from `../automation/core-iam-setup` before running any lab scenario so IAM identities and roles are active.
* **Least-Privilege Testing:** Laboratories validate permissions using both administrative (`aimenrial432`) and unprivileged role-assuming (`aws_test`) CLI profiles.
* **Infrastructure as CLI:** All resources are deployed, inspected, and torn down declaratively via AWS CLI v2 commands without manual console clicks.
