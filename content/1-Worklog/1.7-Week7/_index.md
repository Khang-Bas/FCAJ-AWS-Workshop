---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Explore centralized identity management with IAM Identity Center, IAM Permission Boundaries, conditional IAM roles, and AWS Security Hub.
- Practice securing private S3 connectivity via VPC Endpoints and filtering web traffic with AWS Web Application Firewall.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Centralized identity management with AWS IAM Identity Center** <br> - Review AWS IAM Identity Center for managing employee access across multiple AWS accounts under AWS Organizations using Organizational Units, least privilege, and Zero Trust principles. <br> - Explore configuring AWS CLI access with manual credential refresh, setting up time-based access control, attaching customer managed policies, using Identity Store APIs, and cleaning up resources. | 26/10/2026 | 26/10/2026 | - [Module 7 - 1: Using AWS IAM Identity Center for Robust Identity Management](https://000012.awsfcaj.com/) |
| 2 | **Limiting user rights with IAM Permission Boundaries** <br> - Study how IAM Permission Boundaries define the maximum permissions an identity-based policy can grant to an IAM user or group, ensuring effective permissions only include actions allowed by both policies to prevent privilege escalation. <br> - Practice creating a restriction policy, assigning it as a permission boundary to a limited IAM user, testing service access boundaries, and cleaning up resources. | 27/10/2026 | 27/10/2026 | - [Module 7 - 2: Limitation of User Rights with IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 3 | **Configuring IAM Roles with IP and time conditions** <br> - Review IAM request authentication, the assume role workflow, and the least privilege principle, then create IAM groups and users with dedicated admin permissions for EC2 and RDS services. <br> - Set up an administrative IAM role, configure role switching, and enforce policy conditions to restrict role assumption by IP address and time window before cleaning up resources. | 28/10/2026 | 28/10/2026 | - [Module 7 - 3: IAM Role & Condition](https://000044.awsfcaj.com/) |
| 4 | **Centralized security posture management with AWS Security Hub** <br> - Review AWS Security Hub for aggregating and prioritizing security alerts and findings from services like Amazon GuardDuty, Amazon Inspector, Amazon Macie, and AWS partner solutions onto a unified dashboard. <br> - Explore security standards, enable Security Hub, evaluate security scores across automated compliance checks, and clean up resources afterward. | 29/10/2026 | 29/10/2026 | - [Module 7 - 4: Getting Started with AWS Security Hub](https://000018.awsfcaj.com/) |
| 5 | **Secure hybrid access to Amazon S3 using VPC Endpoints** <br> - Explore AWS PrivateLink for private S3 connectivity without public internet routing by creating and testing a free Gateway Endpoint via prefix-list routes inside a private VPC. <br> - Configure an Interface Endpoint with private ENI IP addresses for hybrid access from a simulated on-premises VPC over VPC peering, set up Route 53 Resolver DNS simulation, apply VPC endpoint policies, and clean up resources. | 30/10/2026 | 30/10/2026 | - [Module 7 - 5: Secure Hybrid Access to S3 using VPC Endpoints](https://000111.awsfcaj.com/) |
| 6 | **Protecting web applications with AWS Web Application Firewall** <br> - Review AWS Web Application Firewall concepts and prepare the lab environment by creating an S3 bucket and deploying a sample web application. <br> - Configure Web ACLs with AWS managed rules, create custom and advanced custom rules, test rule behavior against incoming traffic, enable request logging, and clean up resources. | 31/10/2026 | 31/10/2026 | - [Module 7 - 6: AWS Web Application Firewall](https://000026.awsfcaj.com/) |

### Week 7 Achievements:

- **Identity Center and Permission Boundaries:**
  - Reviewed multi-account access with IAM Identity Center, including CLI setup, time-based controls, and Identity Store APIs.
  - Applied IAM Permission Boundaries to cap effective user permissions and prevent privilege escalation.
- **Conditional IAM roles and Security Hub:**
  - Set up IAM role switching restricted by IP address and time window conditions.
  - Enabled AWS Security Hub to aggregate alerts from GuardDuty, Inspector, and Macie and check compliance scores.
- **Private S3 connectivity with VPC Endpoints:**
  - Set up a Gateway Endpoint for private VPC access and an Interface Endpoint for hybrid S3 access over VPC peering.
  - Tested Route 53 Resolver DNS routing and applied VPC endpoint policies before tearing down the lab.
- **Traffic filtering with AWS WAF:**
  - Protected a sample web app using AWS WAF Web ACLs with managed, custom, and advanced rules.
  - Verified rule actions against incoming requests, turned on logging, and cleaned up all resources.