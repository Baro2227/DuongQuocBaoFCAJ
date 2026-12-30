---
title: "Week 2 Worklog"
date: 2026-10-27
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

- Review Week 1 knowledge with scenario-based tests.
- Choose the FCAJ group project and check if it is possible on my AWS account.
- Design the first project architecture and estimate the cost.
- Present the idea to the team and prepare the project doc.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 4 | - Finish Week 1 worklog (Achievements, Difficulties, Next Week Plan) <br> - Review Week 1 with 2 scenario-based tests (18 + 16 questions) <br> - Brainstorm the FCAJ project, choose matchmaking + auto-scaling game server (self-built, no GameLift) <br> - Practice: Launch Template + Auto Scaling Group (3 EC2 across 2 AZs, self-healing test) <br> - Set up tools: AWS CLI, Unity Linux Dedicated Server modules, GitHub repo <br> - Start Unity multiplayer prototype (NGO, NetworkManager, Player prefab) | 27/10/2026 | 27/10/2026 | <https://000003.awsstudygroup.com> <br> <https://000006.awsstudygroup.com> |
| 5 | - Design project architecture in draw.io (flows 1-10, design decisions) <br> - Estimate cost for 3 cases (no / few / many players) <br> - Update scope: 2D 1v1 Space game, fallback plan (1 EC2 server) <br> - Confirm the proposal is submitted together with the workshop <br> - Write a project brief for teammates, prepare the pitch | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/> |
| 6 | - Present the project idea to the team <br> - Build the team project doc (architecture, workflow, API, roadmap, cost, onboarding) <br> - Learn VPC CIDR and how VPC / subnet / EC2 / match relate | 30/10/2026 | 30/10/2026 | <https://000003.awsstudygroup.com> |

### Week 2 Achievements

- Reviewed Week 1 with scenario-based tests. Second test: 9 correct, 4 partly correct, 2 wrong. Better than the first test.
- Found my weak points: IAM roles for services, Security Group referencing another Security Group.
- Chose the group project: Multiplayer Matchmaking &amp; Auto-scaling Game Server on AWS.
  - Compared 4 game server architectures. Chose matchmaking + server fleet, built myself without GameLift.
  - Defined the MVP, a fallback plan (one EC2 server) and the main risks.
  - Made the game simple (2D 1v1) so about 80% of the work is AWS.
- Proved the idea works on my account: a Launch Template and an ASG ran 3 EC2 in 2 AZs. I terminated one instance and the ASG replaced it.
- Designed the first architecture:
  - Matchmaking: API Gateway → Lambda → DynamoDB.
  - Game servers: EC2 Auto Scaling in public subnets, scaled by a custom CloudWatch metric.
  - No ALB, no NAT Gateway, DynamoDB instead of RDS.
  - Monthly cost estimate: about $1 (no players), $3-5 (few), $100-200 (many).
- Wrote a project brief and a full project doc for the team. Pitched the idea; the team understood it and is ready to start.
- Set up tools: AWS CLI, Unity 6.3 with Linux Dedicated Server modules, Netcode for GameObjects, GitHub repo and team rules (branches, Pull Requests, .gitignore).
- Learned VPC CIDR: /16 = 65,536 addresses, /24 = 256, AWS keeps 5 addresses per subnet. VPC and subnets are free; EC2 is what scales and costs money. Each match runs as one server process.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| AWS login does not work on the new account type | Use CloudShell |
| My request to work at the office on 30/10 was not approved | I met the team at lunch time outside the office to pitch the idea. |
| Exporting the project doc to Google Docs failed ("You need access") because it was in a different Google account | Switch account or share Editor access |
| I was not sure how many matches one EC2 can hold | Start with 1 match per EC2, measure RAM/CPU later when the server runs on EC2. |

### Next Week Plan

- Review Week 2 with a scenario-based test (ASG self-healing, VPC CIDR, IAM roles, Security Group referencing).
- Finalize the project topic and split tasks in the team.
- Set up the GitHub repo and get the game running locally.
- Build the Unity Linux Dedicated Server.
- Write the first API contract for matchmaking.
