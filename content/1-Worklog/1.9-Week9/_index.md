---
title: "Week 9 Worklog"
date: 2026-12-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

- Add multiple matches on 1 EC2 (3 slots per server) to the MVP.
- Measure RAM and CPU of 1 Unity server process on t3.small.
- Route WebSocket by port through CloudFront (/ws/&lt;host&gt;/&lt;port&gt;).
- Connect the Unity client to the port that the matchmaker gives.
- Test 3 matches in parallel on 1 EC2.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 25 | - Decide to add multi-match into the MVP, with 3 slots per server and buffer 2 (final numbers after measuring RAM) <br> - Choose the way to do it: 1 Unity server process per port (7777, 7778, 7779) on each EC2 | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html> |
| 26 | - Write the code: systemd template unit mm-server@port, serverId = instance-id:port <br> - Update the CloudFront Function to route /ws/host/port <br> - Update Fleet Monitor to group slots by instance <br> - Update Matchmaker to pick a free slot <br> - Measure RAM and CPU of 1 server process with top | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 27 | - Create Launch Template version multi-slot (each EC2 registers 3 slots) <br> - Open SG ports 7777-7779 for the CloudFront prefix list only <br> - Publish CloudFront Function, test port 7777 and 7778 (pass), port 22 (403) <br> - Deploy Fleet Monitor and Matchmaker, set SLOTS = 3 and BUFFER = 2 <br> - Change client path to /ws/host/port (branch fix/ws-port) and push | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 28 | - Switch git to GitHub account Baro2227 (Khang added me as collaborator) <br> - Build Linux Server and WebGL from the same commit, upload Server.zip and web build, turn on versioning for both S3 buckets <br> - Test a match through web on slot 7778 (status 101) <br> - Add a Logout button in code <br> - Test 3 matches in parallel on 1 EC2 | 19/12/2026 | 19/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html> |

### Week 9 Achievements

- Added multi-match to the MVP: 3 matches per EC2 (SLOTS 3, BUFFER 2).
- Measured 1 Unity server process on t3.small: about 136 MB RAM, CPU about 1.3-1.7% when idle and 2.0-2.7% in a match, so the t3.small has room for 3 processes.
- Each EC2 runs 3 Unity server processes (7777, 7778, 7779) with systemd template unit mm-server@port. serverId = instance-id:port.
- Fleet Monitor counts slots, protects an instance that has at least 1 busy slot, and terminates an instance only when all its slots are dead.
- Matchmaker picks a free slot by bin packing.
- CloudFront Function routes /ws/host/port. Tested: 7777 and 7778 pass, port 22 returns 403.
- Web match on slot 7778 connected with wss and status 101.
- Tested 3 matches in parallel on 1 EC2. Test passed on 19/12.
- Learned: systemd template units, bin packing for slot selection, CloudFront Function routing by port, S3 versioning, and that WebGL and Server builds must come from the same commit when scenes change

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| I typed the env var as SLOT instead of SLOTS, so the code used the default 1 and wanted came out 2 | Checked the DESIRED\_CHANGED log (it shows slots), then fixed the key name to SLOTS |
| ps -C could not find the Unity process, because its name is "Unity Main Thre" | Used top -d 3 -n 2 to read CPU and RAM |
| Khang was refactoring the same matchmaking files on branch graphic/-redesign-the-UI | Made branch fix/ws-port from that branch and changed only 1 line in NetworkSession.cs |
| Unity changed ProjectSettings files on its own, so they showed up in git | Stashed them ("unity auto settings 18-12") and used git add for specific files only, not commit -am |
| Local Editor server registered itself to AWS because \~/.mm-server-key existed, and port 7777 stayed busy after the last Play | Moved the key file out of the way and restarted Unity |
| Test account p5 had a password error | Skipped p5, used p1, p2, p3, p4, p6, p7 for the test |

### Next Week Plan

- Review Week 9 with a scenario-based test (why the SG needs ports 7777-7779, why a slot on one EC2 must never be matched to another EC2, bin packing, why scale in works per instance).
- Fix the multi-slot edge cases: a server process or a whole EC2 dies in the middle of a match. Make sure the players and the matchmaker handle it.
- Expand the scaling test: use bots to fill many matches, then check scale out and scale in with more players than the 4 test accounts.
- Start moving the infrastructure to CloudFormation, so the setup can be rebuilt from a template.
- Update the architecture diagram, sequence diagram and cost estimate to match the final multi-match design.
- Work with the team to merge the Unity branches and the login change, so the client and the server come from the same version.
- Start the demo and report material, based on what is working by then.
