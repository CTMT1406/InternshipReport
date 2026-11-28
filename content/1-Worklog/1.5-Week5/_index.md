---
title: "Week 5 Worklog"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 objectives

* Week 1 of the 7 CPAWS build weeks (12/10–29/11).
* Write and deploy my first CDK stack: Amazon S3 as the data lake and Amazon ECR for container images.
* Get the price ingest Lambda running from a container image on AWS.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Start of the build weeks**<br>+ Followed the team's first PR (ingest pipeline) and the CI PR being merged<br>+ Learned how to read and review a pull request | 12/10/2026 | 12/10/2026 | [PR #1](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/1)<br>[PR #3](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/3) |
| Tue–Wed | **Preparing the first infrastructure stack**<br>+ Team project meeting: started writing the proposal, defined the problem statement and the main flows of the web app<br>+ Read the team's cost rules and reference architecture (region `ap-southeast-1`, tags, no NAT Gateway)<br>+ Designed the `CpawsData` stack: an S3 bucket and an ECR repository | 13/10/2026 | 14/10/2026 | [FCJ Lab 000038](https://000038.awsfcaj.com/)<br>[AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html) |
| Thu | **`CpawsData` stack (S3 + ECR)**<br>+ `cdk init`, wrote the stack in Python, `cdk synth` then `cdk diff`<br>+ Signed in with the IAM user from the team, deployed successfully<br>+ Bucket: versioning, deny non-HTTPS access; ECR: lifecycle keeps 5 images<br>+ Opened PR #5, fixed the CI error (`ruff` EXE001)<br>+ Installed Docker Desktop, built and pushed the ingest image to ECR | 15/10/2026 | 15/10/2026 | [PR #5](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/5)<br>[FCJ Lab 000038](https://000038.awsfcaj.com/)<br>[FCJ Lab 000015](https://000015.awsfcaj.com/) |
| Fri | **Ingest Lambda from a container image**<br>+ Lambda running from the image in ECR<br>+ A dedicated IAM role for the Lambda following least privilege<br>+ Log group kept 30 days, `Project`, `Owner`, `Env` tags on resources | 16/10/2026 | 16/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/)<br>[FCJ Lab 000044](https://000044.awsfcaj.com/) |
| Sat | **Review fixes**<br>+ ECR: `DESTROY` in dev, `RETAIN` in prod<br>+ Used an ingest image built from a digest-pinned base image<br>+ Updated the handoff doc, merged PR #9 | 17/10/2026 | 17/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[PR #9](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/9) |
| Sun | **Deploying the ingest Lambda**<br>+ Merged PR #7 and deployed<br>+ Invoked it with `dry_run`, then ran it for real for the first time<br>+ Checked the data quality file and the `REPORT` line in CloudWatch Logs | 18/10/2026 | 18/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |

### Week 5 achievements

* Deployed my first CDK stack (`CpawsData`) and got my first PR merged.
* The ingest Lambda runs from a container image in ECR, writes price data to S3 and logs to CloudWatch.
* Learned the infrastructure workflow: `synth` → `diff` → `deploy`, then `diff` again to confirm nothing is left.

### Difficulties and how I handled them

* `cdk synth` failed with `ModuleNotFoundError` because the stack file was in the wrong folder. Moving it to `infra/stacks/` fixed it.
* The project has two virtual environments both named `.venv` (one for code, one for CDK). With the wrong one active, `cdk` cannot find `aws_cdk` and `ruff` is not found. Since then I always `deactivate` before activating the other one.
* `docker login` to ECR on Windows failed to store the credential (the ECR token is too long for the default store). I used a temporary Docker config that only applies to the open PowerShell window, so the main config stays untouched.
* The first cold start of the ingest Lambda hit the 10-second init timeout (the image is heavy because of pandas). Lambda re-ran init and the invocation still succeeded; I noted it to watch in later runs.
