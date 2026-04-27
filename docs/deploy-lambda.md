# Deploy Lambda Workflow

A versatile workflow for deploying AWS Lambda functions. It supports both Node.js and Python, and can handle single-function repositories or monorepos with multiple functions.

## 📁 File Location
`.github/workflows/deploy-lambda.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `runtime` | Language runtime: `nodejs` or `python` | `string` | **Yes** | - |
| `environment` | Target environment: `develop` or `production` | `string` | **Yes** | - |
| `function_name` | Name of the Lambda function | `string` | No | - |
| `use_layer` | **New**: Automatically extract `node_modules` into a Layer | `boolean` | No | `false` |
| `use_s3` | If true, uploads the ZIP to S3 (Recommended for large packages) | `boolean` | No | `false` |
| `node_version` | Node.js version | `string` | No | `22` |
| `python_version` | Python version | `string` | No | `3.13` |

---
[⬅️ Back to README](../README.md)

## ⚙️ Logic
- **Single Function**: If `function_name` is provided, it deploys that specific function.
- **Auto-Layer (Node.js)**: When `use_layer` is `true`, the workflow performs the following:
  1. Installs dependencies.
  2. Zips `node_modules` separately into a Layer.
  3. Publishes the Layer to AWS.
  4. Deletes `node_modules` from the app bundle to reduce size.
  5. Attaches the new Layer to the Lambda function.
- **Multiple Functions**: If `function_name` is empty, it searches for subdirectories in `lambdas/` and deploys each one following the pattern `${PROJECT}-${DIR_NAME}-${ENV}`.

## 📝 Usage Example (NestJS / Large Node.js)

```yaml
jobs:
  deploy:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: nodejs
      environment: develop
      function_name: "rempays-backend-api"
      use_layer: true  # Optimized for large frameworks
      use_s3: true     # Bypasses 50MB direct upload limit
    secrets: inherit
```

## 🔐 Required Secrets
- `${PROJECT}_ROLE_ARN_DEV` / `${PROJECT}_ROLE_ARN_PDN` (Fetched automatically via project detection).
## 💎 Dynamic Secrets (APP_VAR_)
Any secret in your repository or environment that starts with **`APP_VAR_`** or **`TF_VAR_`** will be automatically available as an environment variable during the deployment process.

This is perfect for passing API keys or configuration secrets that your Lambda needs at runtime without manually defining them in the workflow.
