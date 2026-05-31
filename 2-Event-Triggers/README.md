# 🚀 GitHub Actions Event Triggers

<div align="center">

![Triggers](https://img.shields.io/badge/Event_Triggers-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-239120?style=for-the-badge&logo=github-actions&logoColor=white)

**Master WHEN your workflows execute — one of the MOST ASKED interview topics** 🔥

</div>

---

## 📋 Table of Contents

- [🚀 Introduction](#-introduction)
- [1️⃣ push Trigger](#1️⃣-push-trigger)
- [2️⃣ pull_request Trigger](#2️⃣-pull_request-trigger)
- [3️⃣ workflow_dispatch Trigger](#3️⃣-workflow_dispatch-trigger)
- [4️⃣ schedule Trigger](#4️⃣-schedule-trigger)
- [5️⃣ release Trigger](#5️⃣-release-trigger)
- [6️⃣ workflow_call Trigger](#6️⃣-workflow_call-trigger)
- [🖥️ GitHub Hosted Runners](#️-github-hosted-runners)
- [🎯 Interview Questions](#-interview-questions)

---

## 🚀 Introduction

Event Triggers decide **WHEN** a workflow should start.

### 🔥 Basic Syntax

```yaml
on:
  push:
```

> 👉 Start workflow when a `push` event happens.

---

## 1️⃣ `push` Trigger

Runs workflow whenever code is pushed.

### 🔥 Syntax

```yaml
on:
  push:
```

### 🔥 Branch-Specific Push

```yaml
on:
  push:
    branches:
      - main
```

> 👉 Run only when code pushed to `main` branch.

### 🔥 Real-Time Scenario

```mermaid
graph LR
    A[👨‍💻 Developer pushes code] --> B[🧪 Run tests]
    B --> C[📦 Build application]
    C --> D[🚀 Deploy automatically]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ CI pipelines | Auto-build on every push |
| ✅ Unit testing | Run tests automatically |
| ✅ Docker image build | Build containers on code change |
| ✅ PySpark validation | Validate data pipelines |
| ✅ Deploy Lambda/CDK | Deploy serverless apps |
| ✅ Deploy Databricks bundle | Deploy data workflows |

### 🔥 Interview Point

> **When to use `push`?** When automation should happen **immediately** after code changes.

---

## 2️⃣ `pull_request` Trigger

Runs workflow when a PR is created or updated.

### 🔥 Syntax

```yaml
on:
  pull_request:
```

### 🔥 Specific Branch PR

```yaml
on:
  pull_request:
    branches:
      - main
```

> 👉 Run workflow when PR targets `main` branch.

### 🔥 Real-Time Scenario

```mermaid
graph TD
    A[👨‍💻 Developer creates PR] --> B[🧪 Tests execute]
    B --> C[📊 Code quality check]
    C --> D[👀 Review happens]
    D --> E[✅ Merge allowed]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Validate PR code | Ensure code quality |
| ✅ Run unit tests | Catch regressions |
| ✅ SonarQube scan | Code quality analysis |
| ✅ Linting | Style enforcement |
| ✅ Security scanning | Vulnerability detection |

### 🔥 Why Companies Use This?

> Prevents **bad code** from entering the `main` branch 🚀

### 🔥 Interview Point

> **Difference between `push` vs `pull_request`:**
> - `push` = immediate automation after code push
> - `pull_request` = validation **before** merging

---

## 3️⃣ `workflow_dispatch` Trigger

**Manual trigger** — MOST IMPORTANT practical trigger 🔥

### 🔥 Syntax

```yaml
on:
  workflow_dispatch:
```

### 🔥 Real-Time Scenario

```mermaid
graph TD
    A[👨‍💻 Go to Actions tab] --> B[🖱️ Click 'Run Workflow']
    B --> C[⚡ Pipeline starts]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Manual production deployment | Deploy on demand |
| ✅ Trigger Databricks jobs | Manual job execution |
| ✅ Re-run failed deployment | Retry deployments |
| ✅ Adhoc execution | One-off tasks |
| ✅ Emergency hotfix deployment | Quick fixes |

### 🔥 Interview Point

> **When to use `workflow_dispatch`?** When **human/manual control** is needed.

---

## 4️⃣ `schedule` Trigger

Runs workflow automatically on a time basis — like **CRON jobs**.

### 🔥 Syntax

```yaml
on:
  schedule:
    - cron: '0 2 * * *'
```

> 👉 Run daily at **2 AM UTC**

### 🔥 CRON Format

```
┌───────── minute (0-59)
│ ┌───────── hour (0-23)
│ │ ┌───────── day of month (1-31)
│ │ │ ┌───────── month (1-12)
│ │ │ │ ┌───────── day of week (0-6)
│ │ │ │ │
* * * * *
```

### 🔥 Real-Time Scenario

```mermaid
graph TD
    A[🌙 Every night at 2 AM] --> B[⚡ GitHub Actions starts]
    B --> C[📊 Run ETL pipeline]
    C --> D[📋 Generate reports]
    D --> E[💾 Backup database]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Daily ETL jobs | Data processing |
| ✅ Data refresh pipelines | Refresh datasets |
| ✅ Cleanup scripts | Remove old resources |
| ✅ Backup jobs | Database backups |
| ✅ Health checks | System monitoring |

### 🔥 AWS/Data Engineering Scenario

```mermaid
graph TD
    A[🌙 2 AM daily] --> B[⚡ GitHub Actions starts]
    B --> C[📓 Trigger Databricks notebook]
    C --> D[🔥 Run PySpark ETL]
```

### 🔥 Interview Point

> **When to use `schedule`?** For **time-based automation**.

---

## 5️⃣ `release` Trigger

Runs workflow when a GitHub Release is created.

### 🔥 Syntax

```yaml
on:
  release:
    types: [created]
```

### 🔥 Real-Time Scenario

```mermaid
graph LR
    A[🏷️ Version v1.0 released] --> B[📦 Build production package]
    B --> C[🚀 Deploy production app]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Production deployments | Deploy official releases |
| ✅ Publish Docker image | Push to registry |
| ✅ Publish Python package | Upload to PyPI |
| ✅ Create release artifacts | Generate release assets |

### 🔥 Interview Point

> **When to use `release`?** When deployment should happen **ONLY for official versions**.

---

## 6️⃣ `workflow_call` Trigger

Used to create **reusable workflows** — VERY IMPORTANT for enterprise projects 🔥

### 🔥 Problem Without `workflow_call`

```
repo1 → duplicate YAML ❌
repo2 → duplicate YAML ❌
repo3 → duplicate YAML ❌
```

> **Huge maintenance problem** ❌

### 🔥 Solution = `workflow_call`

Create a **common reusable workflow** once.

### 🔥 Syntax

**Reusable Workflow:**
```yaml
on:
  workflow_call:
```

**Calling Workflow:**
```yaml
jobs:
  call-workflow:
    uses: company/repo/.github/workflows/common.yml@main
```

### 🔥 Real-Time Scenario

```mermaid
graph TD
    A[📄 Common Build Workflow] --> B[📁 Repo 1]
    A --> C[📁 Repo 2]
    A --> D[📁 Repo 3]
    A --> E[... 100+ Repositories]
```

### ✅ Example Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Enterprise CI templates | Standardized CI/CD |
| ✅ Common deployment logic | Reusable deployments |
| ✅ Shared Docker build workflow | Container builds |
| ✅ Shared security scan workflow | Security checks |

### 🔥 Interview Point

> **Why use `workflow_call`?** To **avoid duplicate workflows** and improve **maintainability**.

---

## 🔥 SUPER IMPORTANT Interview Summary

| Trigger | When to Use | Interview Answer |
|---------|-------------|------------------|
| `push` | Immediate automation after code push | "Run tests on every push" |
| `pull_request` | Validate code before merging | "Prevent bad code from entering main" |
| `workflow_dispatch` | Manual/human-controlled execution | "Manual production deployment" |
| `schedule` | Time-based automation | "Daily ETL at 2 AM" |
| `release` | Official version deployments | "Deploy only for releases" |
| `workflow_call` | Reusable workflows | "Enterprise CI templates" |

### 🔥 Real Enterprise Pipeline Example

```mermaid
graph TD
    A[👨‍💻 Developer creates PR] --> B[🧪 pull_request trigger runs tests]
    B --> C[✅ Code merged]
    C --> D[⚡ push trigger deploys dev]
    D --> E[🏷️ Release created]
    E --> F[🚀 release trigger deploys prod]
    F --> G[🌙 Nightly schedule trigger runs ETL]
```

---

## 🖥️ GitHub Hosted Runners

A **runner** is the machine/server that executes your GitHub Actions workflow.

### 🔥 What is a Runner?

```mermaid
graph TD
    A[⚡ Code pushed] --> B[⚡ GitHub Actions triggered]
    B --> C[🖥️ Runner machine created]
    C --> D[📥 Repository downloaded]
    D --> E[⚙️ Commands executed]
    E --> F[🗑️ Runner destroyed]
```

### 🔥 Common GitHub Hosted Runners

| Runner | OS | Best For |
|--------|----|----------|
| `ubuntu-latest` | 🐧 Linux | Most common, fast, cheap |
| `windows-latest` | 🪟 Windows | .NET, Windows apps |
| `macos-latest` | 🍎 macOS | iOS, macOS builds |

### 🔥 Why Most Companies Use Ubuntu?

```yaml
runs-on: ubuntu-latest
```

| Reason | Benefit |
|--------|---------|
| ⚡ Fast | Quick execution |
| 💰 Cheap | Cost-effective |
| 🐳 Better Docker support | Container-friendly |
| 🔧 Better DevOps ecosystem | Wide tool support |
| ☁️ Cloud-native | AWS, GCP, Azure ready |

---

## 🎯 Interview Questions

### Q1: Which triggers have you used in your company?
**Answer:** The most commonly used triggers are:
- ✅ `push` — for CI pipelines
- ✅ `pull_request` — for PR validation
- ✅ `workflow_dispatch` — for manual deployments
- ✅ `schedule` — for nightly ETL jobs

### Q2: Difference between `push` and `pull_request`?
**Answer:** `push` triggers immediately when code is pushed. `pull_request` triggers when a PR is created/updated, used for code review validation before merging.

### Q3: What is `workflow_dispatch` and when to use it?
**Answer:** It's a manual trigger that lets you run workflows from the GitHub UI. Used for production deployments, emergency hotfixes, and adhoc tasks.

### Q4: What is a Runner?
**Answer:** A runner is the machine that executes workflow jobs. GitHub provides hosted runners (ubuntu-latest, windows-latest, macos-latest) or you can use self-hosted runners.

### Q5: What is `workflow_call`?
**Answer:** It enables reusable workflows — a central workflow that can be called from multiple repositories, reducing duplication and improving maintainability.

---

<div align="center">

[⬅️ Back: Fundamentals](../1-GitHub-Actions-Fundamentals/README.md) | [Next: Actions Marketplace ➡️](../3-Actions-Marketplace/README.md)

</div>
