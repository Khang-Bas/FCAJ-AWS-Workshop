---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Investigate sensitive data discovery with Amazon Macie, credential rotation with AWS Secrets Manager, and security group auditing via AWS Firewall Manager.
- Implement automated OS patching with EC2 Image Builder, centralized recovery with AWS Backup, and private inter-VPC routing with VPC Peering.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Discovering sensitive data in Amazon S3 using Amazon Macie** <br> - Review Amazon Macie for identifying personally identifiable information and personal health data in S3 buckets using pattern matching and machine learning, alongside continuous bucket evaluation for public access, encryption, and external account sharing. <br> - Practice creating an S3 bucket, enabling Macie, defining custom data identifiers, configuring and running a Macie discovery job, reviewing findings, and cleaning up resources. | 02/11/2026 | 02/11/2026 | - [Module 8 - 1: Discover sensitive data present in S3 bucket using Amazon Macie](https://000090.awsfcaj.com/) |
| 2 | **Managing database credentials with AWS Secrets Manager, RDS, and Fargate** <br> - Set up a VPC with two subnets, an Amazon Linux 2 bastion host, and a private Amazon RDS instance with credentials stored in AWS Secrets Manager, then configure automatic secret rotation and verify password updates using shell scripts. <br> - Deploy a containerized application on AWS Fargate using Amazon ECS and ECR to retrieve secrets securely and connect to the private RDS database before cleaning up resources. | 03/11/2026 | 03/11/2026 | - [Module 8 - 2: Using AWS Secrets Manager with Amazon RDS and AWS Fargate](https://000096.awsfcaj.com/) |
| 3 | **Continuous auditing and limiting of Security Groups with AWS Firewall Manager** <br> - Review network remote access controls for SSH and RDP protocols using Amazon EC2 Security Groups alongside AWS Config, AWS Organizations, AWS Resource Access Manager, and AWS Firewall Manager. <br> - Configure AWS Firewall Manager security group policies to continuously audit and restrict overly permissive security group rules across organizational accounts. | 04/11/2026 | 04/11/2026 | - [Module 8 - 3: Continuous Audit and Limit Security Groups with AWS Firewall Manager](https://000097.awsfcaj.com/) |
| 4 | **Proactive OS patching with EC2 Image Builder and Systems Manager** <br> - Deploy base and application infrastructure using CloudFormation templates including a VPC, NAT Gateway, Application Load Balancer, Launch Template, and Auto Scaling Group, then configure an EC2 Image Builder pipeline to build patched Amazon Linux 2023 AMIs. <br> - Orchestrate the blue-green patching workflow with an AWS Systems Manager Automation Document to roll out updated AMIs to the Auto Scaling Group without downtime before cleaning up resources. | 05/11/2026 | 05/11/2026 | - [Module 8 - 4: Proactive Patching with EC2 Image Builder and Systems Manager](https://000099.awsfcaj.com/) |
| 5 | **Automating backup and recovery validation with AWS Backup** <br> - Review AWS Backup for centralizing data protection across EBS volumes, RDS databases, DynamoDB tables, and EFS file systems, alongside the automated recovery workflow combining AWS Backup, Amazon SNS, and AWS Lambda. <br> - Practice preparing an S3 bucket and infrastructure, creating a backup plan, configuring SNS job notifications, testing restore operations, and cleaning up resources. | 06/11/2026 | 06/11/2026 | - [Module 8 - 5: Deploy AWS Backup to the System](https://000013.awsfcaj.com/) <br> - [Video: Deploy AWS Backup to the System](http://www.youtube.com/watch?v=7r_-MnOO64s) |
| 6 | **Configuring private inter-VPC networking with VPC Peering** <br> - Deploy base network resources using CloudFormation, create security groups and EC2 instances, configure stateless Network ACL rules, and establish a non-transitive VPC Peering connection over the AWS backbone network. <br> - Update route tables for private IP routing, enable Cross-Peer DNS resolution between peered VPCs, verify connectivity, and clean up resources. | 07/11/2026 | 07/11/2026 | - [Module 8 - 6: Setting up VPC Peering](https://000019.awsfcaj.com/) |

### Week 8 Achievements:

- Compare stateless Network ACLs against stateful Security Groups, non-transitive VPC Peering links, and automated versus manual secret rotation.
- Automate AMI patching pipelines, schedule cross-service backups with SNS alerts, and establish private cross-peer DNS resolution across VPCs.