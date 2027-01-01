# <Project Name>

<!-- Optional badges: CI status, Security scan, License -->

> Short 1–2 sentence summary describing what this project builds and which security problem it solves.

## 1. Overview

- **Goal:** <!-- Main security/engineering objective -->
- **Tech Stack:** <!-- e.g., Python (FastAPI), Docker, GitHub Actions, AWS, Terraform -->
- **Key Focus Areas:** <!-- e.g., Shift-Left AppSec, CI/CD Security, IaC Hardening -->

## 2. Architecture

<!-- Replace with your actual pipeline, application, or cloud architecture diagram -->
```mermaid
flowchart LR
    Dev[Developer Push / PR] --> CI[CI Security Gates]
    CI --> Scan[Secrets / SAST / SCA]
    Scan -->|Pass| Build[Build & Test]
    Scan -->|Fail| Block[Block Merge]
```

## 3. Security Problem & Threat Context

<!-- Explain what could go wrong without these controls (e.g., hardcoded secrets reaching main,
unpatched critical CVEs, overly permissive IAM/network rules). Link to THREAT_MODEL.md if applicable. -->

## 4. Security Controls & Implementation

| Stage / Layer | Control | Tool | Enforcement | Configuration |
| --- | --- | --- | --- | --- |
| Pre-commit | Secret Scanning | Gitleaks | Block local commit | `.pre-commit-config.yaml` |
| CI Pipeline | SAST | Semgrep | Fail PR on High/Critical | `.github/workflows/ci.yml` |
| CI Pipeline | SCA | Trivy | Fail PR on fixable High/Critical | `.github/workflows/ci.yml` |

## 5. Architecture Decision Records (ADRs)

Key engineering and security trade-offs are documented under [`docs/adr/`](./docs/adr/):

| ADR | Title | Status |
| --- | --- | --- |
| [ADR-000](./docs/adr/000-adr-template.md) | ADR Template (remove or replace in derived projects) | Template |

## 6. Evidence (Proof of Work)

### Failed Security Gate (Insecure Change Blocked)
- **Scenario:** <!-- e.g., PR introducing a fake API key / vulnerable dependency -->
- **Pull Request:** <!-- Link to closed/remediated PR -->
- **Evidence:** <!-- Screenshot or relevant log excerpt showing the gate blocking the merge -->

### Passed Security Gate (Remediated Change)
- **Fix Applied:** <!-- What was changed to resolve the finding -->
- **Evidence:** <!-- Screenshot or log excerpt showing green checks / clean SARIF output -->

## 7. How to Reproduce

### Prerequisites
- <!-- e.g., Docker >= 24.x, Python >= 3.12, Git >= 2.34 -->

### Steps
```bash
# 1. Clone the repository
git clone git@github.com:riqueosantos/<repo-name>.git
cd <repo-name>

# 2. Run locally / trigger security checks
# <exact commands here>
```

### Expected Output
<!-- Briefly describe what a successful run looks like -->

## 8. Lessons Learned & Known Limitations

- **Lessons Learned:** <!-- Key technical takeaways from building and testing this project -->
- **Known Limitations / Out of Scope:** <!-- Honest engineering boundaries (e.g., local lab only, Free Tier constraints) -->