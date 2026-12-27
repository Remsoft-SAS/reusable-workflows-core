# Deploy a Lambda layer

This workflow publishes a ZIP from a build artifact or selects an existing layer version. It updates functions in the AWS account and region selected by the caller. A consumer is a function with a version of that exact layer ARN attached. The update preserves the other layers and their order. Attach the layer during provisioning for new consumers.

The GitHub Environment selects approvals and credentials. Use a separate AWS account, region, or exact layer name for each environment. If two environments share an account, region, and layer name, automatic discovery includes consumers from both.

## Publish after CI

Package the ZIP in the caller. Use the Lambda directory layout for the runtime, such as `nodejs/node_modules/` for Node or `python/` for Python. Upload `layer.zip` at the root of an artifact in the same run. The layer needs to match the target runtime and architecture, including any native dependencies.

```yaml
  release-layer:
    needs: build
    permissions:
      contents: read
      id-token: write
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-layer.yml@main
    with:
      environment: production
      aws_region: us-east-1
      layer_name: shared-dependencies-production
      artifact_name: lambda-layer
      compatible_runtimes: nodejs22.x
      compatible_architectures: arm64
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

The workflow exposes the selected versioned ARN as `layer_arn`. It waits for each function update and reports failures after attempting the other consumers. If a rollout partially fails, run the manual workflow with the same version number to finish applying it. Functions already on that version are skipped.

## Apply an existing version manually

Add this workflow in the caller repository to get a **Run workflow** button. Leave `function_name` empty to apply the version to all consumers. Enter a function name to update only that consumer. Use a previous version number to roll back.

```yaml
name: Apply Lambda layer version
on:
  workflow_dispatch:
    inputs:
      environment:
        type: environment
        required: true
      layer_version:
        type: string
        required: true
      function_name:
        type: string
        required: false

jobs:
  apply-layer:
    permissions:
      contents: read
      id-token: write
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/deploy-layer.yml@main
    with:
      environment: ${{ inputs.environment }}
      aws_region: us-east-1
      layer_name: ${{ format('shared-dependencies-{0}', inputs.environment) }}
      layer_version: ${{ inputs.layer_version }}
      function_name: ${{ inputs.function_name }}
    secrets:
      AWS_ROLE_TO_ASSUME: ${{ secrets.AWS_ROLE_TO_ASSUME }}
```

## AWS permissions and traffic

The AWS role needs `lambda:PublishLayerVersion` for publishing, or `lambda:GetLayerVersion` for selecting an existing version. The rollout needs `lambda:ListFunctions` when discovering consumers, and `lambda:GetFunctionConfiguration` and `lambda:UpdateFunctionConfiguration` on the target functions.

The workflow updates `$LATEST`. If traffic uses an alias that points to a published function version, promote a new function version through your alias deployment process to send traffic to the updated layer.
