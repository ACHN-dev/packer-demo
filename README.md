# AWS Custom AMI with HashiCorp Packer (Ubuntu 24.04 — No SSM Agent)

This Packer project builds a private **Ubuntu 24.04 LTS** AMI in `ap-southeast-1` with the pre-installed `amazon-ssm-agent` snap removed (`<owner>-ubuntu-no-ssm-agent-<timestamp>`). It is used as the custom base image for demonstrating offline SSM Agent installation via an **S3 Gateway Endpoint**.

## Project Structure

| File | Description |
| :--- | :--- |
| `aws_linux_image.pkr.hcl` | Packer plugin config, `amazon-ebs` source, shell provisioner, and manifest post-processor |
| `variables.pkr.hcl` | Input variable definitions (`owner`, `aws_region`, `aws_instance_type`) |
| `variables.pkrvars.hcl` | Variable values (`owner = "hc"`, `aws_region = "ap-southeast-1"`) |

## Prerequisites

- **HashiCorp Packer** `>= 1.9`
- **AWS CLI v2** configured with valid credentials
- A default VPC available in `ap-southeast-1` for Packer's temporary build instance

## Usage

### 1. Initialize Packer Plugin

```bash
packer init .
```

### 2. Format & Validate

```bash
packer fmt -check .
packer validate -var-file="variables.pkrvars.hcl" .
```

### 3. Build Custom AMI

```bash
packer build -var-file="variables.pkrvars.hcl" .
```

After the build completes, Packer outputs the created AMI ID (and writes it locally to `manifest.json`).

## Clean Up

To avoid ongoing EBS snapshot storage charges after testing, deregister the AMI first and then delete its backing EBS snapshot:

```bash
aws ec2 deregister-image --region ap-southeast-1 --image-id <ami-id>
aws ec2 delete-snapshot --region ap-southeast-1 --snapshot-id <snapshot-id>
```
