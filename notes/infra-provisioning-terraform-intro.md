# Introduction to Infrastructure Provisioning and Terraform

## Overview
Provisioning is setting up servers, networks, etc., which is prone to errors when done manually. Infrastructure as Code (IaC) overcomes this. Terraform is a popular IaC tool that is agnostic to cloud providers. It uses a declarative language (HCL) and a state file to keep track of resources through a plan, apply, and destroy workflow.

## Key Points
*   **Immutable Infrastructure**: Replacing servers instead of patching them.
*   **Dependency Graph**: How Terraform knows the correct order effectively.
*   **Drift Detection**: Finds manual changes that shouldn't be there.
