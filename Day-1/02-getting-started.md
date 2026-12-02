# **Getting Started – Terraform Fundamentals**

1. **Provider:** A plugin that allows Terraform to communicate with and manage a specific platform like AWS, Azure, or GCP.
2. **Resource:** An actual infrastructure component (EC2, S3, VPC) that Terraform creates, updates, or manages.
4. **Module:** A reusable collection of Terraform configuration files used to organize and reuse infrastructure code.
5. **Configuration File:** A `.tf` file where we define Terraform configurations such as providers, resources, variables, and outputs.
6. **Variable:** A placeholder used to pass dynamic values into Terraform configurations, making code flexible and reusable.
7. **Output:** Displays useful information generated after Terraform creates or updates infrastructure, such as an EC2 public IP.
8. **State File:** A file (`terraform.tfstate`) that tracks the infrastructure managed by Terraform and its current known state.
9. **Plan:** `terraform plan` previews the infrastructure changes Terraform intends to make without applying them.
10. **Apply:** `terraform apply` executes the planned changes to create, update, or destroy infrastructure.
11. **Workspace:** Allows you to manage separate Terraform state environments, such as Development, Staging, and Production.
12. **Remote Backend:** Stores Terraform state files remotely (e.g., AWS S3 or Terraform Cloud) for centralized storage and team collaboration.
13. **Arguments** jo hum configuration (`.tf`) file mein define karte hain.

**TWS**
- Agar mujhe S3 resource banana hai, toh block ka type `resource` rahega.
- AWS ki services use karne ke liye provider ka name `aws` rahega.
- Is resource ko locally refer karne ke liye `my_bucket` reference name use karenge.

**Example: S3 Bucket Resource**

```
provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-demo-bucket-12345"
}
```

**Yahan:**

- `resource` → Resource block.
- `aws_s3_bucket` → AWS S3 resource type.
- `my_bucket` → Local reference name.
- `bucket` → Argument (S3 bucket ka naam).
