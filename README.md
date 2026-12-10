# AWS Terraform + Jenkins Lab

A hands-on SRE/CloudOps project that provisions a small AWS web-server environment with Terraform and later automates the workflow with Jenkins.

## Project phases

### Phase 1 — Manual Terraform deployment
- Create a VPC and public subnet.
- Attach an Internet Gateway and public route table.
- Associate a custom Network ACL and a Security Group.
- Look up the latest matching Amazon Linux 2023 AMI.
- Launch a `t2.micro` EC2 instance and install Apache with EC2 user data.
- Review Terraform plans and verify the deployed service.

### Phase 2 — Jenkins CI/CD (added after Phase 1 is verified)
- Check out this repository.
- Run `terraform init`, `terraform fmt -check`, `terraform validate`, and `terraform plan`.
- Require a manual approval before `terraform apply`.
- Use a controlled AWS identity and secure state storage.

## Repository layout

```text
.
├── README.md
├── version.tf
├── provider.tf
├── variables.tf
├── terraform.tfvars.example
├── main.tf
├── outputs.tf
├── .gitignore
└── Jenkinsfile              # planned for Phase 2
```

## Prerequisites

- Terraform CLI >= 1.5.0
- AWS credentials available through the standard AWS credential chain (for example, the KodeKloud lab identity)
- Permissions to create VPC, subnet, Internet Gateway, route table, Network ACL, Security Group, EC2, and related resources in `us-east-1`

Do not put AWS access keys or other credentials in Terraform files, Git, or chat.

## Configure

Copy the example variable file and set your current public IPv4 address with a /32 mask:

```bash
cp terraform.tfvars.example terraform.tfvars
vi terraform.tfvars
```

Example value:

```hcl
ssh_allowed_cidr = "203.0.113.10/32"
```

Replace the example address with your own public IPv4 address. The same value controls SSH ingress in both the Security Group and Network ACL. If your ISP changes your public IP, update this value and review the Terraform plan.

## Validate and deploy

Run these commands from the repository root:

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

Review the plan carefully. Only then deploy:

```bash
terraform apply tfplan
```

After deployment, Terraform prints the VPC, subnet, Security Group, EC2 instance, public IP, and public DNS outputs.

## Verify the web server

Open the EC2 public IP in a browser using HTTP:

```text
http://<ec2_public_ip>
```

The expected page text is: **Welcome to Terraform AWS Project**.

If the instance does not finish bootstrapping, inspect EC2 system/user-data logs and confirm that the subnet route, Internet Gateway, NACL, and Security Group permit the required traffic.

## Network policy in this lab

- Security Group: SSH (TCP/22) only from `ssh_allowed_cidr`; HTTP (TCP/80) from anywhere; outbound traffic allowed.
- Network ACL: explicit inbound SSH/HTTP and ephemeral response ports, plus outbound HTTP/HTTPS and ephemeral ports.
- Network ACLs are stateless. This lab's broad ephemeral-port rules are for learning and should be narrowed according to the required client and application traffic before production use.

This is a learning lab, not a production-ready reference architecture. In production, review least-privilege network rules, private subnet design, highly available architecture, remote Terraform state and locking, IAM roles, patch management, and monitoring.

## Terraform state and cleanup

Terraform state contains infrastructure metadata. Do not commit local state files.

When the lab is finished and you have confirmed that resources can be safely removed, run:

```bash
terraform destroy
```

Review the destroy plan before confirming. Do not destroy shared or pre-existing resources.

## Jenkins phase

The Jenkins pipeline will be added only after the manual Terraform workflow has been successfully applied and verified. Jenkins must use a secure AWS identity and a suitable shared backend for state; do not embed AWS keys in the Jenkinsfile.
