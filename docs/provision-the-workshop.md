# Provision the workshop

The workshop describes portal and historical Terraform paths. The Terraform sample needs review and updating before use; they should not be assumed equivalent.

## Choose a path

| Path | Best when | Outcome |
| --- | --- | --- |
| Azure portal | You are learning the resource setup visually or do not need a reusable deployment definition. | Create the workshop resources in the Azure UI. |
| Terraform | You need repeatable, reviewed infrastructure provisioning. | Deploy Fabric capacity and the workshop's supporting resources from code. |

```mermaid
flowchart TD
  A[Select a provisioning path] --> B{Portal or Terraform?}
  B -->|Portal| C[Create required resources in Azure]
  B -->|Terraform| D[Configure variables and authenticate]
  C --> E[Complete Fabric labs]
  D --> E
```

## Terraform quick start

The historical Terraform configuration targets Fabric capacity and an Azure SQL Server/database. **Do not apply it as-is**: it uses an old beta provider, assumes an interactive Entra user, and includes a Windows-only provisioner. Use the [official Fabric Terraform quickstarts](https://github.com/microsoft/fabric-terraform-quickstart) or update and validate the sample in a test environment first. Protect Terraform state, which can contain secrets, and configure any remote backend independently before initialization.

```sh
cd Terraform/src
az login
terraform init
terraform plan -var-file terraform.tfvars
terraform apply -var-file terraform.tfvars
```

!!! danger
    The supplied templates can use an F64 capacity. Review the selected SKU, costs, and network exposure. Pause capacity when not needed, and remove only workshop resources after reviewing the destruction plan and confirming ownership.

## Provisioning walkthrough

<video controls preload="metadata">
  <source src="https://github.com/user-attachments/assets/1ab31707-6f4c-4ec7-9e92-5d5cc96ac5bb" type="video/mp4">
  Your browser does not support embedded video. Watch the <a href="https://github.com/user-attachments/assets/1ab31707-6f4c-4ec7-9e92-5d5cc96ac5bb">Terraform provisioning walkthrough</a>.
</video>

## Resources and troubleshooting

- Read the complete [Terraform deployment guide](https://github.com/Cloud2BR-MSFTLearningHub/MS-Fabric-Essentials-Workshop/blob/main/Terraform/README.md).
- Use the [troubleshooting guide](https://github.com/Cloud2BR-MSFTLearningHub/MS-Fabric-Essentials-Workshop/blob/main/Terraform/troubleshooting.md) for Terraform installation, resource group, and resource-not-found issues.
- Inspect the [Terraform source](https://github.com/Cloud2BR-MSFTLearningHub/MS-Fabric-Essentials-Workshop/tree/main/Terraform/src) before deployment and keep secrets out of committed `tfvars` files.