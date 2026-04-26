# Deploy Lambda Workflow

A versatile workflow for deploying AWS Lambda functions. It supports both Node.js and Python, and can handle single-function repositories or monorepos with multiple functions.

## 📁 File Location
`.github/workflows/deploy-lambda.yml`

## 📥 Inputs

| Name | Description | Type | Required |
|---|---|---|---|
| `runtime` | Language runtime: `nodejs` or `python` | `string` | **Yes** |
| `environment` | Target environment: `develop` or `production` | `string` | **Yes** |
| `function_name` | Name of the Lambda function (required for single-function repos) | `string` | No |
| `use_s3` | If true, uploads the ZIP to S3 before deploying | `boolean` | No (default: `false`) |
| `python_version` | Python version (if using python runtime) | `string` | No (default: `3.13`) |

## ⚙️ Logic
- **Single Function**: If `function_name` is provided, it deploys that specific function.
- **Multiple Functions**: If `function_name` is empty, it searches for subdirectories in `lambdas/` and deploys each one following the pattern `${PROJECT}-${DIR_NAME}-${ENV}`.

## 📝 Usage Example (Monorepo)

```yaml
jobs:
  deploy:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: python
      environment: production
    secrets: inherit
```

## 🔐 Required Secrets
- `AWS_ROLE_ARN_DEV` / `AWS_ROLE_ARN_PDN`
- `secrets: inherit` is recommended to pass all necessary credentials.
