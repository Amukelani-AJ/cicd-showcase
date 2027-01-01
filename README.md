
<div align="center">

# CI/CD Showcase

**Automated Software Delivery · DevSecOps · GitOps · Progressive Delivery**

A local-first DevOps platform demonstrating the software delivery lifecycle, from source code validation and container supply-chain security to Kubernetes deployment, observability and automated canary rollbacks.

[![CI](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/ci.yml/badge.svg)](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/ci.yml)
[![Security](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/security.yml/badge.svg)](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/security.yml)
[![Publish](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/publish.yml/badge.svg)](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/publish.yml)
[![GitOps](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/gitops-e2e.yml/badge.svg)](https://github.com/Amukelani-AJ/cicd-showcase/actions/workflows/gitops-e2e.yml)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

[Architecture](#system-architecture) · [Results](#demonstrated-results) · [Getting Started](#getting-started) · [Documentation](#documentation)

</div>

---

## Overview

CI/CD Showcase is a DevOps and platform engineering project built around a lightweight FastAPI service.

The primary focus is the infrastructure and engineering practices required to deliver software reliably: automated testing, container security, declarative deployments, continuous reconciliation, runtime monitoring and progressive releases.

The platform is designed to run on a local Kubernetes cluster using freely available tooling, allowing the delivery lifecycle to be explored without requiring paid cloud infrastructure.

## Demonstrated Results

| Demonstration | Recorded Result |
|---|---|
| Automated test coverage | 99% reported during project development |
| Minimum CI coverage threshold | 80% |
| Unhealthy canary release | Aborted in approximately 45 seconds |
| Healthy canary release | Promoted in approximately 3 minutes |
| Healthy canary analysis | 100% measured success rate |
| GitOps reconciliation | Automatic correction of manual deployment drift |
| Container supply-chain verification | Signed images and verified attestations |

These results were recorded during local project demonstrations. They are not production service-level guarantees.

The supporting evidence and release transcripts are available in [CANARY_DEMO.md](docs/CANARY_DEMO.md) and [LESSONS.md](docs/LESSONS.md).

## Engineering Capabilities

### Continuous Integration

- Automated code linting and formatting using Ruff.
- API and delivery-metric tests with pytest.
- Branch coverage with an enforced 80% minimum.
- Repository compliance and hygiene validation.
- Container smoke testing.
- Helm chart validation and Kubernetes deployment testing.

### Software Supply-Chain Security

- Gitleaks secret scanning.
- Semgrep static application security analysis.
- Trivy dependency, configuration and container scanning.
- CycloneDX software bill of materials generation.
- Keyless container image signing using Cosign and GitHub OIDC.
- Signed SBOM and build provenance attestations.
- Immutable GitHub Action references pinned to commit SHAs.
- Automated dependency updates through Dependabot.

### Containerisation and Kubernetes

- Multi-stage Docker image builds.
- Non-root container execution.
- Read-only application container filesystem.
- Linux capability restrictions.
- Kubernetes resource requests and limits.
- Liveness and readiness probes.
- Reusable Helm chart supporting both standard Deployments and Argo Rollouts.

### GitOps

- Git-based application configuration.
- Automated container publication to GitHub Container Registry.
- Commit-based container image versioning.
- Automated updates to deployment configuration.
- Argo CD reconciliation, pruning and self-healing.
- Deployment without CI requiring direct access to the target cluster.

### Observability and Progressive Delivery

- Prometheus application metrics.
- Grafana dashboard configuration.
- Automated canary analysis using Prometheus queries.
- Staged release promotion based on measured success rates.
- Automatic abort of unhealthy canary releases.
- Controlled application failure injection for release testing.

## System Architecture

```mermaid
flowchart TD
    DEV[Developer] --> PR[Pull Request]
    PR --> CHECKS[CI and Security Workflows]
    PR --> MAIN[Main Branch]

    MAIN --> PUB[Publish Workflow]
    MAIN --> CHECKS

    PUB --> BUILD[Docker Build]
    BUILD --> GHCR[GitHub Container Registry]
    GHCR --> SIGN[Signing and Attestations]
    SIGN --> PROMOTE[GitOps Promotion]
    PROMOTE --> VALUES[deploy/values.yaml]

    VALUES --> ARGO[Argo CD]

    subgraph K8S[Kubernetes - kind]
        ARGO --> ROLLOUT[Argo Rollouts]
        ROLLOUT --> STABLE[Stable Revision]
        ROLLOUT --> CANARY[Canary Revision]
        STABLE --> METRICS[Prometheus]
        CANARY --> METRICS
        METRICS --> ANALYSIS[Canary Analysis]
        ANALYSIS --> ROLLOUT
        METRICS --> GRAFANA[Grafana]
    end

    PUB --> DORA[DORA Metrics Reporter]
```

CI and security checks currently run independently from the Publish workflow. Explicit release gating and protected-branch enforcement are proposed improvements.

## Delivery Pipeline

| Workflow | Responsibility |
|---|---|
| [CI](.github/workflows/ci.yml) | Compliance, linting, testing, container validation and Helm deployment |
| [Security](.github/workflows/security.yml) | Secret detection, static analysis and vulnerability scanning |
| [Publish](.github/workflows/publish.yml) | Container build, publication, signing, attestation and GitOps promotion |
| [GitOps E2E](.github/workflows/gitops-e2e.yml) | Argo CD deployment verification and drift reconciliation |
| [DORA Metrics](.github/workflows/dora.yml) | Automated delivery metrics and dashboard generation |

## Progressive Delivery

The Kubernetes chart uses Argo Rollouts to progressively introduce new application revisions.

The default strategy uses five replicas, with the canary progressing through approximate pod-based weights of 20%, 60% and 100%.

```mermaid
flowchart TD
    A[New Application Revision] --> B[20% Canary]
    B --> C[Pause and Measure]
    C --> D{Success Rate}

    D -->|At least 95%| E[60% Canary]
    D -->|Below 95%| F[Abort Rollout]
    D -->|Missing Data| G[Inconclusive]

    E --> H[Pause and Measure]
    H --> I{Success Rate}

    I -->|At least 95%| J[Full Promotion]
    I -->|Below 95%| F
    I -->|Missing Data| G
```

Analysis evaluates the canary revision independently using Prometheus metrics associated with its pod-template hash.

A successful measurement permits progression, an unhealthy measurement aborts the rollout, and missing data is treated as inconclusive rather than automatically triggering a rollback.

The demonstration uses Kubernetes Service routing and pod-based weights rather than a dedicated traffic router.

Detailed implementation and demonstration evidence: [CANARY_DEMO.md](docs/CANARY_DEMO.md).

## DORA Delivery Metrics

A Python-based reporting module retrieves GitHub workflow and pull request data to calculate five software delivery metrics.

| Metric | Description |
|---|---|
| Deployment Frequency | Successful publishing events per day |
| Change Lead Time | Time from the earliest associated PR commit to successful publication |
| Failed Deployment Recovery Time | Time from a failed publishing event to the next successful one |
| Change Fail Rate | Proportion of unsuccessful publishing events |
| Deployment Rework Rate | Proportion of qualifying releases classified as corrective work |

Reports are generated as:

- Self-contained HTML dashboards.
- JSON reports.
- Markdown workflow summaries.
- GitHub Actions artifacts.

The reporting workflow runs daily and after Publish workflow completion. GitHub Pages hosting is optional.

These measurements are explicitly treated as delivery proxies because GitHub workflow data does not include the final outcome of every Kubernetes rollout.

For methodology and limitations, see [DORA.md](docs/DORA.md).

## Technology Stack

| Category | Technologies |
|---|---|
| Application | Python 3.12, FastAPI, Uvicorn |
| Testing | pytest, pytest-cov, HTTPX |
| Code Quality | Ruff |
| Automation | GitHub Actions, Dependabot |
| Containers | Docker, GitHub Container Registry |
| Orchestration | Kubernetes, kind |
| Packaging | Helm |
| GitOps | Argo CD |
| Progressive Delivery | Argo Rollouts |
| Monitoring | Prometheus, Grafana |
| Security | Gitleaks, Semgrep, Trivy |
| Supply Chain | Cosign, CycloneDX, build provenance attestations |
| Delivery Analytics | Python, GitHub REST API, DORA metrics |

## Project Structure

```text
cicd-showcase/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── security.yml
│   │   ├── publish.yml
│   │   ├── gitops-e2e.yml
│   │   └── dora.yml
│   └── dependabot.yml
├── app/
│   └── main.py
├── argocd/
│   ├── application.yaml
│   └── platform/
├── charts/
│   └── cicd-showcase/
│       ├── templates/
│       ├── files/
│       ├── Chart.yaml
│       └── values.yaml
├── deploy/
│   └── values.yaml
├── dora/
│   ├── cli.py
│   ├── github.py
│   ├── metrics.py
│   └── render.py
├── docs/
├── k8s/
├── scripts/
├── tests/
├── Dockerfile
├── docker-compose.ci.yml
├── pyproject.toml
├── requirements.txt
└── requirements-dev.txt
```

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Application response and controlled failure testing |
| GET | `/health` | Application health |
| GET | `/version` | Build version and Git commit information |
| GET | `/metrics` | Prometheus-compatible application metrics |
| GET | `/docs` | Interactive API documentation |

## Getting Started

### Prerequisites

- Git
- Python 3.12
- Docker
- kind
- Helm
- PowerShell for the local cluster automation scripts

The cluster scripts were developed and tested on Windows.

### Clone the Repository

```bash
git clone https://github.com/Amukelani-AJ/cicd-showcase.git
cd cicd-showcase
```

### Run the Application

```bash
docker build -t cicd-showcase:dev .
docker run --rm -p 8000:8000 cicd-showcase:dev
```

Open [http://localhost:8000/docs](http://localhost:8000/docs).

### Run Automated Tests

```bash
pip install -r requirements-dev.txt

ruff check .
ruff format --check .
pytest -v
```

Alternatively, reproduce the Python CI environment using Docker:

```bash
docker compose -f docker-compose.ci.yml --profile python run --rm ci-python
```

### Deploy the Local GitOps Platform

From PowerShell:

```powershell
./scripts/cluster.ps1 gitops
```

The local platform includes Kubernetes, Argo CD, Prometheus, Grafana and Argo Rollouts.

Verify the application at:

```text
http://localhost:8088/version
```

### Demonstrate Canary Releases

```powershell
./scripts/demo-canary.ps1
```

The demonstration exercises both healthy release promotion and unhealthy rollout abortion on the local cluster.

### Generate a DORA Report

```bash
python -m dora --repo Amukelani-AJ/cicd-showcase --days 30 --out build/dora
```

Open `build/dora/index.html` to view the generated report.

GitHub authentication can be supplied through an environment variable or the authenticated GitHub CLI.

For detailed setup, verification, credentials and troubleshooting, consult the [Runbook](docs/RUNBOOK.md).

## Engineering Decisions

This project documents architectural decisions, constraints and trade-offs rather than treating technology selection as an isolated checklist.

Key decisions include:

- Keeping the application small to focus on software delivery.
- Using GitOps reconciliation instead of direct CI-to-cluster deployment.
- Using keyless signing to avoid maintaining long-lived signing keys.
- Separating canary measurements from stable application metrics.
- Treating unavailable monitoring data as inconclusive.
- Explicitly acknowledging the limitations of workflow-derived delivery metrics.

See [DECISIONS.md](docs/DECISIONS.md) for the detailed decision log.

## Lessons Learned

Several real engineering challenges were identified and addressed during development:

- Unsafe shell interpolation detected by static security analysis.
- Container registry throttling during Kubernetes integration tests.
- Missing Prometheus measurements affecting canary decisions.
- Clock discrepancies affecting delivery lead-time calculations.

These incidents, their causes and the resulting improvements are documented in [LESSONS.md](docs/LESSONS.md).

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | System components and architectural design |
| [Runbook](docs/RUNBOOK.md) | Setup, operation and troubleshooting |
| [Decision Log](docs/DECISIONS.md) | Engineering decisions and trade-offs |
| [Canary Demonstration](docs/CANARY_DEMO.md) | Recorded promotion and rollback scenarios |
| [DORA Metrics](docs/DORA.md) | Delivery metric definitions and measurement limitations |
| [Lessons Learned](docs/LESSONS.md) | Development incidents and improvements |
| [API Design](docs/API_DESIGN.md) | Service endpoints and instrumentation |
| [Project Plan](docs/PLAN.md) | Implementation phases |
| [Worklog](WORKLOG.md) | Development history |

## Known Limitations and Roadmap

The project is a local-first engineering demonstration, not a production-hosted platform.

- [ ] Explicitly gate publishing on successful CI and security checks.
- [ ] Enable protected-branch and promotion controls.
- [ ] Enforce signed-image verification at Kubernetes admission.
- [ ] Deploy images using immutable digests.
- [ ] Automate canary promotion and rollback tests in CI.
- [ ] Integrate cluster-level deployment events into DORA reporting.
- [ ] Introduce cloud infrastructure using Terraform.

## Author

**Amukelani Ndlovu**

Software Engineering | Cloud Computing | DevOps | Platform Engineering

- [GitHub](https://github.com/Amukelani-AJ)
- [LinkedIn](https://www.linkedin.com/in/amukelanij/)

Development contributions and AI-assisted engineering attribution are recorded in the repository's source headers, commit history and worklog.


## How the work is run

Work happens on branches and lands through pull requests with every check green. Each change is logged in [WORKLOG.md](WORKLOG.md), code files carry cumulative attribution headers, and [scripts/validate-compliance.py](scripts/validate-compliance.py) enforces the hygiene rules in CI. The rules are in [CLAUDE.md](CLAUDE.md).
