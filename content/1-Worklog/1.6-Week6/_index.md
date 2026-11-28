---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Examine tag-based IAM access control, fleet management with AWS Systems Manager, Infrastructure as Code with CloudFormation and CDK, and VPC Flow Logs.
- Practice writing conditional IAM policies, connecting to private instances via Session Manager, and deploying stacks from AWS CloudShell.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Managing EC2 resource tag access with AWS IAM** <br> - Apply the IAM least privilege principle by creating an AdminGroup, a tagged AdminUser with MFA, and five custom JSON policies with conditions restricting EC2 actions to us-east-1, us-west-1, and the Alpha team tag. <br> - Build the ec2-admin-team-alpha role, attach the custom policies, and update its trust policy so AdminUser can assume the role via STS before testing permissions and cleaning up resources. | 19/10/2026 | 19/10/2026 | - [Module 6 - 1: Managing EC2 Resource Tag Access with AWS IAM](https://000028.awsfcaj.com/) <br> - [Video: Create IAM User](http://www.youtube.com/watch?v=vkBJ0Cxc6Nw) <br> - [Video: Create IAM Policy](http://www.youtube.com/watch?v=XXjEpIRWJBk) <br> - [Video: Create IAM Role](http://www.youtube.com/watch?v=pJWANviu8QM) |
| 2 | **Patch management and fleet operations with AWS Systems Manager** <br> - Review AWS Systems Manager for centralizing operational data, tracking API activity, inventory, and compliance across logical resource groups. <br> - Use Patch Manager to automate operating system and application updates across EC2 fleets, edge devices, and on-premises Windows or Linux servers. | 20/10/2026 | 20/10/2026 | - [Module 6 - 2: Manage Patches and Run Commands with AWS Systems Manager](https://000031.awsfcaj.com/) |
| 3 | **Secure server access with AWS Systems Manager Session Manager** <br> - Explore Session Manager within AWS Systems Manager for connecting to public and private instances inside a VPC without opening inbound SSH ports, running Bastion Hosts, or managing SSH keys. <br> - Practice establishing managed sessions to enforce corporate access policies, maintain audit logs, and simplify cross-platform administration. | 21/10/2026 | 21/10/2026 | - [Module 6 - 3: Working with Amazon Systems Manager - Session Manager](https://000058.awsfcaj.com/) |
| 4 | **Infrastructure as Code with AWS CloudFormation and CloudShell** <br> - Study AWS CloudFormation for modeling and provisioning cloud resources automatically across regions and accounts using code templates with no extra service charges. <br> - Use AWS CloudShell as a free browser-based shell pre-configured with the AWS CLI that inherits active IAM user permissions without requiring EC2 boot time or VPC setup. | 22/10/2026 | 22/10/2026 | - [Module 6 - 4: AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | **Defining cloud infrastructure with AWS Cloud Development Kit** <br> - Review how CloudFormation deploys resource stacks from JSON or YAML files to simplify version control, updates, and full stack deletion. <br> - Explore AWS CDK operating on top of CloudFormation so developers can define cloud architectures using familiar programming languages like TypeScript, JavaScript, Python, Java, and C#. | 23/10/2026 | 23/10/2026 | - [Module 6 - 5: CDK Basic](https://000038.awsfcaj.com/) |
| 6 | **Monitoring VPC network traffic with VPC Flow Logs** <br> - Configure VPC Flow Logs to capture IP traffic metadata moving to and from network interfaces in a VPC and publish stream logs to Amazon CloudWatch Logs or Amazon S3. <br> - Analyze flow log records to troubleshoot overly restrictive security group rules, verify traffic direction, and monitor EC2 traffic without adding network latency. | 24/10/2026 | 24/10/2026 | - [Module 6 - 6: Monitor Network Infrastructure](https://000074.awsfcaj.com/) |

### Week 6 Achievements:

- Contrast SSH bastion access with Session Manager, declarative CloudFormation templates with AWS CDK code, and CloudWatch versus S3 destinations for VPC Flow Logs.
- Configure tag-restricted IAM roles, automate server patching with Systems Manager, and inspect network traffic flows without impacting latency.