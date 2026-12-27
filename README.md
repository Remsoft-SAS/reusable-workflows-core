# Reusable Workflows Core

Reusable GitHub Actions workflows for application CI and artifact deployment. Each active workflow has a matching usage guide next to its YAML file.

## Workflows

| Workflow | Purpose | Usage guide |
|---|---|---|
| [`ci-node.yml`](.github/workflows/ci-node.yml) | Builds one app or discovers monorepo service folders and publishes one artifact per service. | [ci-node.md](.github/workflows/ci-node.md) |
| [`ci-python.yml`](.github/workflows/ci-python.yml) | Installs and checks one Python app or changed monorepo components, with optional packaging and artifact upload. | [ci-python.md](.github/workflows/ci-python.md) |
| [`cd.yml`](.github/workflows/cd.yml) | Detects changed components, applies resource naming conventions, and deploys artifacts to AWS Lambda/S3 or GCP Cloud Run/Cloud Storage. | [cd.md](.github/workflows/cd.md) |
| [`deploy-layer.yml`](.github/workflows/deploy-layer.yml) | Publishes Lambda layer versions and updates the functions that consume them. | [deploy-layer.md](.github/workflows/deploy-layer.md) |
| [`terraform.yml`](.github/workflows/terraform.yml) | Plans, validates, and optionally applies or destroys the caller's Terraform stack on AWS or GCP with OIDC. | [terraform.md](.github/workflows/terraform.md) |

## Conventions

- Active reusable workflows live in [`.github/workflows/`](.github/workflows/).
- Each workflow has a sibling Markdown guide with the same basename.
- Callers provide project-specific paths, commands, secrets, and deployment settings; reusable workflows should not hardcode project names or credentials.
- Previous implementations are preserved in [`.github/workflows-deprecate/`](.github/workflows-deprecate/) while replacements are introduced incrementally.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
