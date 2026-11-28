---
title: "Week 6 Worklog"
date: 2026-11-03
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 objectives

* Run the ingest Lambda on a schedule with an alert on errors.
* Build the React web skeleton and connect it to the real API (API Gateway, Cognito, DynamoDB).
* Add the forecast (predict) Lambda that runs right after ingest.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Weekly plan**<br>+ Team project meeting: defined and researched the solution architecture for the web app<br>+ Agreed on the order: schedule and alarm first, then the web app<br>+ Started the ingest schedule PR | 19/10/2026 | 19/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17) |
| Tue | **Schedule and alert**<br>+ Amazon EventBridge Scheduler invokes the ingest Lambda every evening, Tuesday to Saturday<br>+ CloudWatch alarm on the `Errors` metric, email through Amazon SNS | 20/10/2026 | 20/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/)<br>[FCJ Lab 000077](https://000077.awsfcaj.com/) |
| Wed | **Web skeleton and trust policy fix**<br>+ Vite + React skeleton: sample data, fan chart, per-asset pages<br>+ From review feedback: scoped the Scheduler role trust policy with `aws:SourceArn`<br>+ Added tests for the CDK stacks | 21/10/2026 | 21/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17)<br>[PR #20](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/20)<br>[FCJ Lab 000044](https://000044.awsfcaj.com/) |
| Thu | **Real API for the web app**<br>+ Team project meeting: finalized the solution architecture and the budget estimation for the web app<br>+ Reviewed the team's predict and API infrastructure PRs<br>+ Merged and deployed PR #17<br>+ Deployed API Gateway + Cognito + DynamoDB (PR #27), fixed a duplicate log group name<br>+ Web app calls the real API; added a CI job for the web app, pinned Node 22 for Amplify builds | 22/10/2026 | 22/10/2026 | [PR #27](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/27)<br>[FCJ Lab 000078](https://000078.awsfcaj.com/)<br>[FCJ Lab 000081](https://000081.awsfcaj.com/) |
| Fri | **Finishing the web PR**<br>+ Updated PR #20 after review<br>+ Discussed a Cognito test user and the Amplify plan with the team | 23/10/2026 | 23/10/2026 | [PR #20](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/20)<br>[FCJ Lab 000079](https://000079.awsfcaj.com/) |
| Sat | **Predict Lambda**<br>+ Predict Lambda from an image, invoked after ingest through Lambda destinations (`OnSuccess`/`OnFailure`)<br>+ Web: "252-session statistical baseline" label for the baseline model | 24/10/2026 | 24/10/2026 | [PR #32](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/32)<br>[PR #33](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/33)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/) |
| Sun | **Checking ingest → predict**<br>+ Merged PRs #32 and #33, deployed the predict infrastructure<br>+ Checked that forecasts are written to DynamoDB<br>+ Started reviewing PRs #36–#41 | 25/10/2026 | 25/10/2026 | [PR #32](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/32)<br>[FCJ Lab 000060](https://000060.awsfcaj.com/) |

### Week 6 achievements

* Ingest runs automatically on a schedule, with an email alarm when the Lambda fails.
* The React web app calls the real API after signing in with Cognito.
* An automatic flow Scheduler → ingest → predict → DynamoDB is in place.

### Difficulties and how I handled them

* Deploying the API stack failed with `NAME_CONFLICT` because the Lambda log group already existed from an older deploy. The team chose to let CDK name the log group; after that `cdk diff` could create a change set and the deploy succeeded.
* While reviewing the API PR I saw the browser would block the web app with CORS: with Lambda proxy integration, the `GET` response must return `Access-Control-Allow-Origin` itself; configuring the `OPTIONS` preflight is not enough. The 22/10 deploy added CORS headers in the Lambda code and Gateway Responses for 4xx/5xx errors.
* A reviewer asked to tighten the Scheduler role trust policy. I added an `aws:SourceArn` condition next to `aws:SourceAccount` and wrote a test that checks it.
