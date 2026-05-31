# 🚀 Artifacts and Caching in GitHub Actions

<div align="center">

![Artifacts](https://img.shields.io/badge/Artifacts-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Cache](https://img.shields.io/badge/Caching-239120?style=for-the-badge&logo=github-actions&logoColor=white)
![Enterprise](https://img.shields.io/badge/Enterprise_Ready-CB171E?style=for-the-badge&logo=amazonaws&logoColor=white)

**VERY IMPORTANT interview topic — understand the critical difference between Artifacts and Cache** 🔥

</div>

---

## 📋 Table of Contents

- [🚀 Understanding the Runner Environment](#-understanding-the-runner-environment)
- [🚀 What are Artifacts?](#-what-are-artifacts)
- [🏢 Enterprise Artifact Approaches](#-enterprise-artifact-approaches)
- [📦 What is Caching?](#-what-is-caching)
- [⚡ Artifact vs Cache (MOST IMPORTANT)](#-artifact-vs-cache-most-important)
- [🏭 Real Enterprise Architecture](#-real-enterprise-architecture)
- [🎯 Interview Questions](#-interview-questions)

---

## 🚀 Understanding the Runner Environment

### 🔥 What Happens During Workflow Execution

When a GitHub Actions workflow starts:

```mermaid
graph TD
    A[⚡ GitHub Actions workflow starts] --> B[🖥️ GitHub creates temporary runner VM]
    B --> C[📥 Code downloaded]
    C --> D[📦 Dependencies installed]
    D --> E[📄 Files generated]
    E --> F[🛠️ Scripts executed]
    F --> G[📦 Builds created]
```

### ⚠️ IMPORTANT: Runner is TEMPORARY

```mermaid
graph LR
    A[🖥️ Runner VM] -->|After job finishes| B[🗑️ Runner Destroyed]
    B --> C[❌ Local files disappear]
    B --> D[❌ Generated zips disappear]
    B --> E[❌ Temporary folders disappear]
```

> **After the job finishes, the runner is destroyed. Everything on it is gone.**

### 🔥 Then How Do Companies Preserve Generated Files?

**Using Artifacts** ✅

---

## 🚀 What are Artifacts?

Artifacts are **generated deployment/build/output files** created during workflow execution.

### 🔥 Examples of Artifacts

| Type | Examples |
|------|----------|
| 📦 Lambda packages | `.zip` deployment packages |
| 📜 Glue scripts | ETL Python scripts |
| 📋 JSON configs | Deployment configurations |
| 📊 Reports | Test reports, coverage reports |
| 🐳 Docker metadata | Image manifests |
| 📦 Wheel/Jar/Zip | Build outputs |

### 🔥 VERY IMPORTANT UNDERSTANDING

> **Artifacts are created DURING workflow execution — NOT after workflow completely ends.**

### 🔥 Real Workflow Execution Flow

```mermaid
graph TD
    A[⚡ Workflow Starts] --> B[🖥️ Runner VM Created]
    B --> C[📄 Files Generated]
    C --> D[📤 Artifacts Uploaded]
    D --> E[📥 Other Jobs/Systems Use Them]
    E --> F[✅ Workflow Ends]
```

---

## 🏢 Enterprise Artifact Approaches

### 🔥 SIMPLE DEMO APPROACH

In tutorials, you'll see:

```yaml
- uses: actions/upload-artifact@v4
```

This uploads files to **temporary GitHub artifact storage**.

### 🔥 ENTERPRISE APPROACH (Like Your Company)

Your company workflow uses **S3 Artifact Bucket** instead of temporary GitHub storage.

```yaml
# Enterprise approach: Upload to S3
- name: Upload Artifacts to S3
  run: |
    aws s3 cp ./build/output.zip s3://my-artifact-bucket/deploy/
```

### 🔥 Why Enterprises Prefer S3 Artifact Buckets?

| Benefit | Description |
|---------|-------------|
| 💾 **Persistent storage** | Files don't expire |
| 📈 **Scalable storage** | Handles any volume |
| 🎯 **Centralized access** | Single source of truth |
| 🔒 **IAM security** | Fine-grained access control |
| 📋 **Versioning** | Track file history |
| 🔄 **Lifecycle policies** | Auto-cleanup old files |
| 🔗 **Cross-system access** | Used by CDK, Glue, Lambda |

### 🔥 REAL COMPANY FLOW

```mermaid
graph TD
    A[👨‍💻 Developer pushes code] --> B{dev / qa / main branch}
    B --> C[⚡ Workflow triggers]
    C --> D[🖥️ GitHub creates temporary runner]
    D --> E[📦 Dependencies installed]
    E --> F[🔑 AWS Authentication via OIDC]
    F --> G[🔍 Workflow Dynamically Finds Files]
    G --> H[📤 Upload Artifacts to S3 Bucket]
    H --> I[🏗️ CDK Deployment Uses Them]
    I --> J[☁️ AWS Resources Deployed]
    J --> K[🗑️ Runner Destroyed]
```

### 🔥 Why Dynamic Discovery is Important

```bash
# Enterprise workflows use dynamic discovery
find "${GITHUB_WORKSPACE}" -type f -name "*.json"
```

> **Why?** Companies may generate 100 files today, 500 tomorrow, 5000 next month. Nobody manually writes `file1.zip, file2.zip, file3.zip` — **impossible in enterprise systems**.

### 🔥 Real Enterprise Logic

```yaml
- name: Upload Artifacts
  run: |
    # Dynamically scan directories
    find "${GITHUB_WORKSPACE}/cdk/data_quality_automation" -type d -print0 | while IFS= read -d '' subfolder; do
      for item in "${list[@]}"; do
        for json_file in "$subfolder"/"$item"/*.json; do
          if [ -f "$json_file" ]; then
            echo "Processing JSON file: $json_file"
            aws s3 cp ${json_file} s3://${ARTIFACT_BUCKET}/deploy/
          fi
        done
      done
    done
```

### 🔥 VERY IMPORTANT

> **Artifacts are uploaded DURING workflow execution** so they can later be:
> - ✅ Deployed
> - ✅ Consumed by CDK
> - ✅ Used by Glue/Lambda
> - ✅ Reused by other systems

### 🔥 Even if Runner Gets Destroyed

```mermaid
graph LR
    A[🗑️ Runner destroyed] --> B[✅ S3 artifact bucket still has files]
    B --> C[📤 Artifacts already uploaded before destruction]
```

---

## 📦 What is Caching?

Caching is **COMPLETELY DIFFERENT** from Artifacts.

### 🔥 Cache Purpose

> **Speed optimization** ⚡

### 🔥 Problem Without Cache

```mermaid
graph LR
    A[⚡ Every workflow run] --> B[📥 npm install]
    B --> C[📥 pip install]
    C --> D[🐌 Downloads dependencies again ❌]
    D --> E[⏱️ Very slow]
```

### 🔥 Solution = Cache

Store dependencies once. **Reuse them in future workflow runs.**

### 🔥 Most Common Cache Action

```yaml
- uses: actions/cache@v4
  with:
    path: ${{ env.pythonLocation }}
    key: ${{ env.pythonLocation }}-pip-${{ hashFiles('.github/requirements.txt') }}
```

### 🔥 What Happens?

```mermaid
graph TD
    A[⚡ First workflow run] --> B[📦 pip packages downloaded]
    B --> C[💾 cache saved]
    D[⚡ Future workflows] --> E[♻️ cache restored]
    E --> F[⚡ faster execution]
```

### 🔥 Cache Flow

```mermaid
graph TD
    A[⚡ Workflow Starts] --> B{🔍 Check Cache Exists?}
    B -->|✅ YES| C[♻️ Restore Dependencies]
    B -->|❌ NO| D[📥 Download Dependencies]
    D --> E[💾 Save Cache]
    C --> F[⚡ Execute Workflow]
    E --> F
```

### 🔥 Cache is Mainly Used For

| Dependency Type | Example |
|----------------|---------|
| 📦 pip packages | Python dependencies |
| 📦 npm packages | Node.js dependencies |
| 🐳 Docker layers | Container build cache |
| 📦 Maven/Gradle | Java dependencies |

---

## ⚡ Artifact vs Cache (MOST IMPORTANT)

| Aspect | Artifact 📤 | Cache 💾 |
|--------|-----------|---------|
| **Purpose** | Save generated deployment files | Speed up workflow execution |
| **Examples** | Configs, scripts, Lambda packages | pip, npm, Docker layers |
| **Storage** | S3 / GitHub artifact storage | GitHub cache storage |
| **Persistence** | Long-term (enterprise S3) | Temporary (key-based) |
| **When created** | DURING workflow execution | After first dependency install |
| **Consumed by** | CDK, Glue, Lambda, other systems | Same workflow, future runs |
| **Lifecycle** | Kept for deployment | Expires after inactivity |

### 🔥 REAL ENTERPRISE UNDERSTANDING

| Concept | What it saves | Real Example |
|---------|--------------|--------------|
| **Artifact** | "Save generated deployment files" | ✅ JSON configs, Glue scripts, Lambda packages |
| **Cache** | "Reuse dependencies to make workflow faster" | ✅ pip packages, npm packages, Docker layers |

---

## 🏭 Real Enterprise Architecture

```mermaid
graph TD
    A[⚡ GitHub Actions Workflow] --> B[📦 Install Dependencies]
    B --> C[♻️ Restore Cache]
    C --> D[📄 Generate Deployment Assets]
    D --> E[📤 Upload Artifacts to S3]
    E --> F[🏗️ CDK Deploy Uses Artifacts]
    F --> G[☁️ AWS Infrastructure Deployed]
```

### 🔥 Your Company's Real Pipeline

```yaml
name: "CDK"

on:
  push:
    branches: [dev, qa, main, support]

permissions:
  id-token: write
  contents: read

env:
  aws-region: us-east-2

jobs:
  CDKDeployment:
    runs-on: ubuntu-latest
    steps:
      # Step 1: Checkout
      - uses: actions/checkout@v5

      # Step 2: Setup Node + Cache
      - uses: actions/setup-node@v5
        with:
          node-version: 22
          cache: "npm"

      # Step 3: Install dependencies
      - run: npm ci

      # Step 4: Setup Python + Cache
      - uses: actions/setup-python@v6
        with:
          python-version: 3.13
          cache: "pip"

      # Step 5: Additional Python Cache
      - uses: actions/cache@v4
        with:
          path: ${{ env.pythonLocation }}
          key: ${{ env.pythonLocation }}-pip-${{ hashFiles('.github/requirements.txt') }}

      # Step 6: AWS Authentication (OIDC)
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          aws-region: ${{env.aws-region}}
          role-to-assume: arn:aws:iam::${{secrets.AWS_ACCOUNT_ID}}:role/${{env.aws-assume-role}}

      # Step 7: Upload Glue Scripts (Artifacts)
      - name: S3 github glue sync
        run: |
          aws s3 sync ./glue/glue-scripts s3://artifact-bucket/aws_glue/glue-scripts

      # Step 8: Upload Dynamic Artifacts
      - name: Upload Artifacts
        run: |
          find "${GITHUB_WORKSPACE}/cdk" -type f -name "*.json" | while read json_file; do
            aws s3 cp ${json_file} s3://${ARTIFACT_BUCKET}/deploy/
          done

      # Step 9: CDK Deploy
      - name: CDK Deploy
        run: npm run cdk deploy -- --verbose
```

---

## 🎯 Interview Questions

### Q1: What are artifacts?
**Answer:** Artifacts are deployment/build/output files generated during workflow execution and stored for later deployment or usage. Examples include Lambda packages, Glue scripts, JSON configs, and reports.

### Q2: When are artifacts uploaded?
**Answer:** Artifacts are uploaded **DURING** workflow execution so other jobs or systems can use them later — NOT after the workflow ends.

### Q3: Why do enterprises use S3 artifact buckets?
**Answer:** Because S3 provides scalable, persistent, centralized, and secure artifact storage with IAM security, versioning, and lifecycle policies.

### Q4: What is caching?
**Answer:** Caching stores reusable dependencies (pip packages, npm modules) to speed up workflow execution by avoiding re-downloading them on every run.

### Q5: Difference Between Artifact and Cache?

| Artifact | Cache |
|----------|-------|
| "Save generated deployment files" | "Reuse dependencies to make workflow faster" |
| Configs, scripts, Lambda packages | pip, npm, Docker layers |
| Long-term storage | Temporary, key-based |
| Consumed by deployment systems | Consumed by same workflow |

---

## 🎯 Most Important Things to Remember

| # | Concept | Details |
|---|---------|---------|
| ✅ | Runner is temporary | Everything is lost after job ends |
| ✅ | Artifacts uploaded DURING workflow | Not after completion |
| ✅ | Enterprises use S3 artifact buckets | Not GitHub temporary storage |
| ✅ | Files are dynamically discovered | Not hardcoded |
| ✅ | Cache improves CI/CD speed | Reuses dependencies |
| ✅ | Artifacts = deployment assets | For CDK, Glue, Lambda |
| ✅ | Cache = reusable dependencies | pip, npm, Docker layers |
| ✅ | Your company YAML is REAL enterprise-grade CI/CD | 🔥 |

---

<div align="center">

[⬅️ Back: Secrets & Environment Variables](../4-Secrets-and-Environment-Variables/README.md) | [Next: Enterprise CDK Pipeline ➡️](../6-Enterprise-CDK-Pipeline/README.md)

</div>
