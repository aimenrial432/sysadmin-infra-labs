# 🛡️ Linux Server Hardening — Hands-On Labs

Collection of reproducible Standard Operating Procedure (SOP) laboratories focused on securing Linux production environments, reducing attack surfaces, enforcing cryptographic access controls, and automating perimeter defense.

Each laboratory includes a full architectural breakdown, step-by-step configuration commands, hardened configuration templates, runtime validation scripts, and real-world troubleshooting runbooks.

---

### 📂 Laboratory Index

| ID | Laboratory | Key Objectives | Stack & Tools | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [SSH Hardening, UFW & Fail2Ban](./01-ssh-ufw-hardening) | Enforce Ed25519 key authentication, migrate SSH to a non-standard port, configure default-deny perimeter firewalling, deploy active brute-force banning, and automate runtime security auditing | Ubuntu Server 22.04, OpenSSH, UFW, Fail2Ban, `unattended-upgrades`, Bash | Completed |
| **02** | *Kernel Hardening & Mandatory Access Control* | Harden kernel parameters via `sysctl`, enforce AppArmor/SELinux profiles, and audit privileged binaries | Linux Kernel, `sysctl`, AppArmor, `auditd` | 🚧 Planned |

---

### 🛠️ Lab Standards & Methodology

* **Defense in Depth:** Security controls are layered across network filtering, service configuration, active intrusion response, and automated patch management.
* **Runtime Verification:** Configurations are validated both syntactically on disk (`sshd -t`) and in active memory (`sshd -T`, `ufw status verbose`, `fail2ban-client status`) via custom Bash auditing scripts.
* **Safe Administration:** All procedures include anti-lockout safeguards, isolated out-of-band console recovery steps, and modular drop-in files (`.d/`) to ensure upgrade resilience.
