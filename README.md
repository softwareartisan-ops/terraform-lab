
# Terraform Lab — Azure

Hands-on Terraform laboratory using **Microsoft Azure** as the cloud provider.

The purpose of this repository is to use **Infrastructure as Code (IaC)** to provision and manage Azure infrastructure with Terraform.

## Stack

* Terraform
* Microsoft Azure
* AzureRM Provider
* Git / GitHub

## Structure

```text
terraform-lab/
├── main.tf
├── providers.tf
├── variables.tf
├── output.tf
├── .terraform.lock.hcl
└── .gitignore
```

## Workflow

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

Terraform state and generated files are intentionally excluded from version control.

**Status:** Active learning lab.
