# Environments & Branching Strategy

This guide explains how the Remsoft-SAS ecosystem manages different environments, ensuring security, isolation, and a smooth promotion path from development to production.

---
[⬅️ Back to README](../README.md)

## 🏗️ Environment Structure

We use two primary environments, mapped to separate AWS Accounts for total isolation:

| Environment | Branch | AWS Account | Purpose |
|---|---|---|---|
| **Develop** | `develop` | Dev Account | Feature testing, QA, and internal review. |
| **Production** | `main` | Prod Account | Live customer environment. Requires approval. |

## 🔄 The Promotion Flow

1.  **Feature Development**: Create a branch from `develop`.
2.  **CI**: Every push to any branch triggers the CI workflows (Lint, Test).
3.  **Deploy to Develop**: When code is merged into `develop`, it is automatically deployed to the Dev AWS Account.
4.  **Promote to Production**: When `develop` is merged into `main` (via Pull Request), the production deployment is triggered.

## 🛡️ Environment Protection (Safety First)

To prevent accidental deployments to Production, we use **GitHub Environments**:

1.  Navigate to **Settings > Environments** in your repository.
2.  Create an environment named `production`.
3.  Add **Required Reviewers**: Add yourself or a Lead Dev.
4.  **Deployment**: The workflow will PAUSE when it hits the production stage and wait for your manual approval (button click).

## 🏷️ Resource Naming Convention

To avoid resource collision, all infrastructure follows this naming pattern:
`${PROJECT_NAME}-${SERVICE_NAME}-${ENVIRONMENT}`

*   **Example**: `rempays-auth-api-develop`
*   **Example**: `rempays-auth-api-production`

## 🔐 Secret Resolution

The workflows use **Dynamic Secret Resolution** to pick the right IAM Role:

- **Branch `develop`**: Looks for `${PROJECT}_ROLE_ARN_DEV` in Organization Secrets.
- **Branch `main`**: Looks for `${PROJECT}_ROLE_ARN_PDN` in Organization Secrets.

## 📦 State Management (Terraform)

Terraform states are isolated by bucket naming:
- `STATE_BUCKET-develop`
- `STATE_BUCKET-production`

---

> [!IMPORTANT]
> **Total Isolation**: Never use the same IAM Role for both environments. Ensure your Trust Policies in AWS are restricted to the specific organization and repository pattern.
