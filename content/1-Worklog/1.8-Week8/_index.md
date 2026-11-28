---
title: "Week 8 Worklog"
date: 2026-11-03
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 objectives

* Deploy the chatbot API and connect the chat panel on the web app.
* Run a new model in shadow mode next to the current one; write the infrastructure for the accuracy evaluation job.
* Put the web app on AWS Amplify Hosting, draw the current architecture diagram and write the operations chapter of the team report.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Deploying `/chat` and the 7-card web view**<br>+ Team project meeting: set the direction for displaying the data and the data design<br>+ Recorded evidence of past forecasts for the evaluation (#74)<br>+ Merged PR #63, deployed one stack at a time: `CpawsServing` → `CpawsApi` → `CpawsOps`<br>+ Reviewed web PR #73; built the 7 horizon cards, hid the accuracy panel behind a flag until the route is deployed | 02/11/2026 | 02/11/2026 | [PR #63](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/63)<br>[PR #74](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/74)<br>[PR #78](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/78) |
| Tue | **Shadow model and chat panel**<br>+ CDK PR enabling the shadow model and per-asset model versions<br>+ Connected `ChatPanel` on the web app to `POST /chat`, fixed review points (request_id, quota after a 429, citation date) | 03/11/2026 | 03/11/2026 | [PR #79](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/79)<br>[PR #80](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/80) |
| Wed | **Shadow deploy, accuracy job, Amplify**<br>+ Merged #79 and #80; deployed the shadow model<br>+ PR #89: Lambda for the `rolling_8w` accuracy job, schedule disabled, error alarm<br>+ Deployed the web app to Amplify Hosting with a manual upload | 04/11/2026 | 04/11/2026 | [PR #89](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/89)<br>[FCJ Lab 000134](https://000134.awsfcaj.com/)<br>[Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |
| Thu | **Architecture diagram and CI**<br>+ Team project meeting: built the price collection pipeline based on the data design<br>+ `shadow_release` evidence for the accuracy job<br>+ Drew the current architecture in draw.io with AWS Architecture Icons (PR #94)<br>+ CI installs `aws-cdk-lib` so infrastructure tests run (PR #95) | 05/11/2026 | 05/11/2026 | [PR #94](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/94)<br>[PR #95](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/95)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Fri | **"Deployment and operations" chapter**<br>+ Wrote the chapter for the team's final report: 5 stacks, run flow, rollback, alarms, Amplify<br>+ Addressed review comments | 06/11/2026 | 06/11/2026 | [PR #96](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/96) |
| Sat | **CORS for Amplify**<br>+ Deployed `CpawsApi` with the Amplify domain as the allowed origin<br>+ Rebuilt the web app and uploaded it to Amplify twice; the web app shows the price data source (PR #101)<br>+ Recorded the deploy in the operations chapter (PR #99) | 07/11/2026 | 07/11/2026 | [PR #99](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/99)<br>[PR #101](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/101)<br>[FCJ Lab 000134](https://000134.awsfcaj.com/) |
| Sun | **Preparing the internal trial**<br>+ Uploaded the new web build to Amplify<br>+ Updated the operations chapter (PR #103), clarified the diagram (#94) | 08/11/2026 | 08/11/2026 | [PR #103](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/103) |

### Week 8 achievements

* The chatbot works on the web app through `POST /chat`.
* A new model runs in shadow every evening next to the baseline model without changing what users see.
* The web app runs on Amplify Hosting; the team has a current architecture diagram and an operations chapter for the report.

### Difficulties and how I handled them

* The `/accuracy` route was not deployed yet, so API Gateway returned 403 even for the `OPTIONS` preflight and the browser reported a CORS error. I added a build flag to hide the accuracy panel until the route exists on AWS.
* The API allows a single origin. After switching to the Amplify domain, running the web app on localhost against the real API was blocked by CORS. The team decided to demo on Amplify and use sample data locally.
* Connecting Amplify to GitHub needs the organization owner to approve the GitHub App. To stay on schedule the team deployed manually first and left the GitHub connection for later.
* CDK did not know that `CpawsApi` depends on the new table in `CpawsServing` (the ARN is built from the name). I deployed the stacks one by one in the right order instead of all at once.
