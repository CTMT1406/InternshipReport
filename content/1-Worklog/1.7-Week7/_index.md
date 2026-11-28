---
title: "Week 7 Worklog"
date: 2026-11-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 objectives

* Watch the first automatic forecast runs and handle the issues they raise.
* Add a DynamoDB table for news labels and an alert when price data goes stale.
* Write the infrastructure for the chatbot API `POST /chat` (a Lambda calling Amazon Bedrock).

### Tasks this week

| Day | Task | Start date | Completion date | References |
| --- | ---- | ---------- | --------------- | ---------- |
| Mon | **PR reviews and dashboard spec**<br>+ Team meeting: assessed the Well-Architected criteria and revised the project architecture<br>+ Reviewed the team's PRs #36–#41<br>+ Wrote the spec for the web dashboard<br>**Event: Smart Plushies for Children (afternoon)**<br>+ Volunteered with Amazon and Operation Smile Vietnam at the HCMC office | 26/10/2026 | 26/10/2026 | [Pull requests](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pulls?q=is%3Apr) |
| Tue | **News label table and stale data alert**<br>+ DynamoDB table `NewsLabels` in the `CpawsServing` stack, IAM split into separate statements<br>+ Ingest logs `INGEST_STALE` when the latest price session is older than the trading calendar expects | 27/10/2026 | 27/10/2026 | [PR #43](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/43)<br>[PR #44](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/44)<br>[FCJ Lab 000060](https://000060.awsfcaj.com/) |
| Wed | **First automatic forecast run**<br>+ Checked the run on the evening of 27/10: Scheduler → ingest → predict wrote 4 assets to DynamoDB<br>+ Built a new ingest image and changed the default tag in CDK<br>+ Merged PRs #43, #44, #50 and deployed `CpawsServing`<br>+ Reviewed the rolling accuracy RFC (#45) | 28/10/2026 | 28/10/2026 | [PR #50](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/50)<br>[PR #45](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/45)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |
| Thu | **Reviews and operations**<br>+ Team working day: completed the full CPAWS proposal<br>+ Reviewed PRs #48 and #51–#57<br>+ Checked the `created_at` field on forecast records<br>+ Watched the ingest Lambda init timeout | 29/10/2026 | 29/10/2026 | [PR #48](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/48)<br>[PR #53](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/53) |
| Fri–Sat | **`POST /chat` infrastructure and a new predict image**<br>+ CDK PR for `/chat`: chat Lambda, usage counter table (TTL), alarms<br>+ Built and deployed the predict image from PR #48, confirmed a real write; changed the default image tag (PR #68)<br>+ Reviewed the evaluation data contract (#65) | 30/10/2026 | 31/10/2026 | [PR #63](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/63)<br>[PR #68](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/68)<br>[FCJ Lab 000066](https://000066.awsfcaj.com/) |

### Week 7 achievements

* The system now forecasts the 4 assets (gold, silver, Brent, WTI) every evening without manual steps.
* There is a news label table for the chatbot and an alert when price data is stale.
* Finished the infrastructure PR for the chatbot API, ready to deploy early next week.

### Difficulties and how I handled them

* The ingest Lambda sometimes hit the init timeout on cold starts (over 10 seconds importing libraries from a large image). Lambda re-ran init so the run still finished; the team kept 1024 MB / 300 seconds and kept watching.
* With many PRs open at once it was easy to review an old version. I always checked the latest commit of a PR and ran the tests on it before commenting.
