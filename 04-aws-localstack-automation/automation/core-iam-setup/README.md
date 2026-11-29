# ⚙️ Automation: AWS LocalStack Core Bootstrap & IAM Lifecycle Engine

Foundational Infrastructure-as-Code (IaC) and lifecycle automation engine for local AWS cloud emulation using **Docker Compose** and **LocalStack**. Leverages native *Lifecycle Hooks* (`ready.d` and `shutdown.d`) to provision a zero-touch IAM baseline on startup and execute automated compliance auditing on teardown—serving as the shared runtime backbone for all laboratories in `../labs/`.

---

## 🎯 1. Context & Technical Motivation (The Why)

In local cloud engineering and rapid prototyping environments running **LocalStack** (*Freemium/Community* tier), resource state is stored in volatile RAM: every container restart wipes all IAM identities, policies, roles, and infrastructure configurations.

Rather than repeating manual setup before each lab session—and to enforce **AWS Well-Architected & IAM (SAA-C03)** security principles from day one—this core engine automates the environment lifecycle around three architectural pillars:

1. **Immutable & Modular Bootstrap (`ready.d`):** Once LocalStack reaches the `READY` state, sequentially numbered Bash hooks (`01-*`, `02-*`, ...) reconstruct the baseline infrastructure from scratch in under 10 seconds and export fresh runtime credentials to a Git-ignored `output/` directory.
2. **Strict Privilege Separation & Role Assumption:**
   - **Administrative Tier:** User `aimenrial432` inherits permissions exclusively through the `admin` IAM Group (`AdministratorAccess`), avoiding direct user-attached policies.
   - **Workload / Testing Tier:** User `aws_test` holds zero direct service permissions; instead, it is restricted to `sts:AssumeRole` against `DemoRole*` targets (`DemoRoleForEC2` with `IAMReadOnlyAccess` and its corresponding *Instance Profile*), mirroring how production AWS workloads consume temporary credentials.
3. **Automated Compliance Auditing (`shutdown.d`):** Upon graceful container termination, teardown hooks automatically generate and export the account-wide **IAM Credential Report** (CSV) and **IAM Access Advisor** telemetry (JSON) for least-privilege verification.

---

## 🏗️ 2. Engine Architecture & Extensibility

The hook pipeline follows a modular execution order (`01` -> `99`), allowing new foundational services (networking, storage, or compute helpers) to be plugged in as independent scripts without altering the IAM core:

```text
04-aws-localstack-automation/automation/core-iam-setup/
├── docker-compose.yml              # LocalStack orchestration, ports & hook volume mounts
├── hooks/
│   ├── ready.d/                    # Sequential startup provisioning pipeline
│   │   ├── 01-init-iam.sh          # [Core] Users, admin group, roles, instance profiles & keys
│   │   └── 02-*.sh                 # [Extensible] Future base VPC, S3, or compute hooks
│   └── shutdown.d/                 # Graceful teardown & compliance extraction pipeline
│       └── 99-audit-iam.sh         # [Core] Credential Report (CSV) & Access Advisor (JSON)
├── .env                            # [Local / Git-ignored] LocalStack Freemium auth token
└── output/                         # [Auto-generated / Git-ignored] Ephemeral session artifacts
    ├── iam-credentials.json        # Fresh Access Keys generated during bootstrap
    ├── credential-report.csv       # Account-wide credential audit exported on shutdown
    └── access-advisor-*.json       # Service last-accessed telemetry per IAM user
```

### Lifecycle Execution Pipeline

| Phase | Hook Stage | Script | Automated Operations |
| :--- | :--- | :--- | :--- |
| **1. Bootstrap** | `ready.d` | `01-init-iam.sh` | • Purges stale session artifacts from `output/`.<br>• Configures account alias (`aimenrial-cloud-lab`), `admin` group (`AdministratorAccess`), and user `aimenrial432`.<br>• Provisions unprivileged user `aws_test` and exports active *Access Keys* to `output/iam-credentials.json`.<br>• Deploys `DemoRoleForEC2` (`IAMReadOnlyAccess`), attaches its *Instance Profile*, and grants `aws_test` `sts:AssumeRole` permissions on `DemoRole*`. |
| **2. Runtime** | Active | AWS CLI / Labs | • Serves as the live local AWS endpoint (`http://localhost:4566`) for CLI profile switching (`--profile`), temporary role assumption, and standalone labs in `../labs/`. |
| **3. Teardown** | `shutdown.d` | `99-audit-iam.sh` | • Triggers, polls, and Base64-decodes the **IAM Credential Report** into `output/credential-report.csv`.<br>• Executes asynchronous **IAM Access Advisor** jobs for `aimenrial432` and `aws_test`, exporting telemetry to JSON. |

---

## ⚙️ 3. Deployment & Operational Usage

### Prerequisites
- **Docker Engine / Docker Desktop** running.
- **AWS CLI v2** installed on the host.
- LocalStack Freemium activation token stored in `.env` inside `core-iam-setup/`:

```env
LOCALSTACK_AUTH_TOKEN=ls-xxxxxxxxxxxxxxxxxxxx
```

### 1. Start the Core Cloud Environment

```powershell
cd 04-aws-localstack-automation\automation\core-iam-setup
docker compose up -d
docker logs -f localstack-aws-lab
```

> **Validation:** Confirm `[INIT-IAM] Bootstrap IAM completed successfully.` in the container logs and verify that `output/iam-credentials.json` has been populated.

### 2. Configure Host AWS CLI Profiles
Register both generated identities in `~/.aws/credentials` using the keys exported in `output/iam-credentials.json`:

```powershell
aws configure --profile aimenrial432
aws configure --profile aws_test
```

### 3. Graceful Teardown & Audit Extraction

```powershell
docker compose down
```

> **Validation:** Verify that `credential-report.csv`, `access-advisor-aimenrial432.json`, and `access-advisor-aws_test.json` are generated inside `output/` before the container exits.

---

## 🛠️ 4. Documented Troubleshooting

- **`exit code 55 (License activation failed)` on startup:** Current LocalStack builds enforce token validation even on the free (*Freemium*) tier. Resolved by passing `LOCALSTACK_AUTH_TOKEN` via `.env` into `docker-compose.yml`.
- **`/bin/bash^M: bad interpreter` on Windows hosts:** Shell scripts saved with Windows `CRLF` line endings fail inside the Linux container. Enforced repository-wide **`LF`** line endings via `.gitattributes` and UTF-8 without BOM encoding.
- **`awslocal` deprecation noise in hook logs:** Replaced `awslocal` calls inside lifecycle scripts with a lightweight wrapper targeting `aws --endpoint-url=http://localhost:4566` directly for clean execution logs.

---

## 🚀 5. Evolution & Modular Roadmap

Because `hooks/ready.d/` executes scripts in lexicographical order, this engine is designed to scale incrementally as new cloud labs require shared foundational resources:

- [x] **Layer 01 — Core IAM & Audit Pipeline (`01-init-iam.sh` / `99-audit-iam.sh`):** Zero-touch identity provisioning, role assumption baseline, and automated teardown telemetry.
- [ ] **Layer 02 — Network & Perimeter Baseline (`02-init-network.sh`):** Optional bootstrap hook for custom VPCs, subnets, and baseline Security Groups when running multi-tier EC2/container labs.
- [ ] **Layer 03 — Storage & Artifact Buckets (`03-init-storage.sh`):** Pre-provisioned S3 buckets with versioning and bucket policies for state/log testing across labs.

