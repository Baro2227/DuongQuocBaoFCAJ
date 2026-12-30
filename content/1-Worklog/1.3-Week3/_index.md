---
title: "Week 3 Worklog"
date: 2026-11-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

- Clean up the project doc and links for the team.
- Prepare the Unity project and GitHub repo for team work.
- Continue lab 000003 (Amazon VPC and Site-to-Site VPN).

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 7 | - Move the project timeline so Week 2 starts on 02/11 <br> - Make a list of AWS services for the project, with a Cloud Journey link for each <br> - Check which Cloud Journey pages open on the new domain (up to 000045 OK, from 000046 blocked) | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com> |
| 8 | - Change all Cloud Journey links in the Project Doc to the new domain with Google Apps Script (60 links, 42 pages), check the PDF export <br> - Plan a new Unity 2D project and the repo structure (unity/, lambda/, bot/, infra/, docs/), .gitignore rules <br> - Try to connect the GitHub MCP server, learn to use a fine-grained Personal Access Token <br> - Go back to lab 000003, check the VPC dashboard (Sydney, no NAT Gateway, no Elastic IP, no running instance) | 03/11/2026 | 03/11/2026 | <https://000003.awsfcaj.com> |

### Week 3 Achievements

- Updated the Project Doc: new timeline and 60 Cloud Journey links moved to the new domain with Apps Script. No old links left.
- Planned a clean Unity 2D project and a team repo structure.
- Learned Unity + Git setup for team work: .gitignore, .gitattributes, Force Text, Visible Meta Files, branch and PR workflow.
- Learned that a stopped EC2 gets a new public IP when started again (no Elastic IP). The private IP stays the same.
- Learned the NAT Gateway cost (about $0.06/hour plus Elastic IP) and that it must be deleted right after the lab.
- Learned the difference between opt-in Regions and default Regions.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| I forgot to push my old Unity project to GitHub, so I lost it | Start a new Unity 2D project and push to GitHub from day one |
| I did not remember what I had stopped in the lab last time | Write clean-up notes at the end of each lab session |
| GitHub MCP server failed ("does not support dynamic client registration") | Use a fine-grained Personal Access Token instead |
| The VPC dashboard showed "Unsupported" for Regions other than Sydney | Keep the lab in Sydney for now, check Region access later |
| Lab 000003 not finished (paused at 4.2, before the NAT Gateway part) | Continue next week and clean up NAT Gateway and Elastic IP in the same session |

### Next Week Plan

- Review Week 3 with a scenario-based test (public IP after stop/start, NAT Gateway cost, opt-in Regions, VPC basics).
- Build a VPC + Security Group and run 1 game server on 1 EC2.
- Set up an AWS Budget.
- Continue lab 000003 from step 4.2.
