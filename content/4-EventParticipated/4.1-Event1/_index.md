---
title: "Event 1"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Weekly Meet Up 24/10 - First Cloud AI Journey

| | |
| --- | --- |
| **Date and time** | 9:00 - 12:00, Saturday, October 24, 2026 |
| **Location** | 26th floor, Bitexco Financial Tower, Ho Chi Minh City |
| **Role** | Attendee |
| **Links** | [Recording on YouTube](https://www.youtube.com/live/dJiP5890kTg), [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2315876889177270/) |

### About the event

This was a meet up for the First Cloud AI Journey community. Engineers and tech leads shared how they use cloud and AI agents in real work. There were 5 sessions in one morning.

### Sessions and speakers

| No. | Session | Speaker |
| --- | --- | --- |
| 1 | Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS | Kiet Tran (Revve AI) |
| 2 | AWS Resource Access Manager | Long Huynh (Styl Solution) |
| 3 | AWS Pentest with AWS Continuum / Security Agent | Thinh Nguyen (Styl Solution) |
| 4 | Amazon Bedrock AgentCore | Xuan An (Leader, AWS Student Builder Group HCMUTE) |
| 5 | Kiro Crew | Khoa Kieu (Tech Lead, ACB) and Nghi Danh (AWS Community Builder) |

### What I learned

**1. Voice AI.** In a phone call, a slow answer feels unnatural. The team worked to bring the delay down to about 1.8 seconds. In the live demo, the AI called a person and did a first interview in Vietnamese for a Cloud Engineer job.

**2. AWS Resource Access Manager (RAM).** A company with many AWS accounts can share one resource and does not need to create it again in each account. This saves money and keeps the network in one place. Two things control access: the IAM policy gives permission, and the SCP (Service Control Policy) sets the highest limit.

**3. Security testing.** Security checks can start early, before the deployment. The tool reviews Terraform code, comments on pull requests in GitHub or GitLab, and then tests the running application in a test environment.

**4. Amazon Bedrock AgentCore.** An AI agent needs a place to run and a place to remember. AgentCore Runtime runs the agent. AgentCore Memory has short-term memory for the current conversation and long-term memory for information about the user.

**5. Kiro Crew.** AI agents can work all day to help with code review and system checks. The speakers also talked about the limits: watch how many tokens each part uses, compact the context before it is full, delete old memory, and set guardrails so the agent cannot delete infrastructure or show secrets.

### How it relates to my project

| Idea from the event | In our matchmaking project |
| --- | --- |
| Give only the permission that is needed | Each Lambda function has its own IAM role |
| Keep secrets safe | The server key is in Parameter Store as a SecureString, not in the code |
| Speed matters to the user | A warm pool makes a new game server ready in about 17-22 seconds |
| Watch the cost | One EC2 instance runs 3 matches |

### Photos

![Check-in photo at the event](/images/4-Event/event1-checkin.jpg)

![Group photo at the AWS office](/images/4-Event/event1-group.jpg)

![In the meeting room](/images/4-Event/event1-seats.jpg)
