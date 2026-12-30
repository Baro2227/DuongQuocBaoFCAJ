---
title: "Week 11 Worklog"
date: 2026-12-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

- Understand the submission rules and the new scoring rules.
- Estimate the project cost with AWS Pricing Calculator.
- Stop adding features and make all documents match the running system.
- Write the project proposal in English and Vietnamese.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 34 | - Read the FCAJ submission guide, the new scoring rules and the report content rules <br> - Make a proposal tracker: what to submit, what is missing, final checklist <br> - List the AWS Console screenshots we need | 28/12/2026 | 28/12/2026 | <https://hcm-rules.awsfcaj.com/instructions/fcaj-submission> <br> <https://hcm-rules.awsfcaj.com/scoring/workshop> |
| 35 | - Estimate the cost with AWS Pricing Calculator for 3 cases (demo, small, busy) <br> - Use real numbers from the project: Lambda time, WebSocket data per match, web build size <br> - Calculate cost per match and write cost optimization notes | 29/12/2026 | 29/12/2026 | <https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html> |
| 36 | - Decide to stop adding features, move CloudFormation and the bot load test to future work <br> - Update the project doc, runbook and sequence diagram to 3 matches per EC2 <br> - Review the architecture diagram and list what to fix <br> - Check that the live web login is the same version as the master branch <br> - Write the full proposal (English and Vietnamese) from the team draft | 30/12/2026 | 30/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |

### Week 11 Achievements

- Understood how to submit: the team submits one .md file and one .xml diagram, only one time. Each member also submits a personal report.
- Finished the cost estimate (Singapore, On-Demand):
  - Demo: $34.11/month.
  - Small: $67.48/month.
  - Busy: $127.82/month.
- Finished a full draft of the proposal in English and Vietnamese: problem, solution, workflow, AWS services, cost and additional information.
- The project doc, runbook and sequence diagram now match the running system.
- Learned: how to group services in Pricing Calculator, how to explain a design with the Well-Architected pillars, and that global services like CloudFront and IAM should be outside the Region box in a diagram.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| Not enough time for CloudFormation and the bot load test before the deadline | Stopped adding features and wrote them as future work |
| Old documents still described 1 match per EC2 | Updated all documents to 3 matches per EC2 |
| The team draft had some wrong points, like scaling with a CloudWatch alarm | Checked the draft against the running system and fixed them |
| The architecture diagram had global services inside the Region box | Made a list of fixes to do before exporting the .xml file |
| We can submit only one time | Made a checklist to check everything before submitting |

### Next Week Plan

- Review Week 11 with a scenario-based test (Pricing Calculator, Well-Architected pillars, global vs Region services, cost per match).
- Finish the workshop report, the demo and the final submission.
- Clean up the AWS resources when the live demo is no longer needed.
- Continue studying for the AWS Certified Cloud Practitioner exam.
- Improve the project in the future: infrastructure as code, load testing and stronger security.
