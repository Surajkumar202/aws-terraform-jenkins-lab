# Fresh-lab handover: AWS Terraform + Jenkins

This repository was successfully used in a KodeKloud CI/CD lab to provision an AWS web-server environment through Jenkins.

## What is in this repository

- Terraform configuration for a VPC, public subnet, Internet Gateway, route table and association, Network ACL, Security Group, Amazon Linux 2023 EC2 instance, and Apache user data.
- `.terraform.lock.hcl` pins the AWS provider selection used in the tested lab.
- `Jenkinsfile` implements checkout, variable creation, init, fmt, validate, plan, manual approval, and apply.

## Fresh KodeKloud lab prerequisites

The prior lab's Jenkins controller, Jenkins agent, AWS credentials, local Terraform state, and workspace are temporary. Recreate them in each new lab.

1. Launch the KodeKloud CI/CD lab and its AWS lab environment.
2. Confirm the Jenkins agent node label. This Jenkinsfile currently targets `docker-host`.
3. Ensure the agent has Git, Terraform (tested with 1.17.3), and a working AWS CLI. The pipeline's Terraform AWS provider uses the AWS environment variables supplied by Jenkins; the AWS CLI is not invoked by this Jenkinsfile.
4. Ensure the agent has outbound access to GitHub and the Terraform provider registry.
5. Clone/check out this repository through Jenkins Pipeline from SCM:
   - Repository: `https://github.com/Surajkumar202/aws-terraform-jenkins-lab.git`
   - Branch: `main`
   - Script path: `Jenkinsfile`

## Jenkins credentials to recreate

Create these credentials in **Manage Jenkins → Credentials → System → Global credentials**. Do not commit credentials to this repository.

| Credential ID | Jenkins kind | Value |
|---|---|---|
| `aws-credentials` | Username with password | Username = current lab AWS Access Key ID; Password = current lab AWS Secret Access Key |
| `ssh-allowed-cidr` | Secret text | Your current public IPv4 address with `/32`, e.g. `198.51.100.25/32` (replace with your real current address) |

If the lab issues temporary AWS credentials with a session token, this Jenkinsfile must be extended to inject `AWS_SESSION_TOKEN` as a separate Secret text credential. Do not assume every lab credential is permanent.

## Run behavior

The pipeline:
1. Checks out `main`.
2. Creates `terraform.tfvars` from the masked Jenkins secret text credential.
3. Initializes Terraform and checks formatting and configuration.
4. Generates a saved plan using the AWS credential.
5. Pauses at the Jenkins UI `input` step for human approval.
6. Applies the exact saved plan after approval.
7. Removes the saved `tfplan` file in the post action.

The approval is performed in the Jenkins web UI (or the Jenkins input action page), not by typing into Console Output.

## Critical state warning

The tested lab used Terraform's default local state in the Jenkins workspace. A fresh lab starts with no previous state. Do not assume the state survives a lab reset, workspace cleanup, or moving to another agent.

Before running apply repeatedly or using this beyond a disposable lab, configure a shared remote backend (for example S3 with appropriate state locking), secure and back up state, and ensure all pipeline runs use the same backend and workspace. Do not store state files or saved plan files in Git.

## Cleanup

When finished with the temporary AWS lab, destroy only the resources created by this project using the same Terraform configuration and the matching state. Review the destroy plan before confirming. If the lab/workspace has already expired and the state is lost, inspect AWS resources in the lab account before attempting cleanup; do not blindly delete resources by broad filters.

## Tested in the lab

- Jenkins controller on `jump-host`
- Jenkins agent on `docker-host`, running as `admin`
- Terraform v1.17.3 on the agent
- AWS CLI v2 on the agent
- Pipeline completed successfully: plan reported 8 to add, 0 to change, 0 to destroy; manual approval succeeded; apply reported 8 added, 0 changed, 0 destroyed.
- Apache served the expected page: `Welcome to Terraform AWS Project`

This is a learning lab, not a production-ready reference architecture. In production, use short-lived AWS identities/roles where available, remote state and locking, tightly controlled approvals, least-privilege IAM, hardened network rules, and protected plan/state handling.
