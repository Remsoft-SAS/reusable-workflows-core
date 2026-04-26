# CI Python Workflow

Standardized Continuous Integration for Python projects. It uses `astral-sh/uv` for extremely fast dependency installation and environment setup.

## 📁 File Location
`.github/workflows/ci-python.yml`

## 📥 Inputs

| Name | Description | Type | Default |
|---|---|---|---|
| `python_version` | Python version to install | `string` | `3.13` |
| `run_tests` | Run `pytest` | `boolean` | `true` |
| `run_lint` | Run `ruff` check | `boolean` | `true` |
| `test_path` | Path to the tests directory | `string` | `tests` |
| `python_path` | Additional PYTHONPATH entries | `string` | `''` |

## ⚙️ Features
- **Fast Setup**: Uses `uv` to install dependencies in seconds.
- **Ruff Linting**: Performs static analysis and formatting checks.
- **Pytest**: Runs unit and integration tests.
- **Agnostic**: Does not require any project-specific secrets to run basic CI.

## 📝 Usage Example

```yaml
jobs:
  ci:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/ci-python.yml@main
    with:
      python_version: '3.13'
      run_tests: true
    secrets: inherit
```
