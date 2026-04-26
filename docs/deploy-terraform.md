# Deploy Terraform Workflow

This workflow automates the infrastructure lifecycle using Terraform. It handles OIDC authentication with AWS, state backend injection, and provides automated comments on Pull Requests.

## 📁 File Location
`.github/workflows/deploy-terraform.yml`

## 📥 Inputs

| Name | Description | Type | Default | Required |
|---|---|---|---|---|
| `plan_only` | If true, only runs `terraform plan`. If false, runs `apply`. | `boolean` | `false` | No |

## 🔐 Required Secrets

The following secrets must be available in the calling repository:
- `AWS_ROLE_ARN_DEV`: IAM Role ARN for development environment.
- `AWS_ROLE_ARN_PDN`: IAM Role ARN for production environment.

## ⚙️ Global Variables (Vars)

- `PROJECT_NAME`: Used for tagging and default state bucket naming.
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
