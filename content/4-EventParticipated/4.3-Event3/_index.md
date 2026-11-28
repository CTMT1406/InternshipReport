---
title: "Event 3: Fireside Chat with Dr. Werner Vogels"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

A community session with Dr. Werner Vogels, CTO of Amazon, organized by AWS First Cloud AI Journey and Amazon.

### Event Objectives

- Hear Dr. Werner Vogels share his experience building and operating systems at global scale.
- Discuss the future of cloud, AI and the software engineering profession as AI writes more and more code.
- Live Q&A and networking with students and engineers in the community.

### Speakers

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer, Amazon

### Key Highlights

#### From an outage to DynamoDB

- On a peak shopping day, Amazon's relational database cluster was overloaded and customer data storage went down for a whole day.
- Looking back at the workload, the team found about 70% of queries were simple key-value lookups (such as fetching a cart by ID), 20% used a single table, and only 10% really needed a relational database.
- Amazon then built its own distributed key-value store, the basis of Dynamo and DynamoDB.

#### Four operational habits

- Measure latency at P99.9, not just the median, because the median ignores the experience of half of the users.
- Design for "everything fails all the time": the system keeps running when one or two data centers go down.
- Run GameDays: deliberately cut off real data centers to test automatic failover.
- Pay-as-you-go: customers are not locked into long contracts, so the provider has to serve them well every day.

#### The "Renaissance Developer"

- Engineers will not be replaced by AI if they keep evolving, with five traits: curiosity and continuous learning, systems thinking, ownership, T-shaped expertise and communication.
- A communication example: explaining to the business why 99.99% uptime costs much more than 99%.

#### AI as a catalyst, humans at the core

- AI has cut prototyping from weeks to hours.
- But he compared AI to an imprecise natural-language compiler: its code still needs a human to check security, edge cases and efficiency.

### Key Takeaways

#### Choose a database by how the data is queried

- Choose a database by how the data is really queried, not by habit. When most queries are simple, a key-value store like DynamoDB is cheaper and scales more easily than a relational database.

#### Monitor high percentiles

- Averages and medians can hide the users with the worst experience. Monitoring should also look at high percentiles.

#### Design to tolerate failure

- Reliability does not come from hoping nothing breaks, but from designing to tolerate failure and rehearsing failures regularly.

#### Owning code written by AI

- AI helps write code faster, but the engineer is still responsible for that code. Understanding the system and reviewing code matter even more.

### Some event photos

![Group photo at the Fireside Chat event](/images/4-EventParticipated/4.3-Event3/checkin.jpg)
*Figure 1: With my team at the event, 26th floor, Bitexco Financial Tower, 02/10/2026.* 

![Fireside Chat with Dr. Werner event poster](/images/4-EventParticipated/4.3-Event3/poster.png)

*Figure 2: Poster of Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam.*

> Overall, the session let me look at system design through Amazon's real experience: pick the tool for the problem, measure the right numbers, prepare for failure, and keep the engineer's responsibility when using AI.
