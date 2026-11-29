# 🖥️ SysAdmin, Cloud & Security Infrastructure Labs

Hands-on laboratory repository, technical *runbooks*, and operational automation scripts focused on systems administration, networking, cloud architecture (AWS), and defensive cybersecurity across Linux, Windows, and containerized environments.

Each module is documented with a structured operational approach covering architecture, applied configuration, technical validation, and troubleshooting.

---

### 📂 Hands-On Infrastructure & Cloud Labs

| ID | Lab | Technologies | Domain | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [SSH Hardening, UFW & Automated Auditing](./01-linux-hardening-ssh-ufw/labs) | Linux, OpenSSH, UFW, Fail2Ban, Bash | Systems & Hardening | In Progress |
| **02** | VLAN Network Segmentation & Inter-VLAN Routing | Cisco IOS, VLANs, 802.1Q, DHCP, ACLs | Networking (CCNA) | 🚧 Coming Soon |
| **03** | Secure Deployment with Reverse Proxy & TLS/PKI | Docker, Nginx, OpenSSL / PKI, Linux | Infrastructure & Web | 📋 Planned |
| **04** | [AWS Cloud Simulation Labs (LocalStack)](./04-aws-localstack-automation/labs) | AWS CLI, EC2, LocalStack, Docker | Cloud Architecture | In Progress |
| **05** | [Blue Team Defensive Security Labs](./05-blueteam-security-labs/labs) | Linux, Log Analysis, Threat Detection | Defensive Security | 🚧 Coming Soon |

---

### ⚙️ Security & Cloud Automations

| ID | Automation | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **04-A** | [AWS Core IAM Setup](./04-aws-localstack-automation/automation/core-iam-setup) | Automated provisioning & auditing of IAM users, groups, and least-privilege policies via LocalStack init/shutdown hooks | AWS CLI, IAM, Docker Compose, Bash | Active |
| **05-A** | [Log Sentinel (SSH Triage Engine)](./05-blueteam-security-labs/automation/01-log-sentinel) | Streaming log triage engine using chained Python generators (`yield`) with $O(1)$ memory overhead, brute-force aggregation, and JSON reporting | Python, Generators (`yield`), `pytest`, JSON | Active |

---

### 🧰 Lab Environment
- **Hypervisor & Containers:** VMware Workstation Pro, Docker Engine & Docker Compose
- **Operating Systems:** Debian / Ubuntu Server, Arch (Archcraft) Linux, Windows Server
- **Cloud & Emulation:** LocalStack (AWS Cloud Emulator), AWS CLI v2, IAM, EC2
- **Networking, Security & Automation:** Cisco Packet Tracer, OpenSSH, UFW, Fail2Ban, Bash, Python (`pytest`)
