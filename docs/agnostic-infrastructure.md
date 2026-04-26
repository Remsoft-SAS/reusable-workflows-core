# Agnostic Infrastructure Stacks

This guide explains how to leverage centralized infrastructure stacks from `IaC-core` to set up new projects within the Remsoft-SAS organization in minutes.

---
[⬅️ Back to README](../README.md)

## 🏗️ Philosophy: Don't Repeat Yourself (DRY)

Instead of maintaining complex Terraform code in every project's `infra-base` repository, we keep the logic in `IaC-core/stacks`. Your project-specific repository should only act as a "caller."

## 🚀 Setting up a New Project Base

### 1. Create a Repository
Create a repository following the convention: `projectname_iac-base`.

### 2. Standard Structure
Your repository should only contain the following structure:
```text
stacks/
  ├── bootstrap/
  │   └── main.tf  <-- Calls Core Bootstrap
  └── dns-certificates/
      └── main.tf  <-- Calls Core DNS/SSL
```

### 3. Example: Calling the DNS Stack
In your `stacks/dns-certificates/main.tf`, simply add:

```hcl
module "dns_certificates" {
  source = "git::https://github.com/Remsoft-SAS/IaC-core.git//stacks/dns-certificates?ref=main"

  domain_name = "yourproject.com"
  environment = var.environment
  aws_region  = "us-east-1"
}
```

## 🛠️ Available Stacks in `IaC-core`

| Stack | Purpose |
|---|---|
| `bootstrap` | Creates the Terraform State S3 Bucket and OIDC IAM Roles. |
| `dns-certificates` | Manages Route53 Zones and global Wildcard SSL Certificates. |

## 🔑 Why this approach?
1.  **Consistency**: Every project uses the same battle-tested security patterns.
2.  **Upgradability**: If we improve a module in `IaC-core`, all projects can inherit the fix by simply running a new deployment.
3.  **Simplicity**: Project-specific repos stay clean and readable.

---

> [!TIP]
> **Agnosticism**: Notice how the `source` points to the centralized repository. You don't need to copy any `.tf` files from other projects.
