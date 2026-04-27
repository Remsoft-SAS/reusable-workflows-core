# Deploy Terraform Workflow

This workflow automates the infrastructure lifecycle using Terraform. It handles OIDC authentication with AWS, state backend injection, and provides automated comments on Pull Requests.

## 📁 File Location
`.github/workflows/deploy-terraform.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `stack_name` | Name of the terraform stack (e.g., `vpc`, `dns`) | `string` | **Yes** | - |
| `environment` | Target environment: `develop` or `production` | `string` | **Yes** | - |
| `plan_only` | If true, only runs `terraform plan`. | `boolean` | No | `false` |
| `terraform_version` | Terraform version to use | `string` | No | `1.10.0` |

---
[⬅️ Back to README](../README.md)

## 🔐 Required Secrets (Org Level)

The workflow automatically picks the role based on the project detection:
- `${PROJECT}_ROLE_ARN_DEV`
- `${PROJECT}_ROLE_ARN_PDN`

## 💎 Dynamic Secrets (TF_VAR_)
You don't need to manually map your secrets in the workflow. Any secret in your repository or environment that starts with **`TF_VAR_`** will be automatically exported as a Terraform variable.

**Example:**
1. Create a secret named `TF_VAR_db_password` in your GitHub Environment.
2. The workflow will automatically pick it up and pass it to Terraform.
3. No changes needed in your `.yml` file!

## ⚙️ Global Variables (Vars)

- `PROJECT_NAME`: Automatically detected from repo name (e.g., `rempays_iac-base` -> `rempays`).
- `AWS_REGION`: AWS region for deployment (default: `us-east-1`).

## 📝 Usage Example (Agnostic Stack)

```yaml
jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-terraform.yml@main
    with:
      stack_name: "dns-certificates"
      environment: ${{ github.ref == 'refs/heads/main' && 'production' || 'develop' }}
    secrets: inherit
```

## 💡 Features
- **Agnostic Architecture**: Use this workflow to call centralized stacks from `IaC-core`.
- **Dynamic Backend**: Automatically configures the S3 backend following the pattern: `${PROJECT}-terraform-state-${ENV}`.
- **Auto-Tags**: Injects `Project`, `Environment`, `ManagedBy`, and `Stack` tags into the AWS provider.
- **PR Comments**: Posts the plan output directly into the Pull Request for easy review.
