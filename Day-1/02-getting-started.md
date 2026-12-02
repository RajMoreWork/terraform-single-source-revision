# **Getting Started – Terraform Fundamentals**

1. **Provider:** A plugin that allows Terraform to communicate with and manage a specific platform like AWS, Azure, or GCP.
2. **Resource:** An actual infrastructure component (EC2, S3, VPC) that Terraform creates, updates, or manages.
3. **Module:** A reusable collection of Terraform configuration files used to organize and reuse infrastructure code.
4. **Configuration File:** A `.tf` file where we define Terraform configurations such as providers, resources, variables, and outputs.
5. **Variable:** A placeholder used to pass dynamic values into Terraform configurations, making code flexible and reusable.
6. **Output:** Displays useful information generated after Terraform creates or updates infrastructure, such as an EC2 public IP.
7. **State File:** A file (`terraform.tfstate`) that tracks the infrastructure managed by Terraform and its current known state.
8. **Plan:** `terraform plan` previews the infrastructure changes Terraform intends to make without applying them.
9. **Apply:** `terraform apply` executes the planned changes to create, update, or destroy infrastructure.
10. **Workspace:** Allows you to manage separate Terraform state environments, such as Development, Staging, and Production.
11. **Remote Backend:** Stores Terraform state files remotely (e.g., AWS S3 or Terraform Cloud) for centralized storage and team collaboration.
12. **Arguments** jo hum configuration (`.tf`) file mein define karte hain.
