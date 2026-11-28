---
title: "Self-Assessment"
date: 2026-11-03
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I interned at **Amazon Web Services Vietnam Company Limited** in the **First Cloud AI Journey (FCAJ)** program from 14/09/2026 to 14/12/2026. In the first four weeks I learned AWS fundamentals through the FCJ roadmap and the AWS Cloud Practitioner Essentials course. From 12/10 I worked on the **CPAWS** team project (gold, silver and crude oil price forecasting with an explanatory chatbot) as the **Platform** member: writing and deploying infrastructure with AWS CDK, Lambda, a React web app on AWS Amplify, reviewing the infrastructure parts of the team's pull requests, and operating the production release. The skills I improved most are infrastructure as code, deploying safely (`cdk diff` first, one stack at a time), checking claims against the AWS documentation, and working as a team through pull requests.

| No. | Criteria | Good | Fair | Average | Comments |
| --- | -------- | ---- | ---- | ------- | -------- |
| 1 | **Professional knowledge** | ☐ | ✅ | ☐ | Starting as a newcomer to AWS, I wrote and deployed CDK stacks with S3, ECR, Lambda container images, EventBridge Scheduler, DynamoDB, API Gateway, Cognito and CloudWatch alarms, and published the web app on Amplify. Networking (VPC, subnets, VPN) I only practiced in labs, since the project is serverless. |
| 2 | **Self-learning and research** | ✅ | ☐ | ☐ | Finished the Cloud Practitioner Essentials course with notes and a quiz for every module. During the project I checked the CloudFormation and CDK docs before drawing conclusions, for example which Cognito user pool properties update in place. I also built my own experiments on a personal account to write my blog posts. |
| 3 | **Proactiveness** | ✅ | ☐ | ☐ | Took on infrastructure and deploy tasks and raised risks early (user pool replacement, the web flag not blocking anyone, the chatbot usage limit). Prepared a cost report for the team on my own and found a leftover charge in a region outside the project. |
| 4 | **Discipline and compliance with rules** | ☐ | ✅ | ☐ | Followed the team process: deploying outside the system's run windows, review before merge, no account details in the repo. I did not reach the recommended number of office days, and I forgot the monitoring check on two evenings. |
| 5 | **Communication** | ☐ | ✅ | ☐ | Reported deploy results, checks and costs to the team after each task; my review comments say what I checked and what I found. Some of my messages are still long and should be shorter so the team can read them quickly. |
| 6 | **Teamwork** | ✅ | ☐ | ☐ | Reviewed the infrastructure, CDK and IAM parts of teammates' PRs, followed the team lead's assignments and deadlines, and worked with the security owner before changing the sign-in configuration. Attended all team meetings. |
| 7 | **Problem-solving** | ✅ | ☐ | ☐ | Solved the issues I ran into: a duplicate log group name on deploy, CORS between the web app and the API, image file hashes differing because of CRLF/LF line endings, a release tag pointing at the wrong commit. Each time I found the cause first and wrote down how to avoid it. |
| 8 | **Contribution to the Workshop** | ✅ | ☐ | ☐ | The CDK infrastructure, scheduled Lambda functions, API, Cognito and the Amplify web app in our team Workshop include parts I wrote and deployed. I also wrote Chapter 4 (architecture, deployment, operations) of the team report and deployed `v1.0.0` and `v1.0.1` from the `production` branch. |

### Needs improvement

* Learn AWS networking in more depth (VPC, private subnets, VPC endpoints), which the project did not need.
* Write shorter messages and reports, with the conclusion first.
* Set reminders for daily recurring tasks so none are missed.
