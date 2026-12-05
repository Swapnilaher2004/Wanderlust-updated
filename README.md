<div align="center">

<img src="docs/banner.svg" alt="Wanderlust — DevSecOps CI/CD Pipeline" width="100%"/>

<br/>

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-SAST-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-Dependency--Check-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-Security%20Scan-1904DA?style=for-the-badge&logo=aqua&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_20-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_7-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

**A full-stack travel blog shipped through a security-first Jenkins pipeline:
every commit is statically analysed, quality-gated, dependency-audited and vulnerability-scanned
before it is containerised and deployed to AWS EC2.**

[Pipeline](#-devsecops-pipeline) •
[Proof](#-proof-of-work) •
[Architecture](#%EF%B8%8F-deployment-architecture) •
[Security Controls](#%EF%B8%8F-security-controls) •
[Tech Stack](#-tech-stack) •
[Setup](#-setting-up-the-pipeline) •
[Run Locally](#-run-locally-with-docker-compose) •
[Roadmap](#%EF%B8%8F-roadmap)

</div>

---

## 📌 Overview

Wanderlust is a MERN travel blog: React + TypeScript frontend, Node.js/Express API, MongoDB storage and Redis caching. This repository is about **how the app is built, secured and delivered**.

> **Shift-left security:** problems are caught in the pipeline, before they reach a running server.

| What | How |
|------|-----|
| 🔁 **Continuous Integration** | Jenkins declarative pipeline, triggered automatically by a **GitHub webhook** on every push |
| 🔍 **SAST** (static code analysis) | **SonarQube** scans the frontend and backend for bugs, code smells, vulnerabilities and security hotspots |
| 🚦 **Quality Gate** | The pipeline waits for SonarQube's gate result through a **webhook callback** |
| 📦 **SCA** (dependency audit) | **OWASP Dependency-Check** matches every npm dependency against the NVD CVE database and publishes an HTML report |
| 🛡️ **Filesystem scanning** | **Trivy** scans the repo for vulnerable packages, **hard-coded secrets** and **IaC/Dockerfile misconfigurations** |
| 🚀 **Continuous Deployment** | **Docker Compose** builds and runs the 4-container stack on **AWS EC2** |

---

## 🔄 DevSecOps Pipeline

```mermaid
flowchart LR
    DEV([👨‍💻 Developer]) -->|git push| GH[(GitHub)]
    GH -->|webhook| J{{Jenkins}}

    subgraph PIPE["Jenkins Pipeline"]
        direction LR
        S1[📥 Code Clone<br/>from GitHub] --> S2[🔍 SonarQube<br/>Quality Checks]
        S2 --> S3[🚦 SonarQube<br/>Quality Gate]
        S3 --> S4[📦 OWASP<br/>Dependency Check]
        S4 --> S5[🛡️ Trivy<br/>FS Scan]
        S5 --> S6[🚀 Deploy using<br/>Docker Compose]
    end

    J --> S1
    S2 <-.analysis + webhook.-> SQ[(SonarQube Server)]
    S4 -.-> R1[/dependency-check-report.html/]
    S5 -.-> R2[/trivy-fs-report.txt/]
    S6 --> EC2[☁️ AWS EC2<br/>running app]
```

### Stages

| # | Stage | Tool | Purpose | Output |
|:-:|-------|------|---------|--------|
| 1 | **Code Clone from GitHub** | Git | Pull the latest `main` | Workspace |
| 2 | **SonarQube Quality Checks** | SonarQube Scanner | Static analysis (SAST) of the JS/TS code, skipping `node_modules`, `dist` and `coverage` | SonarQube dashboard |
| 3 | **SonarQube Quality Gate** | SonarQube webhook | Wait for the pass/fail verdict on the analysis | Gate status |
| 4 | **OWASP Dependency Check** | Dependency-Check | Software composition analysis (SCA) against known CVEs | `dependency-check-report.html` (archived artifact) + trend graph |
| 5 | **Trivy FS Scan** | Trivy | Vulnerability, secret and misconfiguration scan of the source tree | `trivy-fs-report.txt` (archived artifact) |
| 6 | **Deploy using docker compose** | Docker Compose | Rebuild images and restart the stack | Live app on port 80 |

### 📸 Pipeline in action

<p align="center">
  <img src="docs/jenkins-pipeline.png" alt="Jenkins Stage View of the DevSecOps-01 pipeline" width="95%"/>
</p>

*Jenkins Stage View of the `DevSecOps-01` job on AWS EC2: all six stages, average run time ≈ 1 min 44 s, with the OWASP report saved as a build artifact. Builds #21–#23 failed at the deploy stage. After debugging, build #24 ran green end to end.*

---

## 📸 Proof of Work

Captured from the live pipeline on AWS EC2: Jenkins on `:8080`, SonarQube on `:9000`, and the app on port 80.

🎬 **Screen recording:** [Video-proof/DesSecOps.mp4](Video-proof/DesSecOps.mp4). It shows the live Wanderlust site, the running containers, the SonarQube results, the Jenkins build history and the OWASP report.

<table>
<tr><td align="center" width="50%"><a href="Screenshot-proof/01-jenkins-pipeline-stage-view.png"><img src="Screenshot-proof/01-jenkins-pipeline-stage-view.png" alt="Jenkins Stage View: all 6 DevSecOps stages, build #24 green"/></a><br/><sub>Jenkins Stage View: all 6 DevSecOps stages, build #24 green</sub></td><td align="center" width="50%"><a href="Screenshot-proof/02-sonarqube-projects-overview.png"><img src="Screenshot-proof/02-sonarqube-projects-overview.png" alt="SonarQube project overview: bugs, vulnerabilities, hotspots, smells, duplication"/></a><br/><sub>SonarQube project overview: bugs, vulnerabilities, hotspots, smells, duplication</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/03-sonarqube-quality-gate-dashboard.png"><img src="Screenshot-proof/03-sonarqube-quality-gate-dashboard.png" alt="SonarQube quality gate results on new code"/></a><br/><sub>SonarQube quality gate results on new code</sub></td><td align="center" width="50%"><a href="Screenshot-proof/04-sonarqube-hotspot-cors.png"><img src="Screenshot-proof/04-sonarqube-hotspot-cors.png" alt="Security hotspot: permissive CORS in <code>backend/server.js</code>"/></a><br/><sub>Security hotspot: permissive CORS in <code>backend/server.js</code></sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/05-sonarqube-hotspot-cors-detail.png"><img src="Screenshot-proof/05-sonarqube-hotspot-cors-detail.png" alt="Hotspot detail with the flagged line in context"/></a><br/><sub>Hotspot detail with the flagged line in context</sub></td><td align="center" width="50%"><a href="Screenshot-proof/06-sonarqube-hotspot-fingerprinting.png"><img src="Screenshot-proof/06-sonarqube-hotspot-fingerprinting.png" alt="Security hotspot: Express technology fingerprinting"/></a><br/><sub>Security hotspot: Express technology fingerprinting</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/07-owasp-dependency-check-summary.png"><img src="Screenshot-proof/07-owasp-dependency-check-summary.png" alt="OWASP Dependency-Check: 61 dependencies scanned, 154 CVEs found"/></a><br/><sub>OWASP Dependency-Check: 61 dependencies scanned, 154 CVEs found</sub></td><td align="center" width="50%"><a href="Screenshot-proof/08-owasp-vulnerable-dependencies.png"><img src="Screenshot-proof/08-owasp-vulnerable-dependencies.png" alt="Vulnerable npm packages by severity (CRITICAL / HIGH / MEDIUM)"/></a><br/><sub>Vulnerable npm packages by severity (CRITICAL / HIGH / MEDIUM)</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/09-docker-compose-deployed.png"><img src="Screenshot-proof/09-docker-compose-deployed.png" alt="Deploy stage result: backend, frontend and healthy MongoDB running via Docker Compose"/></a><br/><sub>Deploy stage result: backend, frontend and healthy MongoDB running via Docker Compose</sub></td></tr>
</table>

> **What the scans found:** SonarQube flagged 2 security hotspots (permissive CORS, Express fingerprinting), and OWASP Dependency-Check found 154 known CVEs across 48 npm dependencies. The quality gate is set to report rather than block, so the next step is fixing these findings and then making the gate fail the build ([Roadmap](#%EF%B8%8F-roadmap)).

---

## ☁️ Deployment Architecture

```mermaid
flowchart LR
    U([👤 User]) -->|HTTP :80| NG

    subgraph EC2["☁️ AWS EC2 — Docker Compose"]
        NG["🌐 frontend<br/>Nginx serving the React build"]
        BE["⚙️ backend<br/>Node 20 · Express :5000"]
        MG[("🍃 mongo:7<br/>volume: mongo-data")]
        RD[("⚡ redis:7-alpine<br/>post cache")]
    end

    NG -->|"/  → static SPA"| NG
    NG -->|"/api/* → reverse proxy"| BE
    BE --> MG
    BE --> RD
```

- **Single public port:** only Nginx is exposed (`80`). The API, MongoDB and Redis are reachable only on the private Compose network.
- **Reverse proxy:** Nginx serves the static React build and proxies `/api/*` to the backend, so there are **no CORS problems in production** and no exposed backend URL.
- **Health-aware startup:** the backend waits until MongoDB passes its `mongosh ping` **healthcheck**.
- **Persistence:** blog data lives in the named volume `mongo-data` and survives redeploys.
- **Caching:** Redis caches the *all*, *featured* and *latest* post queries and clears them when posts are written.

---

## 🛡️ Security Controls

| Layer | Control | Where |
|-------|---------|-------|
| **Code** | SAST + quality gate | SonarQube stages |
| **Dependencies** | CVE scanning of npm packages (NVD) | OWASP Dependency-Check |
| **Secrets** | Detection of committed keys and tokens | Trivy `--scanners secret` |
| **Config / IaC** | Dockerfile and config misconfiguration checks | Trivy `--scanners misconfig` |
| **Images** | Small `node:20-alpine` / `nginx:alpine` bases, multi-stage frontend build (no build tools in the final image), `npm ci --omit=dev` for the API | Dockerfiles |
| **Build context** | `.dockerignore` keeps `.env`, `.git` and `node_modules` out of images | `backend/`, `frontend/` |
| **Runtime config** | Secrets such as `JWT_SECRET` are passed in as environment variables, not hard-coded | `docker-compose.yml` |
| **Network** | Only port 80 is published; data stores are private | Compose network |
| **App hardening** | `x-powered-by` disabled, CORS allow-list, response compression | `backend/server.js` |
| **Pipeline** | `disableConcurrentBuilds`, build retention, timestamps, quality-gate timeout | `Jenkinsfile` |

---

## 🧰 Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=jenkins,docker,aws,linux,nginx,react,ts,vite,tailwind,nodejs,express,mongodb,redis,jest,git,github&perline=16" alt="tech stack icons"/>
</p>

| Category | Tools |
|----------|-------|
| **CI/CD** | Jenkins (declarative pipeline, GitHub webhook trigger) |
| **Security** | SonarQube, OWASP Dependency-Check, Trivy |
| **Containers** | Docker, Docker Compose, multi-stage builds, Nginx |
| **Cloud** | AWS EC2 (Ubuntu) |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Hook Form + Zod, Axios |
| **Backend** | Node.js 20, Express, Mongoose, JWT auth (email/password, Google & GitHub OAuth), Redis caching |
| **Data** | MongoDB 7, Redis 7 |
| **Testing & quality** | Jest, Supertest, React Testing Library, ESLint, Prettier |

---

## 📂 Project Structure

```text
wanderlust/
├── Jenkinsfile              # DevSecOps pipeline (6 stages)
├── docker-compose.yml       # mongo + redis + backend + frontend
├── backend/
│   ├── Dockerfile           # node:20-alpine, production deps only
│   ├── server.js            # Express app, CORS allow-list, compression
│   ├── routes/              # /api/posts, /api/auth
│   ├── controllers/         # posts + auth (JWT, Google, GitHub OAuth)
│   ├── models/              # Post, User (Mongoose)
│   ├── services/redis.js    # Redis client (optional; caching turns off without it)
│   ├── utils/               # cache middleware, cookie options
│   └── tests/               # unit + integration (Jest, Supertest)
├── frontend/
│   ├── Dockerfile           # multi-stage: Vite build → nginx:alpine
│   ├── nginx.conf           # SPA routing + /api reverse proxy
│   └── src/                 # pages, components, layouts, tests
├── Screenshot-proof/        # Jenkins, SonarQube, OWASP and deploy screenshots
├── Video-proof/             # screen recording walkthrough
└── docs/                    # banner + pipeline screenshot
```

---

## ⚙️ Setting up the Pipeline

### 1️⃣ Provision the server (AWS EC2)
Ubuntu instance, **t2.large or bigger** (SonarQube + Jenkins + the app need ~8 GB RAM). Open ports **8080** (Jenkins), **9000** (SonarQube) and **80** (app) in the security group.

### 2️⃣ Install tooling

```bash
# Docker + Compose
sudo apt-get update && sudo apt-get install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER && sudo usermod -aG docker jenkins   # after Jenkins is installed

# Jenkins (needs Java 17)
sudo apt-get install -y fontconfig openjdk-17-jre
# → follow https://www.jenkins.io/doc/book/installing/linux/#debianubuntu

# SonarQube (as a container)
docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community

# Trivy
# → follow https://trivy.dev/latest/getting-started/installation/
```

### 3️⃣ Configure Jenkins

| Where | Setting |
|-------|---------|
| **Plugins** | SonarQube Scanner, OWASP Dependency-Check, Pipeline: Stage View, GitHub |
| **Tools** | SonarQube Scanner → name **`Sonar`** · Dependency-Check → name **`OWASP`** (install automatically) |
| **System** | SonarQube server → name **`Sonar`**, URL `http://<ip>:9000`, token stored as a *Secret text* credential |
| **SonarQube** | Administration → Webhooks → `http://<jenkins-ip>:8080/sonarqube-webhook/` |
| **GitHub** | Repo → Settings → Webhooks → `http://<jenkins-ip>:8080/github-webhook/` |
| **Job** | New *Pipeline* → *Pipeline script from SCM* → this repo, branch `main`, script path `Jenkinsfile` |

Push a commit and watch the stages turn green. ✅

---

## 💻 Run Locally with Docker Compose

```bash
git clone https://github.com/Swapnilaher2004/Wanderlust-updated.git
cd Wanderlust-updated
export JWT_SECRET=$(openssl rand -hex 32)   # optional; a dev default is used otherwise
docker compose up -d --build
```

Open **http://localhost** 🎉

| Service | Image | Port |
|---------|-------|------|
| frontend | built from `frontend/` → `nginx:alpine` | **80** (public) |
| backend | built from `backend/` → `node:20-alpine` | 5000 (internal) |
| mongo | `mongo:7` | 27017 (internal) |
| redis | `redis:7-alpine` | 6379 (internal) |

Stop with `docker compose down` (add `-v` to wipe the database volume).

---

## 🔌 API Reference

| Method | Endpoint | Description |
|:------:|----------|-------------|
| `GET` | `/api/posts` | All posts *(cached)* |
| `GET` | `/api/posts/featured` | Featured posts *(cached)* |
| `GET` | `/api/posts/latest` | Latest posts *(cached)* |
| `GET` | `/api/posts/categories/:category` | Posts by category |
| `GET` | `/api/posts/:id` | Single post |
| `POST` | `/api/posts` | Create post |
| `PATCH` | `/api/posts/:id` | Update post |
| `DELETE` | `/api/posts/:id` | Delete post |
| `POST` | `/api/auth/email-password/signup` · `/signin` | Email/password auth (JWT cookies) |
| `GET` | `/api/auth/google` · `/api/auth/github` | OAuth sign-in |

---

## 💡 Key Learnings

- **Shift-left security:** combining **SAST** (SonarQube), **SCA** (OWASP) and **filesystem / secret / misconfiguration scanning** (Trivy) gives several overlapping checks before deployment.
- **Asynchronous quality gates:** SonarQube analysis runs on the server, and the pipeline uses a **webhook callback** with a timeout instead of polling.
- **Pipeline debugging:** working through failed deploy runs (#21–#23 in the screenshot) to a fully green build.
- **Container hardening:** multi-stage builds, Alpine bases, production-only dependencies and strict `.dockerignore` files keep images small and lower the attack surface.
- **Reverse proxying with Nginx** removes cross-origin issues and hides internal services.
- **Service health dependencies** in Compose prevent race conditions at startup.

---

## 🗺️ Roadmap

- [ ] **Fail the build on findings:** `abortPipeline: true` on the quality gate, and Trivy `--exit-code 1 --severity HIGH,CRITICAL`
- [ ] **Image scanning:** run `trivy image` on the built images before deploy
- [ ] **Container registry:** push versioned images to Docker Hub / Amazon ECR instead of building on the server
- [ ] **Secrets management:** Jenkins credentials or AWS Secrets Manager for `JWT_SECRET` and OAuth keys
- [ ] **Kubernetes + GitOps:** deploy to EKS with ArgoCD
- [ ] **Observability:** Prometheus + Grafana dashboards, plus email/Slack pipeline notifications
- [ ] **Infrastructure as Code:** provision the EC2 server with Terraform

---

## 📄 License

MIT. See [LICENSE](LICENSE). The application code comes from the open-source [Wanderlust](https://github.com/krishnaacharyaa/wanderlust) project. The DevSecOps pipeline, containerisation and deployment are by Swapnil Aher.

---

<div align="center">

### 👨‍💻 Author

**Swapnil Aher**
*DevOps & DevSecOps Engineer*

[![GitHub](https://img.shields.io/badge/GitHub-Swapnilaher2004-181717?style=for-the-badge&logo=github)](https://github.com/Swapnilaher2004)

⭐ **If this pipeline helped you, consider giving the repo a star!** ⭐

</div>
