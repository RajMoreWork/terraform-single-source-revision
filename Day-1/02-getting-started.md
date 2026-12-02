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
--------------------------------------------------------------------------------------------------------------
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

- ab local file ha aws ka provider ke liye 1 baar terraform init karna hoga  local defout provider hota hai aws aap ko install karna ho to terraform.tf

##terraform.tf##
- aapko teraform ko modify and terraform me kuch install karna ho to what is the name of block - terraform
- terraform is block without parametrs 
- terraform name is the block
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

-> requrement provider sare aapake arguments hai 
-> check karo ls -a -> .terraform -> aws melega
-> ab aws ka account konsa hai kya hai = aws cli 
   aws cli # install
   aws version 
   aws configure
   aws s3 ls # to check 
   **PAGE 4**
   
 ## **PAGE 4 → Provider Configuration**

Agar kisi specific region mein AWS resource banana ho, toh hum `provider.tf` file configure kar sakte hain.

- **Block name:** `provider`
- **Parameter:** `aws` (kis provider ko configure karna hai).
- **Argument:** `region` (kis AWS region mein resource create karna hai).

### **TASK: AWS mein S3 Bucket Create Karna**

**provider.tf**

```
provider "aws" {
  region = "us-east-2"
}
```

**Why do we configure&#x20;**`provider.tf`**?**

- AWS provider ko configure karne ke liye.
- Particular region mein resource create karne ke liye.
- Terraform ko batane ke liye ki kis cloud environment ka use karna hai.

 ## **PAGE 5 → AWS EC2 Instance + SSH Key Pair**

### **Required AWS Resources**
- Key Pair
- VPC & Security Group
- EC2 Instance

### SSH Key Pair Create Karna**
Local machine par SSH key generate karne ke liye:
```
ssh-keygen 
name = terra-key-ec2 # Isse 2 files create hongi:
- `terra-key-ec2` → Private Key
- `terra-key-ec2.pub` → Public Key

### **2. Interpolation**

Interpolation ek way hai jiske through hum Terraform mein doosre resources ki values ko reference karke extract kar sakte hain.
- EC2 create karne ke liye required AWS access hona chahiye.
- generally production me administrator access nahi dena chahiye
- ssh karo jo create kiye

## **PAGE 6 Variable.tf
- ec2 ya aur me agar mujhe size,type,kuch bhi change karna ho to baar baar code ko nahi chedana
- ec2 ki configuraction me value pass karne ka and ek variable.tf file likhane ka jaha se terraform size utha lega
- ec2.tf me vrfile hai paste karo

### output.tf ###
- Agar AWS Console par jaaye bina IP address, DNS aur all things apni screen par visible karna ho.
- terraform plan - yaha aapko atribute dekhate hai
- generally terraform destory command hum production me nahi chalate it is very risky
- terraform fmt
- target = specific target and destory

