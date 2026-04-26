# Publish NPM Package Workflow

Automates the lifecycle of an NPM package, including version bumping for beta releases, publishing to the registry, and creating GitHub Releases.

## 📁 File Location
`.github/workflows/publish-npm.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `package_name` | Full name of the package | `string` | **Yes** | - |
| `node_version` | Node.js version | `string` | No | `22` |
| `run_migrations` | Run migrations after publishing | `boolean` | No | `false` |

---
[⬅️ Back to README](../README.md)

## ⚙️ Logic
- **Develop Branch**: Automatically bumps the version to `x.x.x-beta.N` and publishes to the `beta` tag on NPM.
- **Main Branch / Tags**: Publishes the stable version to the `latest` tag and creates a GitHub Release.
- **Migration Support**: If `run_migrations` is true, it runs `npm run migration:run` using the `DATABASE_URL` secret.

## 📝 Usage Example

```yaml
jobs:
  publish:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/publish-npm.yml@main
    with:
      package_name: "@rempays/core-utils"
    secrets: inherit
```
