# Deploy Lambda Layer Workflow

Automates the publishing of AWS Lambda Layers and optionally updates all functions currently using the layer.

## 📁 File Location
`.github/workflows/deploy-layer.yml`

## 📥 Inputs

| Name | Description | Type | Required |
|---|---|---|---|
| `layer_name` | Name of the layer | `string` | **Yes** |
| `environment` | `develop` or `production` | `string` | **Yes** |
| `update_functions` | Automatically update functions using this layer | `boolean` | No (default: `true`) |

## ⚙️ Logic
The workflow packages the `node_modules` and `dist` folders into a ZIP file compatible with the Lambda Node.js runtime.

---

# Publish NPM Package Workflow

Handles publishing packages to the NPM registry and creating GitHub Releases.

## 📁 File Location
`.github/workflows/publish-npm.yml`

## 📥 Inputs

| Name | Description | Type | Required |
|---|---|---|---|
| `package_name` | Name of the package (e.g., `@org/lib`) | `string` | **Yes** |
| `run_migrations` | Run database migrations after publishing | `boolean` | No (default: `false`) |
