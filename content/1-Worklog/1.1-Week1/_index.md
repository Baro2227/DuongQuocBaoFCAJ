---
title: "Week 1 Worklog"
date: 2026-10-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

- Get familiar with basic AWS services and operations (EC2, Lambda, RDS, Bedrock, Budgets, and pricing &amp; support plans).
- Get familiar with the working environment and culture of First Cloud AI Journey.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Learn AWS Free Tier &amp; pricing: Free vs Paid plan, Budgets, EC2 purchasing options <br> - Practice: 5 Explore AWS activities (EC2, Lambda, Budget, Bedrock, RDS) | 21/10/2026 | 21/10/2026 | <https://000001.awsstudygroup.com> <br> <https://000007.awsstudygroup.com> |
| 2 | - Learn AWS Support Plans &amp; support case types <br> - Learn Amazon S3 basics | 22/10/2026 | 22/10/2026 | <https://000009.awsstudygroup.com> <br> <https://000057.awsstudygroup.com> |
| 3 | - Learn Amazon VPC: subnets, routing, gateways, security, hybrid connectivity <br> - Practice: Build a custom VPC, launch EC2 in public/private subnets, SSH via jump host. | 23/10/2026 | 23/10/2026 | <https://000003.awsstudygroup.com> |

### Week 1 Achievements

- Understood how AWS pricing and cost management work:
  - Free plan vs Paid plan (credits, 6-month limit, spend limit)
  - EC2 purchasing options: On-Demand, Reserved Instances, Spot, Dedicated Hosts, Savings Plans
  - AWS Budgets types (Cost, Usage, RI, Savings Plans) and utilization vs coverage
  - Common "credit killers": NAT Gateway, public IPv4, RDS, forgotten EC2 instances
- Completed the 5 Explore AWS activities:
  - Launched and terminated an EC2 instance
  - Created, deployed, and tested a Lambda function (web form)
  - Set up a Cost Budget with email alerts
  - Chatted with an AI model in the Amazon Bedrock Playground
  - Created an RDS database (Express configuration)
- Extended the Lambda exercise into a small serverless app:
  - Stored form data in DynamoDB using AWS SDK v3
  - Granted access through an IAM Role and an inline policy following least privilege
  - Debugged issues with CloudWatch Logs (syntax error, ES Module, Region mismatch)
- Learned the AWS Support plans (Basic, Business Support+, Enterprise, and Unified Operations) and the 3 support case types (Account &amp; Billing, Service Limit Increase, and Technical); opened a real case and handled account verification with AWS Support.
- Understood the core concepts of IAM:
  - Root user, IAM User, Group, Policy, Role
  - Best practices: least privilege, MFA, roles instead of access keys
- Understood Amazon S3 basics: bucket, object, key, and storage classes; compared S3 vs EC2, S3 vs DynamoDB, and CloudFront (cache) vs Cross-Region Replication (copy).
- Built a custom VPC and connected to EC2:
  - Created VPC, public/private subnets, Internet Gateway, Route Tables, Security Groups, Flow Logs
  - Launched EC2 instances in public and private subnets
  - Connected via SSH to the public EC2 and used it as a jump host to reach the private EC2
  - Understood Security Group (stateful) vs NACL (stateless), NAT Gateway, VPC Endpoint, VPN, Peering, Transit Gateway
- Built safe and cost-aware habits: checking the Region before creating resources, protecting private key files, stopping/deleting resources after each lab.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| Personal AWS account sign-up failed at phone verification (Error 83740); the account was suspended for review. | Contacted AWS Support and uploaded ID + bank statement (compressed under 4 MB); used a secondary account to keep learning while waiting |
| Lambda kept failing: extra bracket, missing event parameter, require not allowed in ES module. | Read the stack traces in CloudWatch Logs, fixed each error, and migrated the code to AWS SDK v3. |
| Lambda could not find the DynamoDB table (ResourceNotFoundException). | The table was in us-east-1 while Lambda was in ap-southeast-2 → recreated the table in the same Region, deleted the old one |
| Could not find User groups in IAM. | Free plan account (new sign-up type) locks this feature → learned Groups through theory, practiced with Roles and Policies |
| SSH to EC2 rejected (UNPROTECTED PRIVATE KEY FILE) | Restricted the .pem file permissions with icacls (Windows version of chmod 400). |
| Command-line mistakes: typed &lt;placeholder&gt; literally, ran commands on the wrong machine, used a private IP from my PC | Learned to read the shell prompt to know which machine I am on; private IPs only work inside the VPC |

### Next Week Plan

- Review Week 1 with a scenario-based test, focusing on weak points:
  - IAM Roles for services (Lambda, EC2)
  - Security Groups referencing Security Groups
  - Limiting Lambda cost with Reserved concurrency
  - Multi-AZ fault-tolerant design (Load Balancer, NAT per AZ, RDS Multi-AZ)
- Finish the VPC lab: NAT Gateway, Reachability Analyzer, Session Manager, Site-to-Site VPN
- Study EC2 in depth: instance types, AMI, EBS, Elastic IP
- Practice IAM Roles for EC2
