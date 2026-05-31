# 🚀 Enterprise CDK Pipeline — Full YAML Breakdown

<div align="center">

![CDK](https://img.shields.io/badge/AWS_CDK-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Enterprise](https://img.shields.io/badge/Enterprise_Grade-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![OIDC](https://img.shields.io/badge/OIDC-239120?style=for-the-badge&logo=amazonaws&logoColor=white)

**A complete, real-world enterprise CDK deployment pipeline — step by step** 🔥

</div>

---

## 📋 Table of Contents

- [📄 Full YAML](#-full-yaml)
- [🏗️ High Level Flow](#️-high-level-flow)
- [🔍 Step-by-Step Explanation](#-step-by-step-explanation)
- [🚀 Why This is Enterprise-Grade](#-why-this-is-enterprise-grade)
- [🎯 Interview Questions](#-interview-questions)

---

## 📄 Full YAML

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
  ea-version: v1.4.0
  aws-session-name: lusa-cma-cdk
  aws-assume-role: lusa-cma-IAMRoleForGithubOIDC
  engine-stack-name: pipeline-lusa-cma
  s3-bucket-prefix: deploy/lusa-cma

jobs:
  ENV:
    uses: ./.github/workflows/environment.yml

  SetupPython:
    uses: ./.github/workflows/setup-python.yml

  CDKDeployment:
    runs-on: ubuntu-latest
    needs: [ENV, SetupPython]
    environment: ${{ needs.ENV.outputs.Env }}

    steps:
      - name: Checkout Current Repo
        uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: 22
          cache: "npm"
          cache-dependency-path: ./package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: setup python
        uses: actions/setup-python@v6
        with:
          python-version: 3.13
          cache: "pip"

      - uses: actions/cache@v4
        with:
          path: ${{ env.pythonLocation }}
          key: ${{ env.pythonLocation }}-pip-${{ hashFiles('.github/requirements.txt') }}

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v5
        with:
          aws-region: ${{env.aws-region}}
          role-to-assume: arn:aws:iam::${{secrets.AWS_ACCOUNT_ID}}:role/${{env.aws-assume-role}}
          role-session-name: ${{env.aws-session-name}}

      - name: S3 github glue sync
        env:
          ARTIFACT_BUCKET: ${{secrets.ARTIFACT_BUCKET}}
          AWS_ACCOUNT_ID: ${{secrets.AWS_ACCOUNT_ID}}
          AWS_REGION: ${{env.aws-region}}
          DEPLOY_ROLE_ARN: ${{secrets.CLOUDFORMATION_ROLE_ARN}}
          ENVIRONMENT: ${{ needs.ENV.outputs.Env }}
        run: |
          aws s3 sync ./glue/glue-scripts s3://lly-lusa-cma-config-$ENVIRONMENT/aws_glue/glue-scripts

      - name: Upload Artifacts
        env:
          ARTIFACT_BUCKET: ${{secrets.ARTIFACT_BUCKET}}
        run: |
          list=("rulesets" "alert")
          find "${GITHUB_WORKSPACE}/cdk/data_quality_automation" -type d -print0 | while IFS= read -d '' subfolder; do
            for item in "${list[@]}"; do
              for json_file in "$subfolder"/"$item"/*.json; do
                if [ -f "$json_file" ]; then
                  echo "Processing JSON file: $json_file"
                  aws s3 cp ${json_file} s3://${ARTIFACT_BUCKET}/deploy/cma/data_quality_automation/${item}/
                fi
              done
            done
          done

      - name: CDK Deploy
        env:
          ARTIFACT_BUCKET: ${{secrets.ARTIFACT_BUCKET}}
          AWS_ACCOUNT_ID: ${{secrets.AWS_ACCOUNT_ID}}
          AWS_REGION: ${{env.aws-region}}
          DEPLOY_ROLE_ARN: ${{secrets.CLOUDFORMATION_ROLE_ARN}}
          ENVIRONMENT: ${{ needs.ENV.outputs.Env }}
        run: |
          npm run cdk deploy CmaCdkStack_$ENVIRONMENT/* --verbose
```

---

## 🏗️ High Level Flow

```mermaid
graph TD
    A[👨‍💻 Developer Pushes Code] --> B[⚡ GitHub Actions Triggered]
    B --> C[🖥️ Temporary Ubuntu Runner Created]
    C --> D[🟢 Setup Node + Python]
    D --> E[♻️ Restore Cache]
    E --> F[🔑 OIDC Authentication to AWS]
    F --> G[📤 Upload Glue Scripts to S3]
    G --> H[📤 Upload Dynamic JSON Artifacts to S3]
    H --> I[🏗️ CDK Deploy Starts]
    I --> J[☁️ AWS Infrastructure Updated]
    J --> K[🗑️ Runner Destroyed]
```

---

## 🔍 Step-by-Step Explanation

### 1️⃣ Workflow Name

```yaml
name: "CDK"
```

> Workflow name shown inside GitHub Actions UI.

---

### 2️⃣ Trigger

```yaml
on:
  push:
    branches: [dev, qa, main, support]
```

Workflow executes when code is pushed to:
| Branch | Purpose |
|--------|---------|
| ✅ `dev` | Development |
| ✅ `qa` | Quality Assurance |
| ✅ `main` | Production |
| ✅ `support` | Support branches |

```mermaid
graph LR
    A[👨‍💻 Developer pushes code] --> B[⚡ CDK pipeline automatically starts]
```

---

### 3️⃣ Permissions

```yaml
permissions:
  id-token: write    # 🔑 For OIDC Authentication
  contents: read     # 📖 For actions/checkout
```

**VERY IMPORTANT** 🔥

| Permission | Purpose |
|------------|---------|
| `id-token: write` | GitHub requests temporary JWT token from AWS |
| `contents: read` | Needed for `actions/checkout` to download code |

---

### 4️⃣ Global Environment Variables

```yaml
env:
  aws-region: us-east-2
  ea-version: v1.4.0
  aws-session-name: lusa-cma-cdk
  aws-assume-role: lusa-cma-IAMRoleForGithubOIDC
  engine-stack-name: pipeline-lusa-cma
  s3-bucket-prefix: deploy/lusa-cma
```

> Reusable variables used throughout the workflow — avoids repeating values.

---

### 5️⃣ Reusable Workflows

```yaml
ENV:
  uses: ./.github/workflows/environment.yml

SetupPython:
  uses: ./.github/workflows/setup-python.yml
```

| Workflow | Purpose |
|----------|---------|
| `ENV` | Determines deployment environment (dev/qa/prod) |
| `SetupPython` | Reusable Python setup logic |

> **VERY enterprise-level design** 🔥 — reusable workflows reduce duplication.

---

### 6️⃣ Main Deployment Job

```yaml
CDKDeployment:
  runs-on: ubuntu-latest
  needs: [ENV, SetupPython]
  environment: ${{ needs.ENV.outputs.Env }}
```

| Property | Description |
|----------|-------------|
| `runs-on: ubuntu-latest` | GitHub creates temporary Ubuntu VM |
| `needs: [ENV, SetupPython]` | Waits for both to complete first |
| `environment: ${{ ... }}` | Dynamic environment (dev/qa/prod) |

```mermaid
graph TD
    A[ENV job completes] --> C[CDKDeployment starts]
    B[SetupPython completes] --> C
```

---

### 7️⃣ Checkout Repository

```yaml
- name: Checkout Current Repo
  uses: actions/checkout@v5
```

> Downloads repository code into the runner VM.

---

### 8️⃣ Setup Node.js

```yaml
- uses: actions/setup-node@v5
  with:
    node-version: 22
    cache: "npm"
    cache-dependency-path: ./package-lock.json
```

**IMPORTANT:** `cache: "npm"` enables npm dependency caching ⚡

| Run | Behavior |
|-----|----------|
| First run | npm packages downloaded |
| Next runs | Cache restored → Faster pipeline 🚀 |

---

### 9️⃣ Install Node Dependencies

```yaml
- name: Install dependencies
  run: npm ci
```

> `npm ci` installs exact versions from `package-lock.json` — **preferred in CI/CD pipelines**.

---

### 🔟 Setup Python

```yaml
- name: setup python
  uses: actions/setup-python@v6
  with:
    python-version: 3.13
    cache: "pip"
```

> `cache: "pip"` automatically caches pip dependencies.

---

### 1️⃣1️⃣ Additional Python Cache

```yaml
- uses: actions/cache@v4
  with:
    path: ${{ env.pythonLocation }}
    key: ${{ env.pythonLocation }}-pip-${{ hashFiles('.github/requirements.txt') }}
```

> Caches the full Python environment to avoid reinstalling dependencies every run — **massive speed optimization** ⚡

---

### 1️⃣2️⃣ AWS Authentication (VERY IMPORTANT)

```yaml
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v5
  with:
    aws-region: ${{env.aws-region}}
    role-to-assume: arn:aws:iam::${{secrets.AWS_ACCOUNT_ID}}:role/${{env.aws-assume-role}}
    role-session-name: ${{env.aws-session-name}}
```

#### 🔥 What Happens?

```mermaid
graph TD
    A[⚡ GitHub Actions starts] --> B[🔑 GitHub requests temporary token]
    B --> C[✅ AWS validates GitHub identity]
    C --> D[👤 IAM Role assumed temporarily]
    D --> E[🔐 Temporary AWS credentials generated]
```

#### 🔥 MOST IMPORTANT LINE

```yaml
role-to-assume: arn:aws:iam::***:role/lusa-cma-IAMRoleForGithubOIDC
```

> 👉 GitHub **temporarily assumes** an AWS IAM Role. **No permanent AWS keys needed** — very secure enterprise approach 🔥

---

### 1️⃣3️⃣ Glue Script Sync

```yaml
- name: S3 github glue sync
  run: |
    aws s3 sync ./glue/glue-scripts s3://lly-lusa-cma-config-$ENVIRONMENT/aws_glue/glue-scripts
```

```mermaid
graph LR
    A[📁 Local glue scripts] --> B[📤 Uploaded to S3 bucket]
    B --> C[⚡ Glue jobs later use them]
```

---

### 1️⃣4️⃣ Upload Artifacts (VERY IMPORTANT)

This is **REAL enterprise artifact handling** 🔥

```yaml
- name: Upload Artifacts
  run: |
    list=("rulesets" "alert")
    find "${GITHUB_WORKSPACE}/cdk/data_quality_automation" -type d -print0 | while IFS= read -d '' subfolder; do
      for item in "${list[@]}"; do
        for json_file in "$subfolder"/"$item"/*.json; do
          if [ -f "$json_file" ]; then
            echo "Processing JSON file: $json_file"
            aws s3 cp ${json_file} s3://${ARTIFACT_BUCKET}/deploy/cma/data_quality_automation/${item}/
          fi
        done
      done
    done
```

#### 🔥 What Makes This Enterprise-Grade?

| Feature | Description |
|---------|-------------|
| 🔍 **Dynamic discovery** | `find "${GITHUB_WORKSPACE}"` — scans folders automatically |
| 🔄 **Loops dynamically** | No hardcoded filenames |
| 📂 **Folder-based** | Organized by `rulesets` and `alert` |
| ☁️ **S3 storage** | Enterprise artifact bucket |

> **NO hardcoded filenames** ❌ — Today 100 files, tomorrow 5000 files, **NO YAML changes needed** 🚀

#### 🔥 Artifact Flow

```mermaid
graph TD
    A[⚡ Workflow Running] --> B[🔍 JSON/config files discovered dynamically]
    B --> C[📤 Artifacts uploaded to S3]
    C --> D[🏗️ CDK deployment consumes them]
```

> **Artifacts Are Uploaded DURING Workflow** — NOT after workflow ends. VERY IMPORTANT 🔥

---

### 1️⃣5️⃣ CDK Deployment

```yaml
- name: CDK Deploy
  run: |
    npm run cdk deploy CmaCdkStack_$ENVIRONMENT/* --verbose
```

> CDK converts infrastructure code into CloudFormation, then deploys AWS resources.

#### 🔥 Final Flow

```mermaid
graph TD
    A[👨‍💻 Code Push] --> B[⚡ GitHub Actions]
    B --> C[🔑 OIDC Authentication]
    C --> D[📤 Artifacts Uploaded to S3]
    D --> E[🏗️ CDK Deploy]
    E --> F[☁️ AWS Infrastructure Updated]
```

---

## 🚀 Why This is Enterprise-Grade Pipeline

| Feature | Benefit |
|---------|---------|
| ✅ **Reusable workflows** | `ENV`, `SetupPython` — DRY principle |
| ✅ **OIDC authentication** | No permanent AWS keys |
| ✅ **Dynamic environment selection** | dev/qa/prod based on branch |
| ✅ **Dependency caching** | npm + pip cache for speed |
| ✅ **Dynamic artifact discovery** | No hardcoded file paths |
| ✅ **S3 artifact storage** | Persistent, scalable, secure |
| ✅ **Automated CDK deployment** | Infrastructure as Code |
| ✅ **Environment-based deployment** | Isolated stages |

> **This is REAL production CI/CD architecture** 🔥🔥🔥

---

## 🎯 Interview Questions

### Q1: What is OIDC and why is it used?
**Answer:** OIDC (OpenID Connect) allows GitHub to securely authenticate with AWS using IAM roles without storing permanent AWS keys. It generates temporary credentials for each workflow run.

### Q2: How does this enterprise pipeline handle artifacts?
**Answer:** Instead of using `actions/upload-artifact`, it dynamically discovers JSON/config files using `find` and uploads them to an S3 artifact bucket during workflow execution.

### Q3: Why use reusable workflows?
**Answer:** To avoid duplicating YAML across multiple repositories. Common logic (environment detection, Python setup) is defined once and called from multiple workflows.

### Q4: What is the purpose of `needs: [ENV, SetupPython]`?
**Answer:** It ensures the CDK deployment job only starts after both the environment detection and Python setup workflows complete successfully.

### Q5: Why is dynamic file discovery important?
**Answer:** In enterprise systems, the number of generated files grows over time. Dynamic discovery eliminates the need to manually update YAML when new files are added.

---

## 🎯 Most Important Things to Remember

| # | Concept | Details |
|---|---------|---------|
| ✅ | Reusable workflows | `uses: ./.github/workflows/` |
| ✅ | OIDC authentication | `id-token: write` + `role-to-assume` |
| ✅ | Dynamic environment | `${{ needs.ENV.outputs.Env }}` |
| ✅ | Dependency caching | npm + pip cache |
| ✅ | Dynamic artifact discovery | `find` + loops |
| ✅ | S3 artifact storage | Enterprise-grade |
| ✅ | CDK deployment | Infrastructure as Code |
| ✅ | **This is REAL production CI/CD** | 🔥🔥🔥 |

---

<div align="center">

[⬅️ Back: Artifacts & Caching](../5-Artifacts-and-Caching/README.md) | [Back to Main ➡️](../README.md)

</div>
