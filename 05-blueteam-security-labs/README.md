# 🛡️ Blue Team & Defensive Security Labs

Modular defensive cybersecurity repository combining hands-on incident response & threat hunting laboratories (`labs/`) with lightweight, automated detection & log triage engines (`automation/`).

---

### 📂 Hands-On Defensive Labs (`/labs`)

| ID | Lab | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | *SSH Brute-Force Triage & Incident Simulation* | End-to-end attack simulation, authentication log extraction, IOC identification, and automated triage using Log Sentinel | Linux, OpenSSH, `/var/log/auth.log`, Python | 🚧 Coming Soon |

---

### ⚙️ Detection & Triage Automations (`/automation`)

| ID | Automation | Description | Technologies | Status |
| :--- | :--- | :--- | :--- | :--- |
| **05-A** | [Log Sentinel (Streaming SSH Triage Engine)](./automation/01-log-sentinel) | Constant-memory (`O(1)`) streaming authentication log analyzer built with chained Python generators (`yield`), brute-force aggregation, `root` escalation alerts, and JSON reporting | Python 3.12+, Generators (`yield`), `pytest`, GitHub Actions | Active |

---

### 🗂️ Module Structure

```text
05-blueteam-security-labs/
├── README.md                  # Module index and defensive security overview
├── automation/                # Reusable detection engines & triage CLI utilities
│   └── 01-log-sentinel/
└── labs/                      # Reproducible incident response & threat hunting labs
```
