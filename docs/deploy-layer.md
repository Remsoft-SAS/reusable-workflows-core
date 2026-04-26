# Deploy Lambda Layer Workflow

Automates the creation and deployment of AWS Lambda Layers, with an intelligent feature to update all functions that depend on the layer.

## 📁 File Location
`.github/workflows/deploy-layer.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `layer_name` | Base name of the layer | `string` | **Yes** | - |
| `environment` | `develop` or `production` | `string` | **Yes** | - |
| `update_functions` | Auto-update dependent functions | `boolean` | No | `true` |
| `compatible_runtimes` | Space-separated runtimes | `string` | No | `nodejs22.x` |

---
[⬅️ Back to README](../README.md)

## ⚙️ Features
- **Auto-Update**: After publishing a new layer version, the workflow scans all Lambda functions in the account and updates those using this layer to the latest version.
- **Dynamic Naming**: Prefixes the layer name with the project name if detected.

## 📝 Usage Example

```yaml
jobs:
  layer:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-layer.yml@main
    with:
      layer_name: shared-utils
      environment: develop
    secrets: inherit
```
