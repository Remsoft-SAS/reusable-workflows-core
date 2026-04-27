# CI Node.js Workflow

Standardized Continuous Integration for Node.js projects. Handles linting, testing, and optional artifact uploading for subsequent CD steps.

## 📁 File Location
`.github/workflows/ci-node.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `node_version` | Node.js version | `string` | No | `22` |
| `package_manager` | `npm` or `pnpm` | `string` | No | `npm` |
| `run_tests` | Run tests script | `boolean` | No | `true` |
| `run_lint` | Run lint script | `boolean` | No | `true` |
| `upload_artifact` | Upload build output | `boolean` | No | `false` |

---
[⬅️ Back to README](../README.md)

## 📝 Usage Example

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      run_tests: true
```

## 🔐 Testing with Secrets (APP_VAR_)
Any secret in your repository that starts with **`APP_VAR_`** will be automatically available as an environment variable during the `npm test` or `pnpm test` phase. 

This allows you to run integration tests that require real API keys or database connection strings securely.
