---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Review managed relational databases with Amazon RDS, shared storage with EFS and FSx, and Amazon Lightsail.
- Practice connecting EC2 to RDS, managing Lightsail instances and containers, and scaling apps with Auto Scaling Groups.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Managed relational databases with Amazon RDS** <br> - Review Amazon RDS as a managed relational database service for OLTP workloads supporting MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Aurora. Note storage types like General Purpose SSD and Provisioned IOPS, Multi-AZ for failover, Read Replicas for read scaling, and VPC and KMS security. <br> - Walk through the setup flow including VPC, security groups, and a database subnet group before creating an RDS instance. Review automated backups, manual snapshots, and cleanup steps. | 21/09/2026 | 21/09/2026 | - [Module 2 - 1: Get Started with Amazon RDS](https://000005.awsfcaj.com/) |
| 2 | **Provisioning RDS, launching EC2, and deploying the app** <br> - Create a Multi-AZ MySQL RDS instance with full configuration, gp3 storage, and private VPC access. Check the endpoint, logs, events, and maintenance settings, then launch an Amazon Linux 2023 EC2 instance in a public subnet and connect over SSH. <br> - Install Git and the MariaDB client on EC2 to reach the RDS endpoint, build the user table, and insert sample data. Clone the Node.js app, set database details in the env file, run it with PM2, and verify access on port 5000. | 22/09/2026 | 22/09/2026 | - [Module 2 - 2: Create RDS database instance](https://000005.awsfcaj.com/3-create-rds/) <br> - [Module 2 - 3: Launch EC2 instance](https://000005.awsfcaj.com/4-create-ec2/) <br> - [Module 2 - 4: Application deployment](https://000005.awsfcaj.com/5-deploy-app/) |
| 3 | **EC2 Auto Scaling, shared storage, MGN, and Lightsail** <br> - Review how EC2 Auto Scaling works with an Application Load Balancer while mixing Savings Plans, On-Demand, and Spot instances. Compare shared storage options like Amazon EFS for Linux and Amazon FSx with deduplication for Windows and Linux, plus AWS MGN for server migration. <br> - Learn how Amazon Lightsail bundles compute, storage, and transfer at a fixed monthly cost with VPC peering to EC2. Create a Lightsail managed MySQL database with daily backups and private regional access for WordPress. | 23/09/2026 | 23/09/2026 | - [Module 2 - 5: Amazon Lightsail Workshop](https://000045.awsfcaj.com/) <br> - [Module 2 - 6: Create a Lightsail Database](https://000045.awsfcaj.com/1-create-database/) <br> - [Video: EC2 Auto Scaling, EFS/FSx, Lightsail & MGN](https://www.youtube.com/watch?v=hFVYG8WqfU0) |
| 4 | **Securing, scaling, monitoring, and cleaning up Lightsail** <br> - Restrict Lightsail firewall rules so SSH only works through the browser SSH client instead of any IP address. Practice moving to a larger plan by launching a new instance from a snapshot, switching the static IP over, checking firewall rules, and deleting the old instance. <br> - Set up CPU utilization alarms to get early warnings before burst capacity runs low. Clean up all instances, databases, snapshots, and unused static IPs through the Console or CloudShell CLI. | 24/09/2026 | 24/09/2026 | - [Module 2 - 7: Secure the Applications](https://000045.awsfcaj.com/4-secure-the-applications/) <br> - [Module 2 - 8: Migrate to a Larger Instance](https://000045.awsfcaj.com/6-migrate-to-larger-instance/) <br> - [Module 2 - 9: Create Alarms](https://000045.awsfcaj.com/7-create-alarms/) <br> - [Module 2 - 10: Clean Up Lightsail Resources](https://000045.awsfcaj.com/8-clean-up/) |
| 5 | **Amazon Lightsail Containers and public image deployment** <br> - Review Amazon Lightsail Containers for running Docker containers behind a managed load balancer and HTTPS domain at a fixed monthly price. Create a container service by picking the node power and scale to balance cost and availability. <br> - Set up the first deployment using the official nginx image from Docker Hub, open HTTP port 80, and configure the public endpoint with a root health check. Test the live HTTPS URL in a browser and via CloudShell. | 25/09/2026 | 25/09/2026 | - [Module 2 - 11: Amazon Lightsail Containers Overview](https://000046.awsfcaj.com/) <br> - [Module 2 - 12: Create a Container Service](https://000046.awsfcaj.com/1-create-container-service/) <br> - [Module 2 - 13: Deploy a Public Image](https://000046.awsfcaj.com/2-deploy-public-image/) |
| 6 | **Deploying apps with EC2 Auto Scaling Group** <br> - Set up the network, EC2 web server, and RDS database, then build a Launch Template and an Elastic Load Balancer with a Target Group to spread traffic across instances. <br> - Create an Auto Scaling Group to replace unhealthy instances automatically and adjust capacity based on load. Test manual, scheduled, dynamic, and predictive scaling policies, then clean up all resources. | 26/09/2026 | 26/09/2026 | - [Module 2 - 14: Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |

### Week 2 Achievements:

- **Managed databases and EC2 app deployment:**
  - Provisioned a private Multi-AZ MySQL RDS instance and reviewed Read Replicas, backups, and KMS security.
  - Connected an EC2 instance to RDS, initialized sample data, and ran a Node.js app with PM2.
- **Shared storage, migration, and Lightsail operations:**
  - Reviewed EFS, FSx, and AWS MGN, then set up a managed MySQL database in Amazon Lightsail.
  - Tightened Lightsail SSH firewall rules, upgraded an instance via snapshot and static IP switch, set up CPU alarms, and cleaned up resources.
- **Container hosting with Lightsail Containers:**
  - Created a Lightsail container service configured with node power, scale, and a managed HTTPS endpoint.
  - Deployed an nginx image from Docker Hub on port 80 with a health check and verified it via browser and CloudShell.
- **Scaling and high availability with Auto Scaling Groups:**
  - Built a Launch Template, Elastic Load Balancer, Target Group, and Auto Scaling Group for an EC2-RDS web app.
  - Tested auto-healing along with manual, scheduled, dynamic, and predictive scaling policies before tearing down the lab.