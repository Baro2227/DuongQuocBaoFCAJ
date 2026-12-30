---
title: "Week 7 Worklog"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

- Build the API that game servers use to talk to matchmaking.
- Connect the Unity game with matchmaking and play a full match.
- Host the web game with HTTPS and connect to game servers with WSS.
- Run game servers on EC2 with a Launch Template and an Auto Scaling Group.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 19 | - Build Lambda mm-server-api: /server/register, /heartbeat, /result <br> - Store the server key in SSM Parameter Store (SecureString) <br> - Add table mm-players for wins/losses <br> - Test 14 cases locally, then with curl on AWS <br> - Team: Khang ran the Linux server and WebGL build on EC2 (his account) | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| 20 | - Write Unity code to connect the game with matchmaking (branch feature/matchmaking) <br> - Fix ProtocolError when joining a match (MaxPacketQueueSize = 1024) <br> - Play a full match in Unity Editor + MPPM through matchmaking <br> - Compare 3 ways to host the web game and connect to servers (S3 website, CloudFront http, CloudFront https + wss) <br> - Lambda returns host; client uses wss&#58;//&lt;cloudfront&gt;/ws/&lt;host&gt; <br> - Test CloudFront Function routing with curl (101 Switching Protocols, on Quân's account) | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 21 | - Choose option 3 and build everything on my account <br> - Create IAM user baro-admin for daily work (no root) <br> - S3 private bucket + CloudFront (OAC) for the WebGL build; CloudFront Function mm-ws-router for /ws\* <br> - S3 bucket for server builds, EC2 role, EC2 with User Data + systemd <br> - Play p1 vs p2 through the web on EC2 with wss <br> - Write the threat list (cheating, direct connect, DDoS) and the scale formula <br> - Rotate the server key; create Launch Template + ASG (2 AZs), test ASG replacing a terminated instance | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> <br> <https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html> |

### Week 7 Achievements

- Game servers can register, send heartbeats and report results. The key is in SSM, not in code.
- Played a full match through matchmaking, first in Unity Editor, then through the web on EC2.
- The web game runs on HTTPS (CloudFront + private S3). Players connect to servers with wss through a CloudFront Function, so many servers still work.
- Moved all project resources into my account, so the real setup matches the architecture.
- Daily login with an IAM user, not root.
- Launch Template + ASG across 2 AZs work: when I terminated an instance, the ASG started a new one.
- Decided the scale rule: always keep 1 free server (desired = ⌈(BUSY + BUFFER) / SLOTS⌉). Buffer 2 was too expensive (\~$47/month vs \~$24/month).
- Learned: SSM SecureString, server-to-server auth with a shared key, DynamoDB transactions, CloudFront OAC, behaviors and Functions, edge locations, IMDSv2, systemd, Session Manager.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| A test server key showed in a screenshot | Rotated the key in SSM and updated the Lambda |
| ProtocolError when players joined the match | Raised MaxPacketQueueSize to 1024 |
| An https page cannot open ws&#58;//ip:7777, and ACM cannot be put on EC2 | End TLS at CloudFront, route /ws/&lt;host&gt; to the right EC2 with a CloudFront Function |
| CloudFront needed account verification on the new account | Opened a case with AWS Support |
| Unity server got Insecure connection not allowed when reading EC2 info | A bash script reads IMDSv2 and passes -serverId, -publicIp, -publicHost to Unity |
| set -x in User Data printed the server key to a log | Removed set -x and rotated the key |
| Old cache in CloudFront and the browser made tests fail | Invalidation /\* and test in an incognito tab |

### Next Week Plan

- Review Week 7 with a scenario-based test (why wss needs CloudFront, OAC vs public bucket, IMDSv2, ASG self-healing, buffer cost).
- Build the Fleet Monitor (Lambda + EventBridge Scheduler): mark dead servers, set ASG desired capacity, scale-in protection.
- Push custom metrics to CloudWatch and make a dashboard.
- Test scale out and scale in with 4 players.
- Make new servers start faster.
