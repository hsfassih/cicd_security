# CICD_Security

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.2-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=github-actions&logoColor=white)

**CICD_Security** is a DevSecOps learning project that combines a Flask user-management application with a secure CI/CD pipeline. It demonstrates how source code, dependencies, containers, and running applications can be checked for secrets and vulnerabilities before deployment.

The repository also includes OWASP Juice Shop as a deliberately vulnerable validation target for practicing dynamic application security testing (DAST).

## Project Purpose

- Provide a small, understandable Flask CRUD application for CI/CD demonstrations.
- Shift security checks left with pre-commit hooks and pull-request automation.
- Validate infrastructure and application behavior in isolated containers.
- Demonstrate source analysis, software composition analysis, container analysis, and DAST.
- Compare a protected production-style branch with a vulnerable test branch used for security-tool validation.

## Application Features

- Add, view, edit, search, and delete users.
- Store records in SQLite through Flask-SQLAlchemy.
- Validate form input and prevent duplicate email addresses.
- Protect forms with Flask-WTF and CSRF handling.
- Use Bootstrap-based HTML templates with custom 404 and 500 pages.
- Initialize the database automatically in the container entrypoint.

## Tech Stack

### Application

| Area | Technology |
| --- | --- |
| Language | Python 3.14 |
| Web framework | Flask 3.1.2 |
| ORM | Flask-SQLAlchemy 3.1.1 |
| Database | SQLite |
| Forms and validation | Flask-WTF 1.2.2, WTForms 3.2.1 |
| Frontend | HTML5, CSS, Bootstrap |
| Application server | Gunicorn |

### DevSecOps Toolchain

| Purpose | Tools |
| --- | --- |
| Pre-commit quality and secrets | Black, Gitleaks |
| CI orchestration | GitHub Actions |
| Unit testing | pytest, unittest |
| Secret and dependency/SCA scanning | Gitleaks, Trivy |
| Static application security testing | Semgrep, SonarQube / SonarCloud |
| Container scanning | Docker, Trivy |
| Dynamic application security testing | OWASP ZAP |
| Container registry | GitHub Container Registry (GHCR) |
| Artifact reporting | GitHub Actions artifacts |

## Pipeline Architecture

```mermaid
flowchart LR
    A[Developer commit / pull request] --> B[Pre-commit hooks]
    B --> C[Gitleaks secret detection]
    C --> D[Pre-commit validation]
    D --> E[pytest]
    E --> F[Trivy filesystem scan]
    F --> G[Semgrep Python + OWASP Top 10]
    G --> H[SonarCloud quality gate]
    H --> I[Docker image build]
    I --> J[Trivy image scan]
    J --> K[Push image to GHCR]
    K --> L[Docker Compose startup]
    L --> M[OWASP ZAP baseline scan]
    M --> N[ZAP report evaluation]
    N --> O[Upload HTML, XML, and Markdown reports]
```

The pipeline fails on:

- Gitleaks findings.
- Python test failures.
- Trivy `HIGH` or `CRITICAL` filesystem findings.
- Semgrep findings with `ERROR` severity.
- SonarCloud `HIGH` or `CRITICAL` issues.
- Trivy `HIGH` or `CRITICAL` container image findings.
- OWASP ZAP `HIGH` alerts.

ZAP `MEDIUM` alerts are reported as warnings and do not fail the build.

## Branch Strategy

The repository uses separate branches for protected deployment behavior and security validation:

| Branch | Purpose |
| --- | --- |
| `main` | Production-style baseline for the Flask CRUD application. Security gates must pass before an image is published. |
| `test/juice-shop-pipeline` | Validation environment containing OWASP Juice Shop for observing security scans against known vulnerabilities. |
| `feature/test-protection` | Feature branch used to test and refine branch-protection behavior. |

The branch names should be treated as educational validation paths, not a production deployment recommendation.

## Repository Structure

```text
.
├── .github/workflows/ci.yml     # Security-focused GitHub Actions pipeline
├── instance/                    # Local SQLite database directory
├── juice-shop/                  # OWASP Juice Shop validation application
├── scripts/
│   ├── entrypoint.sh            # Gunicorn startup and database initialization
│   └── zap-hook.py              # ZAP XML report evaluator
├── static/                      # Static web assets
├── templates/                   # Flask Jinja HTML templates
├── tests/
│   └── basic_test.py            # Isolated Flask CRUD unit tests
├── app.py                       # Flask application and SQLite models/routes
├── docker-compose.yml           # Runs the containerized Flask app
├── dockerfile                   # Multi-stage, non-root container image
├── requirements.txt             # Python application dependencies
├── .gitleaks.toml               # Gitleaks rules and allowlist
├── .pre-commit-config.yaml      # Black and Gitleaks hooks
├── sonar-project.properties     # SonarCloud project configuration
└── test-cases.md                # Pre-commit hook validation cases
```

## Getting Started

### Run Locally

**Prerequisites**

- Python 3.14
- pip
- Git

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000`.

Set a secret key before starting the application. Use environment-variable configuration rather than a hard-coded value:

```powershell
$env:SECRET_KEY = (python -c "import secrets; print(secrets.token_hex(32))")
python app.py
```

On macOS or Linux:

```bash
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python app.py
```

### Run with Docker Compose

```bash
docker compose up --build -d
```

Open `http://localhost:8080`.

Stop and remove the container:

```bash
docker compose down -v
```

The container runs Gunicorn on port `8080` as a non-root `appuser` and includes a container health check.

## Testing

Run the Flask test suite with an isolated in-memory SQLite database:

```bash
pip install pytest
pytest --maxfail=1 --disable-warnings -q
```

The tests cover the home page, user creation, form validation, duplicate emails, and user display.

Install and run the local pre-commit hooks:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files --show-diff-on-failure
```

## Security Checks

### Local Secret Scanning

```bash
# Gitleaks CLI or CI action configuration
gitleaks detect --source . --config .gitleaks.toml
```

### Static and Dependency Scanning

```bash
pip install semgrep
semgrep --config p/owasp-top-ten --config p/python .

trivy fs --security-checks vuln,secret --severity HIGH,CRITICAL .
```

### Container and DAST Scanning

```bash
docker build -t cicd-security:local .
trivy image --security-checks vuln,config --severity HIGH,CRITICAL cicd-security:local

docker compose up -d
# Run ZAP against http://localhost:8080
docker compose down -v
```

The GitHub Actions pipeline also performs SonarCloud analysis and uploads ZAP reports as build artifacts.

## Required CI/CD Secrets

Configure these in **GitHub repository settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `GITHUB_TOKEN` | Provided automatically; used for Gitleaks and GHCR access. |
| `SONAR_TOKEN` | Authenticates the SonarCloud analysis. |
| `SONAR_PROJECT_KEY` | Identifies the SonarCloud project. |
| `SECRET_KEY` | Flask application signing and session key. |
| `GITLEAKS_LICENSE` | Optional Gitleaks Enterprise license. |

Never commit real secret values or environment files. Rotate credentials immediately if they are accidentally exposed.

## Database and Routes

The SQLite database is stored in `instance/exam_app.db` for local development.

| Route | Method | Purpose |
| --- | --- | --- |
| `/` | GET | List users |
| `/add` | GET, POST | Add a user |
| `/view/<id>` | GET | View one user |
| `/update/<id>` | GET, POST | Update a user |
| `/delete/<id>` | GET | Delete a user |
| `/search` | GET | Search users |

## OWASP Juice Shop

The `juice-shop/` directory contains a deliberately vulnerable web application used to validate security tooling and pipeline behavior. It must not be treated as a safe application or exposed to the public Internet.

The test branch is intended to show that SAST, SCA, container scanning, and DAST tools detect different risk classes in a controlled environment. Findings should be reviewed and remediated in the main Flask baseline.

## License

No license file is included in the repository. Use and distribution should therefore be limited to educational or authorized purposes until a license is added.
