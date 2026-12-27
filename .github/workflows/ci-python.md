# Python CI (`ci-python.yml`)

## Contents

- [What it does](#what-it-does)
- [Single Python application](#single-python-application)
- [Project layout and commands](#project-layout-and-commands)
- [Monorepos and change detection](#monorepos-and-change-detection)
- [Build artifacts and CD](#build-artifacts-and-cd)
- [Inputs and outputs](#inputs-and-outputs)
- [Troubleshooting](#troubleshooting)

## What it does

The workflow sets up the requested Python version, installs dependencies, and runs optional lint and test commands. Packaging and artifact upload are opt-in because Python deployment packages differ by target; when enabled, the caller supplies the packaging command and output path. It supports Lambda packages, Cloud Run source trees, static files for S3 or Cloud Storage, and other build outputs. The workflow does not infer the target cloud or package type.

The defaults assume a pip project with `requirements.txt`, Ruff, and pytest. Build and artifact upload default to disabled. Override commands and paths to match the repository. A successful CI result is exposed as `needs.<job>.outputs.result`; artifact names are available as a JSON list.

## Single Python application

The caller owns its triggers. This example works for a small project with `requirements.txt`, Ruff and pytest installed from that file, and a custom packaging script that creates `release/`:

```yaml
name: Build Python application
on:
  pull_request:
  push:
    branches: [develop, main]

jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-python.yml@main
    with:
      python_version: '3.12'
      install_command: python -m pip install -r requirements.txt
      lint_command: python -m ruff check .
      test_command: python -m pytest tests -q
      run_build: true
      build_command: ./scripts/package.sh
      upload_artifact: true
      artifact_path: release
      artifact_name: backend
```

For a project using uv, set `package_manager: uv`; the default install command remains pip-oriented, so provide `install_command` and use `uv run` for checks and packaging:

```yaml
with:
  package_manager: uv
  dependency_file: uv.lock
  install_command: uv sync --locked --extra dev
  lint_command: uv run ruff check .
  test_command: uv run pytest
  run_build: true
  build_command: uv run python scripts/package.py --output release
  upload_artifact: true
  artifact_path: release
```

The workflow installs uv but leaves project-specific dependency groups and packaging choices to the caller. For Poetry or another tool, set `package_manager: custom` and configure `install_command`, `lint_command`, `test_command`, and `build_command`. The caller can install its tool in `install_command`; all commands are configurable.

## Project layout and commands

One application or monolith should leave `components_directory` empty. Set `working_directory` if its project root is below the repository root. Both `artifact_directory` and `artifact_path` are resolved from the repository root; set them to the folder produced by your build command.

Example repository:

```text
repository/
  services/api/
    pyproject.toml
    requirements.txt
    src/
    tests/
    scripts/package.sh
```

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-python.yml@main
    with:
      working_directory: services/api
      artifact_directory: services/api
      artifact_path: release/lambda
      artifact_name: api-lambda
      run_build: true
      upload_artifact: true
      install_command: python -m pip install -r requirements.txt
      build_command: ./scripts/package.sh
```

The packaging command must create the complete deployable output. For Lambda, that means the handler and required runtime dependencies must be present in the artifact directory. The workflow does not guess how to assemble a Lambda zip or install production dependencies.

## Monorepos and change detection

Set `components_directory` to the parent directory of independently buildable Python applications. Each immediate child must contain `component_manifest`, which defaults to `pyproject.toml`. The CI builds only components with changed files. If any changed file matches `shared_paths`, it builds every discovered component. With no usable base commit, it also builds every component.

Example layout:

```text
services/
  users/
    pyproject.toml
    requirements.txt
    src/
    tests/
  orders/
    pyproject.toml
    requirements.txt
    src/
    tests/
packages/
  common/
```

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-python.yml@main
    with:
      components_directory: services
      component_manifest: pyproject.toml
      working_directory: services/{component}
      artifact_directory: services/{component}
      artifact_path: release
      artifact_name: backend
      install_command: python -m pip install -r requirements.txt
      lint_command: python -m ruff check .
      test_command: python -m pytest tests -q
      run_build: true
      build_command: ./package.sh
      upload_artifact: true
      shared_paths: |
        requirements-common.txt
        packages/common
        pyproject.toml
```

`{component}` is replaced with the child folder name. A change in `services/users/` produces only `backend-users`; a change in `packages/common/` produces one artifact for each service. The caller's CD job must use the same `components_directory`, `component_manifest`, artifact prefix, and `shared_paths` so it selects the matching component and artifact:

```yaml
  deploy:
    needs: ci
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/cd.yml@main
    with:
      cloud_provider: aws
      deployment_target: lambda
      project_name: menlu
      environment: develop
      components_directory: services
      component_manifest: pyproject.toml
      shared_paths: |
        requirements-common.txt
        packages/common
        pyproject.toml
      artifact_name: backend
      aws_region: us-east-1
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

`ci-python.yml` and `cd.yml` are separate reusable jobs. Put them in the same caller workflow run so CD can download the artifact produced by CI. CD deploys the artifact; it does not rebuild it.

## Build artifacts and CD

When the build and artifact upload are enabled, CI checks that the configured output exists before uploading. The artifact name is the configured `artifact_name` for a single project and `<artifact_name>-<component>` for monorepo projects.

For a deployment-only caller, set CI and CD to the same artifact name and, for monorepos, matching component and manifest settings. AWS Lambda and Cloud Run artifacts must already have the directory structure and runtime contents expected by those platforms. S3 and Cloud Storage artifacts should contain the final static files to sync.

Set `run_build: false` and `upload_artifact: false` if the workflow is being used only for installation, lint, and tests. In that mode, no artifact is produced and it cannot feed the reusable CD workflow.

## Inputs and outputs

| Input | Default | Purpose |
|---|---|---|
| `python_version` | `3.12` | Python runtime installed on the runner. |
| `package_manager` | `pip` | `pip`, `uv`, or `custom`; selects setup and dependency cache behavior. |
| `dependency_file` | `requirements.txt` | File used by default pip installation and cache key. |
| `install_command` | `python -m pip install -r requirements.txt` | Dependency installation command. |
| `run_lint`, `lint_command` | `true`, `python -m ruff check .` | Optional lint check. |
| `run_tests`, `test_command` | `true`, `python -m pytest` | Optional test command. |
| `test_environment` | `{}` | JSON object of string environment values supplied to tests. |
| `run_build`, `build_command` | `false`, empty | Optional build/package command. Set it for the project's packaging process. |
| `upload_artifact` | `false` | Upload the configured build output for CD; enable with `run_build`. |
| `artifact_name` | `python-build` | Artifact name or monorepo prefix. |
| `artifact_directory`, `artifact_path` | `.`, `release` | Output folder to verify and upload. |
| `components_directory` | empty | Parent of independent projects; empty means one app or monolith. |
| `component_manifest` | `pyproject.toml` | File used to discover immediate child components. |
| `working_directory` | `.` | Directory in which project commands run; supports `{component}`. |
| `shared_paths`, `base_sha` | empty | Shared-path fan-out and optional diff base override. |

Outputs:

| Output | Description |
|---|---|
| `result` | Overall result of the CI matrix job. |
| `artifact_names` | JSON array of artifact names produced for the selected components. |
| `components` | JSON array of components selected by path detection. |

## Troubleshooting

| Symptom | What to check |
|---|---|
| pip install cannot find requirements | Set `dependency_file` and `install_command` to match the project. |
| Ruff or pytest module is missing | Add it to the project's development dependencies or override the command to use the project's runner (for example, `uv run`). |
| No component folders discovered | Confirm `components_directory` and that each immediate child contains `component_manifest`. |
| Artifact output not found | Confirm `build_command`, `artifact_directory`, and `artifact_path` point to the same generated directory. |
| CD cannot find the artifact | Use the same CI/CD artifact name, component folder, manifest, and caller workflow run. |
