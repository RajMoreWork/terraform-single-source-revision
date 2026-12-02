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
