# Component deployment (`cd.yml`)

## Contents

- [What this workflow does](#what-this-workflow-does)
- [Component layout](#component-layout)
- [Single service or monolith](#single-service-or-monolith)
- [Resource naming conventions](#resource-naming-conventions)
- [Change detection](#change-detection)
- [Examples](#examples)
- [Inputs, secrets, and outputs](#inputs-secrets-and-outputs)
- [Current scope and limitations](#current-scope-and-limitations)
- [Troubleshooting](#troubleshooting)

## What this workflow does

The reusable CD checks out the caller's repository, downloads an artifact created earlier in the same workflow run, detects which component directories changed, and deploys selected components in parallel. It does not install dependencies or rebuild source code.

Built-in destinations:

| Provider | Target | Deployment behavior |
|---|---|---|
| AWS | `lambda` | Zips the selected component directory and updates an existing Lambda function's code. |
| AWS | `s3` | Syncs the selected static artifact directory to an existing S3 bucket and removes remote files that are no longer in the artifact. |
| GCP | `cloud-run` | Deploys the selected component directory as a Cloud Run service using `gcloud run deploy --source`. |
| GCP | `cloud-storage` | Syncs the selected static artifact directory to an existing Cloud Storage bucket and removes remote files that are no longer in the artifact. |

Resource creation and infrastructure changes are expected to be managed separately. This workflow updates application code for existing resources. The `deploy` job is assigned the GitHub Environment named by the `environment` input, so environment-level secrets, variables, protection rules, and required approvals apply to deployment.

## Component layout

Set `components_directory` when one repository contains multiple independently deployable applications/services, such as microservices or multiple Lambdas. It points to their parent directory; each immediate child is a separate component and must contain the file named by `component_manifest` (default `package.json`; use `pyproject.toml` for Python projects). This does not mean one monolith split internally into modules: a monolith is one deployable unit and should leave this input empty. The same component folder structure must exist in the caller's source tree and in the downloaded artifact:

```text
services/
  users/
    index.js       # or built output for this component
  orders/
    index.js
```

The component name is its folder name (`users`, `orders`). For Lambda, the folder contents are zipped before calling `update-function-code`. For Cloud Run, the folder is passed to its source deployment. For S3 and Cloud Storage, the folder is synced as static files to that component's bucket. Include everything the destination needs in each folder.

CI publishes one artifact per component named `<artifact_name>-<component>`. With CD `artifact_name: backend`, `components_directory: services`, and the changed component `users`, CD downloads `backend-users` into `artifact/services/users`.

## Single service or monolith

Leave `components_directory` empty in both CI and CD. CI uploads the configured artifact as-is (without a component suffix). CD treats the repository as one deployable unit, uses `component_name` for the resource naming template, and downloads the matching unsuffixed artifact. Set `component_manifest` to the project's root manifest when it is not `package.json` (for example, `pyproject.toml` for Python).

Example caller for a monolithic Express/NestJS backend packaged for Lambda:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      build_command: run build:lambda
      artifact_path: release/lambda
      artifact_name: backend

  deploy:
    needs: ci
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: aws
      deployment_target: lambda
      project_name: payments
      environment: production
      component_name: api
      artifact_name: backend
      aws_region: us-east-1
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

The `release/lambda` folder must already contain a deployable Lambda package, including the handler and runtime dependencies. CD zips its contents and updates the existing function named `payments_api-production`.

For a monolithic service deployed to GCP Cloud Run, keep the same empty `components_directory` mode, set `component_name: api`, and use `deployment_target: cloud-run`. The uploaded artifact must contain a Cloud Run deployable source tree, including its `package.json` or `Dockerfile`:

```yaml
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      build_command: run build:release
      artifact_path: release/cloud-run
      artifact_name: backend

  deploy:
    needs: ci
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: gcp
      deployment_target: cloud-run
      project_name: payments
      environment: production
      component_name: api
      artifact_name: backend
      gcp_project_id: payments-production
      gcp_region: us-central1
    secrets:
      GCP_WORKLOAD_IDENTITY_PROVIDER: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
      GCP_SERVICE_ACCOUNT: ${{ secrets.GCP_SERVICE_ACCOUNT }}
```

## Resource naming conventions

The caller sets `environment` and may set `project_name`. The default templates produce:

| Provider | Default template | Example (`payments`, `users`, `develop`) |
|---|---|---|
| AWS Lambda | `{project}_{component}-{environment}` | `payments_users-develop` |
| AWS S3 | `{project}-{component}-{environment}` | `payments-users-develop` |
| GCP Cloud Run | `{project}-{component}-{environment}` | `payments-users-develop` |
| GCP Cloud Storage | `{project}-{component}-{environment}` | `payments-users-develop` |

`project_name` is optional. Without it, the default becomes `{component}-{environment}`, for example `users-develop`. In single-service mode, set `resource_name` to use an exact existing resource name. For multi-component mode, use `resource_name_template` if the default convention does not fit; `{component}` is replaced separately for each folder. S3 bucket names are globally unique, so include a globally unique project or organization prefix in `project_name` or the template.

For a single service with an existing nonconventional name:

```yaml
with:
  cloud_provider: aws
  deployment_target: lambda
  environment: production
  component_name: api
  resource_name: legacy-payments-api-prod
  artifact_name: backend
  aws_region: us-east-1
```

To use another convention, set `resource_name_template`. Supported placeholders are `{project}`, `{component}`, and `{environment}`. Example:

```yaml
resource_name_template: '{project}-{environment}-{component}'
```

GCP names are lowercased and underscores are changed to hyphens. Names are validated against the target's supported format and length. A component folder should use a stable service identifier, not a display label.

## Change detection

The workflow compares changed repository paths with component folders:

| Changed path | Deployment decision |
|---|---|
| `services/users/**` | Deploy `users`. |
| `services/orders/**` | Deploy `orders`. |
| A path listed under `shared_paths` | Deploy every component found in the artifact. |
| No relevant component or shared paths changed | Skip the deploy matrix. |
| No usable base commit (for example, first push) | Deploy every component. |

For `push`, it compares the pushed commit with the event's previous commit. For `pull_request`, it compares with the pull request base. For manual or custom events, set `base_sha`; leave it empty to deploy all components.

`shared_paths` is newline-separated and matches a file or directory prefix. Include root lockfiles, shared libraries, common build configuration, or any shared source that can affect all components:

```yaml
shared_paths: |
  package.json
  pnpm-lock.yaml
  packages/common
  tsconfig.base.json
```

This is intentionally configured by each caller because only that repository knows which shared paths affect which services. Currently, a shared path triggers all components; dependency-specific fan-out is not configured per component.

## Examples

### 1. AWS backend with multiple Lambda components

```yaml
name: Build and deploy backend
on:
  push:
    branches: [develop, main]

permissions:
  contents: read
  id-token: write

jobs:
  build:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      lockfile_path: pnpm-lock.yaml
      components_directory: services
      working_directory: .
      lint_command: --filter @acme/{component} run lint
      test_command: --filter @acme/{component} test
      build_command: --filter @acme/{component} run build
      artifact_directory: services/{component}
      artifact_path: dist
      artifact_name: backend

  deploy:
    needs: build
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: aws
      deployment_target: lambda
      project_name: payments
      environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
      artifact_name: backend
      components_directory: services
      shared_paths: |
        package.json
        pnpm-lock.yaml
        packages/common
      aws_region: us-east-1
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

CI and CD receive the same `components_directory`, artifact prefix, and `shared_paths`. CI builds only changed services and uploads separate artifacts such as `backend-users` and `backend-orders`. If only `services/users/` changed, CD downloads `backend-users` and updates `payments_users-develop` (or the production name on `main`). If `packages/common/` changed, CI builds every service and CD downloads/deploys every component artifact.

### 1a. Python services with one artifact per changed service

Python CI discovers each service using `pyproject.toml` by default. Set the same `component_manifest` in CD so it detects the same folders and path changes:

```yaml
jobs:
  build:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-python.yml@main
    with:
      package_manager: uv
      dependency_file: uv.lock
      components_directory: services
      component_manifest: pyproject.toml
      working_directory: services/{component}
      install_command: uv sync --locked --extra dev
      lint_command: uv run ruff check .
      test_command: uv run pytest
      run_build: true
      build_command: uv run python package.py --output release
      upload_artifact: true
      artifact_directory: services/{component}
      artifact_path: release
      artifact_name: backend
      shared_paths: |
        uv.lock
        packages/common

  deploy:
    needs: build
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: aws
      deployment_target: lambda
      project_name: payments
      environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
      artifact_name: backend
      components_directory: services
      component_manifest: pyproject.toml
      shared_paths: |
        uv.lock
        packages/common
      aws_region: us-east-1
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

A change in `services/users/**` builds and deploys only `users`; a change in `packages/common/**` builds and deploys all services. Each package command must create a complete Lambda deployment directory under that service's `release/` folder.

### 2. Multiple static sites to AWS S3

Use a dedicated component folder for each site. Each folder has its own Node package and build output, so a changed site produces and deploys only its matching artifact. Files under `shared_paths` rebuild and deploy every site.

```yaml
jobs:
  build:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      lockfile_path: pnpm-lock.yaml
      components_directory: sites
      working_directory: .
      build_command: --filter @acme/{component} run build
      artifact_directory: sites/{component}
      artifact_path: dist
      artifact_name: websites
      shared_paths: |
        package.json
        pnpm-lock.yaml
        packages/ui

  deploy:
    needs: build
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: aws
      deployment_target: s3
      project_name: acme-web-prod-4821
      environment: production
      artifact_name: websites
      components_directory: sites
      shared_paths: |
        package.json
        pnpm-lock.yaml
        packages/ui
      aws_region: us-east-1
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

For folders `sites/storefront` and `sites/admin`, the default bucket names are `acme-web-prod-4821-storefront-production` and `acme-web-prod-4821-admin-production`. Create the buckets and configure access and any CDN through IaC. S3 bucket names must be globally unique.

For one static site, leave `components_directory` empty and provide `resource_name` with the exact bucket name, or customize `resource_name_template`.

#### CloudFront cache invalidation

Pass the ID of the existing distribution in the deploy job's `with` block.

```yaml
      cloudfront_distribution_id: ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}
```

Define `CLOUDFRONT_DISTRIBUTION_ID` as a repository variable in the caller. If the caller deploys to multiple environments, it can pass the appropriate distribution ID for each environment. Grant the AWS role used by CD `cloudfront:CreateInvalidation` on the distribution ARN.

After each successful S3 sync, CD requests invalidation for `/*`. A rejected request fails the job. CloudFront processes accepted requests asynchronously. Each component in a matrix uses the same configured distribution ID. Use separate deploy calls when sites have distinct distributions.

### 3. GCP Cloud Run services

Use the same component layout and change detection, but configure GCP authentication and project/region:

```yaml
jobs:
  deploy:
    needs: build
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: gcp
      deployment_target: cloud-run
      project_name: payments
      environment: production
      artifact_name: backend
      components_directory: services
      shared_paths: |
        pnpm-lock.yaml
        packages/common
      gcp_project_id: payments-production
      gcp_region: us-central1
    secrets:
      GCP_WORKLOAD_IDENTITY_PROVIDER: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
      GCP_SERVICE_ACCOUNT: ${{ secrets.GCP_SERVICE_ACCOUNT }}
```

Set up Workload Identity Federation in GCP to trust the calling repository and grant the service account only the permissions required to deploy Cloud Run services. No service account key is used.

### 4. Multiple static sites to GCP Cloud Storage

Use the same component and artifact layout as the S3 example, with GCP authentication and project settings. Cloud Storage does not require a region:

```yaml
  deploy:
    needs: build
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: gcp
      deployment_target: cloud-storage
      project_name: acme-web-production
      environment: production
      artifact_name: websites
      components_directory: sites
      shared_paths: |
        package.json
        pnpm-lock.yaml
        packages/ui
      gcp_project_id: acme-production
    secrets:
      GCP_WORKLOAD_IDENTITY_PROVIDER: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
      GCP_SERVICE_ACCOUNT: ${{ secrets.GCP_SERVICE_ACCOUNT }}
```

Each site folder maps to one existing bucket, named from the project, folder, and environment. Configure bucket access and any load balancer/CDN separately through IaC.

### 5. Migration before deployment

Use `needs` to make a migration job a gate before CD:

```yaml
  migrate:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Apply migrations
        run: ./scripts/migrate.sh
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

  deploy:
    needs: [build, migrate]
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    # Add the provider and artifact inputs from the examples above.
```

To migrate after deployment instead, make the migration job depend on `deploy`. The project workflow owns the order and the migration secrets; CD only deploys the artifact.

### 6. Standalone deployment without CI

CD can run without the reusable CI, but an earlier job in the same GitHub Actions run must upload the artifact. CD downloads artifacts from the current run only; it does not fetch artifacts from a previous run or rebuild source.

## Inputs, secrets, and outputs

| Input | Type | Required | Default | Description |
|---|---|---:|---|---|
| `cloud_provider` | string | Yes | — | `aws` or `gcp`. |
| `deployment_target` | string | Yes | — | `lambda` or `s3` for AWS; `cloud-run` or `cloud-storage` for GCP. |
| `project_name` | string | No | empty | Optional project prefix used in resource naming. |
| `environment` | string | Yes | — | GitHub Environment and resource naming value, such as `develop` or `production`. Configure matching GitHub Environments in the caller repository. |
| `resource_name` | string | No | empty | Exact resource name for one service; overrides the naming convention. Not used in multi-component mode. |
| `resource_name_template` | string | No | Provider default | Name template with `{project}`, `{component}`, `{environment}`. |
| `artifact_name` | string | Yes | — | Artifact prefix used by CI. CD appends `-<component>` when downloading, e.g. `backend-users`. |
| `artifact_path` | string | No | `artifact` | Directory where the artifact is downloaded. |
| `components_directory` | string | No | empty | Parent of multiple independently deployable apps/services (for example, microservices or Lambdas); empty selects one service or monolith. |
| `component_manifest` | string | No | `package.json` | Relative project marker used at the repository root or inside each component folder; Python callers commonly set `pyproject.toml`. |
| `component_name` | string | No | `app` | Resource component identifier in single-service mode; ignored in multi-component mode. |
| `shared_paths` | string | No | empty | Newline-separated paths that trigger all component deployments. |
| `base_sha` | string | No | empty | Comparison base for manual/custom events; empty deploys all. |
| `aws_region` | string | AWS only | empty | AWS region for Lambda or S3. |
| `cloudfront_distribution_id` | string | No | empty | Existing CloudFront distribution to invalidate after a successful S3 sync. |
| `gcp_project_id` | string | GCP only | empty | Google Cloud project id for Cloud Run or Cloud Storage. |
| `gcp_region` | string | Cloud Run only | empty | Cloud Run region; not required for Cloud Storage. |

| Secret | Provider | Description |
|---|---|---|
| `AWS_ROLE_TO_ASSUME` | AWS | IAM role assumed through GitHub OIDC. |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | GCP | Workload Identity Federation provider resource name. |
| `GCP_SERVICE_ACCOUNT` | GCP | Service account impersonated through Workload Identity Federation. |

The caller must grant `contents: read` and `id-token: write`. Configure GitHub Environments with names matching the `environment` input (for example, `develop` and `production`) and place environment-scoped variables/secrets and approval rules there as needed. Outputs are `result` and `deployed_components` (a JSON array). A dependent job should also inspect `needs.<job>.result`.

## Current scope and limitations

- CI discovers and builds immediate child folders containing the selected project manifest under `components_directory`. Each matrix job installs dependencies and emits one artifact; for large monorepos, dependency installation is repeated per component.
- CI and CD must use the same `components_directory` and artifact prefix. CI artifact names are `<prefix>-<folder-name>`; CD selects the matching artifact after detecting source changes.
- Built-in deploy targets are AWS Lambda, AWS S3 with optional CloudFront invalidation, GCP Cloud Run, and GCP Cloud Storage.
- CD updates existing resources. Create functions/services and infrastructure with the infrastructure workflow or IaC pipeline.

## Troubleshooting

| Error or symptom | Cause | Fix |
|---|---|---|
| Components directory missing | Artifact path/layout does not match `components_directory`. | Inspect the artifact and align its directory structure and input. |
| No component directories found | Artifact has no child folders at the configured path. | Upload one folder per deployable component. |
| No components deployed | No component/shared source paths changed. | Check the diff base and `shared_paths`; this is expected when unrelated files change. |
| AWS function not found | CD updates code but does not create Lambda functions. | Create the function through IaC and check the derived name. |
| S3 or Cloud Storage bucket not found | CD syncs files but does not create buckets. | Create the bucket through IaC and check the derived bucket name. |
| Invalid Cloud Run service name | The rendered template violates Cloud Run naming rules. | Use lowercase DNS-style names and shorten the template/component. |
| GCP auth fails | GitHub identity is not trusted or service account permissions are missing. | Check Workload Identity Federation attributes and IAM grants. |
