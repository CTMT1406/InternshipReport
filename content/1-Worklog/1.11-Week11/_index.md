---
title: "Week 11 Worklog"
date: 2026-11-03
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 objectives

* Release production with the team: check `v1.0.0` after the deploy and deploy the `v1.0.1` bug-fix release.
* Record the deploys in Chapter 4 of the team report.
* Monitor self sign-up accounts every day and write an AWS cost report for the team.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Production release and deploying `v1.0.1`**<br>+ Team working day: production release, completed the submission package and recorded the demo video<br>+ Checked `v1.0.0` after the deploy: no errors in the API Lambda logs, signed up a test account (email code, sign-in, sign-out)<br>+ PR #147 recording the `v1.0.0` deploy in Chapter 4 and the operations doc, merged<br>+ Merged release PR #149; the `v1.0.1` tag pointed at the old release commit, so I moved it to the right commit before deploying<br>+ `cdk diff` on all 5 stacks (only the chat Lambda code changes), deployed `CpawsApi`, built the web app and uploaded it to Amplify | 23/11/2026 | 23/11/2026 | [PR #147](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/147)<br>[PR #149](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/149)<br>[Git tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) |
| Tue | **Sign-up monitoring script**<br>+ Wrote a read-only PowerShell script: `SignUp` events from AWS CloudTrail, the Cognito user list and the chatbot usage for the day<br>+ First check: only team accounts, no threshold reached; reported to the team<br>+ Reviewed the ADR-0014 amendment on keeping self sign-up open for a limited time (PR #148)<br>+ Prepared the Chapter 4 update for `v1.0.1` | 24/11/2026 | 24/11/2026 | [CloudTrail: viewing events with the CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-cli.html)<br>[PR #148](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/148) |
| Wed | **Cost report and monitoring script v2**<br>+ AWS cost report since October with Cost Explorer, by service and against the AWS Budgets threshold; sent to the team<br>+ Found an RDS backup charge in a region outside the project, left over from when the account was created; reported it so it could be deleted<br>+ Updated the script to the final ADR-0014: one check a day at 21:00, count only email-verified accounts, keep a log of the accounts already reviewed<br>+ Took the 21:00 monitoring shift and ran the first check | 25/11/2026 | 25/11/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)<br>[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| Thu | **Chapter 4 for `v1.0.1`**<br>+ PR #153 recording the `v1.0.1` deploy in Chapter 4 and the operations doc, merged | 26/11/2026 | 26/11/2026 | [PR #153](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/153) |

### Week 11 achievements

* `v1.0.1` (web and chatbot fixes) runs on AWS, deployed from the exact commit of the `production` branch.
* Chapter 4 of the team report records both the `v1.0.0` and `v1.0.1` deploys.
* The team has a cost report by service, and the leftover RDS charge was removed.
* Self sign-up accounts are checked with a read-only script; no check has reached the threshold for closing sign-up.

### Difficulties and how I handled them

* The `v1.0.1` tag pointed at the old release commit. Deploying by tag name would have run the old code. I checked the real commit of the `production` branch before deploying, moved the tag to the right commit, and now always check the commit instead of trusting the tag name.
* The AWS CLI on Windows failed with a `charmap` error when output with Vietnamese text was stored in a PowerShell variable. Using `--query` to select only ASCII fields fixed it.
* I could not see the details of the RDS charge because the team policy denies every region outside the project (as designed). I asked the teammate in charge of security to check and delete it.
* On the first test run the invite list file was empty, so the team accounts were marked "not recognized". That run did not write to the log, so nothing was affected. Since then I check the line count of the file before a real run.
