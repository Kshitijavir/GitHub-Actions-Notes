# 🚀 GitHub Actions Fundamentals

<div align="center">

![CI/CD](https://img.shields.io/badge/CI/CD-239120?style=for-the-badge&logo=github-actions&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

**Master the core concepts of CI/CD and GitHub Actions** 🔥

</div>

---

## 📋 Table of Contents

- [🚀 What is CI/CD?](#-what-is-cicd)
- [🚀 What is GitHub Actions?](#-what-is-github-actions)
- [🚀 Workflow Lifecycle](#-workflow-lifecycle)
- [📂 .github/workflows/ Structure](#-githubworkflows-structure)
- [🚀 YAML Basics](#-yaml-basics)
- [🚀 Workflow Structure](#-workflow-structure)
- [🔍 Deep Dive: Workflow Components](#-deep-dive-workflow-components)
- [🎯 Interview Questions](#-interview-questions)

---

## 🚀 What is CI/CD?

CI/CD is a software development practice used to **automate** building, testing, and deploying applications. It helps developers avoid manual work and release code faster with fewer bugs.

### 🔹 CI = Continuous Integration

**Continuous Integration** means developers continuously push code changes to GitHub/GitLab/Bitbucket. Whenever code is pushed:

```mermaid
graph LR
    A[👨‍💻 Push Code] --> B[🛠️ Auto Build]
    B --> C[🧪 Auto Test]
    C --> D[🐛 Detect Bugs Early]
```

✅ Code is automatically built
✅ Tests are automatically executed
✅ Bugs are detected early

#### 🔥 Example

```bash
# You push code to GitHub
git push origin main
```

**Immediately:**
- ✅ Application builds automatically
- ✅ Python tests run
- ✅ Code quality checks happen
- ✅ Failures are reported

> **This is CI.** 🚀

### 🔹 CD = Continuous Delivery / Continuous Deployment

After CI succeeds, the application is automatically deployed. This is called **CD**.

#### Two Types of CD

| Type | Description | Flow |
|------|-------------|------|
| **Continuous Delivery** | Deployment is ready automatically, but human approval is needed | Code → Build → Test → **Ready for Deployment** → You click deploy |
| **Continuous Deployment** | Everything is automatic | Code → Build → Test → **Deploy Automatically** |

#### 🔥 Real Flow of CI/CD

```mermaid
graph TD
    A[👨‍💻 Developer Pushes Code] --> B[⚡ GitHub Actions Triggered]
    B --> C[📦 Code Build Starts]
    C --> D[🧪 Tests Execute]
    D --> E[🐳 Docker Image Created]
    E --> F[🚀 Deploy to Server / AWS / Kubernetes]
```

---

## 🚀 What is GitHub Actions?

**GitHub Actions** is GitHub's built-in CI/CD automation tool. It automates workflows directly inside GitHub repositories.

### 🔥 In Simple Words

> **GitHub Actions = Robot 🤖 inside GitHub**

Whenever something happens:
- ✅ Code pushed
- ✅ Pull request created
- ✅ Merge completed
- ✅ Manual trigger clicked

GitHub Actions **automatically performs tasks**.

### 🔹 What Can GitHub Actions Do?

| Category | Examples |
|----------|----------|
| 🐍 **Scripts** | Run Python scripts, Execute tests |
| 🐳 **Containers** | Build Docker images |
| ☁️ **Cloud** | Deploy applications, Trigger AWS Lambda |
| 📊 **Data** | Run Databricks deployment |
| 🔔 **Notifications** | Send Slack/Teams notifications |
| ☸️ **Kubernetes** | Deploy Kubernetes apps |
| 🏗️ **Infrastructure** | Run Terraform/CDK |

### 🎯 Final Simple Definition

| Concept | Definition |
|---------|------------|
| **CI/CD** | Automation process for: Build → Test → Deploy |
| **GitHub Actions** | GitHub's automation tool used to implement CI/CD pipelines |

---

## 🚀 GitHub Actions Workflow Lifecycle

A GitHub Actions workflow follows a lifecycle from **trigger → execution → completion**.

### 🔥 Complete Workflow Lifecycle

```mermaid
graph TD
    A[👨‍💻 Developer Pushes Code] --> B[🔍 GitHub Detects Event]
    B --> C[📄 Workflow File Read]
    C --> D[🖥️ Runner Machine Starts]
    D --> E[⚙️ Jobs Execute]
    E --> F[📝 Steps Execute]
    F --> G[🛠️ Build/Test/Deploy Happens]
    G --> H{✅ Success or ❌ Failure}
```

---

## 📂 .github/workflows/

GitHub Actions workflow files **MUST** be stored inside:

```
.github/workflows/
```

### ✅ Example

```
.github/workflows/deploy.yml
.github/workflows/ci-pipeline.yml
.github/workflows/test.yml
```

> ⚠️ **Without this folder, GitHub Actions will NOT detect workflows.**

### 🔥 Example Repository Structure

```
my-repo/
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       ├── test.yml
│       └── lint.yml
├── src/
├── tests/
├── requirements.txt
└── README.md
```

---

## 🚀 YAML Basics

GitHub Actions workflows are written in **YAML**.

| Detail | Info |
|--------|------|
| **Extension** | `.yml` or `.yaml` |
| **Type** | Configuration language |
| **Purpose** | Define workflow instructions |

### 🔥 YAML Rules

#### 1️⃣ Indentation is VERY Important

Use **spaces** properly (not tabs).

```yaml
# ✅ Correct
name: My Workflow
on: push

# ❌ Wrong
name: My Workflow
 on: push
```

#### 2️⃣ Key-Value Format

```yaml
name: My Workflow
on: push
```

#### 3️⃣ Lists Use `-`

```yaml
branches:
  - main
  - dev
```

---

## 🚀 Workflow Structure

Every workflow mainly contains:

```mermaid
graph TD
    A[name: Workflow Name] --> B[on: Event Trigger]
    B --> C[jobs:]
    C --> D[job-name:]
    D --> E[runs-on: Runner]
    E --> F[steps:]
    F --> G[uses / run]
```

### 🔥 Full Workflow Example

```yaml
name: Python CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5

      - name: Install Packages
        run: pip install -r requirements.txt

      - name: Run Tests
        run: pytest
```

---

## 🔍 Deep Dive: Workflow Components

### 1️⃣ `name`

Defines the workflow name displayed in GitHub Actions UI.

```yaml
name: Python CI Pipeline
```

**Where it appears:**
```
Actions Tab
   ↓
Python CI Pipeline
```

### 2️⃣ `on`

Defines **WHEN** the workflow should run (event trigger).

```yaml
on: push
```

> 👉 Run workflow whenever code is pushed.

#### 🔥 Common Triggers

| Trigger | Description |
|---------|-------------|
| `push` | Code pushed to repository |
| `pull_request` | PR created/updated |
| `workflow_dispatch` | Manual trigger |
| `schedule` | Cron-based schedule |
| `release` | Release published |

#### 🔥 Trigger with Branch Filter

```yaml
on:
  push:
    branches:
      - main
```

> 👉 Run only when code pushed to `main` branch.

### 3️⃣ `jobs`

Workflow contains one or multiple **jobs**.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."
```

| Feature | Behavior |
|---------|----------|
| **Default** | Jobs run **in parallel** |
| **Sequential** | Use `needs:` to order jobs |

```yaml
jobs:
  build:
    ...
  test:
    needs: build    # Runs AFTER build succeeds
    ...
  deploy:
    needs: test     # Runs AFTER test succeeds
    ...
```

### 4️⃣ `runs-on`

Defines **WHICH machine** executes the workflow (called **Runner**).

```yaml
runs-on: ubuntu-latest
```

> 👉 GitHub creates an Ubuntu VM.

#### 🔥 Available Runners

| Runner | OS | Use Case |
|--------|----|----------|
| `ubuntu-latest` | Linux | Most common, fast, cheap |
| `windows-latest` | Windows | .NET, Windows apps |
| `macos-latest` | macOS | iOS, macOS builds |

#### 🔥 What Happens Internally?

```mermaid
graph TD
    A[⚡ Workflow Triggered] --> B[🖥️ GitHub Creates VM]
    B --> C[📥 Code Downloaded]
    C --> D[⚙️ Commands Executed]
```

### 5️⃣ `steps`

Steps are actual **commands/actions** executed sequentially.

```yaml
steps:
  - name: Checkout Code
    uses: actions/checkout@v4

  - name: Install Dependencies
    run: pip install -r requirements.txt
```

#### 🔥 Two Types of Steps

| Type | Keyword | Example | Purpose |
|------|---------|---------|---------|
| **Action** | `uses` | `uses: actions/checkout@v4` | Use prebuilt GitHub action |
| **Command** | `run` | `run: pip install -r requirements.txt` | Execute shell command |

---

## 🚀 Workflow Lifecycle Deep Dive

### Step 1️⃣ Developer Pushes Code

```bash
git push origin main
```

### Step 2️⃣ GitHub Detects Event

Checks if the event matches the `on:` trigger.

### Step 3️⃣ Workflow File Loaded

GitHub reads `.github/workflows/deploy.yml`

### Step 4️⃣ Runner Starts

```yaml
runs-on: ubuntu-latest
```

Ubuntu VM is created.

### Step 5️⃣ Jobs Execute

Jobs begin execution (parallel or sequential based on `needs`).

### Step 6️⃣ Steps Execute One-by-One

Steps run in order within each job.

### Step 7️⃣ Workflow Completes

```
✅ Success
❌ Failure
```

Logs visible in **Actions tab**.

---

## 🔥 SUPER IMPORTANT: Job vs Step

| Aspect | Job | Step |
|--------|-----|------|
| **Definition** | A unit of work in a workflow | Individual tasks within a job |
| **Execution** | Can run in parallel with other jobs | Runs sequentially within a job |
| **Runner** | Each job gets its own runner | Shares the job's runner |
| **Failure** | Other jobs may continue | Stops the entire job |

---

## 🔥 Real Industry Example

```mermaid
graph TD
    A[👨‍💻 Push Code] --> B[🧪 Run PySpark Tests]
    B --> C[🐳 Build Docker Image]
    C --> D[📤 Push to ECR]
    D --> E[⚡ Deploy Lambda]
    E --> F[📊 Trigger Databricks Job]
```

**All automated using GitHub Actions** 🚀

---

## 🎯 Interview Questions

### Q1: What is CI/CD?
**Answer:** CI/CD is an automation practice for building, testing, and deploying applications. CI (Continuous Integration) automatically builds and tests code changes. CD (Continuous Delivery/Deployment) automatically deploys the application after CI succeeds.

### Q2: What is GitHub Actions?
**Answer:** GitHub Actions is GitHub's built-in CI/CD automation tool that runs workflows based on events like push, PR, or schedule.

### Q3: Difference between Job and Step?
**Answer:** A **job** is a unit of work that runs on a runner. A **step** is an individual task within a job. Jobs can run in parallel; steps run sequentially.

### Q4: Where should workflow files be stored?
**Answer:** In `.github/workflows/` directory at the root of the repository.

### Q5: What is a Runner?
**Answer:** A runner is the machine/server that executes GitHub Actions workflows. It can be GitHub-hosted (ubuntu-latest, windows-latest) or self-hosted.

---

## 🎯 Most Important Things to Remember

| # | Concept | Details |
|---|---------|---------|
| ✅ | `.github/workflows/` | Mandatory folder for workflow files |
| ✅ | YAML indentation | Use spaces, not tabs |
| ✅ | `name` | Workflow name |
| ✅ | `on` | Event trigger |
| ✅ | `jobs` | Execution units |
| ✅ | `runs-on` | Machine/Runner |
| ✅ | `steps` | Commands/Actions |

> **These are the CORE fundamentals asked in interviews** 🔥

---

## 🚀 Complete Practical Workflow — Real Project Example

Here's how a **real CI/CD pipeline** looks for a Python application:

```yaml
# .github/workflows/ci-pipeline.yml
name: Python CI/CD Pipeline

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main]
  workflow_dispatch:  # Manual trigger

env:
  PYTHON_VERSION: "3.11"

jobs:
  # ──────────────────────────────────────────
  # JOB 1: Test
  # ──────────────────────────────────────────
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: pytest tests/ --verbose

  # ──────────────────────────────────────────
  # JOB 2: Build & Deploy (only on main)
  # ──────────────────────────────────────────
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Deploy to server
        run: echo "Deploying to production... 🚀"
```

### 🔄 What Happens When You Push?

```mermaid
graph TD
    A[👨‍💻 git push origin main] --> B[⚡ Workflow Triggered]
    B --> C[🧪 Job 1: Test]
    C --> D{All tests pass?}
    D -->|✅ Yes| E[🚀 Job 2: Deploy]
    D -->|❌ No| F[❌ Pipeline Fails]
    E --> G[🌐 Production Deployed!]
    
    style A fill:#4CAF50,color:#fff
    style G fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
```

### ▶️ How to Use This in Your Project

```bash
# 1️⃣ Create the workflows folder
mkdir -p .github/workflows/

# 2️⃣ Add the YAML file
# Save the above code as .github/workflows/ci-pipeline.yml

# 3️⃣ Push to GitHub
git add .github/
git commit -m "Add CI/CD pipeline"
git push origin main

# 4️⃣ Watch it run!
# Go to your repo → Actions tab → See the workflow running
```

This is the **exact pattern** used in real DevOps teams! 🏢

---

<div align="center">

[⬅️ Back to Main](../README.md) | [Next: Event Triggers ➡️](../2-Event-Triggers/README.md)

</div>
