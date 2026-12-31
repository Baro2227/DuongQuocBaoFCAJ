---
title: "Event 3"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# AWS Student Community Day Vietnam 2026

| | |
| --- | --- |
| **Date and time** | 9:00, Saturday, November 21, 2026 (about 3 hours) |
| **Location** | 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City |
| **Role** | Attendee |
| **Organizers** | AWS Student Builder Groups at HUFLIT, HCMUTE, PTIT and SGU |
| **Link** | [Event page on Meetup](https://www.meetup.com/aws-sbg-at-hcmc-univ-of-foreign-languages-and-info-tech/events/317238332/) |

### About the event

Students organized this event for other students. Experts gave talks in the first part. After that, the 4 student groups went on stage and shared their own stories.

### Main activities

| Activity | Content |
| --- | --- |
| Talks from experts | Security in a company cloud environment, and how to support young developers |
| Talks from 4 student builder groups | HCMUTE, SGU, HUFLIT and PTIT shared their knowledge and how they run a cloud community at school |
| Quiz Quest and Word Quest | Two mini games about cloud, with gifts |
| Networking | Meeting other students who like cloud and AI |

### What I learned

**1. Security has many layers.** One rule is not enough to protect a system. Each layer needs its own control: the public side, the network, the application and the user permissions.

**2. Give only the access that is needed.** Before opening a port or giving a permission, first ask who really needs it.

**3. Students can teach other students.** The speakers from the 4 groups are also students. Explaining a topic to other people is a good way to check if I understand it.

### How it relates to my project

| Idea from the event | In our matchmaking project |
| --- | --- |
| Limit who can connect | The security group opens ports 7777-7779 only for CloudFront. At first the port was open to everyone, and we closed it on 11/12/2026 |
| Avoid an open SSH port | Port 22 is closed. We use Session Manager to open a shell on the server |
| Limit permissions | Each Lambda function has its own IAM role |

### Photos

![Check-in photo at the event](/images/4-Event/event3-checkin.jpg)
