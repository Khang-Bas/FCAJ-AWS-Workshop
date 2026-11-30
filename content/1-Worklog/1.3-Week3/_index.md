---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Review monitoring with Amazon CloudWatch, hybrid DNS with Route 53 Resolver, AWS CLI operations, and NoSQL storage with Amazon DynamoDB.
- Practice managing IAM, VPC, EC2, S3, and SNS from the command line and building Python scripts with the AWS SDK Boto3.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Monitoring and logging with Amazon CloudWatch** <br> - Review how Amazon CloudWatch collects metrics and logs from AWS resources and applications. Deploy three Amazon Linux 2023 EC2 instances with the CloudWatch agent and a least-privilege IAM role using CloudFormation, then inspect metrics using search expressions, math expressions, and dynamic labels. <br> - Explore CloudWatch log groups and log streams, run queries with CloudWatch Logs Insights, and convert error lines into custom metrics through metric filters. Set up an alarm with Amazon SNS for email alerts on error spikes, combine views on a dashboard, and clean up resources afterward. | 28/09/2026 | 28/09/2026 | - [Module 3 - 1: Amazon CloudWatch Workshop](https://000008.awsfcaj.com/) |
| 2 | **Hybrid DNS with Amazon Route 53 Resolver** <br> - Review Amazon Route 53 capabilities including public domain registration, private DNS zones, and recursive lookups. See how to integrate an existing on-premise DNS system with AWS to build a hybrid DNS setup. <br> - Study the three core Route 53 Resolver components for hybrid resolution: Inbound Endpoints to receive queries from on-premise to AWS, Outbound Endpoints to send queries from AWS to on-premise, and Resolver Rules to forward specific domain queries. | 29/09/2026 | 29/09/2026 | - [Module 3 - 2: Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| 3 | **Configuring Route 53 Resolver endpoints and rules** <br> - Create a Route 53 Outbound Endpoint across two private subnets in different AZs so AWS provisions ENIs to forward DNS queries out of the VPC. Add a Forward Resolver Rule for the simulated on-premise domain and point the target IPs to the AWS Managed Microsoft AD DNS servers. <br> - Set up a Route 53 Inbound Endpoint in two private subnets to accept incoming DNS queries from on-premise systems for AWS Private Hosted Zones. Review how EC2 instances use the default VPC+2 resolver address to route queries across both environments. | 30/09/2026 | 30/09/2026 | - [Module 3 - 3: Setup Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/5-setuphyriddns/) <br> - [Video: Create Route 53 Outbound Endpoint](https://www.youtube.com/watch?v=YRNb7bJFtQU) <br> - [Video: Create Route 53 Resolver Rules](https://www.youtube.com/watch?v=3KwnJsVivOs) <br> - [Video: Create Route 53 Inbound Endpoints](https://www.youtube.com/watch?v=tUi1AYFsdbo) |
| 4 | **Managing AWS S3 and SNS using the AWS CLI** <br> - Review AWS CLI setup using aws configure to manage credentials, default regions, named profiles, and output formats like json, text, and table. Practice managing S3 buckets and objects with commands such as mb, ls, cp, rm, and rb. <br> - Use AWS CLI to manage notifications with Amazon SNS by creating a topic, subscribing an email endpoint, confirming the subscription, and publishing a test message to verify delivery. | 01/10/2026 | 01/10/2026 | - [Module 3 - 4: Getting Started with the AWS CLI](https://000011.awsfcaj.com/) <br> - [Module 3 - 5: AWS CLI with Amazon S3](https://000011.awsfcaj.com/5-s3/) <br> - [Module 3 - 6: AWS CLI with Amazon SNS](https://000011.awsfcaj.com/6-sns/) |
| 5 | **Managing IAM, VPC networking, and EC2 with AWS CLI** <br> - Practice managing IAM and VPC networking from the command line by creating an IAM group and user, adding the user to the group, generating and deleting access keys, and building a VPC with subnets, an Internet Gateway, and route tables. <br> - Launch and manage an EC2 instance via AWS CLI by creating a key pair, setting file permissions, configuring a security group for SSH access, running an Amazon Linux 2023 instance, connecting over SSH, and terminating it afterward. | 02/10/2026 | 02/10/2026 | - [Module 3 - 7: AWS CLI with IAM](https://000011.awsfcaj.com/7-iam/) <br> - [Module 3 - 8: AWS CLI with Networking](https://000011.awsfcaj.com/8-network/) <br> - [Module 3 - 9: Create EC2 using AWS CLI](https://000011.awsfcaj.com/9-ec2/) |
| 6 | **Working with Amazon DynamoDB and AWS SDK for Python** <br> - Review Amazon DynamoDB core concepts including tables, items, attributes, primary keys, secondary indexes, read consistency, and capacity modes. Practice creating tables, running CRUD operations, and querying Global Secondary Indexes via the Console and CloudShell. <br> - Set up Python with Boto3 and Botocore to interact with AWS services programmatically. Compare low-level Boto3 Clients against high-level object-oriented Resources, and practice creating, querying, scanning, updating, and deleting DynamoDB items in Python before cleaning up resources. | 03/10/2026 | 03/10/2026 | - [Module 3 - 10: Work with Amazon DynamoDB](https://000060.awsfcaj.com/) <br> - [Module 3 - 11: Begin with AWS SDK](https://000060.awsfcaj.com/3-gettingstartedwithawssdk/) |

### Week 3 Achievements:

### Week 3 Achievements:

- **Monitoring and logging with CloudWatch:**
  - Collected EC2 metrics and logs via CloudWatch Agent, queried them with Logs Insights, and built dashboards.
  - Turned log errors into custom metrics using metric filters and set up SNS email alerts.
- **Hybrid DNS with Route 53 Resolver:**
  - Set up Inbound and Outbound Endpoints across private subnets for two-way DNS resolution.
  - Configured Forward Resolver Rules pointing to AWS Managed Microsoft AD DNS servers.
- **Resource management with AWS CLI:**
  - Configured CLI profiles to manage S3 buckets and send email notifications via SNS.
  - Provisioned IAM users, VPC networks, and EC2 instances from the command line before cleaning up.
- **DynamoDB and Python SDK (Boto3):**
  - Built DynamoDB tables and Global Secondary Indexes, running CRUD operations via Console and CloudShell.
  - Used Boto3 Clients and Resources in Python to query, update, and delete DynamoDB items.