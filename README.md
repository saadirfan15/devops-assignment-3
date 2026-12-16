# DevOps Assignment 3: Terraform Practice

This Terraform configuration provisions three AWS resources:

| # | Resource | Terraform resource | Details |
|---|----------|--------------------|---------|
| 1 | EC2 instance | `aws_instance.web` | Amazon Linux 2023, `t3.micro`, Apache installed through user data |
| 2 | MySQL RDS instance | `aws_db_instance.mysql` | MySQL 8.0, `db.t3.micro`, 20 GB, private, reachable only from the EC2 security group |
| 3 | S3 bucket | `aws_s3_bucket.bucket` | Unique name, versioning on, public access blocked, sample `hello.txt` uploaded |

All three use the account's default VPC. The RDS password comes from `random_password`, so no secret is stored in this repository.

## Files

| File | Purpose |
|------|---------|
| `provider.tf` | Terraform and AWS provider settings |
| `variables.tf` | Input variables (region, instance types, DB name) |
| `main.tf` | EC2, RDS, S3 and security group resources |
| `outputs.tf` | EC2 IP, RDS endpoint, S3 bucket name |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5 or later
- [AWS CLI](https://aws.amazon.com/cli/) set up with `aws configure` (an access key with EC2, RDS and S3 permissions)

## Usage

```bash
terraform init       # download providers
terraform fmt        # format the code
terraform validate   # check the configuration
terraform plan       # preview the changes
terraform apply      # create resources (type "yes"); RDS takes about 5-10 minutes
terraform output     # show the results
terraform output rds_password   # show the generated DB password

terraform destroy    # delete everything afterwards to avoid AWS charges
```

## Screenshots

Deployed in region `ap-southeast-2` (Sydney) from AWS CloudShell.

### 1. terraform init
![terraform init](screenshots/01-terraform-init.jpg)

### 2. terraform plan (11 to add)
![terraform plan](screenshots/02-terraform-plan.jpg)

### 3. terraform apply: Apply complete! Resources: 11 added
![terraform apply](screenshots/03-terraform-apply-complete.jpg)

### 4. terraform output and terraform state list
![terraform output](screenshots/04-terraform-output.jpg)

### 5. EC2 instance running (AWS Console)
![EC2 instance](screenshots/05-aws-ec2-instance.jpg)

### 6. MySQL RDS instance available (AWS Console)
![RDS MySQL](screenshots/06-aws-rds-mysql.jpg)

### 7. S3 bucket with hello.txt (AWS Console)
![S3 bucket](screenshots/07-aws-s3-bucket.jpg)
