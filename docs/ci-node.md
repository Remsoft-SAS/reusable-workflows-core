# CI Node.js Workflow

Standardized Continuous Integration for Node.js projects. Handles linting, testing, and optional artifact uploading for subsequent CD steps.

## 📁 File Location
`.github/workflows/ci-node.yml`

## 📥 Inputs

| Name | Description | Type | Default |
|---|---|---|---|
| `node_version` | Node.js version | `string` | `22` |
| `package_manager` | `npm` or `pnpm` | `string` | `npm` |
| `run_tests` | Run `npm test` | `boolean` | `true` |
| `run_lint` | Run `npm run lint` | `boolean` | `true` |
| `upload_artifact` | Upload `dist` folder as artifact | `boolean` | `false` |

## 📝 Usage Example

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      run_tests: true
```
