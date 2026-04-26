# Deploy S3 + CloudFront Workflow

Designed for static sites (Next.js, Vite, React). It builds the app, syncs files to S3 with optimized cache settings, and invalidates the CloudFront distribution.

## 📁 File Location
`.github/workflows/deploy-s3-cloudfront.yml`

## 📥 Inputs

| Name | Description | Type | Required | Default |
|---|---|---|---|---|
| `environment` | `develop` or `production` | `string` | **Yes** | - |
| `build_command` | Script to build the app | `string` | **Yes** | - |
| `dist_folder` | Folder to upload | `string` | No | `dist` |
| `package_manager` | `pnpm` or `npm` | `string` | No | `pnpm` |

---
[⬅️ Back to README](../README.md)

## ⚙️ Global Variables (Vars)
- `S3_BUCKET`: The destination bucket.
- `CLOUDFRONT_DISTRIBUTION_ID`: The distribution to invalidate.
- `APP_URL`: The final URL (used for environment summary).

## 📝 Usage Example

```yaml
jobs:
  deploy:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-s3-cloudfront.yml@main
    with:
      environment: production
      build_command: pnpm build
    secrets: inherit
```
