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

### Part A — AWS EC2 Setup (Detailed)

**1. Launch the instance**
- AWS Console → EC2 → **Launch Instance**
- Name: `devops-two-tier-app` (or similar)
- AMI: **Ubuntu Server** (latest LTS)
- Instance type: **t3.micro** (free-tier eligible; 1 vCPU, 1GB RAM — enough for this project with swap configured, see below)
- Key pair: create a new one, download the `.pem` file, and store it somewhere safe (e.g., `C:\Users\<you>\devops-project-key.pem` on Windows). You cannot re-download this later.
- Network settings → **Edit** security group rules manually (see next step) rather than accepting defaults

**2. Configure the Security Group (firewall rules)**

This is the most important step for both usability and security. Add these **inbound rules**:

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | My IP only | Terminal access to the server |
| Custom TCP | 8080 | My IP only | Jenkins web UI |
| Custom TCP | 5000 | 0.0.0.0/0 (or My IP) | Flask app — open if you want the app publicly reachable |
| Custom TCP | 3306 | 0.0.0.0/0 (optional) | MySQL — only needed if you want external DB tools to connect; otherwise leave closed since the app talks to MySQL over the internal Docker network |

⚠️ **Tradeoff to know:** Locking 22 and 8080 to "My IP" is the secure choice, but it means services like GitHub webhooks (which need to reach Jenkins from GitHub's own servers) will be blocked. This project deliberately kept things locked down and used manual "Build Now" triggers instead of a webhook — see the [CI/CD Pipeline Flow](#cicd-pipeline-flow) section.

- Your "My IP" can change if your home/office network reassigns IPs — if SSH suddenly stops working, check whether your public IP changed and update the Security Group rule.

**3. Launch and connect**
- Click **Launch Instance**, wait for it to enter the "Running" state
- Note the **Public IPv4 address** (this changes every time you **stop/start** the instance — a **reboot** usually keeps the same IP)
- Connect via SSH (Windows PowerShell / Windows Terminal):
```powershell
ssh -i "C:\Users\<you>\devops-project-key.pem" ubuntu@<public-ip>
```
- On Windows, if you get a "permissions too open" error for the `.pem` file, use `icacls` instead of `chmod`:
```powershell
icacls "C:\Users\<you>\devops-project-key.pem" /inheritance:r /grant:r "%username%:R"
```

**4. Managing costs**
- **Stop** the instance (not terminate) when not actively working, to avoid unnecessary compute charges — data on the attached EBS volume persists across stop/start
- **Terminate** only when you're completely done with the project (this deletes the instance and, depending on settings, the EBS volume)
- Remember: **stopping/starting changes the public IP** (unless you attach an Elastic IP, which has its own small cost if left unattached) — you'll need to reconnect with the new IP and may need to re-update the Security Group's "My IP" rule if your own IP also changed

---

### Part B — Install Docker & Jenkins on EC2

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
sudo apt install docker.io docker-compose-plugin -y
sudo usermod -aG docker ubuntu

# Install Java 21 (required by modern Jenkins)
sudo apt install openjdk-21-jre -y

# Add Jenkins' official repo and install
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key | sudo gpg --dearmor -o /usr/share/keyrings/jenkins-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list
sudo apt update
sudo apt install jenkins -y

# Let Jenkins run docker commands
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

**Get the Jenkins initial admin password** (needed for first-time setup in the browser):
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Access Jenkins in your browser:**
```
http://<public-ip>:8080
```
- Paste the initial admin password
- Choose **"Install suggested plugins"**
- Create your first admin user (username, password, email)
- Confirm the Jenkins URL (should be `http://<public-ip>:8080/`)

**Configure swap** — critical on a 1GB RAM instance, since Docker builds and Jenkins together can trigger Out-Of-Memory kills without it:
```bash
sudo fallocate -l 512M /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h   # verify swap shows up
```

**Cap Jenkins' JVM heap** — prevents Jenkins itself from consuming too much RAM:
```bash
sudo systemctl edit jenkins
```
In the editor that opens, add these lines in the editable section:
```
[Service]
Environment="JAVA_OPTS=-Xmx256m"
```
Save and exit, then:
```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

---

### Part C — Git & GitHub Setup

**1. Configure Git identity on the EC2 instance** (first time only):
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**2. Create a GitHub Personal Access Token (PAT)** — GitHub no longer accepts your account password for `git push`/`git pull` over HTTPS:
- GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → **Generate new token (classic)**
- Name it (e.g., `two-tier-app-cicd`), set an expiration, check the **repo** scope
- **Copy the token immediately** — GitHub shows it only once. Treat it like a password; never paste it into chat, commit it to a file, or share it.

**3. Clone the repo and push code:**
```bash
git clone https://github.com/RUPESHNAIDUMARADANA/two-tier-flask-mysql-cicd.git ~/two-tier-app
cd ~/two-tier-app
# ... add/edit files ...
git add .
git commit -m "Your commit message"
git push
```
When prompted:
- **Username:** your GitHub username
- **Password:** paste the PAT (not your GitHub account password)

**4. If you ever expose a PAT accidentally** (e.g., paste it somewhere public): revoke it immediately in GitHub settings and generate a new one. Update anywhere it's used (local git credential cache, Jenkins credentials) with the new token.

---

### Part D — Set up `.env` and run the app locally (on EC2)

```bash
cd ~/two-tier-app
cat > .env << 'EOF'
DB_ROOT_PASSWORD=<your-password>
DB_USER=root
DB_NAME=testdb
EOF

docker compose up -d
docker ps
curl http://localhost:5000/health
```

---

### Part E — Configure Jenkins (Detailed)

**1. Add credentials Jenkins will need**

Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials** and create each of these:

| Kind | ID | What it stores |
|---|---|---|
| Username with password | `github-credentials` | GitHub username + PAT |
| Secret text | `db-root-password` | MySQL root password |
| Username with password | `gmail-smtp-creds` | Gmail address + App Password |

**2. Create the Pipeline job**
- Jenkins home → **New Item**
- Name: `two-tier-app-pipeline`
- Type: **Pipeline** → OK
- In the job config, go to the **Pipeline** section:
  - Definition: **Pipeline script from SCM**
  - SCM: **Git**
  - Repository URL: `https://github.com/RUPESHNAIDUMARADANA/two-tier-flask-mysql-cicd.git`
  - Credentials: select `github-credentials`
  - Branch Specifier: `*/main`
  - Script Path: `Jenkinsfile` (default — this tells Jenkins to read the pipeline definition from a file in your repo, so pipeline changes are version-controlled just like app code)
- **Save**

**3. Configure email notifications (both plugins, separately)**

Jenkins ships with two independent email systems that must each be configured:

- **Manage Jenkins → System → E-mail Notification** (basic "Mailer" plugin):
  - SMTP server: `smtp.gmail.com`
  - Advanced → check "Use SMTP Authentication" → enter Gmail address + App Password → check "Use SSL" → SMTP Port `465`
  - Use "Test configuration by sending test e-mail" to confirm

- **Manage Jenkins → System → Extended E-mail Notification** (used by the `mail` step in the Jenkinsfile):
  - SMTP server: `smtp.gmail.com`, Port `465`
  - Advanced → Credentials: select `gmail-smtp-creds` → check "Use SSL"

- **Manage Jenkins → System → Jenkins Location:**
  - Jenkins URL: `http://<public-ip>:8080/` (update this any time your EC2 IP changes)
  - System Admin e-mail address: your Gmail address

**4. Run your first build**
- Go to the `two-tier-app-pipeline` job → **Build Now**
- Click the build number → **Console Output** to watch it run live
- On success, you'll get an email notification and the app will be live at `http://<public-ip>:5000`

---

## CI/CD Pipeline Flow

### Git Workflow Used

This project uses a **single-branch (`main`) workflow** — appropriate for a solo learning project, though the same Jenkins setup extends naturally to a multi-branch flow later:

```mermaid
gitGraph
    commit id: "Initial commit: Flask app, Dockerfile, docker-compose.yml"
    commit id: "Add Jenkinsfile for CI/CD pipeline"
    commit id: "Disable Compose Bake to avoid buildx timeout"
    commit id: "Reduce memory pressure during builds"
    commit id: "Force remove old containers before deploy"
    commit id: "Add email notifications"
    commit id: "Move DB credentials to .env"
    commit id: "Generate .env from Jenkins credential"
    commit id: "Add image versioning for rollback"
```

**Day-to-day flow:**
1. Edit files locally on the EC2 instance (or wherever you're working from)
2. `git add .` → `git commit -m "..."` → `git push`
3. Go to Jenkins → **Build Now** (manual trigger, by design — see the webhook note above)
4. Jenkins checks out the exact commit just pushed, builds, deploys, and notifies you by email

**Why manual triggers instead of a webhook:** GitHub webhooks require GitHub's servers to reach Jenkins over the internet on port 8080. Since the Security Group restricts port 8080 to a single trusted IP for security, the webhook is configured but not functional — a deliberate security-over-convenience tradeoff for this project. In a team setting, this would typically be solved with a reverse proxy + IP allowlist for GitHub's webhook IP ranges, or a dedicated CI/CD subnet.

### Pipeline Execution Sequence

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
scp -i "C:\Users\marad\devops-project-key.pem" "C:\Users\marad\Downloads\README.md" ubuntu@3.238.70.237:~/two-tier-app/