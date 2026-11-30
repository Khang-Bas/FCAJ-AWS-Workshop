---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Look into VM Import/Export, AWS DMS database migration, Lambda cost automation, and Grafana monitoring.
- Explore Kiro Spec-Driven Development workflows and resource organization with AWS Tags and Resource Groups.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **VM Import/Export and AWS compute services** <br> - Study VM Import/Export for moving virtual machine images between on-premises environments and Amazon EC2 using Amazon S3 buckets for migration, backup, and disaster recovery with no extra service fees. <br> - Review core AWS compute and storage options from the lecture video including Amazon EC2 with EBS, Amazon Lightsail for lightweight workloads, shared network storage with EFS and FSx, and AWS Application Migration Service. | 12/10/2026 | 12/10/2026 | - [Module 5 - 1: VM Import/Export](https://000014.awsfcaj.com/) <br> - [Video: Compute VM on AWS](https://www.youtube.com/watch?v=-t5h4N6vfBs) |
| 2 | **Database schema conversion and migration with AWS DMS** <br> - Review heterogeneous database migration using AWS Schema Conversion Tool and the in-console Convert and Migrate feature to convert schemas, views, stored procedures, and functions while flagging objects that need manual edits. <br> - Study AWS Database Migration Service for moving data from on-premises, EC2, or RDS sources to relational or non-relational targets with minimal downtime, and explore AWS DMS Serverless for automated capacity scaling during full load and CDC replication. | 13/10/2026 | 13/10/2026 | - [Module 5 - 2: Database Schema Conversion & Migration](https://000043.awsfcaj.com/) <br> - [Module 5 - 3: AWS DMS Serverless Replication](https://000043.awsfcaj.com/4-serverless/) |
| 3 | **Optimizing EC2 costs with AWS Lambda automation** <br> - Set up a VPC, security group, EC2 instance, and Slack incoming webhook, then tag the instance with environment_auto and create an IAM execution role for Lambda. <br> - Write Python Lambda functions to automatically stop and start tagged EC2 instances, compare rate-based test schedules against production cron schedules, verify execution results, and clean up resources. | 14/10/2026 | 14/10/2026 | - [Module 5 - 4: Optimize EC2 Cost with Lambda](https://000022.awsfcaj.com/) <br> - [Module 5 - 5: Create Tag for Instance](https://000022.awsfcaj.com/3-createtagforinstance/) <br> - [Module 5 - 6: Create Role for Lambda](https://000022.awsfcaj.com/4-createroleforlambda/) <br> - [Module 5 - 7: Create Lambda Function](https://000022.awsfcaj.com/5-createlambdafunction/) |
| 4 | **Monitoring AWS resources with Grafana** <br> - Explore Grafana as an open-source visualization and analytics tool for querying time-series databases like Prometheus, InfluxDB, MySQL, and PostgreSQL on customizable dashboards. <br> - Review core features including dynamic dashboards with template variables, ad-hoc metric and log exploration with Loki, mixed data sources on a single graph, event annotations, and visual alert rules. | 15/10/2026 | 15/10/2026 | - [Module 5 - 8: Getting Started with Grafana Basic](https://000029.awsfcaj.com/) |
| 5 | **Applying Kiro Spec-Driven Development** <br> - Study Kiro Spec-Driven Development where technical specifications act as the single source of truth and binding contract across product, development, and QA teams to prevent documentation drift. <br> - Follow the spec-first workflow by defining feature scope, detailing inputs, outputs, rules, and error states, reviewing specs before coding, writing tests from specs, and updating specs prior to code changes. | 16/10/2026 | 16/10/2026 | - [Module 5 - 9: Kiro Spec Driven Development](https://000036.awsfcaj.com/) |
| 6 | **Organizing AWS resources with Tags and Resource Groups** <br> - Review AWS resource tags as key-value metadata pairs supporting up to 50 user-applied tags per resource to categorize infrastructure by purpose, owner, or environment. <br> - Practice using AWS Resource Groups to group and manage multiple resources within the same region through tag-based queries and AWS CloudFormation stack-based queries. | 17/10/2026 | 17/10/2026 | - [Module 5 - 10: Manage Resources Using Tags and Resource Groups](https://000027.awsfcaj.com/) |

### Week 5 Achievements:

- **VM and database migration:**
  - Reviewed VM Import/Export via S3 alongside core compute, shared storage, and MGN options.
  - Studied heterogeneous schema conversion with AWS SCT and low-downtime replication using AWS DMS and DMS Serverless.
- **EC2 cost automation and Grafana monitoring:**
  - Wrote Python Lambda functions with IAM roles, tags, and rate/cron schedules to auto stop/start EC2 instances and notify Slack.
  - Explored Grafana dynamic dashboards, alert rules, and ad-hoc log queries with Loki across multiple data sources.
- **Spec-Driven Development with Kiro:**
  - Learned how Kiro SDD uses technical specs as a shared contract across teams to prevent documentation drift.
  - Practiced the spec-first workflow by defining scope, rules, and error states before writing code and tests.
- **Resource management with Tags and Resource Groups:**
  - Used key-value tags to categorize AWS infrastructure by purpose, owner, and environment.
  - Grouped and managed regional resources using tag-based and CloudFormation stack-based queries in Resource Groups.