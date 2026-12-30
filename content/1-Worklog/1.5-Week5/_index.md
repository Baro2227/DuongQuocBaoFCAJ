---
title: "Week 5 Worklog"
date: 2026-11-16
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

- Review the teammate's game and plan how to connect it with matchmaking.
- Choose the tech stack and draw the design before building.
- Build a first matchmaking prototype on AWS.
- Choose the Region and account for the project.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 12 | - Learn which diagrams to make before building (sequence, state, data model with access patterns, API contract) <br> - Review the teammate's boxing game repo: no network code yet, Unity version differs from the Project Doc <br> - Learn RDS (Multi-AZ vs Read Replica), decide to keep DynamoDB <br> - Plan design changes for Cognito: JWT authorizer, sub as player ID, Players table, matchToken | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| 13 | - Choose the tech stack: WebGL + WebSocket, Cognito + JWT, DynamoDB <br> - Write the API contract <br> - Draw 3 sequence diagrams in Mermaid (find match, server lifecycle, cancel and errors) | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 14 | - Build a matchmaking prototype in Sydney (old account): 3 DynamoDB tables with GSI and TTL <br> - Create a least-privilege IAM role instead of the default role with PowerUserAccess <br> - Create the Lambda matchmaker (arm64, environment variables), test event → WAITING <br> - Learn GSI vs LSI, TTL, ARN, cold start | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> <br> <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |
| 15 | - Learn ElastiCache (Redis) and decide not to use it <br> - Move the project to Singapore on a new AWS account <br> - Read the FCAJ grading rules <br> - Update the project doc; fix and test the Lambda matchmaker (expired tickets, lastSeen), 9/9 local tests pass | 20/11/2026 | 20/11/2026 | <https://000061.awsstudygroup.com> <br> <https://hcm-rules.awsfcaj.com/scoring/workshop> |
| 16 | - Check the project doc against sources: fix cost, Free plan notes, CORS preflight | 21/11/2026 | 21/11/2026 | <https://aws.amazon.com/pricing/> |

### Week 5 Achievements

- Chose the tech stack: Unity WebGL + WebSocket (TCP 7777), Cognito + JWT, API Gateway, Lambda, DynamoDB.
- Wrote the API contract and 3 sequence diagrams.
- Built a first matchmaking prototype:
  - 3 DynamoDB tables with GSI and TTL.
  - A least-privilege IAM role for Lambda.
  - Lambda matchmaker returned WAITING on a test event.
- Fixed the matchmaker for expired tickets and players who left. 9/9 local tests passed.
- Made 2 design decisions with reasons:
  - DynamoDB, not RDS: small data, conditional writes, almost $0 when idle.
  - No ElastiCache: not needed and it costs money 24/7.
- Moved the project to Singapore on a new account, closer to Vietnam.
- Learned: GSI vs LSI, TTL deletes late, ARN, Lambda cold start, RDS Multi-AZ vs Read Replica, cache-aside.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| Console said "Missing the key serverId" even though I typed "serverID" | DynamoDB attribute names are case-sensitive. Used the same camelCase names everywhere (serverId, matchId) |
| The Lambda console created a default role with PowerUserAccess (too wide) | Made a new role with only the actions and table ARNs the Lambda needs |
| Expired tickets were still in the table after TTL time | TTL deletes late, so the code also filters by time (ttl, lastSeen) |
| The old account had limits, and Singapore was not sure to work | Created a new account and moved the project to Singapore |
| State diagrams, data models and API contracts were new to me | Learned how to read each one, then wrote them for the project |

### Next Week Plan

- Review Week 5 with a scenario-based test (GSI permission error, case-sensitive keys, TTL delay, PowerUserAccess vs least privilege, why no ElastiCache).
- Set up the new account: MFA for root, AWS Budgets, check credits.
- Rebuild the DynamoDB tables and Lambda matchmaker in Singapore.
- Create a Cognito User Pool and an API Gateway HTTP API with a JWT authorizer, test with curl.
- Build the project VPC and Security Group.
