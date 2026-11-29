# 🛡️ Automation 05-A: Log Sentinel (Streaming SSH Triage Engine)

[![CI - Test Suite](https://github.com/aimenrial432/sysadmin-infra-labs/actions/workflows/ci-log-sentinel.yml/badge.svg)](https://github.com/aimenrial432/sysadmin-infra-labs/actions/workflows/ci-log-sentinel.yml)
![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-blue?logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Streaming%20Generators-success)

Lightweight, zero-dependency Python CLI utility designed for defensive log triage and brute-force detection on Linux authentication logs (`/var/log/auth.log`).

Built around chained Python generators (`yield`) to process multi-gigabyte log files with constant memory overhead (`O(1)` file buffering), validated via an automated `pytest` suite in GitHub Actions.

---

## 🏗️ Architecture

```text
01-log-sentinel/
├── security/
│   └── log_sentinel/        # Streaming SSH authentication log analyzer package
├── sample_data/             # Sanitized log fixtures for local testing & CI
├── tests/
│   └── security/            # Unit tests for streaming & detection logic
└── pyproject.toml           # Pytest and package configuration
```

### Lazy Processing Pipeline
* **Stream & Parse (`stream_lines` -> `parse_ssh_events`):** Reads log lines lazily without loading the entire file into RAM and extracts failed authentication attempts (`Failed password`, `Invalid user`).
* **Threshold Detection (`detect_bruteforce`):** Aggregates failed attempts per source IP, deduplicates targeted usernames, and automatically escalates alert severity to `CRITICAL` whenever `root` is targeted.
* **Structured Reporting:** Outputs clean terminal summaries alongside ANSI-free JSON reports ready for SIEM ingestion or automated incident response.

---

## ⚙️ Usage

From the `01-log-sentinel/` directory:

```bash
python -m security.log_sentinel.main \
  -f sample_data/auth_sample.log \
  -t 5 \
  -o reports/sentinel_report.json
```

---

## 🧪 Running Tests

```bash
pytest -v
```
