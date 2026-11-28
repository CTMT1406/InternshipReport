---
title: "Week 2 Worklog"
date: 2026-11-03
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 objectives

* Study Module 4 (Going Global) and Module 5 (Networking) of the CPE course.
* Understand how to choose a Region, how networking is organized in Amazon VPC and the ways to connect to AWS.
* Attend the first program event.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **CPE Module 4: Going Global**<br>+ Criteria for choosing a Region (compliance, latency, service availability, pricing)<br>+ Global infrastructure: Regions, Availability Zones, edge locations, AWS Outposts<br>+ Infrastructure as Code with AWS CloudFormation (declarative approach)<br>+ 12-question quiz | 21/09/2026 | 21/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[01-04](https://youtu.be/pjr5a-HYAjI) [01-05](https://youtu.be/2PQYqH_HkXw)<br>[Lab 000037](https://000037.awsfcaj.com/) |
| Tue | **CPE Module 5: Networking (lessons 1–2)**<br>+ Introduction to networking on AWS<br>+ Organizing resources in Amazon VPC: subnets, Internet Gateway, Virtual Private Gateway | 22/09/2026 | 22/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[02-01](https://youtu.be/O9Ac_vGHquM) [Lab 000003](https://000003.awsfcaj.com/) |
| Wed | **CPE Module 5: Networking (lesson 3)**<br>+ Ways to connect to AWS: AWS Client VPN, AWS Site-to-Site VPN, AWS Direct Connect | 23/09/2026 | 23/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[02-03](https://youtu.be/CXU8D3kyxIc) [Lab 000003](https://000003.awsfcaj.com/) |
| Thu | **CPE Module 5: Networking (lessons 4–5)**<br>+ Public and private subnets, Security Groups, Network ACLs<br>+ Watched the Amazon VPC console demo | 24/09/2026 | 24/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[02-02](https://youtu.be/BPuD1l2hEQ4) [Lab 000003](https://000003.awsfcaj.com/) |
| Fri | **CPE Module 5: Networking (lessons 6–7)**<br>+ Team project meeting: brainstormed, analyzed and researched ideas to pick a suitable one<br>+ Global networking: DNS, Amazon Route 53, Amazon CloudFront, AWS Global Accelerator<br>+ Global architecture example (Cloud in Real Life)<br>+ Wrote a summary note, 14-question quiz | 25/09/2026 | 25/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[Lab 000094](https://000094.awsfcaj.com/) [Lab 000010](https://000010.awsfcaj.com/) |
| Sat | **Event: Buildrathon Kickoff (CMC Global x AWS Study Group)**<br>+ Talkshow "The Thinking Behind Building the Bot" on AI agents at the AWS Vietnam office<br>+ Took notes and a check-in photo | 26/09/2026 | 26/09/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |

### Week 2 achievements

* Completed CPE Modules 4 and 5, each with a note and a quiz.
* Can explain how a user request travels through Route 53 and CloudFront to resources inside a VPC.
* Attended the AI agent talkshow (Buildrathon Kickoff) at the AWS Vietnam office.

### Difficulties and how I handled them

* I confused High Availability, Agility and Elasticity. After the quiz I could separate them: HA means the system keeps running when a part fails, Agility is how fast you can try and ship new things, Elasticity is scaling resources up and down with demand.
* I thought a subnet was "public" because of its name or because the VPC had an Internet Gateway. In fact the **route table** decides: a subnet is public when its route table sends `0.0.0.0/0` to the Internet Gateway.
* I mixed up Site-to-Site VPN with the Virtual Private Gateway, and CloudFront with Global Accelerator. I added a comparison table to my note: the VPN is the connection, the Virtual Private Gateway is the AWS-side endpoint; CloudFront caches content at the edge, Global Accelerator only optimizes the network path to the application.
