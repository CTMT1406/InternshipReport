---
title: "Event 5: FCAJ x FPTU – Cloud Mastery 1"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Summary Report: “FCAJ x FPTU: Cloud Mastery 1”

An official First Cloud AI Journey session for FPT University students, on taking AI applications from prototype to enterprise production and on the building blocks of Amazon Bedrock AgentCore.

### Event Objectives

- Show the gap between an AI model that works in class and an AI application serving millions of users.
- Present how companies build AI agents on AWS through real case studies.
- Go deep into the components of Amazon Bedrock AgentCore: Runtime, Identity, Gateway, Memory, Observability.

### Speakers

- **Khang Duong** – FCAJ member
- **Huyen** – AI Engineer Fresher, FPT Software HCMC
- **Nguyen Lam Anh** – AI Engineer, FCAJ
- **Nguyen Quoc Bao** – Cloud Engineer, AWS First Cloud AI Journey
- **Huynh An Khuong** – AI Engineer, FPT Software

### Key Highlights

#### From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

- A restaurant analogy: the prototype is a home kitchen, enterprise AI is a restaurant chain, the cloud is the central kitchen. Academic AI aims for accuracy on a clean dataset; enterprise AI must deliver business value with constantly changing data, millions of users and 24/7 uptime.
- An AI application needs more than a model, built on four pillars:
  - **Security:** KMS for data, IAM for access, Guardrails for AI-specific risk.
  - **Scalability:** Lambda, Auto Scaling, Load Balancer.
  - **Reliability:** health checks, retries, failover, alarms.
  - **Cost:** pay-per-use, right-sizing, caching.
- Use AI wisely: a large model as the "head chef" orchestrating smaller, cheaper models for each task; pick the right model for the task and cache repeated questions.

#### AI in Enterprise: Enterprise Challenges and Amazon Bedrock AgentCore

- **Cox Automotive case study:** scaling agents across the enterprise hit two problems: security (agents touching sensitive data, needing fine-grained access per agent) and no standard environment to run and orchestrate agents. They standardized on AgentCore Runtime, AgentCore Identity and Amazon Bedrock Guardrails, then put 17 agents into production from 57 ideas.
- **Mobileye case study:** a hybrid support agent, with the ticket system on-premises and the agent running on AgentCore. Credentials stay in Secrets Manager and every step is traced. The agent automates about 66% of the total ticket volume, cutting response time from hours to about 1 minute.
- **Agents don't throw errors like normal code,** so every run must be observed and graded: code checks, LLM-as-a-judge, red teaming.
- **Three takeaways from this part:**
  - Build security and scale into the foundation from the start, not as a patch.
  - Agents only create value when they reach real systems and live data.
  - If you can't measure it, you can't trust it: log everything and set targets first.
- **Duolingo case study:** every team kept rebuilding the same agent setup, which is why a shared agent platform matters.
- **Strands Agents SDK and AgentCore Runtime:** build the agent with Strands (the demo was an order lookup agent), run it on AgentCore Runtime. The runtime handles compute, session isolation and scaling; you still own the business rules, data, tools and testing.

#### The Core of Agent

- **AgentCore Identity:** inbound auth (may this user call the agent?) is separated from outbound auth (may the agent access a resource on the user's behalf?), following a 5-step skeleton.
- **AgentCore Gateway:** one gateway for agents to use tools and APIs over MCP, with tool search and authorization, built for hundreds of agents and thousands of tools.
- **AgentCore Memory:** short-term memory (raw interactions) and long-term memory (extracted insights and user preferences in a vector store). Memory is the often-overlooked part of an agent's context.
- **AgentCore Observability:** "You cannot fix what you cannot see." Trace every agent step (tool calls, LLM calls, tokens, latency) and show it on dashboards next to service health metrics. Observability integrates with Amazon CloudWatch.

#### Q&A and closing

- Attendees asked the speakers questions about the topics presented.
- A mini quiz at the end, the feedback form and a souvenir photo with the speakers.

### Key Takeaways

#### The system around the model

- The hard part of enterprise AI is not the model but the system around it: security, reliability, scalability and cost.

#### Identity and access for agents

- For agents, identity and access must be handled in two directions: who may call the agent, and what the agent may do on the user's behalf.

#### Observing and evaluating agents

- An agent can be wrong without raising an error, so each run must be traced and evaluated instead of waiting for failures.

#### Cost of using models

- Not every question needs a large model. Routing work to small models and caching repeated questions cuts cost noticeably.

### Some event photos

![Check-in photo at the Cloud Mastery 1 event](/images/4-EventParticipated/4.5-Event5/checkin.jpg)

*Figure 1: Check-in in the event room, 26th floor, Bitexco Financial Tower, morning of 14/11/2026.*

![From Prototype to Production session](/images/4-EventParticipated/4.5-Event5/slide-prototype-to-production.jpg)

*Figure 2: The opening session "From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud".*

![Components of Amazon Bedrock AgentCore](/images/4-EventParticipated/4.5-Event5/slide-agentcore-map.jpg)

*Figure 3: Overview slide of the Amazon Bedrock AgentCore components: Runtime, Identity, Gateway, Memory, Observability.*

> Overall, the event showed me that taking AI to production is a system problem: security, reliability, observability and cost matter as much as the model itself.
