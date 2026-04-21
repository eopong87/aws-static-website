# AWS Static Website with Terraform

A static portfolio website hosted on AWS, provisioned entirely with Terraform.

## What I Built
- S3 bucket configured for static website hosting
- IAM bucket policy for public read access
- Infrastructure deployed using Terraform (no manual console clicks)

## Services Used
- **AWS S3** — file storage and static website hosting
- **AWS IAM** — access policies and permissions
- **Terraform** — infrastructure as code

## Live URL
http://eddie-cloud-portfolio-2026.s3-website-us-east-1.amazonaws.com

## How to Deploy
1. Clone this repo
2. Configure AWS CLI with `aws configure`
3. Navigate to the terraform folder
4. Run `terraform init`
5. Run `terraform plan`
6. Run `terraform apply`
7. Sync website files with `aws s3 sync ./website s3://your-bucket-name`

## What I Learned
- How to provision AWS infrastructure using Terraform
- How S3 static website hosting works
- How IAM bucket policies control public access
- How to use the AWS CLI to sync files to S3
