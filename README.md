# GitHub Reusable Workflows Core

A centralized library of production-ready GitHub Action workflows for CI/CD. This repository standardizes building, testing, and deploying across the entire organization.

## 🚀 Multi-Project Architecture (Single Organization)

Since all projects (Rempays, Client-B, etc.) live in the same GitHub Organization, we use **Variables** and **Naming Conventions** to keep them isolated.

### 1. Global Variables (Organization Level)
Set these once in `Organization Settings > Secrets and variables > Actions`:
- `TF_VERSION`: (e.g., `1.10.0`) - Used by `deploy-terraform.yml`.
- `AWS_REGION`: (e.g., `us-east-1`) - Used by all AWS workflows.

### 2. Project Variables (Repository Level)
Set these in each repository to identify the project:
- `PROJECT_NAME`: (e.g., `rempays`) - **CRITICAL**. Used to prefix S3 buckets, IAM roles, and resource tags.

> [!TIP]
> **Automatic Filtering**: In Organization Settings, you can set a variable (like `AWS_ROLE_ARN_PDN`) and configure "Repository access" to a "Selected repositories" list or use a naming pattern (e.g., `rempays-*`).

---

## 📊 Workflow Requirements Matrix

| Workflow | Required Variables | Required Secrets |
|---|---|---|
| `deploy-terraform.yml` | `PROJECT_NAME`, `STATE_BUCKET` | `AWS_ROLE_ARN_DEV/PDN` |
| `deploy-lambda.yml` | `PROJECT_NAME` | `AWS_ROLE_ARN_DEV/PDN` |
| `deploy-s3-cloudfront.yml` | `S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID` | `AWS_ROLE_ARN_DEV/PDN` |
| `ci-node.yml` | `NODE_VERSION` | `DATABASE_URL` (Optional) |
| `publish-npm.yml` | `PACKAGE_NAME` | `NPM_TOKEN`, `GITHUB_TOKEN` |

---

## 📂 Detailed Documentation
For deep dives into each workflow, see the [docs/](./docs) folder:
- [Infrastructure (Terraform)](./docs/deploy-terraform.md)
- [Microservices (Lambda)](./docs/deploy-lambda.md)
- [Frontend (S3/CloudFront)](./docs/deploy-s3-cloudfront.md)
- [CI/CD Standard](./docs/ci-node.md)

---

## 📝 Best Practices
1. **Always use `secrets: inherit`**: This ensures the reusable workflow has access to the secrets defined in the calling repository.
2. **Tagging**: All resources deployed via these workflows will be tagged with `Project: ${PROJECT_NAME}` automatically.
3. **Branching**:
   - `main` branch -> Production environment.
   - `develop` branch -> Develop environment.
