---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Study event-driven messaging with Amazon SNS and SQS, container orchestration with Docker and Amazon ECS, and hybrid storage with AWS Storage Gateway.
- Build automated CI/CD release pipelines for ECS and EC2 using GitLab CI, GitHub Actions, CodeBuild, and CodePipeline.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Building an event-driven architecture with Amazon SNS and SQS** <br> - Deploy a serverless ordering application using Amazon S3, AWS Lambda Function URLs, Amazon SNS topics, and Amazon SQS queues to decouple producers from consumers via the fan-out pattern. <br> - Configure SNS subscription filter policies and advanced filtering rules to route VIP orders to dedicated queues, isolate failed messages with a Dead-Letter Queue, and clean up resources. | 09/11/2026 | 09/11/2026 | - [Module 9 - 1: Building an Event-driven Architecture with SNS and SQS](https://000077.awsfcaj.com/) |
| 2 | **Deploying containerized applications with Docker on AWS** <br> - Test the application locally, then prepare a VPC, security groups, IAM roles for ECR access, and a private Amazon RDS database instance. <br> - Configure an Amazon EC2 instance, deploy containers using both standalone Docker images and Docker Compose, push images to Amazon ECR and Docker Hub, and clean up resources. | 10/11/2026 | 10/11/2026 | - [Module 9 - 2: Deploy Application on Docker](https://000015.awsfcaj.com/) |
| 3 | **Deploying containerized applications on Amazon Elastic Container Service** <br> - Configure network infrastructure with NAT Gateways and route tables, push container images to Amazon ECR and Docker Hub, register a namespace in AWS Cloud Map, and create an Amazon ECS cluster. <br> - Define backend and frontend task definitions, configure an Application Load Balancer with target groups, deploy ECS services with rolling updates and service scaling, verify the application, and clean up resources. | 11/11/2026 | 11/11/2026 | - [Module 9 - 3: Deploy applications on Amazon Elastic Container Service](https://000016.awsfcaj.com/) |
| 4 | **Automating CI/CD pipelines and monitoring for Amazon ECS** <br> - Configure automated deployment pipelines for Amazon ECS containers across GitLab CI with self-hosted runners, GitHub Actions, and AWS CodeBuild for frontend and backend services. <br> - Monitor container metrics using CloudWatch Container Insights, route application logs to Amazon S3 with FireLens, and clean up all ECS, ECR, RDS, ALB, and VPC resources. | 12/11/2026 | 12/11/2026 | - [Module 9 - 4: Deploying CI/CD with ECS Container](https://000017.awsfcaj.com/) |
| 5 | **Automating EC2 application deployments with AWS CodePipeline** <br> - Prepare the base infrastructure, encrypted S3 artifact bucket with AWS KMS, Git connections, IAM service roles, EC2 instance profile, and Linux EC2 instances running the CodeDeploy Agent. <br> - Set up an end-to-end CI/CD release pipeline integrating AWS CodeCommit, AWS CodeBuild, AWS CodeDeploy, and CloudWatch Events to build, test, and deploy a Node.js application before troubleshooting and cleaning up resources. | 13/11/2026 | 13/11/2026 | - [Module 9 - 5: Deploy applications to EC2 with AWS CodePipeline](https://000023.awsfcaj.com/) |
| 6 | **Hybrid cloud storage integration with AWS Storage Gateway** <br> - Create an Amazon S3 bucket and launch an Amazon EC2 gateway host configured with security group ports and a 150 GB EBS cache disk to activate an S3 File Gateway. <br> - Configure SMB guest access settings, create file shares backed by S3, mount the shared drive on an on-premises machine, and clean up resources. | 14/11/2026 | 14/11/2026 | - [Module 9 - 6: Using AWS Storage Gateway](https://000024.awsfcaj.com/) <br> - [Video: Create EC2 for Storage Gateway](http://www.youtube.com/watch?v=xVrhpe8OpVU) <br> - [Video: Create Storage Gateway](http://www.youtube.com/watch?v=Je2jPk7HhLQ) |

### Week 9 Achievements:

- Differentiate SNS fan-out filtering with dead-letter queues, standalone Docker versus ECS service scaling, and multi-tool CI/CD workflows.
- Deliver containerized workloads on ECS, automated EC2 deployments via CodePipeline, and S3-backed file shares through Storage Gateway.