---
title: "Week 1 Worklog"
date: 2026-11-03
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 objectives

* Get to know the First Cloud AI Journey program, its rules and scoring.
* Start The First Cloud Journey roadmap: account creation, cost management, AWS Support and IAM.
* Study Modules 1 to 3 of AWS Cloud Practitioner Essentials (CPE): cloud concepts and compute services.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **Program start**<br>+ Read the program details, internship rules and scoring<br>+ Go through the Explore AWS Services roadmap and make a checklist of workshops<br>+ Lab 000001: the Free Tier plan, how to earn the full credit, services that drain credit | 14/09/2026 | 14/09/2026 | [FCAJ rules](https://hcm-rules.awsfcaj.com/)<br>[FCJ: Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/)<br>[FCJ Lab 000001](https://000001.awsfcaj.com/) |
| Tue | **Labs 000007, 000009 and start of 000002**<br>+ AWS Budgets: cost, usage, RI and Savings Plans budgets, clean-up<br>+ AWS Support: support plans, opening and managing support cases<br>+ IAM: introduction, IAM users and groups<br>+ At the IAM lab I switched to the CPE course for theory, then mapped it back to the FCJ roadmap | 15/09/2026 | 15/09/2026 | [FCJ Lab 000007](https://000007.awsfcaj.com/)<br>[FCJ Lab 000009](https://000009.awsfcaj.com/)<br>[FCJ Lab 000002](https://000002.awsfcaj.com/) |
| Wed | **CPE Module 1: Introduction to the Cloud**<br>+ Client-server model, definition of cloud computing, deployment models<br>+ The six benefits of the AWS Cloud<br>+ Global infrastructure: Regions, Availability Zones, edge locations<br>+ Shared Responsibility Model<br>+ Wrote a summary note, did an 8-question quiz | 16/09/2026 | 16/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[01-01](https://youtu.be/HxYZAK1coOI) [01-02](https://youtu.be/IK59Zdd1poE) [01-03](https://youtu.be/HSzrWGqo3ME)<br>[01-04](https://youtu.be/pjr5a-HYAjI) [05-01](https://youtu.be/tsobAlSg19g) |
| Thu | **CPE Module 2: Compute in the Cloud**<br>+ Amazon EC2 and instance type families<br>+ Three ways to provision resources (Console, CLI, SDK), all calling the same APIs<br>+ EC2 pricing options<br>+ EC2 Auto Scaling and Elastic Load Balancing<br>+ Messaging with Amazon SQS and Amazon SNS<br>+ 12-question quiz | 17/09/2026 | 17/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[03-01](https://youtu.be/-t5h4N6vfBs) [03-07](https://youtu.be/Ew3QRaKJQSA) [02-03](https://youtu.be/CXU8D3kyxIc)<br>[Lab 000004](https://000004.awsfcaj.com/) [Lab 000006](https://000006.awsfcaj.com/) [Lab 000077](https://000077.awsfcaj.com/) |
| Thu–Fri | **CPE Module 3: Exploring Compute Services**<br>+ Serverless and AWS Lambda<br>+ Containers and orchestration: Amazon ECS, Amazon EKS, AWS Fargate<br>+ Other compute services: Elastic Beanstalk, AWS Batch, Lightsail<br>+ 10-question quiz | 17/09/2026 | 18/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[Lab 000022](https://000022.awsfcaj.com/) [Lab 000015](https://000015.awsfcaj.com/)<br>[Lab 000016](https://000016.awsfcaj.com/) [Lab 000045](https://000045.awsfcaj.com/) |

### Week 1 achievements

* Understood the program rules and how it is scored.
* Finished the first FCJ labs: account creation, budgets and AWS Support.
* Completed CPE Modules 1 to 3, each with a note file and a quiz.

### Difficulties and how I handled them

* I mixed up EC2 Auto Scaling and Elastic Load Balancing. The difference: Auto Scaling changes the number of instances with the load, ELB spreads requests across the instances that exist.
* I thought Lambda's 15-minute limit applied to a whole queue. It is the maximum duration of **one invocation**; longer jobs belong on another service such as AWS Batch or containers.
