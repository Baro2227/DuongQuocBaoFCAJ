---
title: "Week 6 Worklog"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

- Rebuild matchmaking in Singapore on the new account.
- Add sign-in with Cognito and an API with a JWT authorizer.
- Build the project VPC for the game servers.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 17 | - Learn HTTP/WS vs HTTPS/WSS (TLS on top of TCP, mixed content) <br> - Rebuild DynamoDB tables mm-tickets, mm-servers, mm-matches and Lambda mm-matchmaker in Singapore; test POST/GET/DELETE <br> - Create a Cognito User Pool and test users p1, p2; get ID tokens with curl <br> - Build API Gateway HTTP API mm-api with a JWT authorizer and throttling; test the full flow with curl <br> - Move the build steps from the project doc to a separate runbook | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html> <br> <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 18 | - Build the project VPC mm-vpc: 2 public subnets in 2 AZs, Internet Gateway, route table <br> - Add an S3 Gateway Endpoint (servers download builds from S3 without NAT) <br> - Create Security Group mm-gameserver-sg (TCP 7777 only) | 29/11/2026 | 29/11/2026 | <https://000003.awsfcaj.com> <br> <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |

### Week 6 Achievements

- Matchmaking runs in Singapore: 3 DynamoDB tables + Lambda mm-matchmaker, tested on the console (WAITING → MATCHED).
- Players can sign in with Cognito and get a JWT. The player ID is sub.
- API Gateway checks the JWT and limits requests:
  - No token → 401.
  - With token: p1 WAITING, then p2 MATCHED.
  - Throttling 20/40 to stop spam.
- Built the project VPC with 2 AZs, an S3 Gateway Endpoint (free, no NAT Gateway) and a Security Group that only opens TCP 7777.
- Understood HTTPS/WSS: https = http + TLS, wss = ws + TLS. An https page can only open wss.
- Learned: Cognito User Pool vs Identity Pool, API Gateway routes, integrations and authorizers, VPC endpoints and route tables, testing APIs with curl.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| Opened Cognito Identity Pool by mistake | Learned the difference: User Pool = sign-in and JWT, Identity Pool = AWS credentials. Used User Pool |
| CloudShell was blocked while the new account was being verified | Tested with curl in Git Bash on my PC |
| Paste errors in Git Bash broke the curl commands | Pasted one command at a time and checked quotes and line breaks |

### Next Week Plan

- Review Week 6 with a scenario-based test (User Pool vs Identity Pool, 401 vs 429, S3 Gateway Endpoint without NAT, https page with ws&#58;//).
- Build the game server API (Lambda mm-server-api): register, heartbeat, result.
- Store the server key in SSM Parameter Store.
- Run the Linux game server on EC2 and play a test match.
- Connect the Unity client to matchmaking.
