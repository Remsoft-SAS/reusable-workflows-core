# GitHub Reusable Workflows Core

A centralized library of production-ready GitHub Action workflows for CI/CD. This repository standardizes building, testing, and deploying across the entire organization.

## 🚀 Multi-Project Architecture (Single Organization)

Since all projects (Rempays, Client-B, etc.) live in the same GitHub Organization, we use **Variables** and **Naming Conventions** to keep them isolated.

### 1. Global Variables (Organization Level)
Set these once in `Organization Settings > Secrets and variables > Actions`:
- `TF_VERSION`: (e.g., `1.10.0`) - Used by `deploy-terraform.yml`.
- `AWS_REGION`: (e.g., `us-east-1`) - Used by all AWS workflows.

### 2. Project Identification (Smart Detection)
The workflows automatically detect the project name to fetch the correct secrets and apply tags.

**Method A: Naming Convention (Recommended)**
Name your repositories using the format: `{project}_{service-name}`.
*   Example: `rempays_api-gateway` -> Project is automatically detected as `rempays`.
*   Example: `clientb_frontend` -> Project is automatically detected as `clientb`.

**Method B: Manual Variable**
If your repository doesn't follow the naming convention, create a repository-level variable:
- `PROJECT_NAME`: (e.g., `rempays`) - This will override any automatic detection.

### 3. Smart Secret Discovery (Dynamic Injection)
Our workflows automatically detect and inject secrets from your repository (or environment) based on their prefixes. You don't need to manually map secrets in your workflow YAML anymore.

| Prefix | Targeted To | Description |
|---|---|---|
| **`TF_VAR_`** | **Terraform** | Automatically converted to a Terraform variable (e.g., `TF_VAR_db_password`). |
| **`APP_VAR_`** | **App / Lambda** | Injected as an environment variable in Build, Test, and Deploy phases. |

**Requirements:**
- Always call workflows with `secrets: inherit`.
- For Environment-specific secrets, ensure the `environment` input is provided.

---

---

## 📊 Workflow Requirements Matrix

| Workflow | Required Variables | Required Secrets |
|---|---|---|
| `deploy-terraform.yml` | `PROJECT_NAME`, `STATE_BUCKET` | `AWS_ROLE_ARN_DEV/PDN` |
| `deploy-lambda.yml` | `PROJECT_NAME` | `AWS_ROLE_ARN_DEV/PDN` |
| `deploy-s3-cloudfront.yml` | `S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID` | `AWS_ROLE_ARN_DEV/PDN` |
| `ci-node.yml` | `NODE_VERSION` | `DATABASE_URL` (Optional) |
| `publish-package.yml` | `PACKAGE_NAME`, `LANGUAGE` | `NPM_SECRET`, `PYPI_TOKEN` |
| `sync-database.yml` | - | `DATABASE_URL` |

---

## 📂 Detailed Documentation
For deep dives into each workflow and our architectural strategy, see the [docs/](./docs) folder:

- [🏗️ **Architecture & Strategy (Environments)**](./docs/environments-strategy.md) - **Start here!**
- [🧩 **Agnostic Infrastructure (Centralized Stacks)**](./docs/agnostic-infrastructure.md) - Explains how to use [IaC-core](https://github.com/Remsoft-SAS/IaC-core) stacks.
- [🌍 Infrastructure (Terraform)](./docs/deploy-terraform.md)
- [λ Microservices (Lambda)](./docs/deploy-lambda.md)
- [📦 Lambda Layers](./docs/deploy-layer.md)
- [🌐 Frontend (S3/CloudFront)](./docs/deploy-s3-cloudfront.md)
- [🚀 CI Node.js](./docs/ci-node.md)
- [🐍 CI Python](./docs/ci-python.md)
- [📦 NPM Publishing](./docs/publish-npm.md) (Legacy)
- [📦 Multi-Package Publishing](./docs/publish-package.md) (Node.js & Python)
- [🗄️ Database Sync (Drizzle)](./docs/sync-database.md)

---

## 📝 Best Practices
1. **Always use `secrets: inherit`**: This ensures the reusable workflow has access to the secrets defined in the calling repository.
2. **Tagging**: All resources deployed via these workflows will be tagged with `Project: ${PROJECT_NAME}` automatically.
3. **Branching**:
   - `main` branch -> Production environment.
   - `develop` branch -> Develop environment.
