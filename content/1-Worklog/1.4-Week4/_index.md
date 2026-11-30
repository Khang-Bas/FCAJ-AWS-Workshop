---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Review in-memory caching with Amazon ElastiCache for Redis, Transit Gateway networking, global content delivery with Amazon CloudFront, and Amazon WorkSpaces.
- Practice interacting with Redis using Python Boto3, configuring CloudFront origins, failover, security headers, and Lambda@Edge functions, and aligning team roles for the project.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **In-memory caching with Amazon ElastiCache for Redis and Python SDK** <br> - Review Amazon ElastiCache for Redis setup including subnet groups, access control, user groups for Redis 6.0 onward, and cluster mode disabled versus cluster mode enabled configurations. <br> - Use the AWS SDK for Python Boto3 to connect to ElastiCache nodes and run operations such as setting and getting strings and hashes, publishing and subscribing to Pub/Sub channels, reading and writing streams, and cleaning up clusters. | 05/10/2026 | 05/10/2026 | - [Module 4 - 1: Amazon ElastiCache - Redis](https://000061.awsfcaj.com/) <br> - [Module 4 - 2: Using AWS SDK with ElastiCache](https://000061.awsfcaj.com/4-sdkelasticache/) |
| 2 | **AWS Transit Gateway and advanced VPC networking** <br> - Review AWS global infrastructure including Regions, Availability Zones, and Edge Locations alongside core VPC components such as subnets, route tables, ENIs, Elastic IPs, Internet Gateways, NAT Gateways, Security Groups, NACLs, and VPC Endpoints. <br> - Compare VPC Peering with AWS Transit Gateway hub-and-spoke routing across Non-Prod, Production, Shared Services, and on-premises networks using route tables, blackhole routes, Site-to-Site VPN, Direct Connect, and Layer 4 Network Load Balancers. | 06/10/2026 | 06/10/2026 | - [Module 4 - 3: AWS Transit Gateway and Advanced Networking](https://000092.awsfcaj.com/) |
| 3 | **Static web hosting with CloudFront and S3 plus team project planning** <br> - Practice hosting static web content in an Amazon S3 bucket by creating the bucket, uploading index.html, and placing Amazon CloudFront in front to accelerate delivery and secure access before cleaning up resources. <br> - The team discussed and finalized the project topic for implementation, then researched and listed the tasks required for each role. | 07/10/2026 | 07/10/2026 | - [Module 4 - 4: CloudFront with S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 4 | **CloudFront distributions, cache invalidations, and custom error pages** <br> - Review Amazon CloudFront CDN architecture, edge locations, Origin Access Control for private S3 origins, and pricing models. Create a CloudFront distribution linked to an S3 bucket and set index.html as the default root object. <br> - Test cache invalidations by path to clear stale files from edge caches and check cache hit or miss headers in browser developer tools. Configure custom error responses for 403 Forbidden and 504 Gateway Timeout codes to serve a custom HTML error page. | 08/10/2026 | 08/10/2026 | - [Module 4 - 5: AWS CloudFront Workshop Overview](https://000130.awsfcaj.com/) <br> - [Module 4 - 6: Create CloudFront Distribution](https://000130.awsfcaj.com/3-create-cloudfront-distribution/) <br> - [Module 4 - 7: Test Distribution Invalidations](https://000130.awsfcaj.com/4-distribution-invalidations/) <br> - [Module 4 - 8: Error Page Custom Configuration](https://000130.awsfcaj.com/5-custom-error-page/) |
| 5 | **CloudFront origin groups, security headers, and cache behaviors** <br> - Configure high availability by creating a secondary S3 bucket in another region, updating its bucket policy for CloudFront access, and grouping primary and secondary origins to trigger automatic failover on 403 and 404 errors. <br> - Apply the managed SecurityHeadersPolicy to inject headers like HSTS, X-Frame-Options, and nosniff without modifying the origin. Create a dedicated cache behavior for the /serverless path using CachingDisabled and AllViewer policies. | 09/10/2026 | 09/10/2026 | - [Module 4 - 9: Create Origin Group](https://000130.awsfcaj.com/6-origin-group/) <br> - [Module 4 - 10: Response Headers](https://000130.awsfcaj.com/7-response-headers/) <br> - [Module 4 - 11: Creating Cache Behavior](https://000130.awsfcaj.com/8--cache-behavior/) |
| 6 | **Deploying Lambda@Edge functions and exploring Amazon WorkSpaces** <br> - Build a Node.js Lambda@Edge function in US East N. Virginia, update its IAM trust policy for edgelambda.amazonaws.com, test generating an HTML table from request headers, and publish a numbered version. Attach the function to the /serverless behavior on the origin request event and verify global edge replicas. <br> - Explore Amazon WorkSpaces for cloud-based Windows virtual desktops, covering environment setup, deploying WorkSpaces, connecting through a browser or WorkSpaces client, and cleaning up resources. | 10/10/2026 | 10/10/2026 | - [Module 4 - 12: Create Lambda@Edge Function](https://000130.awsfcaj.com/9-lambda@edge-function/) <br> - [Module 4 - 13: Deploy Lambda@Edge to CloudFront](https://000130.awsfcaj.com/10-deploy-lambda@edge-function/) <br> - [Module 4 - 14: Windows On AWS - Amazon WorkSpaces](https://000093.awsfcaj.com/) |

### Week 4 Achievements:

- **ElastiCache (Redis) and Transit Gateway networking:**
  - Reviewed Redis cluster modes and used Python Boto3 to run string, hash, Pub/Sub, and stream operations.
  - Compared VPC Peering with Transit Gateway hub-and-spoke routing, hybrid connections, and Network Load Balancers.
- **CloudFront delivery, failover, and security:**
  - Hosted static web content on S3 behind CloudFront with OAC, tested cache invalidations, and set up custom 403/504 error pages.
  - Built a multi-region Origin Group for automatic failover and applied managed security headers.
- **Edge computing with Lambda@Edge:**
  - Created a `/serverless` cache behavior and deployed a Node.js Lambda@Edge function from `us-east-1`.
  - Updated the IAM trust policy and verified edge replicas processing origin request headers.
- **Amazon WorkSpaces and team project planning:**
  - Deployed and connected to a Windows virtual desktop on Amazon WorkSpaces before cleaning up lab resources.
  - Finalized the team project topic and mapped out task responsibilities for each role.