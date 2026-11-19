# Terraform infrastructure workflow

Reusable workflow: `.github/workflows/terraform.yml`

Use this workflow to run Terraform stacks hosted in an infrastructure repository such as IaC-core. The workflow handles validation, cloud authentication, planning, and optional protected apply or destroy. The infrastructure repository owns the actual Terraform code and configuration.

## Contents

- [At a glance](#at-a-glance)
- [Responsibilities and repository layout](#responsibilities-and-repository-layout)
- [Execution flow](#execution-flow)
- [Plan, apply, and destroy](#plan-apply-and-destroy)
- [Manual runs from the caller](#manual-runs-from-the-caller)
- [Branch-based environments in the caller](#branch-based-environments-in-the-caller)
- [Required GitHub permissions and environments](#required-github-permissions-and-environments)
- [AWS setup and example](#aws-setup-and-example)
- [GCP setup and example](#gcp-setup-and-example)
- [Terraform backends](#terraform-backends)
- [Variables and secrets](#variables-and-secrets)
- [Validations](#validations)
- [Multiple stacks in one infrastructure repository](#multiple-stacks-in-one-infrastructure-repository)
- [Inputs, secrets, and outputs](#inputs-secrets-and-outputs)
- [Scope and limitations](#scope-and-limitations)
- [Troubleshooting](#troubleshooting)

## At a glance

| Capability | Behavior |
|---|---|
| Cloud authentication | AWS with GitHub OIDC; GCP with Workload Identity Federation. |
| Terraform root | One root module per workflow call, selected with `working_directory`. |
| Default operation | `plan`; no infrastructure changes are applied. |
| Validations | Format, TFLint, Checkov, init, validate, then plan. |
| Apply and destroy | Apply a saved plan after the configured GitHub Environment gate. |
| Pull requests | Plan only. Apply and destroy jobs never run on pull requests. |
| Cloud role selection | The caller resolves role values and passes them through workflow inputs. |
| Backend and provider | Defined by the infrastructure stack; the workflow does not generate Terraform files. |
| Resource naming and tags | Defined by the stack and its input variables. The workflow does not infer project conventions. |

The workflow selects credentials for one cloud per call. Terraform code chooses its providers, resources, names, and state backend.

## Responsibilities and repository layout

Keep the reusable orchestration here and keep infrastructure definitions in the IaC repository. The caller repository is the repository whose workflow uses `terraform.yml`; it must contain the Terraform stack at the configured `working_directory`.

Example infrastructure repository:

```text
IaC-core/
├── .github/
│   └── workflows/
│       └── payments-infra.yml       # caller workflow
└── infra/
    ├── payments/
    │   ├── backend.tf
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   ├── production.tfvars
    │   └── production.backend.hcl
    └── analytics/
        ├── backend.tf
        ├── main.tf
        └── variables.tf
```

The reusable workflow does **not**:

- generate provider or backend blocks;
- create or select a state bucket, state key, lock table, or GCS prefix;
- add project-specific tags or infer an organization, project, or environment from the repository name;
- create placeholder Lambda packages or modify modules before planning;
- inject hardcoded application variables such as database URLs or encryption keys.

Provider setup, backend declarations, resource modules, naming conventions, and variable declarations belong in the stack. The caller supplies the stack directory, cloud authentication, optional variable files, and variable maps.

## Execution flow

The plan job performs these steps in order:

1. Checks the requested provider, operation, stack directory, and required credentials.
2. Checks out the caller repository and configures optional access to private GitHub modules.
3. Installs the requested Terraform version and exposes caller-provided `TF_VAR_*` values.
4. Checks formatting with `terraform fmt -check -recursive`.
5. Runs TFLint and Checkov unless the caller disables either scanner.
6. Configures AWS or GCP credentials through OIDC.
7. Runs `terraform init`, optionally passing `backend_config_file`.
8. Runs `terraform validate`.
9. Creates a saved plan, optionally using `var_file`.
10. For apply/destroy requests outside pull requests, uploads the plan for the apply job.

```mermaid
flowchart TD
    A[Checkout caller stack] --> B[Validate inputs and paths]
    B --> C[Terraform fmt]
    C --> D[TFLint]
    D --> E[Checkov]
    E --> F[Authenticate to AWS or GCP]
    F --> G[Terraform init]
    G --> H[Terraform validate]
    H --> I[Terraform plan]
    I --> J{Action and event?}
    J -->|plan or pull request| K[Finish after plan]
    J -->|apply or destroy on other event| L[Protected GitHub Environment]
    L --> M[Apply the saved plan]
```

The apply job checks out the same caller revision, initializes the same stack/backend, downloads the saved plan from the same workflow run, and applies it. It does not create a new plan after approval. After a successful apply, the GitHub Actions job summary renders each Terraform output as formatted JSON. The apply log's trailing `Outputs:` block is suppressed so values appear in the summary instead; outputs marked sensitive are redacted there.

## Plan, apply, and destroy

### `action: plan`

This is the default. The workflow runs validations and creates a plan. It does not upload the plan artifact for a later run, and it does not change infrastructure. Use it for pull requests and manual review runs.

### `action: apply`

For non-pull-request events, the workflow creates a plan and uploads it as a one-day artifact. The `apply` job waits for the GitHub Environment named by `apply_environment`. After approval, it applies the exact saved plan. Configure required reviewers and deployment branch rules on that environment in GitHub repository settings.

### `action: destroy`

For non-pull-request events, Terraform creates a destroy plan. The same protected environment gate must approve the apply job before that saved destroy plan runs. Treat this as a destructive infrastructure operation and configure the environment with the intended reviewers and branch restrictions.

### Pull request behavior

Pull requests always stop after plan. The apply job condition excludes `pull_request` events, even if the caller sets `action: apply` or `action: destroy`. Prefer setting `action: plan` explicitly in pull request workflows so the intent is clear.

## Manual runs from the caller

The reusable workflow is triggered with `workflow_call`; add `workflow_dispatch` to the caller workflow to run it from GitHub Actions. GitHub's **Run workflow** form provides a branch selector. Select `develop`, `qa`, or `main` there; the caller maps that branch to its environment and passes the selected role ARN. The reusable workflow does not choose a branch or environment.

Use a choice input to let an operator select `plan` or `apply`:

```yaml
on:
  workflow_dispatch:
    inputs:
      terraform_action:
        description: Terraform operation
        required: true
        type: choice
        options: [plan, apply]
        default: plan
```

In the reusable call, pass `action: ${{ inputs.terraform_action }}` and choose the environment and variable file from `github.ref`. For a workflow that also runs on pull requests and pushes, use an expression such as:

```yaml
action: ${{ github.event_name == 'pull_request' && 'plan' || github.event_name == 'workflow_dispatch' && inputs.terraform_action || 'apply' }}
```

This makes pull requests plan-only, lets a manual run choose plan or apply, and keeps push behavior explicit. A manually requested apply still uses `apply_environment` and its approval rules. The workflow file must exist on the repository's default branch for the **Run workflow** button to appear; the branch selector chooses which branch's workflow and Terraform code to run.

### Saved plan considerations

Terraform plan files can contain sensitive values and state information. The workflow retains the plan artifact for one day and restricts it to the workflow run. Mark secret variables and outputs as `sensitive = true` in Terraform and limit access to the repository's workflow runs and artifacts.

`apply_environment` is a GitHub Environment name, not a Terraform variable. Pass Terraform variables separately through `terraform_vars_json`, selected individual repository/organization secrets, or `var_file`.

## Branch-based environments in the caller

The reusable workflow does not infer an environment from a branch. The caller chooses the target environment, role ARN, and `.tfvars` file, then passes them to the reusable workflow.

### Resolving role variables in the caller

The reusable workflow does not inspect GitHub variable scopes or choose an AWS account. It receives the selected role through `aws_plan_role_to_assume` and `aws_apply_role_to_assume` (or the shared `aws_role_to_assume` input) and uses it. This keeps the reusable independent of environment names such as `develop`, `qa`, and `production`.

The caller can read repository or organization Actions Variables directly in its `with` expressions. GitHub resolves duplicate variable names using **Environment → repository → organization** precedence only in a job that declares a GitHub Environment. A caller job that invokes a reusable workflow cannot declare `environment`, so to use Environment-scoped variables, add a regular resolver job in the caller. That job declares the selected Environment, reads `vars.AWS_PLAN_ROLE_ARN` and `vars.AWS_APPLY_ROLE_ARN`, and exposes the values as outputs. The reusable call then passes those outputs through its role inputs.

The resolver job is part of the caller and owns branch/event mapping. For PRs, select using `github.base_ref`; for pushes, select using `github.ref`. If the resolver job uses a protected Environment, its reviewers and allowed-branch rules apply to the resolver and may delay the plan. The reusable's own `apply_environment` can continue to protect apply. Environment variables are optional: if the selected Environment does not define a variable, GitHub can provide the repository or organization value of the same name.

Example resolver for a caller using the `develop` and `production` Environments:

```yaml
jobs:
  resolve_roles:
    runs-on: ubuntu-latest
    environment: ${{ github.event_name == 'pull_request' && (github.base_ref == 'main' && 'production' || 'develop') || (github.ref == 'refs/heads/main' && 'production' || 'develop') }}
    outputs:
      plan_role_arn: ${{ steps.roles.outputs.plan_role_arn }}
      apply_role_arn: ${{ steps.roles.outputs.apply_role_arn }}
    steps:
      - id: roles
        env:
          PLAN_ROLE_ARN: ${{ vars.AWS_PLAN_ROLE_ARN }}
          APPLY_ROLE_ARN: ${{ vars.AWS_APPLY_ROLE_ARN || vars.AWS_ROLE_ARN || vars.AWS_ROLE_AR }}
        run: |
          [ -n "$PLAN_ROLE_ARN" ] || { echo "::error::AWS_PLAN_ROLE_ARN is not defined at Environment, repository, or organization scope"; exit 1; }
          echo "plan_role_arn=$PLAN_ROLE_ARN" >> "$GITHUB_OUTPUT"
          echo "apply_role_arn=$APPLY_ROLE_ARN" >> "$GITHUB_OUTPUT"

  terraform:
    needs: resolve_roles
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: aws
      working_directory: route53
      action: ${{ github.event_name == 'pull_request' && 'plan' || 'apply' }}
      apply_environment: ${{ github.ref == 'refs/heads/main' && 'production' || 'develop' }}
      var_file: ${{ ((github.event_name == 'pull_request' && github.base_ref == 'main') || github.ref == 'refs/heads/main') && 'production.tfvars' || 'develop.tfvars' }}
      aws_region: us-east-1
      aws_plan_role_to_assume: ${{ needs.resolve_roles.outputs.plan_role_arn }}
      aws_apply_role_to_assume: ${{ needs.resolve_roles.outputs.apply_role_arn }}
    secrets: inherit

  acm:
    needs: [resolve_roles, terraform]
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: aws
      working_directory: acm
      action: ${{ github.event_name == 'pull_request' && 'plan' || 'apply' }}
      apply_environment: ${{ github.ref == 'refs/heads/main' && 'production' || 'develop' }}
      var_file: ${{ ((github.event_name == 'pull_request' && github.base_ref == 'main') || github.ref == 'refs/heads/main') && 'production.tfvars' || 'develop.tfvars' }}
      aws_region: us-east-1
      aws_plan_role_to_assume: ${{ needs.resolve_roles.outputs.plan_role_arn }}
      aws_apply_role_to_assume: ${{ needs.resolve_roles.outputs.apply_role_arn }}
    secrets: inherit
```

For repository or organization variables only, the caller can skip the resolver job and pass `${{ vars.AWS_PLAN_ROLE_ARN }}` and `${{ vars.AWS_APPLY_ROLE_ARN }}` directly. The example also accepts `AWS_ROLE_ARN` and the existing `AWS_ROLE_AR` as apply-role fallbacks; use `AWS_APPLY_ROLE_ARN` for new configuration. The ARN is an identifier, not a secret. Restrict organization variable access to repositories that need it. Keep `AWS_PLAN_ROLE_ARN` read-only when it is used for PR plans.

### Branch-based caller example

For a push-based workflow, one caller job can select its environment and `.tfvars` file from the pushed branch. This example passes role ARNs explicitly from organization variables:

```yaml
name: Route53 infrastructure
on:
  push:
    branches: [develop, main]
    paths: ["route53/**"]

permissions:
  contents: read
  id-token: write

jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: aws
      working_directory: route53
      action: apply
      apply_environment: ${{ github.ref == 'refs/heads/main' && 'production' || 'develop' }}
      var_file: ${{ github.ref == 'refs/heads/main' && 'production.tfvars' || 'develop.tfvars' }}
      aws_region: ${{ vars.AWS_REGION }}
      aws_plan_role_to_assume: ${{ github.ref == 'refs/heads/main' && vars.MENLU_PRODUCTION_PLAN_ROLE_ARN || vars.MENLU_DEVELOP_PLAN_ROLE_ARN }}
      aws_apply_role_to_assume: ${{ github.ref == 'refs/heads/main' && vars.MENLU_PRODUCTION_APPLY_ROLE_ARN || vars.MENLU_DEVELOP_APPLY_ROLE_ARN }}
    secrets: inherit
```

The expressions select the matching plan role, apply role, `.tfvars` file, and GitHub Environment for each branch. Store role ARNs as Organization Actions Variables and pass them through the role inputs. `AWS_REGION` can also be an Actions Variable. If the stack needs Terraform secrets, list their names under `terraform_secret_names` and inherit them as shown. Each push creates a plan, then waits for the selected GitHub Environment approval before applying it.

Configure the GitHub Environments `develop` and `production` in repository settings. Add required reviewers to `production`; add reviewers to `develop` too if changes there should wait for approval. This push-only example does not run on PRs. If you add PR plans, use a read-only plan role and pass it through `aws_plan_role_to_assume`. Do not trust a production write role for arbitrary PR subjects. Branch protection and pull request review rules remain caller/repository settings.

For push-only workflows, each account role can trust its corresponding branch and the GitHub Environment used by apply. If PRs also run plans, do not let a write-capable production role trust arbitrary pull-request subjects. Instead, pass a read-only plan role through `aws_plan_role_to_assume` and the write role through `aws_apply_role_to_assume`; those role ARNs can also live in Organization Actions Variables. Use the same caller-side selection pattern with GCP, passing its project and Workload Identity Federation configuration to the reusable workflow.

## Required GitHub permissions and environments

The caller workflow must grant:

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` is required to obtain short-lived AWS or GCP credentials. Do not add broad cloud permissions to the GitHub token; grant the cloud role or service account only the permissions needed for the backend and stack resources.

For apply or destroy, create the environment in repository settings, then configure required reviewers and allowed deployment branches. The environment name passed as `apply_environment` must match exactly. The plan job runs before the approval gate so its plan output is available for review.

## AWS setup and example

### AWS prerequisites

- Create an IAM OIDC provider and roles in the AWS account. Restrict each trust policy to the intended repository, branch, pull-request subject, or protected GitHub Environment.
- Store role ARNs as Actions Variables. The caller resolves scope and branch/event selection, then passes the role through `aws_plan_role_to_assume`, `aws_apply_role_to_assume`, or the shared `aws_role_to_assume` input.
- For PR plans, use a plan role with read access to resources and required state/lock permissions, and an apply role with the stack's write permissions. Pass those separately through `aws_plan_role_to_assume` and `aws_apply_role_to_assume`. Do not grant production write permissions to a role trusted by arbitrary pull requests.
- The old `AWS_ROLE_TO_ASSUME` secret remains as a compatibility fallback.
- Define the AWS provider and backend in the Terraform stack. Set `aws_region` for the credentials action; provider region configuration remains in Terraform or its variables.

### Caller workflow

This example runs a plan on pull requests and applies the saved plan on pushes to `main` after approval:

```yaml
name: Payments infrastructure
on:
  pull_request:
    paths: ["infra/payments/**"]
  push:
    branches: [main]
    paths: ["infra/payments/**"]

permissions:
  contents: read
  id-token: write

jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: aws
      working_directory: infra/payments
      terraform_version: 1.10.0
      action: ${{ github.event_name == 'pull_request' && 'plan' || 'apply' }}
      apply_environment: production
      backend_config_file: production.backend.hcl
      var_file: production.tfvars
      aws_region: us-east-1
      aws_role_to_assume: ${{ vars.PAYMENTS_AWS_ROLE_ARN }}
      terraform_vars_json: '{"project":"payments","environment":"production"}'
      terraform_secret_names: |
        DATABASE_URL
        ENCRYPTION_KEY
    secrets: inherit
```

For a plan-only workflow, omit the event expression and set `action: plan`. To intentionally destroy a stack, use a separately reviewed caller workflow or manual dispatch and set `action: destroy`; keep `apply_environment` protected.

The AWS role is used both for backend access during plan and for resource operations. If the state bucket is managed separately, grant state access to the role without adding backend creation to this workflow.

## GCP setup and example

### GCP prerequisites

- Configure Workload Identity Federation to trust the intended GitHub repository and ref or GitHub Environment.
- Create a service account and grant it access to the stack's state backend and managed resources.
- Store the provider resource name as `GCP_WORKLOAD_IDENTITY_PROVIDER` and the service account email as `GCP_SERVICE_ACCOUNT` in the caller repository.
- Define the Google provider and GCS backend in the Terraform stack. `gcp_project_id` selects the project for authentication; provider project, region, and resource settings remain in Terraform or its variables.

### Caller workflow

```yaml
name: Web platform infrastructure
on:
  pull_request:
    paths: ["infra/web-platform/**"]
  push:
    branches: [main]
    paths: ["infra/web-platform/**"]

permissions:
  contents: read
  id-token: write

jobs:
  terraform:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: gcp
      working_directory: infra/web-platform
      action: ${{ github.event_name == 'pull_request' && 'plan' || 'apply' }}
      apply_environment: production
      backend_config_file: production.backend.hcl
      var_file: production.tfvars
      gcp_project_id: acme-production
      terraform_vars_json: '{"project":"web-platform","environment":"production","region":"us-central1"}'
      terraform_secret_names: |
        DATABASE_URL
        ENCRYPTION_KEY
    secrets: inherit
```

The same workflow handles GCP authentication for both Terraform resources and a GCS state backend. The bucket and prefix are declared in the stack/backend configuration; the reusable workflow does not create them.

## Terraform backends

The root module declares its backend type. For example:

```hcl
terraform {
  backend "s3" {}
}
```

or:

```hcl
terraform {
  backend "gcs" {}
}
```

Put non-secret backend settings in a separate file and pass it with `backend_config_file`. AWS example `production.backend.hcl`:

```hcl
bucket       = "acme-terraform-state"
key          = "payments/production/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

GCP example `production.backend.hcl`:

```hcl
bucket = "acme-terraform-state"
prefix = "payments/production"
```

The `backend_config_file` path is relative to `working_directory`. Keep credentials out of backend files; the workflow authenticates with OIDC before `terraform init`. Create and secure the backend separately before first use. Terraform cannot use a remote state backend that does not exist yet.

## Variables and secrets

### Non-secret literals with `terraform_vars_json`

For a few non-secret literal values, use `terraform_vars_json`, keyed by the Terraform variable name:

```yaml
terraform_vars_json: '{"project":"payments","environment":"production","region":"us-east-1"}'
```

Terraform reads variables from environment names `TF_VAR_<variable_name>`. The workflow converts each JSON key to that form. JSON strings, numbers, booleans, arrays, and objects are encoded as Terraform-compatible values. A caller may also use an already-prefixed key such as `TF_VAR_database_url`; it will not receive a second prefix. The suffix must match the Terraform declaration, including letter case. Duplicate resolved names fail validation.

Terraform variable declaration:

```hcl
variable "database_url" {
  type      = string
  sensitive = true
}
```

### GitHub Actions Variables

For non-secret values managed in GitHub, declare repository or organization **Actions Variables** and list their names in `terraform_variable_names`. Only the listed names are mapped into Terraform:

```yaml
terraform_variable_names: |
  PROJECT_NAME
  AWS_REGION=region
```

By default, the GitHub variable name is lowercased to form the Terraform variable name. Use `SOURCE_NAME=terraform_variable_name` when they differ. For example, GitHub variable `AWS_REGION` maps to Terraform variable `region` and becomes `TF_VAR_region`. The source name must exist in the caller's `vars` context.

Cloud authentication inputs remain explicit. For AWS, `aws_region: ${{ vars.AWS_REGION }}` can use the same GitHub variable both to configure credentials and, via `terraform_variable_names`, to set a Terraform variable.

### Sensitive variables

Create each value as a separate repository or organization Actions secret, using the name you already use for that value. The caller lists only the secrets needed by this stack in `terraform_secret_names` and inherits them into the reusable workflow:

```yaml
terraform_secret_names: |
  DATABASE_URL
  ENCRYPTION_KEY
  EXTERNAL_API_TOKEN
secrets: inherit
```

For each listed secret, the workflow maps its value internally to a Terraform environment variable. By default, it lowercases the secret name to derive the Terraform variable name, so `DATABASE_URL` becomes `TF_VAR_database_url`. If the secret and Terraform variable have different names, use `SECRET_NAME=terraform_variable_name`:

```yaml
terraform_secret_names: |
  DATABASE_URL=db_url
  ENCRYPTION_KEY
```

The values stay in the individual GitHub secrets; the caller passes only their names. The caller should use `secrets: inherit` so the reusable workflow can read the listed secrets and its cloud-authentication secrets. Only names listed in `terraform_secret_names` become `TF_VAR_*` variables. A listed name that is unavailable to the caller fails with a clear error. The selected secret value overrides a non-secret `terraform_vars_json` value with the same Terraform variable name.

Mark the corresponding Terraform variables `sensitive = true`; GitHub secret masking alone does not prevent Terraform from displaying a value in a plan.

Do not put secret values in `terraform_vars_json`, `.tfvars`, backend files, or source control. The saved plan is still considered sensitive even when variables are marked sensitive.

`secrets: inherit` passes secrets available to the caller into the reusable workflow. Store values needed during planning as repository or organization secrets; apply-only GitHub Environment secrets are unavailable to the preceding plan job. Inheritance is supported for callers in the same organization or enterprise. For workflows called across organization boundaries, GitHub does not support `secrets: inherit`; use an approved same-organization caller or a dedicated workflow contract for those secrets.

### Variable precedence

The workflow can use `var_file`, `terraform_vars_json`, selected GitHub Actions Variables, and selected secrets together. For the same Terraform variable, the workflow applies values in this order: JSON literals, selected GitHub Actions Variables, selected secrets. Terraform command-line `-var` and `-var-file` values have higher precedence than environment variables; environment variables override automatically loaded variable files.

## Validations

### Formatting

Runs `terraform fmt -check -recursive` from `working_directory`. This check is blocking and does not rewrite files. Format the stack locally with `terraform fmt -recursive` and commit the changes.

### TFLint

TFLint runs by default and is blocking. It uses the stack's `.tflint.hcl` if present and runs `tflint --init` so declared plugins are installed. Set `run_tflint: false` to skip it, or set `tflint_version` to select another version.

### Checkov

Checkov scans Terraform files by default. Findings are reported but do not fail the workflow because `checkov_soft_fail` defaults to `true`. Set it to `false` to make findings blocking. Set `run_checkov: false` to disable the scan.

### Terraform commands

- `terraform init` initializes providers and the declared backend. If supplied, `backend_config_file` is passed as `-backend-config`.
- `terraform validate` checks Terraform configuration after init.
- `terraform plan` evaluates proposed infrastructure changes with `-input=false` and writes a saved plan.
- `terraform apply` or `terraform destroy` is never run directly from source; the apply job consumes the plan artifact generated earlier in the same run.

The caller can tune TFLint and Checkov, but cannot skip formatting, init, validation, or planning. A failure in any blocking step prevents the apply job.

## Multiple stacks in one infrastructure repository

Each reusable workflow call operates on one Terraform root module. To manage several independent stacks, call the workflow once per stack. A caller can use a matrix when stacks share the same cloud credentials and approval environment:

```yaml
jobs:
  terraform:
    strategy:
      fail-fast: false
      matrix:
        include:
          - directory: infra/payments
            backend: payments-production.backend.hcl
            vars: payments-production.tfvars
          - directory: infra/analytics
            backend: analytics-production.backend.hcl
            vars: analytics-production.tfvars
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/terraform.yml@main
    with:
      cloud_provider: aws
      working_directory: ${{ matrix.directory }}
      action: plan
      backend_config_file: ${{ matrix.backend }}
      var_file: ${{ matrix.vars }}
      aws_region: us-east-1
      aws_role_to_assume: ${{ vars.AWS_ROLE_ARN }}
    secrets: inherit
```

Keep each stack's backend key or prefix unique. For stacks with different credentials, regions, environments, or apply gates, define separate caller jobs or workflows instead of sharing a matrix configuration.

## Private Terraform modules

For modules in private GitHub repositories, pass `MODULES_TOKEN` with read access to those repositories. The token is optional when all modules are public or readable by the caller's `GITHUB_TOKEN`. The checkout of the caller repository uses `GITHUB_TOKEN`; `MODULES_TOKEN` is used only for GitHub module downloads.

Use a fine-grained token with the minimum repository access and `Contents: read`. Do not put the token in a module source URL or Terraform variable.

## Inputs, secrets, and outputs

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---:|---|---|
| `cloud_provider` | string | Yes | — | `aws` or `gcp`; selects OIDC authentication. |
| `working_directory` | string | No | `.` | Terraform root module in the caller repository. |
| `terraform_version` | string | No | `1.10.0` | Terraform CLI version. |
| `run_tflint` | boolean | No | `true` | Run blocking TFLint analysis. |
| `tflint_version` | string | No | `v0.54.0` | TFLint CLI version. |
| `run_checkov` | boolean | No | `true` | Run the Checkov Terraform security scan. |
| `checkov_soft_fail` | boolean | No | `true` | Report findings without failing; set false to block. |
| `action` | string | No | `plan` | `plan`, `apply`, or `destroy`. Pull requests always plan only. |
| `apply_environment` | string | Apply/destroy | empty | Protected GitHub Environment name for non-PR apply/destroy. |
| `var_file` | string | No | empty | `.tfvars` path relative to `working_directory`. |
| `backend_config_file` | string | No | empty | Backend configuration file passed to `terraform init`. |
| `terraform_variable_names` | string | No | empty | Newline-separated Actions Variable names; `SOURCE_NAME=variable_name` maps a GitHub variable to a Terraform variable. |
| `terraform_secret_names` | string | No | empty | Newline-separated inherited secret names; `SECRET_NAME=variable_name` maps a secret to a different Terraform variable. |
| `terraform_vars_json` | string | No | `{}` | JSON object of non-secret Terraform variables. |
| `aws_region` | string | AWS | empty | AWS region for the credentials action. |
| `aws_role_to_assume` | string | No | empty | Fallback AWS role ARN used for both jobs; `AWS_ROLE_TO_ASSUME` secret remains a compatibility fallback. |
| `aws_plan_role_to_assume` | string | No | empty | AWS role ARN selected by the caller for the plan job. |
| `aws_apply_role_to_assume` | string | No | empty | AWS role ARN selected by the caller for the protected apply job. |
| `gcp_project_id` | string | GCP | empty | GCP project selected for authentication. |

### Secrets

| Secret | Provider | Description |
|---|---|---|
| `AWS_ROLE_TO_ASSUME` | AWS | Optional compatibility secret if the caller does not pass an AWS role ARN input. |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | GCP | Workload Identity Federation provider resource name. |
| `GCP_SERVICE_ACCOUNT` | GCP | Service account impersonated through Workload Identity Federation. |
| Individual secrets listed in `terraform_secret_names` | Terraform variables | Caller repository/organization secret values mapped to Terraform variable names. |
| Actions Variables listed in `terraform_variable_names` | Terraform variables | Caller repository/organization variable values mapped to Terraform variable names. |
| `MODULES_TOKEN` | GitHub | Optional read-only token for private GitHub modules. |

### Outputs

| Output | Description |
|---|---|
| `result` | Result of the plan job only. |
| `action` | Requested operation (`plan`, `apply`, or `destroy`). |

For the complete workflow result, the caller should also inspect `needs.<job>.result`; that result includes the apply job. A downstream deployment or notification job can use:

```yaml
if: always()
needs: terraform
```

## Scope and limitations

- One workflow call handles one Terraform root module. Use caller matrix jobs for multiple stacks.
- Cloud authentication supports one provider per call: AWS or GCP. The Terraform stack can use the resources permitted by that cloud identity.
- Provider blocks, backend types, state creation, naming conventions, IAM design, and resource lifecycle remain the IaC repository's responsibility.
- Apply/destroy requires a configured GitHub Environment for the approval gate. The workflow cannot configure repository environment reviewers.
- Pull requests never apply or destroy.
- There is no automatic `-target` or forced-recreate mode. Prefer complete plans so Terraform can account for dependencies. If exceptional targeted operations are necessary, design and review a separate caller workflow for that stack.
- TFLint and Checkov run before cloud authentication. `init`, `validate`, and `plan` require the configured cloud credentials when using a remote backend or provider data.
- The reusable workflow does not trigger application deployment workflows after Terraform. Use caller `needs` relationships if infrastructure changes must precede application CD.

## Troubleshooting

| Error or symptom | Likely cause | What to check |
|---|---|---|
| `cloud_provider must be aws or gcp` | Input value is missing or misspelled. | Set `cloud_provider: aws` or `cloud_provider: gcp`. |
| Terraform directory not found | `working_directory` is not present in the caller repository. | Check out the IaC repository as the caller and point to its stack directory. |
| No Terraform configuration found | The root directory has no top-level `.tf` or `.tf.json` files. | Set `working_directory` to the Terraform root module, not a parent containing multiple stacks. |
| `terraform fmt` fails | Files are not formatted. | Run `terraform fmt -recursive` locally and commit the result. |
| TFLint plugin/init failure | `.tflint.hcl` declares a plugin that cannot be fetched or initialized. | Check the plugin source/version and network availability; disable TFLint only if the stack intentionally cannot use it. |
| Checkov fails the job | `checkov_soft_fail` is false, or the scanner action itself failed. | Review Checkov findings and action logs; set soft fail only when findings should remain advisory. |
| Backend initialization fails | Backend block/config file mismatch, missing state bucket, or insufficient state permissions. | Verify backend type, config path relative to the stack, state resource existence, and OIDC role/service-account access. |
| Provider authentication fails | OIDC trust or cloud permissions are incomplete. | Check the GitHub repository/ref conditions, role/provider trust, region/project, and least-privilege grants. |
| Private module clone fails | `MODULES_TOKEN` cannot read the module repository. | Grant `Contents: read` to each required private repository and check the module source URL. |
| Terraform secret is unavailable | The name is missing from inherited caller secrets or misspelled in `terraform_secret_names`. | Add the individual secret to the caller repository/organization and list its exact name. |
| GitHub Actions Variable is unavailable | The name is absent from the caller's `vars` context or misspelled in `terraform_variable_names`. | Add it under repository/organization Actions Variables and list its exact name. |
| Apply job does not start | Action is `plan`, the event is a pull request, plan failed, or approval is pending. | Inspect `needs.<job>.result`, the plan logs, and the configured GitHub Environment. |
| Approval is not requested | The environment has no required reviewers, or the apply job is not eligible. | Configure required reviewers and allowed branches for the exact `apply_environment` name. |
| Plan artifact cannot be downloaded | Plan job did not upload it, or the workflow run was restarted/expired. | Apply and destroy must run in the same workflow run; the artifact expires after one day. |
| Destroy did not execute | Pull requests are plan-only or the protected environment was not approved. | Run from an allowed non-PR event and approve the configured environment. |
