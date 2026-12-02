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

### page 8 ###
**8**

→ **Count :-** ये एसा मेटा Aargument है जो जीतने resource लीखेगे ये उतने resource बना देगा
↳ most esiest way to Create multiple ec2 instances, buckets, files, resources in terrafom
→ Output.tf मे single resource create करना हो तो हि
नहि तो `[*]`. ये लगाना होगा. (all phee)
ex:
output "ec2_public_ip" {
  value = aws_instance.my_instance[*].public_ip
}

→ **Sport** or **on Demand** > instance
* Sport → biding (सस्ता)
* on Demand → मंहगा

→ **For each** its meta argumen Just like Count
जीतने भी instance होगे उसका Count नी दीखाएगा
for example - 1, 2, 3

* **tomap { }** - एक function लगाना है जीससे आप एक map बना सको
* **key value pair**

*(Left margin note)*
1 more time need to see

### 9 ###

* **foreach** use कीया तो Count use नहि करने का
* **forech** मे जीतने items लीखेगे उतने items create होगे
* instance type - **value** ↳ ex : `t2.micro`

### **Conditional expressions**
* similar like if else
* अगर मेरा environment production है तो मेरी volume size **20GB** होनी चाहिए
↳ Dev environment = **10 GB**

**ec2.tf**
root_block_device
  • volume_size = var.en == "prd" ? 20 : var.ec2_default_root_storge_size

* `var.env == "prd"` } मेरा environment production है या नहि है
↳ variable मे जाके change करो **dev** या **Stage** या **prod**

### PAGE 10 statefile management ###

* हम terrafom file मे `.tf` file लीखते है and aws पे resoures को deploy / apply / create / destroy / modify करते है
* AWS पे 2 ec2 चल रहे है उन्हे stop या running है तो वो terrafom को भी तो पता होना चाहिए
* `.tf` is a file that mantain record like how many resoures create, when locate, what is the resoure of carrent running status
* `terrafom refresh` - cloud के changis state file मे - not use in enterprise
* `terrafom apply` - automatically refresh state
* terrafom के thone AWS की State manage होनी चाहिए
* `terrafom state list`
* `terrafom state show keypair`
* `terrafom state rm key`
↳ शीर्फ terrafom की state delete होगी Actual मे key वही रहेगी

### PAGE 11 ###
* एसी कोई चीज जो terrafom state मे नहि exist करती and Aws के पास है तो मुझको लानी है
↓
मे उसको **import** कर सकता हु
`terrafom import awskeypair.mykey id` (console से keypair की id लो)
→ Aws मे जो चीजे Manuals बनाया था उसको मुझे terrafom मे लेके आना है ।
↓
ec2 मे new block लीखो

resource "Aws_instance" "my_new_instance" {
  ami = "unknown"
  instance_type = "unknown"
}

* `terrafom import aws_instance.mynew_instance` (id from console)
↳ AWS पे जाएगा यह instance को ढुढेगा अपने resource block मे उस instance की जीतनी भी चीज होगी वो import करेगा

#### PAGE 12 **Secure State management Best practices**

**Problems**
→ terraform statefile we can not commit to github
→ State Conflict - 2 developers make different changes

Dig trainwithshubham.com

↓ **Solution :-** kahi door secure location पर रखो जीस location को **Remote Backend** बोलते है
↓
Store in S3 & State file locking (Dynamo-DB database)

* कोई भी Developer ने S3 मे रखे हुए State file को change कीया तो Trigger जाएगा तो S3 bucket से Trigger जाएगा मेरे DynamoDB table मे
* And DynamoDB मे lockid generate हो जाएगी जीतने time कोई Developer S3 bucket पे terraform state file के साथ interact कर रहा है ये lockID genarated रहेगी

— small rule :- if you want to acces S3 file तो ये lockID genrated नहि होगी

### PAGE 13 ###

**13**

* जब तक one Developer ने lockID genrate करी है तब तक कोई भी दुसरा S3 bucket की state file को access नहि कर पाएगा .
↓
this is lock and release muchanism

**Finops** — finaance को केसे एक Devops engineer manage करता है

* कम से कम finance मे जादा से ज्यादा output मीले

— if you create bynomodb table "provisined जो

* हमेशा active ही रहेगा वो ज्यादा पैसे लगने वाले है
या
* Pay per request

Provision means एक बार बना के रख दीया and monthly bill आ रहा है
इसलीए
"PAY PER REQUEST

### PAGE 14 ###

**14**

`terrafom state from backup`
↑
if terrafom deleted

→ Statelock वाली id } Delete Auto remove हो जाती है एक बार काम होने के बाद

---

### **Workspace**

* dev / stage / prod मे देना intrustructre है
* `terrafom workspace list`
* `terrafom workspace new dev`
* `terrafom state list`
* `terrafom workspace select`

→ provider, private, key, log lock file ये कभी भी Git मे नहि डालना है

---

### **terrafom module**

— जब भी आप कोई भी module लीखते है उसका source लीखना बोहोत ज्यादा important है
Why → terrafom internet पे जाके अपनी terrafom की registy से VPC aws को download करेगा
or And variable inject

**15**

**tusk :**
Module को use करके multi environment VPC बना सकते हो ec2 using module

**custom module**
* एक ही बार मे S3 bucket, Dynamodb 

