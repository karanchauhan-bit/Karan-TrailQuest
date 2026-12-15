# Terraform Infrastructure Management

Existing AWS infrastructure was imported instead of recreated.

## Managed and referenced resources

- Existing EC2 instance.
- Existing Security Group.
- SSH, HTTP and HTTPS ingress rules.
- VPC and subnet data sources.
- Existing key pair data source.

## Configuration files

- terraform/provider.tf
- terraform/versions.tf
- terraform/main.tf
- terraform/data.tf
- terraform/security_group.tf
- terraform/variables.tf
- terraform/outputs.tf
- terraform/terraform.tfvars.example

## Verification

Run from the configured local Terraform working directory.

```bash
terraform validate
terraform state list
terraform plan
```

Previously verified result:

    No changes. Your infrastructure matches the configuration.

## Safety policy

Never destroy the existing live infrastructure.

Do not apply plans proposing unexpected infrastructure changes.

Use a separate sandbox for infrastructure creation and destruction.

Never commit Terraform state, credentials or private variable files.
