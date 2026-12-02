# **Infrastructure as Code (IaC)**

**IaC:** Managing and provisioning infrastructure (servers, networks, databases) using code instead of manual configuration, making it automated, consistent, reusable, and version-controlled.

**Before IaC:** Infrastructure was manually configured, error-prone, difficult to track, documentation-heavy, and time-consuming to provision.

**Popular IaC Tools:** Terraform, AWS CloudFormation, Azure Resource Manager (ARM).

# **Why Terraform?**

**Terraform:** An open-source IaC tool used to provision and manage infrastructure across multiple cloud providers.

1. **Multi-Cloud Support:** Manage AWS, Azure, GCP, and on-premises infrastructure using one tool.
2. **Large Ecosystem:** Provides thousands of reusable providers and modules.
3. **Declarative Syntax:** Define what infrastructure you want, and Terraform figures out how to create it.
4. **State Management:** Maintains a state file to track existing infrastructure and its configuration.
5. **Plan & Apply:** `terraform plan` previews changes, and `terraform apply` executes them.
6. **Community Support:** Large community provides documentation, tutorials, and troubleshooting support.
7. **Integration:** Integrates with Jenkins, Docker, Kubernetes, Ansible, and CI/CD pipelines.
8. **HCL Language:** Uses human-readable HashiCorp Configuration Language (HCL) to define infrastructure.


**From TWS**

block parameter  
arguments
           ---  parameters --- 
resource "local_file" "my_file" {
  filename = "localdemo"
  content  = "best lerning for aws"
}

- single block yani yaha par resource
- local_file  # local is provider(plugin) and file is type of resource
- ls -a -> .terraform -> cd terra -> providers
-------------------------------------------------------------------------------------------
- pure block ko terraform ke andar indentify karne ke liye ek unique naam chahiye hota hai yaha my file vahi reference name hai 
below expmnaed line 
### **Why is&#x20;**`my_file`**&#x20;required?**

`my_file` ek unique reference name hai, jiske through Terraform apne code mein particular resource block ko identify aur refer karta hai.

**Yaad rakho:** `my_file` actual file ka naam nahi hai. Actual file ka naam `filename` argument se decide hota hai.

### **Example se samjho**

Maan lo tumhe Terraform se 2 files create karni hain:

```
resource "local_file" "first_file" {
  filename = "localdemo"
  content  = "best learning for aws"
}

resource "local_file" "second_file" {
  filename = "terraform"
  content  = "learning terraform"
}
```

Ab Terraform ko kaise pata chalega ki kis resource ki baat ho rahi hai?

- `local_file.first_file` → First file resource.
- `local_file.second_file` → Second file resource.

**Practical use:** Agar tumhe first file ka filename output mein print karna hai, toh `local_file.first_file.filename` se us resource ko refer kar sakte ho.

-------------------------------------------------------------------------------------------
