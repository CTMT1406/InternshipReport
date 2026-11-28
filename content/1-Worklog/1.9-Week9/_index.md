---
title: "Week 9 Worklog"
date: 2026-11-03
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 objectives

* Deploy the `/accuracy` read API and the `rolling_8w` evaluation job, then enable the daily schedule.
* Show the "Reliability" panel on the web app.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Reviewing the accuracy API**<br>+ Team project meeting: built the baselines and the model evaluation<br>+ Reviewed the CDK, infrastructure and API parts of PR #87 (accuracy table and reader Lambda)<br>+ Reviewed PR #104 (log for the chatbot citation link check)<br>+ Merged the latest `developer` into the #89 branch | 09/11/2026 | 09/11/2026 | [PR #87](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/87)<br>[PR #104](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/104) |
| Tue | **Deploying `/accuracy`**<br>+ Deployed `CpawsServing` (accuracy table), then `CpawsApi` (route `/accuracy/{asset}` behind Cognito)<br>+ Handled PR #89 being merged before the IAM review was finished | 10/11/2026 | 10/11/2026 | [PR #87](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/87)<br>[PR #89](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/89) |
| Wed | **Deploying the accuracy job**<br>+ Addressed the IAM review of PR #89, deployed `CpawsData` (job, schedule off) and `CpawsOps` (alarms)<br>+ Ran a `dry_run` for the 4 assets<br>+ Reviewed PR #117 (amount conversion), opened PR #118 to enable the schedule | 11/11/2026 | 11/11/2026 | [PR #117](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/117)<br>[PR #118](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/118)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/) |
| Thu | **Enabling the accuracy schedule**<br>+ Team project meeting: finalized the production model and wrote the Lambda predict code<br>+ Merged PR #118, deployed `CpawsData`: the schedule is now ENABLED<br>+ Watched the first real run: 4 assets completed, alarms in OK state | 12/11/2026 | 12/11/2026 | [PR #118](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/118)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |
| Fri | **Reliability panel on the web app**<br>+ Built the web app with the accuracy flag on and uploaded it to Amplify; checked `/accuracy` returns 200 for the 4 assets with no CORS error<br>+ Deployed `CpawsApi` with the new news set, ran a smoke test<br>+ Updated the current diagram (#125) and the operations chapter (#124, #126)<br>+ Took my part of the defense slides | 13/11/2026 | 13/11/2026 | [PR #124](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/124)<br>[PR #125](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/125)<br>[PR #126](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/126) |
| Sat | **Event: FCAJ x FPTU – Cloud Mastery 1**<br>+ "From Prototype to Production" session: the security, scalability, reliability and cost pillars of enterprise AI<br>+ Cox Automotive, Mobileye and Duolingo case studies and the Amazon Bedrock AgentCore components (Runtime, Identity, Gateway, Memory, Observability) | 14/11/2026 | 14/11/2026 | [Event 5](../../4-eventparticipated/4.5-event5/) |
| Sun | **Published a blog post**<br>+ Published "One Job Every Night, Then the Next Step: Do You Need a 24/7 Server or Step Functions?" on AWS Study Group (Blog 5 in the Blogs section) | 15/11/2026 | 15/11/2026 | [Blog 5](../../3-blogsposted/3.5-blog5/) |

### Week 9 achievements

* The accuracy job runs on a schedule every evening and its results are readable through `/accuracy`.
* The web app shows the "Reliability" panel (still collecting enough sessions) and the amount conversion panel.
* Published my first blog post on AWS Study Group, about EventBridge Scheduler, Lambda and Lambda Destinations.

### Difficulties and how I handled them

* PR #89 (with IAM changes) was merged by mistake before the IAM owner finished reviewing. The team closed the revert PR, kept the code and finished the IAM review on the merged PR; I only deployed the job after the review passed. From 11/11 the team also requires PRs with IAM changes to be reviewed within 24 hours.
* Invoking Lambda with the AWS CLI in PowerShell 5.1 dropped the double quotes in the JSON. Fix: write the payload to a file and pass it with `fileb://`.
