# 🚀 GitHub Actions Marketplace

<div align="center">

![Marketplace](https://img.shields.io/badge/Actions_Marketplace-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Reusable](https://img.shields.io/badge/Reusable_Blocks-239120?style=for-the-badge&logo=github-actions&logoColor=white)

**Prebuilt automation blocks — the App Store for GitHub Actions** 🚀

</div>

---

## 📋 Table of Contents

- [🚀 What is GitHub Marketplace?](#-what-is-github-marketplace)
- [🔄 Reusable Actions](#-reusable-actions)
- [🏢 Official vs Third-Party Actions](#-official-vs-third-party-actions)
- [⭐ MOST IMPORTANT ACTIONS](#-most-important-actions)
- [🎯 Interview Questions](#-interview-questions)

---

## 🚀 What is GitHub Marketplace?

GitHub Marketplace provides **reusable GitHub Actions** created by:

| Creator | Examples |
|---------|----------|
| ✅ GitHub | `actions/checkout`, `actions/setup-python` |
| ✅ AWS | `aws-actions/configure-aws-credentials` |
| ✅ Docker | `docker/login-action`, `docker/build-push-action` |
| ✅ Microsoft | Azure-related actions |
| ✅ Community | Various open-source actions |

> Instead of writing everything manually, you can directly use **ready-made actions**.

### 🔥 Simple Meaning

> **Marketplace = App Store for GitHub Actions** 🚀

### 🔥 Real Flow

```mermaid
graph TD
    A[Need to checkout code?] --> B[Use actions/checkout]
    C[Need Python setup?] --> D[Use actions/setup-python]
    E[Need AWS login?] --> F[Use aws-actions/configure-aws-credentials]
```

---

## 🔄 Reusable Actions

Reusable actions are **prebuilt automation blocks**. Instead of writing long shell scripts:

```bash
# ❌ Instead of writing this manually
git clone ...
install python ...
configure aws ...
```

You simply use:

```yaml
# ✅ Use prebuilt actions
uses: actions/checkout@v4
uses: actions/setup-python@v5
uses: aws-actions/configure-aws-credentials@v4
```

### 🔥 Benefits

| Benefit | Description |
|---------|-------------|
| ⏱️ **Saves time** | No need to write from scratch |
| 📐 **Standardized** | Consistent across projects |
| 🔒 **Trusted** | Verified by GitHub/community |
| 📝 **Less YAML code** | Cleaner workflow files |
| 🔧 **Easy maintenance** | Updates handled by maintainers |

---

## 🏢 Official vs Third-Party Actions

**VERY IMPORTANT INTERVIEW QUESTION** 🔥

### 1️⃣ Official Actions

Created by **GitHub** or **official organizations**.

```yaml
# ✅ Official Actions
uses: actions/checkout@v4
uses: actions/setup-python@v5
uses: aws-actions/configure-aws-credentials@v4
```

| Why Preferred? | Reason |
|----------------|--------|
| 🔒 **Secure** | Rigorously tested |
| 🔄 **Maintained regularly** | Active updates |
| ✅ **Trusted** | Used by millions |
| 🏢 **Enterprise-ready** | Production-grade |

### 2️⃣ Third-Party Actions

Created by **community developers**.

```yaml
# ⚠️ Third-party example
uses: some-user/custom-action@v1
```

| Risk | Concern |
|------|---------|
| ⚠️ Security risk | Potential vulnerabilities |
| ⚠️ Unmaintained projects | May become outdated |
| ⚠️ Malicious code possibility | Supply chain attacks |

### 🔥 Interview Answer

> **Which actions should companies prefer?** 👉 **Official verified actions** whenever possible.

---

## ⭐ MOST IMPORTANT ACTIONS

### 1️⃣ `actions/checkout`

**MOST USED ACTION** 🔥

#### 🔥 Purpose

Downloads repository code into the runner. **Without this, your workflow cannot access your code.**

```yaml
- uses: actions/checkout@v4
```

#### 🔥 What Happens Internally?

```mermaid
graph LR
    A[🖥️ Runner created] --> B[📥 Repository cloned/downloaded]
    B --> C[📂 Workflow can access files]
```

#### 🔥 Real Example

```yaml
steps:
  - name: Checkout Code
    uses: actions/checkout@v4
```

#### 🔥 Why `@v4`?

`@v4` = version of the action. Companies upgrade versions over time. Latest stable versions are preferred.

| Version | Status |
|---------|--------|
| `@v3` | Older |
| `@v4` | Current stable |
| `@v5` | Latest |

---

### 2️⃣ `actions/setup-python`

Used to install **Python** in the runner.

#### 🔥 Syntax

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
```

#### 🔥 What Happens?

```mermaid
graph TD
    A[🐍 Python installed] --> B[📦 pip commands available]
    B --> C[🐍 Python scripts executable]
```

#### 🔥 Real-Time Usage

| Use Case | Description |
|----------|-------------|
| ✅ Run pytest | Execute test suites |
| ✅ Execute Python scripts | Run automation |
| ✅ Run PySpark tests | Data pipeline testing |
| ✅ Install dependencies | pip install |

---

### 3️⃣ `aws-actions/configure-aws-credentials`

**VERY IMPORTANT for AWS engineers** 🔥

#### 🔥 Purpose

Authenticates GitHub Actions with **AWS**.

#### 🔥 Syntax

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ap-south-1
```

#### 🔥 What Happens?

```mermaid
graph LR
    A[⚡ GitHub Actions] --> B[🔐 Authenticated to AWS]
    B --> C[☁️ Can deploy resources]
```

#### 🔥 Real-Time Use Cases

| Use Case | Description |
|----------|-------------|
| ✅ Deploy Lambda | Serverless functions |
| ✅ Deploy CDK | Infrastructure as Code |
| ✅ Access S3 | Storage operations |
| ✅ Trigger Glue jobs | ETL pipelines |
| ✅ Push Docker image to ECR | Container registry |

> ⚠️ **Credentials should NEVER be hardcoded.** Use **GitHub Secrets**.

---

### 4️⃣ Docker Actions

Very commonly used in **DevOps pipelines** 🔥

#### 🔥 Popular Docker Actions

```yaml
- name: Login to DockerHub
  uses: docker/login-action@v3

- name: Build and Push Docker Image
  uses: docker/build-push-action@v5
```

#### 🔥 Real-Time Scenario

```mermaid
graph TD
    A[📦 Build Docker Image] --> B[📤 Push to DockerHub/ECR]
    B --> C[☸️ Deploy to Kubernetes]
```

---

## 🔥 Complete Workflow Using Marketplace Actions

```yaml
name: Complete CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Step 1: Checkout code
      - name: Checkout Code
        uses: actions/checkout@v4

      # Step 2: Setup Python
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      # Step 3: Install dependencies
      - name: Install Dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest

      # Step 4: Run tests
      - name: Run Tests
        run: pytest

      # Step 5: Configure AWS
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: us-east-2
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role

      # Step 6: Deploy
      - name: Deploy Application
        run: python deploy.py
```

---

## 🎯 Interview Questions

### Q1: What is GitHub Marketplace?
**Answer:** GitHub Marketplace provides reusable, prebuilt GitHub Actions created by GitHub, AWS, Docker, and the community — like an App Store for GitHub Actions.

### Q2: Difference between Official and Third-Party Actions?
**Answer:** Official actions are created and maintained by GitHub or trusted organizations — they're secure and enterprise-ready. Third-party actions are community-created and may have security risks.

### Q3: What is `actions/checkout`?
**Answer:** It's the most used GitHub Action that downloads repository code into the runner so workflows can access project files.

### Q4: Why use `actions/setup-python`?
**Answer:** It installs a specified Python version in the runner, making pip and Python scripts available for the workflow.

### Q5: How do you authenticate GitHub Actions with AWS?
**Answer:** Using `aws-actions/configure-aws-credentials` with either AWS access keys (stored in secrets) or OIDC-based IAM role assumption (modern approach).

---

## 🎯 Most Important Things to Remember

| # | Concept | Details |
|---|---------|---------|
| ✅ | Marketplace = App Store | Prebuilt reusable actions |
| ✅ | Prefer official actions | More secure and maintained |
| ✅ | `actions/checkout` | Always needed for code access |
| ✅ | `actions/setup-python` | Python environment setup |
| ✅ | `aws-actions/configure-aws-credentials` | AWS authentication |
| ✅ | Never hardcode credentials | Always use GitHub Secrets |

---

<div align="center">

[⬅️ Back: Event Triggers](../2-Event-Triggers/README.md) | [Next: Secrets & Environment Variables ➡️](../4-Secrets-and-Environment-Variables/README.md)

</div>
