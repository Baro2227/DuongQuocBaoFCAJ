---
title: "Week 8 Worklog"
date: 2026-12-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

- Build the Fleet Monitor (Lambda + EventBridge Scheduler) to mark dead servers and set the ASG desired capacity.
- Push custom metrics to CloudWatch and make a dashboard.
- Test scale out and scale in with 4 players.
- Make new servers start faster with a warm pool.
- Allow game server port 7777 only from CloudFront.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 22 | - Build Lambda mm-fleet-monitor (Node.js 22.x, arm64): mark servers DEAD after 45 seconds without heartbeat, set ASG desired capacity, turn on scale-in protection for busy servers, terminate dead instances <br> - Schedule it with EventBridge Scheduler (every 1 minute, no retry) <br> - Send custom metrics to CloudWatch (namespace Matchmaking) and make dashboard mm-demo <br> - Add warm pool (Stopped, min 1) and lifecycle hook mm-launch-hook, update User Data to report to the hook <br> - Test scale out and scale in with 4 players | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html> <br> <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> |
| 23 | - Clean up after the 08/12 test: disable Scheduler, set desired 0, delete warm pool, delete test items in mm-servers and mm-tickets <br> - Write a clean-up order for each lab session | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-warm-pool.html> |
| 24 | - Allow TCP 7777 only from the CloudFront origin-facing prefix list, then remove the 0.0.0.0/0 rule <br> - Add scale-in delay (300 seconds) and DynamoDB TTL on mm-servers <br> - Test scale in after the delay and check that a DEAD item gets a TTL | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/working-with-aws-managed-prefix-lists.html> |

### Week 8 Achievements

- Built the Fleet Monitor. It runs every minute, marks a server DEAD after 45 seconds with no heartbeat, sets the ASG desired capacity, and terminates dead instances so the ASG replaces them.
- A server that dies during a match sets the match to ABORTED with reason SERVER\_DEAD, and the players go back to the lobby.
- Busy servers are protected from scale in. Free servers are not.
- Warm pool and lifecycle hook: a new server is ready in about 17-22 seconds. The second pair of players joined after about 40 seconds instead of being cancelled.
- Tested scale out from 1 to 3 with 4 players, then scale in back to 1. Two matches ran on 2 EC2 at the same time.
- Sent custom metrics (FreeServers, BusyServers, WaitingPlayers, DesiredServers) to CloudWatch and made dashboard mm-demo.
- Scale in only happens after 300 seconds of spare capacity. Tested: scale in at 325 seconds.
- Port 7777 only accepts CloudFront. A direct request to the public IP times out, and the web game still works.
- DEAD items are deleted by DynamoDB TTL (ttl = dead time + 1 hour).
- Learned: warm pool and lifecycle hook, scale-in protection, scale-in delay against flapping, managed prefix list, DynamoDB TTL deletes late, and GSI is eventually consistent so I read the heartbeat with GetItem and ConsistentRead.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| I forgot to clean up after the 08/12 test. The Scheduler was still on, and one server ran for about 29 hours (about $0.9), plus 3 stopped servers in the warm pool | Found it on 09/12. Disabled the Scheduler, set desired 0, deleted the warm pool and test items. Wrote a clean-up order for each session |
| Four players at once: the second pair waited 3 minutes and was cancelled | Added warm pool and lifecycle hook. Servers are ready in about 17-22 seconds |
| Port 7777 was open to 0.0.0.0/0, so anyone could connect to the EC2 IP directly | Changed the source to the CloudFront origin-facing prefix list. Added the new rule first, then removed the old one |
| DEAD items kept piling up in mm-servers | Turned on DynamoDB TTL on attribute ttl. DEAD items get ttl = dead time + 1 hour |
| A server that was scaled in stayed FREE for about 1 minute, so it could still be matched | Not fixed yet. Planned: the server reports itself offline when it stops |

### Next Week Plan

- Review Week 8 with a scenario-based test (warm pool vs cold start, why scale-in protection is needed, scale-in delay, DynamoDB TTL is late, why SG uses the CloudFront prefix list).
- Measure RAM and CPU of one Unity server process on t3.small.
- Run 3 matches on 1 EC2 (SLOTS 3, BUFFER 2).
- Start CloudFormation for the infrastructure.
