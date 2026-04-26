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
