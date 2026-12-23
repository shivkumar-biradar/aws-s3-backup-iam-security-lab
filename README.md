# AWS S3 Backup & IAM Security Lab

## Project Overview

This project demonstrates practical AWS Cloud Support skills through S3 backup operations, IAM access control, VPC networking, EC2 deployment and basic troubleshooting.

The project was performed using the AWS Management Console, AWS CLI and Git Bash.

## Architecture Diagram

![AWS Project Architecture](project1_aws_s3_iam_vpc_architecture.png)

## 1. Amazon S3 – Backup and Versioning

### S3 Bucket Creation

Created an S3 bucket named `shivkumar-cloud-backup-lab-2026` in the `us-west-1` region.

![S3 Bucket](project%201%20s3%20bucket.jpg)

### S3 Versioning

Enabled bucket versioning to maintain multiple versions of objects and help recover previous versions.

![S3 Versioning](project%201%20s3%20version.jpg)

### Uploading Objects

Uploaded files to the S3 bucket using the AWS Management Console and AWS CLI.

![S3 Objects](project%201%20s3%20objects.jpg)

### AWS CLI Backup and Download

Practised uploading and downloading files using AWS CLI commands.

```bash
aws s3 ls
aws s3 ls s3://shivkumar-cloud-backup-lab-2026/
aws s3 sync backup/ s3://shivkumar-cloud-backup-lab-2026/
aws s3 cp s3://shivkumar-cloud-backup-lab-2026/sample.txt ./sample.txt
```

## 2. IAM – Identity and Access Management

### IAM User Creation

Created a test IAM user named `s3-test-user` to practise restricted access to AWS resources.

![IAM Users](project%201%20iam%20users.jpg)

### IAM Group Creation

Created an IAM group named `S3-ReadOnly-Group` and added the test user to the group.

![IAM Group](project%201%20iam%20users%20group.jpg)

### IAM Policy

Created a custom policy named `S3-ReadOnly-Lab-Policy` with the following permissions:

- `s3:ListBucket` – Allows listing objects in the specified bucket.
- `s3:GetObject` – Allows downloading objects from the bucket.

![IAM Policy](project%201%20iam%20policies.jpg)

### IAM Policy JSON

Configured resource-level permissions using the bucket ARN for `ListBucket` and the object ARN for `GetObject`.

![IAM Policy JSON](project%201%20json.jpg)

### Testing IAM Permissions

Verified that the test user could list and download S3 objects but could not upload objects because the policy did not grant `s3:PutObject`.

![IAM Access Denied](project%201%20access%20denied%20bcoz%20of%20only%20read%20access.jpg)

**Key Learning:** Practised the Principle of Least Privilege by granting only the permissions required.

## 3. VPC – Virtual Private Cloud

### VPC Creation

Created a custom VPC named `cloud-support-vpc` with CIDR block `10.0.0.0/16`.

![VPC](project%201%20vpc.jpg)

### Subnet Creation

Created two subnets inside the VPC:

- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`

![Subnets](project%201%20subnet.jpg)

### Internet Gateway

Created an Internet Gateway named `cloud-support-igw` and attached it to the VPC to enable internet connectivity for the public subnet.

![Internet Gateway](project%201%20igw.jpg)

### Route Table Configuration

Created a route table named `cloud-public-rt` and configured the default route:

`0.0.0.0/0 → Internet Gateway`

Associated the route table with the public subnet.

![Route Table](project%201%20rt.jpg)

### Security Group

Created a security group named `cloud-support-sg` with the following inbound rules:

- SSH – TCP port 22 (My IP)
- HTTP – TCP port 80 (`0.0.0.0/0`)

![Security Group](project%201%20sg.jpg)

## 4. Amazon EC2 – Instance Configuration

### EC2 Instance Creation

Launched an EC2 instance with the following configuration:

| Configuration | Value |
|---|---|
| Instance Name | cloud-support-ec2 |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.micro |
| VPC | cloud-support-vpc |
| Subnet | cloud-public-subnet |
| Security Group | cloud-support-sg |

![EC2 Instance](project%201%20ec2%20instance.jpg)

### SSH Connection

Connected to the EC2 instance from Git Bash using SSH and a private key pair.

```bash
ssh -i "iamrole.pem" ec2-user@<EC2-Public-IP>
```

## 5. Cloud Support – Troubleshooting Practicals

### SSH Connection Troubleshooting

Investigated an SSH connection timeout caused by an incorrect Security Group inbound rule.

- Checked SSH port 22.
- Corrected the inbound source to My IP.
- Verified SSH connectivity after the correction.

![SSH Connection Timeout](project%201%20ssh%20connection%20timeout%20troubleshoot.jpg)

![SSH Rule Correction](project%201%20ssh%20connection%20timeout%20troubleshoot%20fix%20by%20adding%20ssh%2022%20port.jpg)

![SSH Connection Successful](project%201%20ssh%20connection%20timeout%20troubleshoot%20fix%20gitbash.jpg)

### DNS Resolution Troubleshooting

Used `nslookup` to investigate DNS resolution and checked the VPC DNS resolution setting.

- Verified DNS resolution using `nslookup google.com`.
- Investigated DNS-related connectivity issues.
- Checked and restored the VPC DNS resolution setting.

![DNS Troubleshooting](project%201%20dns%20resolution%20timeout%20troubleshoot.jpg)

![VPC DNS Setting](project%201%20dns%20resolution%20enable%20in%20vpc%20.jpg)

![DNS Verification](project%201%20dns%20resolution%20timeout%20troubleshoot%20fix%20by%20enable%20dns%20resoultion%20fix%20gitbash.jpg)

### Linux Network Troubleshooting Commands

Practised basic Linux commands to inspect network configuration and connectivity.

```bash
ping -c 4 google.com
nslookup google.com
ip addr
ip route
df -h
```

![Important Commands](project%201%20imp%20commands.jpg)

## 6. Key Skills Learned

- AWS S3 bucket creation, versioning, upload and download.
- AWS CLI commands for S3 operations.
- IAM users, groups and custom policies.
- Least Privilege access control.
- VPC, public and private subnets.
- Internet Gateway and route table configuration.
- Security Group inbound rules.
- EC2 instance launch and SSH connectivity.
- Basic Linux networking and disk inspection.
- Troubleshooting SSH connectivity and DNS resolution.

## 7. Project Scope

This is a hands-on Cloud Support and AWS fundamentals lab.

The project focuses on S3, IAM, VPC networking, EC2 and basic troubleshooting. It does not include NAT Gateway, Application Load Balancer, Auto Scaling or RDS.

## 8. Security Notes

- AWS access keys and private SSH keys should never be uploaded to GitHub.
- IAM permissions follow the Principle of Least Privilege.
- SSH access is restricted to the administrator's IP address.

---

**Project:** AWS S3 Backup & IAM Security Lab  
**Category:** AWS Cloud / Cloud Support  
**Tools:** AWS Management Console, AWS CLI, Git Bash, Linux and GitHub
