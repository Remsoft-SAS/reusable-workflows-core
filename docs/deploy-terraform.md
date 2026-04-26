# Deploy Terraform Workflow

This workflow automates the infrastructure lifecycle using Terraform. It handles OIDC authentication with AWS, state backend injection, and provides automated comments on Pull Requests.

## 📁 File Location
`.github/workflows/deploy-terraform.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `plan_only` | If true, only runs `terraform plan`. | `boolean` | No | `false` |

---
[⬅️ Back to README](../README.md)

## 🔐 Required Secrets (Org Level)

The workflow automatically picks the role based on the naming convention:
- `${PROJECT_NAME}_ROLE_ARN_DEV`
- `${PROJECT_NAME}_ROLE_ARN_PDN`

## ⚙️ Global Variables (Vars)

- `PROJECT_NAME`: Automatically detected from repo name or set manually.
- `AWS_REGION`: AWS region for deployment (default: `us-east-1`).
- `STATE_BUCKET`: Overrides the default state bucket name.

## 📝 Usage Example

```yaml
name: Infrastructure
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-terraform.yml@main
    with:
      plan_only: ${{ github.event_name == 'pull_request' }}
    secrets: inherit
```

## 💡 Features
- **Dynamic Backend**: Automatically configures the S3 backend based on the repository name and environment.
- **Auto-Tags**: Injects `Project`, `Environment`, `ManagedBy`, and `Stack` tags into the AWS provider.
- **PR Comments**: Posts the plan output directly into the Pull Request for easy review.
