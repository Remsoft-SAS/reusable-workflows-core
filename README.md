# GitHub Reusable Workflows Core

A centralized library of production-ready GitHub Action workflows for CI/CD. This repository standardizes building, testing, and deploying across the entire organization.

## 🚀 Overview

These workflows are designed to be called from other repositories. They handle AWS authentication, environment detection (dev/prod), and industry-standard deployment patterns.

## 🛠️ Global Prerequisites

For these workflows to work correctly, ensure the following are configured in your GitHub Organization or Repository:

### Variables
- `PROJECT_NAME`: (Required) The base name of the project (e.g., `rempays`).
- `AWS_REGION`: (Optional) Default is `us-east-1`.
- `STATE_BUCKET`: (Optional) Bucket for Terraform state.

### Secrets
- `AWS_ROLE_ARN_DEV`: OIDC Role for Development.
- `AWS_ROLE_ARN_PDN`: OIDC Role for Production.

---

## 📦 Available Workflows

### 1. Terraform Deployment (`deploy-terraform.yml`)
Automates `terraform plan` and `apply` with environment-specific state management.

**Usage:**
```yaml
jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-terraform.yml@main
    with:
      plan_only: ${{ github.event_name == 'pull_request' }}
    secrets: inherit
```

### 2. Lambda Deployment (`deploy-lambda.yml`)
Supports single or multiple Lambda functions in a single repository (Node.js or Python).

**Usage:**
```yaml
jobs:
  deploy:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: nodejs
      environment: production
    secrets: inherit
```

### 3. S3 + CloudFront Deployment (`deploy-s3-cloudfront.yml`)
Optimized for Next.js, Vite, or any static frontend. Handles cache invalidation automatically.

**Usage:**
```yaml
jobs:
  frontend:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-s3-cloudfront.yml@main
    with:
      environment: develop
      build_command: pnpm build
    secrets: inherit
```

### 4. Node.js CI (`ci-node.yml`)
Standardized Linting, Testing, and Building for Node.js projects.

**Usage:**
```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      node_version: '22'
    secrets: inherit
```

### 5. NPM Publish (`publish-npm.yml`)
Handles versioning, publishing to NPM registry, and GitHub Releases.

---

## 🔐 Security
- **OIDC Authentication**: No long-lived AWS keys required. All workflows use IAM Roles.
- **Least Privilege**: Workflows only request the permissions necessary for their specific tasks.

## 📄 License
Managed by Remsoft SAS. Internal Use Only.
