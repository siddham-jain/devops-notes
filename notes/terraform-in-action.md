# Terraform in Action

## Overview
Using Terraform involves a `provider` block (defines the cloud provider) and a `resource` block (defines the infrastructure). `apply` creates the resources. The state file maps the real world to your config. Locking state prevents conflicts. Modules allow for the reuse of configurations, and outputs display useful info after applying.

## Key Points
*   **terraform init**: Downloads the necessary providers.
*   **terraform plan**: Shows what will happen (a dry run).
*   **terraform apply --auto-approve**: Skips the "yes" check; be careful!
