# 🚀 Secrets and Environment Variables in GitHub Actions

<div align="center">

![Secrets](https://img.shields.io/badge/GitHub_Secrets-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![OIDC](https://img.shields.io/badge/OIDC_Auth-239120?style=for-the-badge&logo=amazonaws&logoColor=white)
![Security](https://img.shields.io/badge/Security-CB171E?style=for-the-badge&logo=github-actions&logoColor=white)

**One of the MOST IMPORTANT interview topics — secure CI/CD authentication** 🔥

</div>

---

## 📋 Table of Contents

- [🚀 What are GitHub Secrets?](#-what-are-github-secrets)
- [🏢 Repository vs Organization Secrets](#-repository-vs-organization-secrets)
- [📝 Environment Variables](#-environment-variables)
- [🔑 OLD Authentication Approach](#-old-authentication-approach)
- [🆕 MODERN OIDC Authentication](#-modern-oidc-authentication)
- [🔀 Conditional Execution](#-conditional-execution)
- [🎯 Interview Questions](#-interview-questions)

---

## 🚀 What are GitHub Secrets?

GitHub Secrets are **encrypted sensitive values** securely stored inside GitHub.

### 🔥 Used For

| Secret Type | Examples |
|-------------|----------|
| ☁️ AWS authentication | `AWS_ACCOUNT_ID`, `ARTIFACT_BUCKET` |
| 🔑 API keys | Third-party service keys |
| 🎫 Tokens | `DATABRICKS_TOKEN`, `SLACK_WEBHOOK` |
| 🔐 Passwords | Database passwords |
| 📜 Certificates | SSL/TLS certs |

### ⚠️ NEVER HARDCODE CREDENTIALS

```yaml
# ❌ WRONG - Never do this!
aws-access-key-id: ABCD1234
aws-secret-access-key: xyz123
```

> **Hardcoding credentials is a HUGE security risk** 🚨

### ✅ Correct Way: Use Secrets

```yaml
# ✅ CORRECT - Use GitHub Secrets
aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

---

## 🏢 Repository vs Organization Secrets

### 🔹 Repository Secrets

Stored at the **repository level** — accessible only within that repository.

```mermaid
graph TD
    A[📁 Repository: data-engineering-project] --> B[🔒 DATABRICKS_TOKEN]
    A --> C[🔒 DOCKER_PASSWORD]
    A --> D[🔒 SLACK_WEBHOOK]
```

### 🔹 Organization Secrets

**Shared across multiple repositories** — used heavily in enterprises 🔥

```mermaid
graph TD
    A[🏢 Organization] --> B[🔒 AWS_ACCOUNT_ID]
    A --> C[🔒 ARTIFACT_BUCKET]
    A --> D[🔒 CLOUDFORMATION_ROLE_ARN]
    B --> E[📁 Repo 1]
    B --> F[📁 Repo 2]
    B --> G[📁 Repo 3]
```

#### 🔥 Real Scenario

> Company has **100 repositories** all needing common deployment configuration. Instead of duplicating secrets in every repo, **Organization-level secrets** are used.

#### ✅ Benefits

| Benefit | Description |
|---------|-------------|
| 🎯 **Centralized management** | Single source of truth |
| 🔧 **Easier maintenance** | Update once, apply everywhere |
| 📐 **Standardized configuration** | Consistent across org |

---

## 📝 Environment Variables

Environment variables store **reusable configuration values** — usually **NON-sensitive**.

### 🔥 Syntax

```yaml
env:
  AWS_REGION: ap-south-1
  PYTHON_VERSION: '3.11'
```

### 🔥 Usage

```yaml
steps:
  - name: Deploy
    run: echo $AWS_REGION
```

### 🔥 Difference Between Secrets and Environment Variables

| Aspect | Secrets 🔒 | Environment Variables 📝 |
|--------|-----------|------------------------|
| **Purpose** | Store sensitive values | Store configuration values |
| **Encrypted** | ✅ Yes | ❌ No |
| **Examples** | Passwords, tokens, API keys | Region, version, paths |
| **Access in logs** | Masked (***) | Visible |
| **Storage** | GitHub encrypted store | Workflow file |

---

## 🔑 OLD Authentication Approach (Traditional Method)

Earlier companies used **AWS Access Keys** stored inside GitHub Secrets.

### 🔥 OLD Workflow Example

```yaml
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ap-south-1
```

### 🚨 Problems with OLD Approach

| Problem | Issue |
|---------|-------|
| 1️⃣ **Permanent Credentials** | Long-term AWS keys stored in GitHub. If leaked, permanent AWS access possible |
| 2️⃣ **Manual Rotation Required** | Companies must rotate credentials periodically. GitHub secrets must be manually updated |
| 3️⃣ **Temporary Session Tokens Expire** | `AWS_SESSION_TOKEN` expires frequently, causing `ExpiredToken Exception` |

---

## 🆕 MODERN OIDC Authentication

**MOST IMPORTANT FOR INTERVIEWS** 🚀

Modern companies now use **GitHub OIDC + AWS IAM Roles** instead of storing AWS keys.

### 🔥 What is OIDC?

> **OIDC = OpenID Connect** — GitHub securely authenticates directly with AWS using IAM roles. **No permanent AWS keys stored.**

### 🔥 OIDC Flow

```mermaid
graph TD
    A[⚡ GitHub Actions Workflow Starts] --> B[🔑 GitHub Requests Temporary AWS Access]
    B --> C[✅ AWS IAM Role Validates GitHub Identity]
    C --> D[🔐 AWS Generates Temporary Credentials]
    D --> E[⚙️ Workflow Executes Securely]
```

### 🔥 HUGE BENEFITS OF OIDC

```mermaid
graph LR
    A[OIDC Authentication] --> B[✅ Fresh temporary credentials every run]
    A --> C[❌ No expired session token]
    A --> D[❌ No manual AWS key updates]
    A --> E[❌ No permanent secrets stored]
```

### 🔥 Modern OIDC Workflow Example

```yaml
name: AWS Deployment

on:
  push:
    branches:
      - main

permissions:
  id-token: write       # 🔑 Required for OIDC
  contents: read        # 📖 Required for checkout

env:
  AWS_REGION: ap-south-1

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: ${{ env.AWS_REGION }}

      - name: Deploy Application
        run: python deploy.py
```

### 🔥 MOST IMPORTANT LINE

```yaml
role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
```

> 👉 GitHub **temporarily assumes** an AWS IAM role. AWS automatically provides **temporary credentials**.

### 🔥 Real Enterprise Scenario

```mermaid
graph TD
    A[👨‍💻 Developer Pushes Code] --> B[⚡ GitHub Actions Triggered]
    B --> C[🔑 OIDC Authentication Happens]
    C --> D[🔐 Temporary AWS Credentials Generated]
    D --> E[🚀 Deploy Lambda / CDK / Databricks Resources]
```

### 🔥 Environment-Level Deployments

GitHub environments can also be used for different deployment stages:

```yaml
environment: production
```

| Environment | IAM Role | Approvals |
|-------------|----------|-----------|
| `dev` | Dev IAM Role | Auto-deploy |
| `qa` | QA IAM Role | Auto-deploy |
| `prod` | Prod IAM Role | Manual approval |

---

## 🔀 Conditional Execution

**VERY IMPORTANT real-world topic** 🔥

Conditional execution means running jobs/steps **ONLY when certain conditions are true**.

### 🔥 What is `if` Condition?

```yaml
if: condition
```

### 🔥 Example

```yaml
if: github.ref == 'refs/heads/main'
```

> 👉 Execute only if current branch is `main`.

### 🔥 Real Flow

```mermaid
graph TD
    A[⚡ Push happens] --> B{🔍 GitHub checks condition}
    B -->|✅ TRUE| C[⚙️ Execute]
    B -->|❌ FALSE| D[⏭️ Skip]
```

### 🔥 Branch-Based Deployment

**MOST COMMON real-world use case** 🔥

```yaml
deploy-prod:
  if: github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    - run: echo "Deploying Production 🚀"
```

### 🔥 Real Enterprise Scenario

```mermaid
graph LR
    A[🌿 feature branch] --> B[🧪 run tests only]
    C[🌿 main branch] --> D[🚀 deploy production]
```

### 🔥 Multiple Branch Conditions

```yaml
if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/dev'
```

> 👉 Run workflow for both `main` and `dev` branches.

### 🔥 Environment-Based Deployment

```yaml
jobs:
  deploy-dev:
    if: github.ref == 'refs/heads/dev'
    environment: dev
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to Dev 🚀"

  deploy-prod:
    if: github.ref == 'refs/heads/main'
    environment: production
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to Production 🚀"
```

---

## 🎯 Interview Questions

### Q1: How do you securely authenticate GitHub Actions with AWS?
**Answer:** Modern organizations use **GitHub OIDC with AWS IAM Roles** instead of storing long-term AWS access keys. OIDC generates temporary credentials dynamically for each workflow run.

### Q2: Why is OIDC better than storing AWS keys?
**Answer:**
- ✅ No permanent credentials
- ✅ Temporary credentials generated dynamically
- ✅ More secure
- ✅ No manual key rotation
- ✅ Reduced credential leakage risk

### Q3: Why can session tokens fail in workflows?
**Answer:** Temporary AWS session credentials expire frequently, causing authentication failures if stored statically. OIDC solves this by generating fresh temporary credentials automatically.

### Q4: Difference between OLD and NEW approach?

| Aspect | OLD Approach | NEW OIDC Approach |
|--------|-------------|-------------------|
| Credentials | Permanent AWS keys | Temporary IAM role |
| Security | Risk of leakage | More secure |
| Maintenance | Manual rotation | Automatic |
| Session expiry | Can fail | Always fresh |

### Q5: What is conditional execution?
**Answer:** Using `if` conditions to control when jobs/steps run — for example, deploying to production only from the `main` branch.

---

## 🎯 Most Important Things to Remember

| # | Concept | Details |
|---|---------|---------|
| ✅ | Never hardcode credentials | Always use GitHub Secrets |
| ✅ | GitHub Secrets | Encrypted sensitive values |
| ✅ | Environment variables | Reusable config values |
| ✅ | OLD method | Permanent AWS keys (risky) |
| ✅ | **OIDC** | **Modern enterprise approach** 🔥 |
| ✅ | OIDC benefits | Temporary credentials, no expiry |
| ✅ | Conditional execution | `if:` for branch/env control |
| ✅ | Best practice | GitHub Actions + OIDC + IAM Roles |

---

<div align="center">

[⬅️ Back: Actions Marketplace](../3-Actions-Marketplace/README.md) | [Next: Artifacts & Caching ➡️](../5-Artifacts-and-Caching/README.md)

</div>
