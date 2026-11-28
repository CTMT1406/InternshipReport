---
title: "Week 10 Worklog"
date: 2026-11-03
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 objectives

* Open self sign-up on the web app for the graders (Amazon Cognito and the web UI).
* Write Chapter 4 (architecture, deployment, operations) of the team report.
* Review the PRs before the release and deploy `v1.0.0` from the `production` branch.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Sign-up screen and Chapter 4**<br>+ Team project meeting: finalized the evaluation results and opened accounts for the graders<br>+ Took the self sign-up task; web PR adding a build flag that shows the Cognito sign-up screen (off by default), with tests; merged the same day<br>+ Compared the SHA-256 of the files in the running ingest image on ECR with the commit used for the test set, reading layers through the ECR API so no Docker was needed (#88)<br>+ Drafted Chapter 4 of the team report and the architecture diagram slide | 16/11/2026 | 16/11/2026 | [PR #132](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/132)<br>[PR #134](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/134)<br>[Cognito: signing up users](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html) |
| Tue | **Chapter 4 review fixes, Lambda packaging test**<br>+ Updated Chapter 4 and the slide after the team's review, merged PR #134<br>+ Learned the team's release flow: code goes to `developer`, the submitted version goes to `production` through a release PR and gets a tag<br>+ Packaged the same Lambda function as a zip and as a container image to compare them | 17/11/2026 | 17/11/2026 | [PR #134](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/134)<br>[Lambda deployment packages](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-package.html) |
| Wed | **Docs review**<br>+ Reviewed PR #139 (wording in the final report docs) and PR #140 (new README), checked the numbers against the code | 18/11/2026 | 18/11/2026 | [PR #139](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/139)<br>[PR #140](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/140) |
| Thu | **Reviewing the `CpawsAuth` CDK PR**<br>+ Reviewed PR #141 that enables self sign-up on the user pool: ran the infrastructure tests, compared the synthesized templates before and after<br>+ Ran `cdk diff` against the real account: only 3 user pool properties change, no Replacement<br>+ Checked the CloudFormation docs: all 3 properties update in place; approved, the PR was merged | 19/11/2026 | 19/11/2026 | [PR #141](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/141)<br>[AWS::Cognito::UserPool](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cognito-userpool.html)<br>[cdk diff](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-diff.html) |
| Fri | **Weekly news review, `cdk destroy` test**<br>+ Reviewed PR #142 (new weekly news set for the chatbot): ran tests, compared synthesized templates, only the chat Lambda code package changes<br>+ Tested `cdk destroy` in AWS CloudShell on my personal account to see which buckets and log groups are left behind; cleaned the account afterwards | 20/11/2026 | 20/11/2026 | [PR #142](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/142)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |
| Sat | **Reviewing the new UI**<br>+ Reviewed the API and CDK parts of PR #143: a parameter for 2 years of price history, IAM read access to the price history files on S3, the export script; approved<br>+ Planned the deploy order for after the release | 21/11/2026 | 21/11/2026 | [PR #143](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/143) |
| Sun | **Deploying `v1.0.0` from `production`**<br>+ `cdk diff` on all 5 stacks: only `CpawsAuth` and `CpawsApi` change, as reviewed<br>+ Deployed `CpawsAuth` (self sign-up open), then `CpawsApi`; exported 2 years of price history for the 4 assets to S3<br>+ Built the web app from `production`, ran the tests, uploaded it to AWS Amplify<br>+ Post-deploy checks: the landing page calls no API, pages that need sign-in redirect to the sign-in page, light/dark themes and the mobile layout | 22/11/2026 | 22/11/2026 | [cdk deploy](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-deploy.html)<br>[Amplify: manual deploys](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) |

### Week 10 achievements

* The web app has a sign-up screen and an email code screen. The user pool opened self sign-up without being replaced, and all existing accounts were kept.
* Chapter 4 of the team report and the architecture slide were merged.
* `v1.0.0` runs on AWS from the exact code of the `production` branch; the web app now has a 2-year price history view.

### Difficulties and how I handled them

* I was worried that changing the Cognito settings would make CloudFormation replace the user pool. That would delete every account and force a web rebuild with a new Pool ID. The team agreed to change only properties that update in place. Before approving, I checked that `cdk diff` showed no Replacement and read the CloudFormation docs for each property.
* The web sign-up flag does not block anyone: the client ID is public in the bundle, so once the user pool allows sign-up anyone can call the sign-up API. Opening or closing self sign-up therefore has to happen in the `CpawsAuth` stack first; the web flag only shows or hides the UI.
* When comparing the ingest image hashes, 8 files did not match even though their content was the same. My Windows working copy still had CRLF line endings although the repo enforces LF. After converting CRLF to LF, every file matched. I noted that the working copy must be normalized before the next image build.
* `cdk diff` said it could not resolve the AWS account. The `aws login` session had expired; logging in again fixed it.
