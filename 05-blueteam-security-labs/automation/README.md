# ⚙️ Blue Team — Defensive Security Automations

Collection of lightweight, dependency-minimal CLI utilities and automated detection engines designed for defensive security operations, log triage, and incident response workflows.

Each tool is engineered for low resource overhead, structured JSON/SIEM-ready reporting, and continuous validation via automated `pytest` suites.

---

### 📂 Automation Index

| ID | Tool | Core Capabilities | Stack & Architecture | CI Status | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [Log Sentinel (SSH Triage Engine)](./01-log-sentinel) | Constant-memory (`O(1)`) streaming authentication log parser, brute-force IP aggregation, `root` targeting escalation (`CRITICAL`), and ANSI-free JSON reporting | Python 3.12+, Chained Generators (`yield`), `pytest` | [![CI](https://github.com/aimenrial432/sysadmin-infra-labs/actions/workflows/ci-log-sentinel.yml/badge.svg)](https://github.com/aimenrial432/sysadmin-infra-labs/actions/workflows/ci-log-sentinel.yml) | Active |
| **02** | *Network & IOC Enrichment CLI* | Automated reputation lookups, suspicious connection filtering, and PCAP/socket telemetry parsing | Python, Socket/Packet Analysis, JSON | — | 🚧 Planned |

---

### 🛠️ Engineering Standards

* **Memory Efficiency:** Log and telemetry parsers rely on lazy evaluation and streaming generators (`yield`) rather than loading full datasets into RAM.
* **Automated Testing:** Every module includes isolated unit tests executed automatically on push via GitHub Actions (`.github/workflows/`).
* **Structured Output:** Tools decouple human-readable terminal alerts from clean, machine-parsable JSON exports for downstream correlation.
