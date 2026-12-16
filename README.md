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

Screenshots of `terraform apply` and the resources in the AWS Console are in the [`screenshots/`](screenshots/) folder.
