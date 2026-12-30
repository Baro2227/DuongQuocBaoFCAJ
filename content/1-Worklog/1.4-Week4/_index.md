---
title: "Week 4 Worklog"
date: 2026-11-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

- Learn where AWS runs near Vietnam (Region, Local Zone, edge location).
- Understand how matchmaking works and what my new role in the team is.
- Learn what a web (WebGL) client changes in the network design.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 9 | - Learn AWS in Vietnam: no full Region, Local Zone in Hanoi (parent Region Singapore), CloudFront edge locations <br> - Decide Local Zone is only a "future improvement" idea for the project | 12/11/2026 | 12/11/2026 | <https://aws.amazon.com/about-aws/global-infrastructure/localzones/> |
| 10 | - Role change: teammate handles game mechanics, I focus on AWS infrastructure (matchmaking with Lambda + DynamoDB) <br> - Team decides the game client is a Unity WebGL build <br> - Study matchmaking: data flow, input/output between game and matchmaker, what the web build changes | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| 11 | - Learn WebSocket: ws&#58;// vs wss&#58;//, why HTTPS pages block ws&#58;// <br> - Choose S3 static website (http) for the MVP | 14/11/2026 | 14/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |

### Week 4 Achievements

- Understood AWS Region vs Local Zone vs edge location, and what exists for Vietnam.
- Got a clear role in the team: AWS infrastructure, mainly matchmaking.
- Understood the matchmaking idea:
  - Lambda is stateless, DynamoDB keeps the shared state.
  - Client polls the API to know when a match is found.
  - Race conditions can be stopped with conditional writes and TransactWriteItems.
- Understood browser limits for a WebGL game:
  - No UDP, so the game uses WebSocket over TCP.
  - Mixed content: an HTTPS page cannot open ws&#58;//.
  - CORS, and Brotli compression only works over HTTPS.
- Chose S3 static website (http) for the first version of the web client.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| I did not understand ws&#58;//, wss&#58;// and HTTPS at first | Asked for a simple explanation with examples, then wrote down the rule: https page → only wss |
| Moving to a web client changes the old design (UDP, Space game) | Studied the new data flow again and listed what needs to change |
| The team has not agreed on the Unity version | Note it as an open issue for the next team meeting |

### Next Week Plan

- Review Week 4 with a scenario-based test (Region vs Local Zone vs edge location, ws vs wss, mixed content, why Lambda needs DynamoDB for state).
- Review the teammate's game repo and list what is needed to connect it with matchmaking.
- Draw the design before building: sequence diagrams, data model, API contract.
- Build the first DynamoDB tables and the Lambda matchmaker.
- Choose the Region for the project.
