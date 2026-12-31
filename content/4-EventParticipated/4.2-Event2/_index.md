---
title: "Event 2"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Community Day 31/10 - First Cloud AI Journey

| | |
| --- | --- |
| **Date and time** | 9:00 - 12:00, Saturday, October 31, 2026 |
| **Location** | Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City |
| **Role** | Attendee |
| **Links** | [Recording on YouTube](https://www.youtube.com/live/qRSxBAPYttM), [Agenda on Luma](https://luma.com/1izeyind) |

### About the event

FCAJ Community Day had 6 short talks in one morning. Some talks were about AWS services. The others were about how to learn, how to work with AI and how to join open source.

### Sessions and speakers

| No. | Session | Speaker |
| --- | --- | --- |
| 1 | Education: where to start with AWS | Tuan Tran (FCAJ) |
| 2 | Lessons Learned from Building Software Factories | Henry Duc Bui (CloudThinker) |
| 3 | My 3-Month AWS Internship Journey | Khang Duong (FCAJ) |
| 4 | AWS Lambda Web Functions: Rethinking Serverless Web Architecture | Thinh Nguyen (STYL Solutions) |
| 5 | Amazon SQS: Building Asynchronous Systems | Dao Luong (FCAJ) |
| 6 | Start & Maintain Consistency with Open Source Contributing | Hung Tran (NAB) |

### What I learned

**1. Where to start with AWS.** The speaker gave a clear path: learn the theory on AWS Skill Builder, do the labs on AWS Study Group, write down the errors, build a small project, then share an article on AWS Builder Center. AWS Cloud Quest is a 3D game to learn by playing.

**2. Software factories.** When a team has enough AI tools, the new limit is the people, because one person cannot control many agents at the same time. In this team, AI agents review most of the merge requests. To trust the result, the agent has to run end-to-end tests and show before and after screenshots or a video.

**3. Internship journey.** The project was an online card game on serverless services. If 1,000 matches end at the same time, writing all results to the database at once can overload it. The team put Amazon SQS in the middle, and a Lambda function saves the results little by little. The speaker also shared some mistakes. The queue was called too often and created more than 800,000 requests, so the team moved the turn timer to Amazon EventBridge. All functions used one IAM role at first, and secret keys were saved in the environment variables.

**4. Lambda Web Functions.** The speaker first explained the problems of normal Lambda functions: cold starts when many requests come together, an adapter to read the event, and paying while the function only waits for the database. Web Functions handle HTTP directly, serve many requests in one environment and charge for active CPU time. The demo was a personality test website.

**5. Amazon SQS.** A queue lets the first service continue without waiting for the second one. With Amazon SNS, one message can go to many queues. Someone in the audience asked a hard question: how can we stop a customer from paying twice if the consumer fails before it deletes the message? There was no full answer on stage. It made me check how my own project handles a repeated request.

**6. Open source.** Start with issues that have the label "good first issue". After that, do not wait for issues. The speaker read the AWS "What's New" page every day and tried to be the first to add new versions to AWS CDK.

### How it relates to my project

| Idea from the event | In our matchmaking project |
| --- | --- |
| Simple requests use HTTP, real-time play uses WebSocket (session 3) | Matchmaking uses an HTTP API. The match uses a WebSocket connection to the game server |
| One role for each function, no secret in the code (session 3) | Each Lambda function has its own IAM role, and the server key is a SecureString in Parameter Store |
| Do not pay for waiting time (session 4) | 3 Lambda functions run only when they are needed. The game servers need a long connection, so they run on Amazon EC2 |
| A queue separates two parts (session 5) | The waiting players are tickets in a DynamoDB table. We did not use SQS, because the matchmaker has to find, cancel and pair tickets in one transaction |
| The same message can arrive twice (session 5) | If a server sends a match result again, `mm-server-api` answers "Already finished" and does not count it twice |

### Photos

![Check-in photo during the open source session](/images/4-Event/event2-checkin.jpg)
