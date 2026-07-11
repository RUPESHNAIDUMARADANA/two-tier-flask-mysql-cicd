# Two-Tier Flask + MySQL CI/CD Pipeline on AWS

A production-style two-tier web application (Flask + MySQL) with a fully automated CI/CD pipeline using Jenkins, Docker, and AWS EC2. Built as a hands-on DevOps portfolio project covering provisioning, containerization, CI/CD, security hardening, and rollback strategy.

**Repo:** `github.com/RUPESHNAIDUMARADANA/two-tier-flask-mysql-cicd`

---

## Table of Contents

1. [Architecture](#architecture)
2. [Tech Stack](#tech-stack)
3. [Project Phases](#project-phases)
4. [Setup Instructions](#setup-instructions)
5. [CI/CD Pipeline Flow](#cicd-pipeline-flow)
6. [Security Hardening](#security-hardening)
7. [Rollback / Versioning](#rollback--versioning)
8. [Errors Faced & Fixes](#errors-faced--fixes)
9. [Future Improvements](#future-improvements)

---

## Architecture

```mermaid
graph TD
    Dev[Developer] -->|git push| GitHub[GitHub Repo]
    GitHub -->|checkout via credential| Jenkins[Jenkins on EC2:8080]
    Jenkins -->|docker compose build| Build[Build Stage]
    Build -->|tag: build number + latest| Registry[Local Docker Images]
    Jenkins -->|docker compose up -d| Deploy[Deploy Stage]
    Deploy --> Flask[Flask App Container :5000]
    Deploy --> MySQL[MySQL 8.0 Container :3306]
    Flask <-->|SQL queries| MySQL
    Jenkins -->|curl /health| HealthCheck[Health Check Stage]
    Jenkins -->|SMTP| Email[Gmail Notification]
    Jenkins -.->|reads secrets| Creds[Jenkins Credentials Store]
    Creds -.-> GitPAT[GitHub PAT]
    Creds -.-> DBPass[DB Root Password]
    Creds -.-> SMTPCred[Gmail SMTP Password]
```

```mermaid
graph LR
    subgraph EC2["AWS EC2 (t3.micro, Ubuntu)"]
        Jenkins2[Jenkins :8080]
        Docker[Docker Engine]
        Swap[512MB Swapfile]
        Flask2[flask-app :5000]
        MySQL2[mysql-db :3306]
        Jenkins2 --> Docker
        Docker --> Flask2
        Docker --> MySQL2
    end
    User[Browser] -->|HTTP| Flask2
    Admin[You] -->|SSH :22| EC2
    Admin -->|HTTP :8080| Jenkins2
```

**Two-tier design:**
- **Tier 1 — Application:** Flask REST API (Python 3.11-slim, containerized)
- **Tier 2 — Database:** MySQL 8.0 (containerized, persistent volume)
- Both run on a single EC2 instance, connected via a dedicated Docker bridge network (`two-tier-network`)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Cloud | AWS EC2 (t3.micro, Ubuntu), EBS, Security Groups |
| Containerization | Docker 29.x, Docker Compose v2 |
| CI/CD | Jenkins 2.555.3 (Java 21) |
| App | Flask 3.0.0, Python 3.11-slim |
| Database | MySQL 8.0 |
| Version Control | Git, GitHub (PAT auth) |
| Notifications | Gmail SMTP (App Password) |
| Secrets | Jenkins Credentials Store, `.env` (git-ignored) |

---

## Project Phases

| Phase | Description | Status |
|---|---|---|
| 1–2 | EC2 provisioning, toolchain install (Docker, Jenkins, Git) | ✅ |
| 3–4 | Flask app + MySQL containerized with Dockerfile | ✅ |
| 5–6 | Docker Compose stack with healthchecks, memory tuning | ✅ |
| 7 | Code pushed to GitHub, PAT-based auth | ✅ |
| 8 | Jenkins connected to GitHub, Pipeline job created | ✅ |
| 9 | Email notifications on build success/failure | ✅ |
| 10 | Security hardening — secrets moved out of hardcoded files | ✅ |
| 11 | Image versioning & rollback capability | ✅ |
| — | GitHub webhook (auto-trigger) | ⏸️ Skipped — see note below |

**Note on webhooks:** A GitHub webhook was configured but intentionally left non-functional. Port 8080 on the EC2 Security Group is locked to a single trusted IP for security, which blocks GitHub's servers from reaching Jenkins. Builds are triggered manually via **Build Now** as a deliberate tradeoff favoring security over convenience.

---

## Setup Instructions

### 1. Provision EC2
- Launch a t3.micro Ubuntu instance
- Security Group: allow inbound `22` (SSH, your IP only), `8080` (Jenkins, your IP only), `5000` (Flask, open or restricted per your needs), `3306` (MySQL, internal use)
- Download the `.pem` key pair; on Windows, set permissions with `icacls` instead of `chmod`

### 2. Install Docker & Jenkins
```bash
# Docker
sudo apt update
sudo apt install docker.io docker-compose-plugin -y
sudo usermod -aG docker ubuntu
sudo usermod -aG docker jenkins

# Jenkins (Java 21 required)
sudo apt install openjdk-21-jre -y
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key | sudo gpg --dearmor -o /usr/share/keyrings/jenkins-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list
sudo apt update
sudo apt install jenkins -y
```

### 3. Configure swap (critical for 1GB RAM instances)
```bash
sudo fallocate -l 512M /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 4. Cap Jenkins JVM heap
```bash
sudo systemctl edit jenkins
```
Add:
```
[Service]
Environment="JAVA_OPTS=-Xmx256m"
```
```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

### 5. Clone repo and set up `.env`
```bash
git clone https://github.com/RUPESHNAIDUMARADANA/two-tier-flask-mysql-cicd.git ~/two-tier-app
cd ~/two-tier-app
cat > .env << 'EOF'
DB_ROOT_PASSWORD=<your-password>
DB_USER=root
DB_NAME=testdb
EOF
```

### 6. Run locally
```bash
docker compose up -d
docker ps
curl http://localhost:5000/health
```

### 7. Configure Jenkins
- Add credentials: GitHub PAT (`github-credentials`), DB password (`db-root-password`, Secret Text), Gmail SMTP (`gmail-smtp-creds`)
- Create a Pipeline job → Pipeline script from SCM → point to this repo, branch `main`, script path `Jenkinsfile`
- Click **Build Now**

---

## CI/CD Pipeline Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant J as Jenkins
    participant D as Docker
    participant App as Flask + MySQL

    Dev->>GH: git push
    Dev->>J: Click "Build Now"
    J->>GH: Checkout (via PAT credential)
    J->>D: docker compose down (free memory)
    J->>D: docker compose build (tag: build# + latest)
    J->>D: docker rm -f old containers
    J->>D: docker compose up -d
    D->>App: Start MySQL, wait for healthy
    D->>App: Start Flask
    J->>App: curl /health
    App-->>J: {"status":"healthy"}
    J->>Dev: Email notification (success/failure)
```

**Pipeline stages** (see `Jenkinsfile`):
1. **Checkout** — pull latest code from GitHub
2. **Build** — generate `.env` from Jenkins credential, stop old containers (free RAM), build Docker image, tag with build number + `latest`
3. **Deploy** — force-remove old containers, `docker compose up -d`
4. **Health Check** — wait 10s, curl the `/health` endpoint
5. **Post actions** — email notification on success or failure

---

## Security Hardening

| Secret | Where it lives now | Where it used to live |
|---|---|---|
| GitHub PAT | Jenkins Credentials (`github-credentials`) | — |
| MySQL root password | `.env` (git-ignored) + Jenkins Credentials (`db-root-password`) | Hardcoded in `docker-compose.yml` |
| Gmail App Password | Jenkins Credentials (`gmail-smtp-creds`) | — |

`docker-compose.yml` now references `${DB_ROOT_PASSWORD}`, `${DB_USER}`, `${DB_NAME}` instead of literal values. The Jenkinsfile generates a fresh `.env` at build time using `withCredentials`, so secrets never touch the GitHub repo in plain text.

⚠️ Note: a GitHub PAT was accidentally pasted in a chat session earlier in this project — it was immediately revoked and regenerated. This reinforced the need for proper secrets management from the start.

---

## Rollback / Versioning

Every Jenkins build tags its image with the build number (e.g., `two-tier-app-web:13`) in addition to updating `latest`. Old versions remain on disk, enabling manual rollback:

```bash
docker rm -f mysql-db flask-app
IMAGE_TAG=<previous-build-number> docker compose up -d
```

```bash
docker images | grep two-tier-app-web
# two-tier-app-web   13   ...
# two-tier-app-web   12   ...
# two-tier-app-web   latest   ...
```

---

## Errors Faced & Fixes

| Error | Cause | Fix |
|---|---|---|
| `git push` → "Password authentication is not supported" | GitHub requires PAT, not account password | Generated a PAT, used it as the password |
| Jenkins: `ERROR: No flow definition, cannot run` | Pipeline job hadn't been saved with SCM config yet | Re-saved job config with "Pipeline script from SCM" |
| Build stuck: `DeadlineExceeded: context deadline exceeded` | Docker Compose defaulted to "Bake" builder, but `buildx` plugin wasn't installed | Set `COMPOSE_BAKE=false` in the build command |
| `Resuming build ... after Jenkins restart` + build failure | Jenkins process was OOM-killed by the kernel — 1GB RAM instance ran out of memory during `docker compose build` | Added a 512MB swapfile, capped Jenkins JVM heap to `-Xmx256m`, and stopped containers before building to free RAM |
| `Conflict: container name "/mysql-db" is already in use` | Leftover containers from manual testing collided with Jenkins-managed ones | Added `docker rm -f mysql-db flask-app \|\| true` before every deploy |
| Email test: `Connection refused` to `localhost:25` | Jenkins has two separate email plugins (basic Mailer + Extended E-mail) that must be configured independently | Configured SMTP settings in both plugin sections |
| Groovy `MultipleCompilationErrorsException: expecting '}'` | Missing closing brace after adding the `post` block to the Jenkinsfile | Recounted braces; used `cat > file << EOF` heredocs going forward to avoid manual editing mistakes |
| Webhook ping never delivered (⚠️ in GitHub) | EC2 Security Group restricted port 8080 to a single IP, blocking GitHub's servers | Deliberately kept builds manual (Build Now) rather than opening port 8080 to the internet |

---

## Future Improvements

- Automated rollback (Jenkins parameterized job to redeploy any previous build number)
- Move to a managed database (RDS) instead of a containerized MySQL for production realism
- HTTPS via reverse proxy (Nginx + Let's Encrypt)
- Slack notifications alongside email
- Automated image cleanup (prune old versioned images beyond N builds)
- Infrastructure as Code (Terraform) for reproducible EC2 provisioning

---

## Author

Rupesh Naidu Maradana — built as a hands-on DevOps learning project covering the full lifecycle from provisioning to production-style CI/CD.
