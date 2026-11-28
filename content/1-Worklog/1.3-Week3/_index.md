---
title: "Week 3 Worklog"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 objectives

* Study Module 6 (Storage) of the CPE course, the longest module with 11 lessons.
* Tell block, object and file storage apart, and know when to use EBS, S3, EFS and FSx.
* Attend two events: the AWS Cloud & AI Day Hanoi Watch Party and the Fireside Chat with Dr. Werner Vogels.

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **CPE Module 6: Storage (lessons 1–3)**<br>+ Block, object and file storage; the Shared Responsibility Model for storage<br>+ EC2 instance store and Amazon EBS<br>+ EBS data lifecycle: incremental snapshots, Amazon Data Lifecycle Manager | 28/09/2026 | 28/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[03-03](https://youtu.be/yAR6QRT3N1k) [03-04](https://youtu.be/hKr_TfGP7NY)<br>[Lab 000088](https://000088.awsfcaj.com/) |
| Tue | **Event: AWS Cloud & AI Day Hanoi – HCMC Watch Party**<br>+ Followed sessions from Hanoi on agentic AI and AWS infrastructure in Vietnam<br>+ Took notes and check-in photos<br>**Team project meeting: finalized the idea and added the planned features** | 29/09/2026 | 29/09/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |
| Wed | **CPE Module 6: Storage (lessons 4–6)**<br>+ Amazon S3: buckets, objects, Block Public Access, bucket policies<br>+ S3 storage classes and S3 Lifecycle<br>+ Watched the S3 console demo | 30/09/2026 | 30/09/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[04-01](https://youtu.be/_yunukwcAwc) [04-02](https://youtu.be/mPBjB6Ltl_Q)<br>[Lab 000057](https://000057.awsfcaj.com/) |
| Thu | **CPE Module 6: Storage (lessons 7–9)**<br>+ Amazon EFS and its storage classes<br>+ Amazon FSx and how to pick an FSx type per workload<br>+ AWS Storage Gateway: S3 File Gateway, Volume Gateway, Tape Gateway | 01/10/2026 | 01/10/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[04-03](https://youtu.be/YXn8Q_Hpsu4) [Lab 000025](https://000025.awsfcaj.com/)<br>[Lab 000024](https://000024.awsfcaj.com/) |
| Fri | **Event: Fireside Chat with Dr. Werner Vogels (morning)**<br>+ Amazon's CTO on operating systems at scale, the origin of DynamoDB and the engineer's role in the AI era<br>**CPE Module 6: Storage (lessons 10–11, afternoon)**<br>+ AWS Elastic Disaster Recovery<br>+ Comparing storage services with real-life scenarios<br>+ Wrote a summary note with a module-wide comparison table and self-check questions | 02/10/2026 | 02/10/2026 | [CPE course (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ equivalent:<br>[Lab 000100](https://000100.awsfcaj.com/) [Lab 000013](https://000013.awsfcaj.com/) |

### Week 3 achievements

* Completed all 11 lessons of Module 6, with a comparison table of storage services.
* Can pick a storage service per scenario: S3 for static websites and backups, EBS for a database on EC2, EFS when many instances share files.
* Attended the AWS Cloud & AI Day Hanoi Watch Party and the Fireside Chat with Dr. Werner Vogels.

### Difficulties and how I handled them

* Module 6 has many easily confused pairs (instance store vs EBS, S3 Lifecycle vs Intelligent-Tiering, EBS snapshots vs Data Lifecycle Manager). I collected them in one "easily confused" table in my note for quick review.
* I first read S3's "11 nines" as availability. It is **durability** (the chance an object is not lost over a year); availability is a separate figure.
