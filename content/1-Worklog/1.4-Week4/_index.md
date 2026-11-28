---
title: "Week 4 Worklog"
date: 2026-11-03
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 objectives

* Finish Module 7 (Databases) of the CPE course and review Modules 1 to 7.
* Prepare for the CPAWS team project: forecasting gold, silver and crude oil prices with a chatbot that explains the forecasts, running serverless on AWS.
* Take the Platform role in the 5-person team and set up my working environment.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **CPE Module 7: Databases**<br>+ Shared Responsibility Model for databases<br>+ Amazon RDS and Amazon Aurora; Multi-AZ and Read Replicas<br>+ Amazon DynamoDB (NoSQL), ElastiCache and DAX<br>+ DocumentDB, Neptune, AWS Backup<br>+ 15-question quiz; progress board updated: Modules 1–7 done<br>+ The team created the CPAWS repository | 05/10/2026 | 05/10/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[06-01](https://youtu.be/OOD2RwWuLRw) [06-02](https://youtu.be/qbrobQZrokY) [06-03](https://youtu.be/UvdiRW34aNI)<br>[Lab 000005](https://000005.awsfcaj.com/) [Lab 000060](https://000060.awsfcaj.com/) [Lab 000061](https://000061.awsfcaj.com/) |
| Tue | **Review of Modules 1–7**<br>+ Worked through the Module 6 self-check questions<br>+ Reviewed the common mistakes noted for each module | 06/10/2026 | 06/10/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>[FCJ: Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| Wed | **Starting the CPAWS project**<br>+ Cloned the repository, read the proposal, planned architecture and ADRs<br>+ Listed the Platform tasks for the first week | 07/10/2026 | 07/10/2026 | [CPAWS repository](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| Thu | **Learning Git and installing tools**<br>+ Git basics: clone, branch, commit, push, pull request<br>+ Installed Python 3.11, Node.js, AWS CLI v2, AWS CDK CLI | 08/10/2026 | 08/10/2026 | [Pro Git](https://git-scm.com/book/en/v2)<br>[FCJ Lab 000011](https://000011.awsfcaj.com/) |
| Fri | **Infrastructure as Code**<br>+ How CDK generates CloudFormation templates<br>+ The `cdk synth`, `cdk diff`, `cdk deploy` commands | 09/10/2026 | 09/10/2026 | [FCJ Lab 000037](https://000037.awsfcaj.com/)<br>[FCJ Lab 000038](https://000038.awsfcaj.com/) |
| Sat | **Branch workflow and CI**<br>+ Agreed on `developer` (default) and `production` branches, PRs into `developer`<br>+ Set up CI running `ruff` and `pytest`<br>+ Wrote a handoff file recording my role, environment and progress | 10/10/2026 | 10/10/2026 | [GitHub Actions](https://docs.github.com/en/actions)<br>[FCJ Lab 000017](https://000017.awsfcaj.com/) |

### Week 4 achievements

* Completed CPE Modules 1 to 7, each with a note and a quiz.
* Took the Platform role in CPAWS: writing and deploying infrastructure with CDK, building images, the web app and Amplify.
* My machine has all the tools (Git, Python, Node.js, AWS CLI, CDK) and I know the team's branch and PR workflow.

### Difficulties and how I handled them

* I confused RDS Multi-AZ with Read Replicas. How I remember it: Multi-AZ is for fault tolerance (the standby does not serve reads), Read Replicas are for read scaling.
* I confused the number of Aurora Replicas (up to 15) with the 6 copies of data in Aurora's storage layer. They are different layers: replicas are instances for reads, the 6 copies are how storage keeps data across 3 AZs.
* I had never used Git before the project. I learned step by step on the team repository and ran risky commands (commit, push, merge) only after I understood their effect and how to undo them.
