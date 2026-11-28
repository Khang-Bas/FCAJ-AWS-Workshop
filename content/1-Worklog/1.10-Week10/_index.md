---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Examine NoSQL data modeling in Amazon DynamoDB, monolith migration via AWS CodeStar, and serverless architectures using Lambda, S3, and API Gateway.
- Construct infrastructure-as-code deployments with AWS SAM and secure serverless web applications with Amazon Cognito authentication.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Mastering NoSQL modeling and architectures in Amazon DynamoDB Immersion Day** <br> - Practice core DynamoDB operations via CLI and console including queries, scans, transactions, Global Secondary Indexes, Point-In-Time Recovery backups, and relational migration from MySQL using AWS DMS. <br> - Explore advanced NoSQL design patterns such as GSI write sharding, key overloading, sparse indexes, composite keys, adjacency lists, Global Tables, Change Data Capture with DynamoDB and Kinesis Streams, and zero-ETL integration with OpenSearch and Amazon Bedrock. | 16/11/2026 | 16/11/2026 | - [Module 10 - 1: Amazon DynamoDB Immersion Day](https://000039.awsfcaj.com/) |
| 2 | **Automating monolith migration and Windows service deployment with AWS CodeStar and CodeDeploy** <br> - Set up an AWS CodeStar project and connect Eclipse IDE to AWS CodeCommit to migrate a Java Spring monolith application onto Amazon Elastic Beanstalk with an automated CI/CD release pipeline and troubleshoot deployment errors. <br> - Launch a Windows EC2 instance, configure an S3 deployment bucket and CodeDeploy deployment group to automate Windows Service releases, and monitor the service through Eclipse IDE and Elastic Beanstalk. | 17/11/2026 | 17/11/2026 | - [Module 10 - 2: Configure app auto-release](https://000051.awsfcaj.com/) |
| 3 | **Building serverless workflows with AWS Lambda, Amazon S3, and DynamoDB** <br> - Review serverless application architecture on AWS, create an S3 bucket with IAM access policies, and build an AWS Lambda function triggered by S3 events for automated image processing and optimization. <br> - Create an Amazon DynamoDB table, develop a Lambda function to write and store records in DynamoDB, verify end-to-end execution, and clean up resources. | 18/11/2026 | 18/11/2026 | - [Module 10 - 3: Serverless - Interaction between Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| 4 | **Building a serverless web application with React, API Gateway, Lambda, and DynamoDB** <br> - Deploy a React front-end application, create an Amazon DynamoDB table, and build AWS Lambda functions for writing, listing, and deleting records. <br> - Configure Amazon API Gateway methods with CORS enabled, validate endpoints using Postman and the front-end interface, and clean up resources. | 19/11/2026 | 19/11/2026 | - [Module 10 - 4: Serverless - Build Frontend to call API Gateway](https://000079.awsfcaj.com/) |
| 5 | **Deploying serverless applications with AWS SAM** <br> - Explore the AWS Serverless Application Model framework for defining functions, APIs, and databases in YAML templates that transform into AWS CloudFormation stacks during deployment. <br> - Deploy the front-end application, DynamoDB table, Lambda functions for listing, writing, deleting, and resizing images, and API Gateway CRUD endpoints using SAM, then validate with Postman and clean up resources. | 20/11/2026 | 20/11/2026 | - [Module 10 - 5: Serverless - Deploying applications with SAM](https://000080.awsfcaj.com/) |
| 6 | **Securing serverless web applications with Amazon Cognito** <br> - Review Amazon Cognito User Pools for user registration, sign-in, and token issuance alongside Identity Pools for exchanging user tokens into temporary AWS credentials. <br> - Create a Cognito User Pool, configure API Gateway and Lambda integration with authentication protection, validate user login flows on the front-end application, and clean up resources. | 21/11/2026 | 21/11/2026 | - [Module 10 - 6: Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/) |

### Week 10 Achievements:

- Contrast NoSQL secondary index strategies, console-driven serverless setup versus YAML templates in AWS SAM, and Cognito User Pools versus Identity Pools.
- Integrate DynamoDB storage, Lambda compute, API Gateway endpoints, and Cognito user authentication into an end-to-end serverless web application.