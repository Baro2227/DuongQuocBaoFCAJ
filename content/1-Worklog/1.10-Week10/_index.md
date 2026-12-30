---
title: "Week 10 Worklog"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

- Merge the Unity branches so the client and the server come from the same code.
- Fix the match screen (cancel button, search status, player layer on the web).
- Connect the team's login change (Cognito Hosted UI) to the web game.
- Redraw the architecture diagram to match the final design.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 29 | - Merge origin/graphic/-redesign-the-UI into fix/ws-port (no conflict) <br> - Make MatchmakingClient.cs find Cancel\_Btn even when it is hidden, show it only while searching | 21/12/2026 | 21/12/2026 | <https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges> |
| 30 | - Fix Player.prefab sorting layer to Characters so players show in front of the audience <br> - Build Linux Server and WebGL, upload Server.zip and web, invalidate /\* <br> - Hide Logout\_Btn and Join\_Btn while searching, show Cancel\_Btn and "Finding a match... Ns" label | 22/12/2026 | 22/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |
| 31 | - Test the new Cognito Hosted UI login on the web (made by Khang, authorization code + PKCE, merged into master) | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-integration.html> |
| 32 | - Redraw the architecture diagram in draw.io with AWS icons, flows 1-12 (Hosted UI, CloudFront Function with wss, Scheduler, Fleet Monitor, ASG, warm pool, S3 Gateway Endpoint) | 26/12/2026 | 26/12/2026 | <https://aws.amazon.com/architecture/icons/> |
| 33 | - Write the missing worklogs (Week 8 to Week 10) <br> - Find reference links for each day | 27/12/2026 | 27/12/2026 | <https://workshop-sample.awsfcaj.com/> |

### Week 10 Achievements

- Merged Khang's UI branch into fix/ws-port with no conflict.
- The cancel button is found even when hidden in the scene. It shows only while searching, with a "Finding a match... Ns" label.
- Players now show in front of the audience on the web after the prefab sorting layer fix. Tested through CloudFront at 16:00 on 22/12.
- Khang's Cognito Hosted UI redirect login works on the web through CloudFront.
- Redrew the architecture diagram with AWS icons and 12 numbered flows.
- Learned: FindObjects needs the inactive option to find hidden objects, a sorting layer name in TagManager does nothing until the prefab uses it, and Cognito Hosted UI needs an HTTPS callback, which CloudFront gives us.

### Difficulties and Solutions

| Difficulty | Solution |
| --- | --- |
| Cancel\_Btn was hidden in the scene, so the code could not find it | Used FindObjectsByType with FindObjectsInactive.Include, and show the button only while searching |
| Players were behind the audience on the web. The sorting layer name was added in TagManager, but Player.prefab still used Default | Set the prefab sorting layer to Characters, rebuilt, uploaded, invalidated /\*, and tested in an incognito tab |
| "Authentication failed" alert on 22/12 | Khang changed the login to Hosted UI redirect on 24/12. The alert is gone |

### Next Week Plan

- Review Week 10 with a scenario-based test (cognito login flow, sorting layers, why the cancel button is found when hidden, what happens when a process or an instance dies during a match).
- Finish the CloudFormation template so the whole setup can be rebuilt from code.
- Run a bot load test to show scale out and scale in with many players.
- Update the cost estimate and the sequence diagram to match the final design.
- Prepare the final submission: proposal, workshop report and demo video.
- Use the last days for fixes, and clean up resources after the final test (scheduler off, ASG desired 0, warm pool deleted).
