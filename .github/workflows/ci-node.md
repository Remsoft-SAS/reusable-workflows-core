# Node.js CI (`ci-node.yml`)

## Contents

- [What this workflow does](#what-this-workflow-does)
- [How to call it](#how-to-call-it)
- [Common project layouts](#common-project-layouts)
- [Lambda monolith vs. multiple Lambdas](#lambda-monolith-vs-multiple-lambdas)
- [Package managers](#package-managers)
- [Tests and environment variables](#tests-and-environment-variables)
- [Artifacts and CD](#artifacts-and-cd)
- [Inputs and outputs](#inputs-and-outputs)
- [Blocking and non-blocking steps](#blocking-and-non-blocking-steps)
- [Troubleshooting](#troubleshooting)

## What this workflow does

`ci-node.yml` supports either one Node.js application (including a monolith) or a repository containing multiple independently buildable applications/services. Set `components_directory` only for the latter layout, such as multiple microservices or Lambda functions in one monorepo. Each immediate child folder must contain its own `package.json`; CI builds changed folders in a matrix and uploads one artifact per folder. Artifact names use `<artifact_name>-<component>`.

It is runtime-oriented, not framework-oriented: React, Angular, NestJS, Express, and other frameworks use the same workflow. The caller selects the working directory, scripts, and artifact path. Defaults assume one project in the repository root using npm.

For multiple independently deployable applications/services, set `components_directory` to their parent folder. CI discovers its immediate child directories that contain `package.json`, compares paths with the base commit, and runs builds only for changed components. If a changed file matches `shared_paths`, CI builds every discovered component. The artifact names are `<artifact_name>-<component-folder>`. A single monolithic application should leave `components_directory` empty; it produces one artifact and runs one build.

## How to call it

The caller defines its own triggers and calls the reusable workflow as a job:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [develop, main]

jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
```

The example uses all defaults: Node 22, npm, lint, tests, build, and an artifact from `dist/`. The scripts `lint`, `test`, and `build` must exist in `package.json`, and `package-lock.json` must exist.

## Common project layouts

### 1. Single application at repository root

Works for a typical React, Angular, NestJS, or Express app:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: npm
      artifact_path: dist
      artifact_name: web-build
```

For a React app that outputs to `build/`, set `artifact_path: build`. For a NestJS app that outputs to `dist/`, keep the default.

### 1a. Express API with no compile step

Express apps written directly in JavaScript may have no build script. Keep tests and lint enabled if those scripts exist, and disable build/artifact upload:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      run_lint: true
      run_tests: true
      run_build: false
      upload_artifact: false
```

If the deployment needs a package, add a packaging script in the app and enable build with its output directory as `artifact_path`.

### 1b. NestJS API deployed as one Lambda

NestJS usually compiles TypeScript to `dist/`. A Lambda artifact must include the Lambda handler at its root and all required runtime dependencies. Use a project script to create that deployable package instead of assuming `dist/` alone is sufficient:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      build_command: run build:lambda
      artifact_directory: .
      artifact_path: release/lambda
      artifact_name: api-lambda
```

### 1c. React or Angular static frontend

The CI workflow runs the framework's own build script. React and Angular projects often output to different folders, so configure the generated output path:

```yaml
# React example
with:
  build_command: run build
  artifact_path: build
  artifact_name: customer-portal
```

```yaml
# Angular example
with:
  build_command: run build
  artifact_path: dist/customer-portal/browser
  artifact_name: customer-portal
```

This artifact can be consumed by `cd.yml` with `deployment_target: s3` for AWS or `deployment_target: cloud-storage` for GCP. The bucket must already exist; CDN configuration and cache invalidation remain infrastructure responsibilities.

### 2. Application in a subdirectory

For a repository like `apps/admin/package.json`:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      working_directory: apps/admin
      artifact_directory: apps/admin
      artifact_path: dist
      artifact_name: admin-build
```

`working_directory` controls where installation and scripts run. `artifact_directory` plus `artifact_path` identify the output to upload. Keep the artifact name unique if the caller has more than one CI job.

### Package managers

For pnpm:

```yaml
with:
  package_manager: pnpm
  pnpm_version: '9'
  lockfile_path: pnpm-lock.yaml
```

For Yarn Berry or Yarn Classic, configure the version and install flags to match the repository:

```yaml
with:
  package_manager: yarn
  yarn_version: '4.5.0'
  yarn_install_flags: --immutable
  lockfile_path: yarn.lock
```

For Yarn Classic, a project may use `yarn_version: '1.22.22'` and `yarn_install_flags: --frozen-lockfile`. The reusable workflow enables Corepack and uses the selected lockfile for dependency caching.

For npm projects, `install_flags` are appended to `npm ci`. pnpm currently installs with `--frozen-lockfile`.

### 4. Monorepo using package-manager workspaces (one call, any number of services)

When the repository has a root lockfile and workspace scripts, run from the root and select the package in the commands:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      lockfile_path: pnpm-lock.yaml
      components_directory: services
      shared_paths: |
        pnpm-lock.yaml
        packages/common
      working_directory: .
      lint_command: --filter @acme/{component} run lint
      test_command: --filter @acme/{component} test
      build_command: --filter @acme/{component} run build
      artifact_directory: services/{component}
      artifact_path: dist
      artifact_name: backend
```

For folders `services/users` and `services/orders`, the workflow discovers components automatically, runs commands with `{component}` replaced by the folder name, and uploads artifacts such as `backend-users` and `backend-orders`. The caller does not add one job per service. Root `package.json` and the lockfile are installed in each matrix job; workspace filters select the current service. A change under `services/users/` builds only `users`; a change under `shared_paths` builds every service. Each service folder must contain its own `package.json`; the root manifest/lockfile defines the shared npm/pnpm/Yarn workspace.

### 5. Different commands or no lint/tests

The reusable workflow does not assume every project has the same scripts. Override the command for that project or turn off a check it does not have:

```yaml
with:
  lint_command: run eslint
  test_command: test:ci
  build_command: run build:lambda
```

```yaml
with:
  run_lint: false
  run_tests: false
```

Enabled lint, tests, and build are required checks. A missing script or failing command fails CI.

### Lambda monolith vs. multiple Lambdas

CI does not infer the deployment target from the source code. The caller chooses the build shape; CD separately receives `deployment_target: lambda`.

**One backend packaged for one Lambda:** leave `components_directory` empty. CI builds the root app and uploads one artifact without a component suffix:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      build_command: run build:lambda
      artifact_directory: .
      artifact_path: release/lambda
      artifact_name: backend
```

CD then uses the same `artifact_name: backend`, leaves `components_directory` empty, and sets `component_name: api` (or `resource_name` for a nonconventional existing Lambda).

**Many independent Lambdas in a workspace:** set `components_directory` to the directory containing one package folder per Lambda. CI discovers them, builds changed folders, and uploads a separate artifact per folder:

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-node.yml@main
    with:
      package_manager: pnpm
      lockfile_path: pnpm-lock.yaml
      components_directory: lambdas
      working_directory: .
      lint_command: --filter @acme/{component} run lint
      test_command: --filter @acme/{component} test
      build_command: --filter @acme/{component} run build:lambda
      artifact_directory: lambdas/{component}
      artifact_path: release
      artifact_name: backend
      shared_paths: |
        pnpm-lock.yaml
        packages/common
```

For folders `lambdas/users` and `lambdas/orders`, the artifacts are `backend-users` and `backend-orders`. CD uses `components_directory: lambdas` and `artifact_name: backend`; a change in `lambdas/users/**` builds and deploys only `users`, while a change in `packages/common/**` builds and deploys all discovered Lambdas. Keep the directory and shared path settings identical in CI and CD.

## Tests and environment variables

Tests receive `NODE_ENV=test` by default. Supply additional values using `test_environment`, a JSON object with string values:

```yaml
with:
  test_environment: '{"NODE_ENV":"test","FEATURE_MODE":"ci"}'
```

For secret values, pass GitHub expressions from the caller; do not put literal credentials in the workflow file:

```yaml
with:
  test_environment: '{"NODE_ENV":"test","DATABASE_URL":"${{ secrets.CI_DATABASE_URL }}"}'
```

The caller owns the secret names and values. The reusable workflow does not assume database or encryption variables.

## Artifacts and CD

With `run_build: true` and `upload_artifact: true`, CI uploads each component's configured output as an independent artifact and retains it for seven days. In component mode, artifact names are `<artifact_name>-<folder-name>`; in single-project mode, CI uses `artifact_name` unchanged. CD consumes the matching artifact from the same workflow run and does not rebuild.

Set `components_directory` to the same folder in CI and CD. Set CI `artifact_name` and CD `artifact_name` to the same prefix. CI uploads `backend-users`; CD detects `users` and downloads exactly `backend-users`.

## Inputs and outputs

| Input | Type | Default | Description |
|---|---|---|---|
| `node_version` | string | `22` | Node.js version. |
| `package_manager` | string | `npm` | `npm`, `pnpm`, or `yarn`. The configured lockfile must exist. |
| `pnpm_version` | string | `9` | pnpm version when selected. |
| `yarn_version` | string | empty | Optional Yarn version; empty uses the project/Corepack version. |
| `lockfile_path` | string | `package-lock.json` | Lockfile path relative to `working_directory`. |
| `yarn_install_flags` | string | `--frozen-lockfile` | Flags passed to `yarn install`; choose flags compatible with the Yarn version. |
| `working_directory` | string | `.` | Project directory for validation, install, lint, tests, and build. |
| `run_lint` | boolean | `true` | Whether to run lint. |
| `lint_command` | string | `run lint` | Arguments after `npm`, `pnpm`, or `yarn`. |
| `run_tests` | boolean | `true` | Whether to run tests. |
| `test_command` | string | `test` | Arguments after the package manager. |
| `test_environment` | string | `{"NODE_ENV":"test"}` | JSON string map passed to tests. |
| `run_build` | boolean | `true` | Whether to run the build. |
| `build_command` | string | `run build` | Arguments after the package manager; supports `{component}` in component mode. |
| `artifact_directory` | string | `.` | Base directory for locating build output. |
| `artifact_path` | string | `dist` | Build output file or directory. |
| `upload_artifact` | boolean | `true` | Whether to upload the build output. |
| `artifact_name` | string | `build-artifact` | Artifact name for a later job. |
| `install_flags` | string | empty | Extra flags appended to `npm ci`; not used by pnpm or Yarn. |
| `components_directory` | string | empty | Parent folder for multiple independently buildable apps/services (for example, microservices or Lambdas); each immediate child needs a `package.json`. Leave empty for one app or monolith. |
| `shared_paths` | string | empty | Newline-separated paths that trigger builds for all discovered components. Keep this list aligned with CD. |
| `base_sha` | string | empty | Comparison base for manual/custom events; empty means build every component. |

Outputs: `result` is the CI job result; `components` is a JSON list of discovered folder names; `artifact_names` is a JSON list of produced artifact names. Downstream jobs should also use `needs.<job>.result`.

## Blocking and non-blocking steps

- Blocking: checkout, configuration and lockfile validation, install, enabled lint/tests/build, output verification, and enabled artifact upload.
- Non-blocking: Codecov upload and the summary step.
- If the repository has no lint or test script, disable that check explicitly.
- If build is disabled, also set `upload_artifact: false`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `package.json not found` | Wrong `working_directory`. | Point it to the directory containing the project manifest. |
| Lockfile not found | Wrong package manager or `lockfile_path`. | Set the lockfile path relative to `working_directory`. |
| Script not found | Script name differs or is absent. | Set `lint_command`, `test_command`, or `build_command`, or disable the optional check. |
| Build output not found | `artifact_directory` and `artifact_path` do not match the build output. | Configure both paths to match the generated file/directory. |
| CD cannot find a service folder | Artifact does not have the layout CD expects. | Upload/assemble `services/<component>/...` and use that artifact name in CD. |
