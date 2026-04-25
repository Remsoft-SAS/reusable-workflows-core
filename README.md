# REMPAYS — Shared GitHub Actions Workflows

Centralized, reusable CI/CD workflows for all REMPAYS repositories. Every workflow here is a `workflow_call` template — consume it from any repo with a single `uses:` reference instead of copy-pasting pipeline logic.

---

## Table of Contents

- [Overview](#overview)
- [Authentication — AWS OIDC](#authentication--aws-oidc)
- [Required Secrets & Variables](#required-secrets--variables)
- [Workflows](#workflows)
  - [CI — Node.js](#ci--nodejs-ci-nodeyml)
  - [CI — Python](#ci--python-ci-pythonyml)
  - [Deploy — AWS Lambda](#deploy--aws-lambda-deploy-lambdayml)
  - [Deploy — Lambda Layer](#deploy--lambda-layer-deploy-layeryml)
  - [Deploy — S3 + CloudFront](#deploy--s3--cloudfront-deploy-s3-cloudfrontyml)
  - [Deploy — Terraform](#deploy--terraform-deploy-terraformyml)
  - [Publish — NPM Package](#publish--npm-package-publish-npmyml)
- [Common Patterns](#common-patterns)
- [Usage Examples](#usage-examples)

---

## Overview

| Workflow | Trigger Type | Runtime | Purpose |
|---|---|---|---|
| `ci-node.yml` | `workflow_call` | Node.js | Lint, test, build, artifact upload |
| `ci-python.yml` | `workflow_call` | Python | Lint, test with uv/pytest |
| `deploy-lambda.yml` | `workflow_call` | Node.js / Python | Deploy Lambda functions |
| `deploy-layer.yml` | `workflow_call` | Node.js | Publish Lambda Layer, update dependent functions |
| `deploy-s3-cloudfront.yml` | `workflow_call` | Node.js | Deploy static frontend, invalidate CDN |
| `deploy-terraform.yml` | `workflow_call` | Terraform | Plan / apply infrastructure |
| `publish-npm.yml` | `workflow_call` | Node.js | Publish npm packages, run DB migrations |

All workflows follow a consistent structure:
- **Environment-aware** — behaviour differs between `develop` and `production`
- **AWS OIDC** — keyless authentication via short-lived tokens
- **GitHub Step Summary** — every workflow appends a markdown summary to the job

---

## Authentication — AWS OIDC

All AWS-touching workflows authenticate via OpenID Connect (OIDC), eliminating long-lived credentials. They require two secrets per environment:

| Secret | Used for |
|---|---|
| `AWS_ROLE_ARN_DEV` | Assumed when `environment == 'develop'` |
| `AWS_ROLE_ARN_PDN` | Assumed when `environment == 'production'` |

The role is selected automatically:

```yaml
role-to-assume: ${{ inputs.environment == 'production' && secrets.AWS_ROLE_ARN_PDN || secrets.AWS_ROLE_ARN_DEV }}
```

Make sure each role's trust policy allows `token.actions.githubusercontent.com` as an OIDC provider.

---

## Required Secrets & Variables

The table below lists every secret and variable consumed across all workflows. Configure them at the organisation or repository level.

### Secrets

| Name | Used in | Description |
|---|---|---|
| `AWS_ROLE_ARN_DEV` | All deploy/terraform | IAM role ARN for the development environment |
| `AWS_ROLE_ARN_PDN` | All deploy/terraform | IAM role ARN for the production environment |
| `NPM_TOKEN` | `publish-npm` | npm automation token for publishing packages |
| `DATABASE_URL` | `ci-node`, `ci-python`, `publish-npm` | Database connection string used during tests and migrations |
| `ENCRYPTION_KEY` | `ci-node`, `ci-python` | Encryption key injected into test environment |
| `INFRACOST_API_KEY` | `deploy-terraform` | [Infracost](https://www.infracost.io/) API key for cost estimation |
| `GEMINI_API_KEY` | `ci-python` | Gemini API key injected during Python tests |

### Variables (org / environment level)

| Name | Used in | Description |
|---|---|---|
| `APP_URL` | `deploy-s3-cloudfront` | Public URL of the deployed frontend (used for environment URL and `NEXT_PUBLIC_APP_URL` / `VITE_*` build vars) |
| `S3_BUCKET` | `deploy-s3-cloudfront` | S3 bucket name that holds the static assets |
| `CLOUDFRONT_DISTRIBUTION_ID` | `deploy-s3-cloudfront` | CloudFront distribution to invalidate after deploy |
| `VITE_USER_POOL_ID` | `deploy-s3-cloudfront` | Cognito User Pool ID injected at build time |
| `VITE_USER_POOL_CLIENT_ID` | `deploy-s3-cloudfront` | Cognito User Pool Client ID injected at build time |
| `VITE_API_BASE_URL` | `deploy-s3-cloudfront` | Backend API base URL injected at build time |
| `VITE_FACEBOOK_APP_ID` | `deploy-s3-cloudfront` | Facebook App ID injected at build time |
| `VITE_CDN_URL` | `deploy-s3-cloudfront` | CDN URL for static assets injected at build time |
| `VITE_WSS_URL` | `deploy-s3-cloudfront` | WebSocket endpoint URL injected at build time |
| `CHATS_TABLE` | `ci-python` | DynamoDB table name for chats (test environment) |
| `CDN_ENDPOINT` | `ci-python` | CDN endpoint used in Python tests |

---

## Workflows

### CI — Node.js (`ci-node.yml`)

Runs lint, tests, build, and optionally uploads a build artifact. Supports both **npm** and **pnpm**.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `node_version` | string | `'22'` | Node.js version to use |
| `package_manager` | string | `'npm'` | `npm` or `pnpm` |
| `pnpm_version` | string | `'9'` | pnpm version (only when `package_manager=pnpm`) |
| `run_tests` | boolean | `true` | Execute the test suite |
| `run_lint` | boolean | `true` | Execute the linter |
| `run_build` | boolean | `true` | Execute the build step |
| `build_command` | string | `'build'` | npm script to call for builds (e.g. `build:lambda`, `build:all`) |
| `upload_artifact` | boolean | `false` | Upload the build output as an artifact |
| `artifact_name` | string | `'build-artifact'` | Name of the uploaded artifact |
| `artifact_path` | string | `'dist'` | Path to upload as artifact |
| `install_flags` | string | `''` | Extra flags passed to `npm ci` (e.g. `--legacy-peer-deps`) |

#### What it does

1. Installs dependencies (`npm ci` or `pnpm install`)
2. Runs lint — continues on error so tests still run
3. Runs tests with `NODE_ENV=test`, injecting `DATABASE_URL` and `ENCRYPTION_KEY`
4. Uploads coverage to [Codecov](https://codecov.io/)
5. Builds the project with the specified `build_command`
6. Verifies the output exists and prints its size
7. Optionally uploads the artifact (retention: 1 day)

#### Minimal usage

```yaml
jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-node.yml@main
    secrets: inherit
```

---

### CI — Python (`ci-python.yml`)

Runs lint and tests using [uv](https://github.com/astral-sh/uv) and pytest.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `python_version` | string | `'3.13'` | Python version to install via uv |
| `run_tests` | boolean | `true` | Execute pytest |
| `run_lint` | boolean | `true` | Execute ruff check |
| `test_path` | string | `'tests'` | Path passed to pytest (e.g. `lambdas/my_function/tests`) |
| `python_path` | string | `''` | Extra paths to prepend to `PYTHONPATH` (e.g. `lambdas/my_function/src:.`) |

#### What it does

1. Installs Python and dependencies via `uv sync --extra dev`
2. Runs `ruff check .` — continues on error
3. Runs `pytest {test_path} -v` with full environment injection:
   - `GEMINI_API_KEY`, `DATABASE_URL`, `ENCRYPTION_KEY`
   - `ENVIRONMENT=test`, `LOG_LEVEL=INFO`
   - `CHATS_TABLE`, `CDN_ENDPOINT`

#### Minimal usage

```yaml
jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-python.yml@main
    with:
      test_path: lambdas/my_service/tests
      python_path: lambdas/my_service/src:.
    secrets: inherit
```

---

### Deploy — AWS Lambda (`deploy-lambda.yml`)

Deploys one or multiple Lambda functions for Node.js or Python runtimes. Supports downloading a pre-built artifact from CI (skipping the build entirely), S3 staging, Docker builds for native dependencies, version publishing, and change-based skipping.

#### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `runtime` | string | yes | — | `nodejs` or `python` |
| `environment` | string | yes | — | `develop` or `production` |
| `node_version` | string | no | `'22'` | Node.js version |
| `python_version` | string | no | `'3.13'` | Python version |
| `aws_region` | string | no | `'us-east-1'` | Target AWS region |
| `use_s3` | boolean | no | `false` | Stage the zip in S3 before updating Lambda |
| `s3_bucket` | string | no | `'rempays-lambda-deployments'` | Bucket for S3 staging |
| `publish_version` | boolean | no | `false` | Publish a new Lambda version after deploy |
| `use_docker_build` | boolean | no | `false` | Build inside a Docker container (Python with native deps) |
| `function_name` | string | no | `''` | Target a single function; leave empty to deploy all in `lambdas/` |
| `check_changes` | boolean | no | `false` | Skip deploy when no files in `change_paths` changed |
| `change_paths` | string | no | `'src/,package.json,package-lock.json'` | Comma-separated paths for change detection |
| `download_artifact` | boolean | no | `false` | Download artifact from CI instead of building — skips all install/build steps |
| `artifact_name` | string | no | `'build-artifact'` | Artifact name to download — must match the `artifact_name` used in `ci-node.yml` or `ci-python.yml` |
| `artifact_path` | string | no | `'dist'` | Local directory where the artifact is extracted |

#### Behaviour by mode

**With `download_artifact: true`**  
Skips all setup, install, and build steps. Downloads the artifact produced by the CI job (via `actions/download-artifact@v4`) into `artifact_path` and proceeds directly to deploy. Works for all runtimes, including Python with Docker builds done in CI.

**Multi-Lambda (Python, `function_name` empty)**  
Iterates every directory under `lambdas/`, auto-detects architecture (`x86_64` / `arm64`), optionally builds with Docker, and deploys each function independently.

**Single Lambda (any runtime)**  
Builds once (or downloads artifact), uploads via S3 or direct zip, and optionally publishes a version tagged with the current git SHA.

#### Minimal usage

```yaml
# Deploy all Python lambdas (self-contained build)
jobs:
  deploy:
    uses: rempays/.github/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: python
      environment: develop
    secrets: inherit

# Deploy a single Node.js Lambda from a pre-built CI artifact
jobs:
  deploy:
    uses: rempays/.github/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: nodejs
      environment: production
      function_name: my-api-handler
      download_artifact: true
      artifact_name: my-api-handler-build
    secrets: inherit
```

---

### Deploy — Lambda Layer (`deploy-layer.yml`)

Packages and publishes a Node.js Lambda Layer, then automatically updates every Lambda function in the account that already depends on a previous version of that layer.

#### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `environment` | string | yes | — | `develop` or `production` |
| `layer_name` | string | yes | — | Layer name (e.g. `rempays-core`) |
| `node_version` | string | no | `'22'` | Node.js version |
| `aws_region` | string | no | `'us-east-1'` | Target AWS region |
| `compatible_runtimes` | string | no | `'nodejs22.x'` | Space-separated runtime list |
| `compatible_architectures` | string | no | `'x86_64'` | `x86_64` or `arm64` |
| `update_functions` | boolean | no | `true` | Auto-update dependent Lambda functions |

#### What it does

1. Builds the package and creates the required `layer/nodejs/` directory structure
2. Publishes the layer version to AWS Lambda
3. Queries all Lambda functions in the region
4. Finds functions that reference the old layer ARN (by name match)
5. Updates each function with the new layer ARN and waits for the update to complete

#### Minimal usage

```yaml
jobs:
  deploy-layer:
    uses: rempays/.github/.github/workflows/deploy-layer.yml@main
    with:
      environment: production
      layer_name: rempays-core
    secrets: inherit
```

---

### Deploy — S3 + CloudFront (`deploy-s3-cloudfront.yml`)

Builds and deploys a frontend application to S3 with an intelligent two-pass sync strategy, then invalidates the CloudFront distribution.

#### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `environment` | string | yes | — | `develop` or `production` |
| `build_command` | string | yes | — | Full build command (e.g. `pnpm build:dev`) |
| `package_manager` | string | no | `'pnpm'` | `npm` or `pnpm` |
| `node_version` | string | no | `'22'` | Node.js version |
| `pnpm_version` | string | no | `'9'` | pnpm version |
| `dist_folder` | string | no | `'dist'` | Output directory to deploy |
| `aws_region` | string | no | `'us-east-1'` | Target AWS region |
| `invalidate_cache` | boolean | no | `true` | Run CloudFront invalidation after sync |

#### Cache strategy

| Files | Cache-Control | Rationale |
|---|---|---|
| Hashed assets (`*.js`, `*.css`, images, fonts…) | `max-age=31536000, immutable` | Content-addressed — safe to cache forever |
| `*.html`, `*.json`, `robots.txt`, `manifest.json` | `max-age=0, must-revalidate` | Entry points must always be fresh |

#### What it does

1. Builds the app injecting all `VITE_*` / `NEXT_PUBLIC_APP_URL` variables
2. Syncs hashed assets with long-lived cache headers (with `--delete`)
3. Syncs HTML/JSON files with no-cache headers
4. Invalidates the CloudFront distribution (`/*`)
5. Sets the GitHub environment URL to `vars.APP_URL`

#### Minimal usage

```yaml
jobs:
  deploy:
    uses: rempays/.github/.github/workflows/deploy-s3-cloudfront.yml@main
    with:
      environment: production
      build_command: pnpm build:prod
    secrets: inherit
```

---

### Deploy — Terraform (`deploy-terraform.yml`)

Runs `terraform init → validate → plan → apply` via a Makefile, with optional [Infracost](https://www.infracost.io/) cost estimation and PR comments.

#### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `environment` | string | yes | — | `develop` or `production` |
| `terraform_version` | string | no | `'1.10.0'` | Terraform CLI version |
| `aws_region` | string | no | `'us-east-1'` | Target AWS region |
| `plan_only` | boolean | no | `false` | Only plan (skip apply) — useful for PRs |
| `post_cost_comment` | boolean | no | `true` | Post Infracost estimate as a PR comment |

#### Makefile convention

The workflow calls Terraform via `make` commands:

```
make init ENV=<environment>
make validate ENV=<environment>
make plan ENV=<environment>
make apply ENV=<environment>    # only when plan_only=false
```

Ensure your `Makefile` accepts the `ENV` variable and that `environments/<environment>/` contains the corresponding Terraform variable files.

#### What it does

1. Configures AWS credentials for the target environment
2. Initialises, validates, and plans Terraform
3. If `plan_only=true` and the trigger is a pull request:
   - Runs Infracost against `environments/<environment>`
   - Posts a cost breakdown comment on the PR
4. If `plan_only=false`: applies the plan

#### Minimal usage

```yaml
# On PR — plan + cost estimate only
jobs:
  plan:
    uses: rempays/.github/.github/workflows/deploy-terraform.yml@main
    with:
      environment: develop
      plan_only: true
    secrets: inherit

# On merge to main — apply
jobs:
  apply:
    uses: rempays/.github/.github/workflows/deploy-terraform.yml@main
    with:
      environment: production
    secrets: inherit
```

---

### Publish — NPM Package (`publish-npm.yml`)

Publishes an npm package with automatic semantic versioning based on the git ref, supports beta releases from the `develop` branch, and optionally runs database migrations after publishing.

#### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | yes | — | Fully scoped package name (e.g. `@rempays/data-core`) |
| `node_version` | string | no | `'22'` | Node.js version |
| `run_migrations` | boolean | no | `false` | Run `migration:run` and `seed:run` after publishing |

#### Version strategy

| Git ref | npm tag | Version |
|---|---|---|
| `develop` branch | `beta` | `{package.json version}-beta.{n+1}` — auto-increments the highest existing beta |
| `main` branch | `latest` | Version from `package.json` |
| `v*` tag | `latest` | Version extracted from the tag |
| Anything else | — | Workflow exits with an error |

If the resolved version already exists on the registry, the publish step is skipped (idempotent).

#### Jobs

**`publish`** — builds and publishes the package; creates a GitHub Release when triggered by a `v*` tag.

**`migrations`** — runs after `publish` (only when `run_migrations=true`):
1. Installs dependencies and builds
2. Executes `npm run migration:run`
3. Executes `npm run seed:run`

#### Minimal usage

```yaml
# publish-package.yml in your repo
on:
  push:
    branches: [develop, main]
    tags: ['v*']

jobs:
  publish:
    uses: rempays/.github/.github/workflows/publish-npm.yml@main
    with:
      package_name: '@rempays/data-core'
      run_migrations: true
    secrets: inherit
```

---

## Common Patterns

### Environment-aware AWS role

Every deploy workflow resolves the IAM role from the `environment` input:

```yaml
role-to-assume: ${{ inputs.environment == 'production' && secrets.AWS_ROLE_ARN_PDN || secrets.AWS_ROLE_ARN_DEV }}
```

### Skipping deploys on no changes

`deploy-lambda.yml` supports change detection to avoid unnecessary deploys:

```yaml
with:
  check_changes: true
  change_paths: 'src/,package.json,package-lock.json,lambdas/my_function/'
```

### Build command fallback

Lambda and layer deploy workflows attempt multiple build scripts in sequence so that packages only need to define the scripts they use:

```bash
npm run build || npm run bundle || npm run build:lambda || npm run build:all || true
```

### Artifact sharing between CI and CD

Upload the artifact in the CI job and download it in the deploy job to avoid rebuilding:

```yaml
jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-node.yml@main
    with:
      upload_artifact: true
      artifact_name: my-service-build   # retained for 1 day
      build_command: build:lambda

  deploy:
    needs: ci
    uses: rempays/.github/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: nodejs
      environment: develop
      function_name: my-service
      download_artifact: true
      artifact_name: my-service-build   # must match ci upload
    secrets: inherit
```

The artifact name must be identical in both jobs. `artifact_path` defaults to `dist` on both sides, so only set it if your build outputs to a different directory.

---

## Usage Examples

### Full CI/CD for a Node.js Lambda

```yaml
# .github/workflows/pipeline.yml  (in your service repo)
name: Pipeline

on:
  push:
    branches: [develop, main]

jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-node.yml@main
    with:
      upload_artifact: true
      artifact_name: my-service-build
      build_command: build:lambda
    secrets: inherit

  deploy:
    needs: ci
    uses: rempays/.github/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: nodejs
      environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
      function_name: my-service
      download_artifact: true
      artifact_name: my-service-build
    secrets: inherit
```

### Full CI/CD for a Python Lambda

```yaml
name: Pipeline

on:
  push:
    branches: [develop, main]

jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-python.yml@main
    with:
      test_path: lambdas/my_service/tests
      python_path: lambdas/my_service/src:.
    secrets: inherit

  deploy:
    needs: ci
    uses: rempays/.github/.github/workflows/deploy-lambda.yml@main
    with:
      runtime: python
      environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
    secrets: inherit
```

### Frontend with PR preview costs

```yaml
name: Frontend

on:
  push:
    branches: [develop, main]
  pull_request:

jobs:
  ci:
    uses: rempays/.github/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
    secrets: inherit

  deploy:
    if: github.event_name == 'push'
    needs: ci
    uses: rempays/.github/.github/workflows/deploy-s3-cloudfront.yml@main
    with:
      environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
      build_command: pnpm build:${{ github.ref_name == 'main' && 'prod' || 'dev' }}
    secrets: inherit
```

### Infrastructure with PR cost estimate

```yaml
name: Infrastructure

on:
  push:
    branches: [main]
  pull_request:

jobs:
  terraform:
    uses: rempays/.github/.github/workflows/deploy-terraform.yml@main
    with:
      environment: ${{ github.event_name == 'pull_request' && 'develop' || 'production' }}
      plan_only: ${{ github.event_name == 'pull_request' }}
    secrets: inherit
```
