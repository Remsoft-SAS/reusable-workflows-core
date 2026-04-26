# GitHub Reusable Workflows Core

A centralized library of production-ready GitHub Action workflows for CI/CD. This repository standardizes building, testing, and deploying across the entire organization.

## 🚀 Multi-Project Architecture (Single Organization)

Since all projects (Rempays, Client-B, etc.) live in the same GitHub Organization, we use **Variables** and **Naming Conventions** to keep them isolated.

### 1. Global Variables (Organization Level)
Set these once in `Organization Settings > Secrets and variables > Actions`:
- `TF_VERSION`: (e.g., `1.10.0`) - Used by `deploy-terraform.yml`.
- `AWS_REGION`: (e.g., `us-east-1`) - Used by all AWS workflows.

### 2. Project Secrets (Organization Level)
To support multiple projects, secrets follow a naming convention: `${PROJECT_NAME}_ROLE_ARN_${ENV}`.
Create these secrets in `Organization Settings > Secrets and variables > Actions > Secrets`:

| Secret Name (Example) | Value | Description |
|---|---|---|
| `REMPAYS_ROLE_ARN_DEV` | `arn:aws:iam::...` | Role for Rempays Develop |
| `REMPAYS_ROLE_ARN_PDN` | `arn:aws:iam::...` | Role for Rempays Production |
| `CLIENTB_ROLE_ARN_DEV` | `arn:aws:iam::...` | Role for Client-B Develop |

> [!IMPORTANT]
> **Isolation**: The workflows automatically pick the right secret based on the `PROJECT_NAME` variable of the calling repository. Ensure the `PROJECT_NAME` is set in each repository's variables.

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
