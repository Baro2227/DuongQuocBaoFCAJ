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

| Time | Session | Speaker |
| --- | --- | --- |
| 9:00 | Lessons Learned from Building Software Factories | Henry Duc Bui (CloudThinker) |
| 9:30 | Education: where to start with AWS | Tuan Tran (FCAJ) |
| 10:00 | AWS Lambda Web Functions: Rethinking Serverless Web Architecture | Thinh Nguyen (STYL Solutions) |
| 10:30 | Amazon SQS: Building Asynchronous Systems | Dao Luong (FCAJ) |
| 11:00 | My 3-Month AWS Internship Journey | Khang Duong (FCAJ) |
| 11:30 | Start & Maintain Consistency with Open Source Contributing | Hung Tran (NAB) |

### Main points

**1. Software factories.** A team can use AI in many steps of software development. The team still needs checks and numbers to know if the process is good.

**2. Where to start with AWS.** Each learning site has a different use. AWS Skill Builder has courses, AWS Study Group has step-by-step labs, and AWS Builder Center has articles from the community.

**3. Lambda Web Functions.** A function can work like a normal web server and handle many requests at the same time in one environment. The billing follows the active CPU time. The first request can be slower because of the cold start.

**4. Amazon SQS.** A queue stands between two parts of a system. The first part sends a message and does not wait. The second part processes it later. A Standard queue is fast but can change the order or send a message twice. A FIFO queue keeps the order.

**5. Internship journey.** The project in this talk was an online card game on serverless services. It is close to our topic, because it is also a multiplayer game on AWS.

**6. Open source.** A new contributor can start with a small and clear issue, then continue with small changes.

### How it relates to my project

| Idea from the event | In our matchmaking project |
| --- | --- |
| Lambda has no server to manage | 3 Lambda functions handle matchmaking, the server API and scaling |
| A long connection needs another choice | Each match keeps a WebSocket connection to one server, so the game servers run on Amazon EC2 |
| A queue separates two parts | The waiting players are tickets in a DynamoDB table. We did not use SQS, because the matchmaker has to find, cancel and pair tickets in one transaction |
| The same request can arrive twice | If a server sends a match result again, `mm-server-api` answers "Already finished" and does not count it twice |
