# 🛡️ Linux Server Hardening & System Security

Modular collection of hands-on Linux hardening laboratories, Standard Operating Procedures (SOPs), and system security automation scripts focused on perimeter defense, access control, service bastioning, and compliance auditing.

---

### 📂 Hands-On Labs (`/labs`)

| ID | Lab | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [SSH Hardening, UFW & Fail2Ban](./labs/01-ssh-ufw-hardening) | Baseline hardening for Ubuntu Server: Ed25519 key enforcement, non-standard SSH port, UFW perimeter firewall, Fail2Ban brute-force mitigation, and automated patching | Ubuntu Server, OpenSSH, UFW, Fail2Ban, Bash | Completed |

---

### ⚙️ Security & Hardening Automations (`/automations`)

| ID | Automation | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01-A** | *Planned Automation Suite* | Standalone compliance auditing, CIS baseline checks, and automated remediation scripts | Bash, Python, Linux | 🚧 Coming Soon |

---

### 🗂️ Module Structure

```text
01-linux-hardening-ssh-ufw/
├── README.md                  # Module index and overview
├── labs/                      # Reproducible SOP laboratories and hardened configs
│   └── 01-ssh-ufw-hardening/
└── automations/               # Standalone auditing & remediation tools (Planned)
