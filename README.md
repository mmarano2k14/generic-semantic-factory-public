# [![Generic Semantic Factory — Knowledge Studio](assets/figures/banner.png)](assets/figures/banner.png)

**Discover how enterprise software behaves. Verify the rules. Reuse what you learn.**

When a warehouse sends a quantity, should the receiving system replace the balance or add to it? Generic Semantic Factory (GSF) traces each interpretation to its sources, predicts the effect and tests it where authorized. Your integration team gets a rule it can apply again, the conditions that limit it and the evidence behind it.

![Python](https://img.shields.io/badge/Python-244b67?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-08655c?logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-315575?logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-182d38?logo=react&logoColor=78efd2)

[Business cases](docs/cases.md) · [Evidence](docs/evidence.md) · [Studio tour](docs/studio.md) · [Architecture](docs/architecture.md) · [Live demo](#live-demo)

## Three decisions backed by evidence

| Question | Result within the study |
| --- | --- |
| Can we predict a stock count? | In the [Grocy study](docs/evidence.md#stock-reuse), the reused rule matches **9 of 10 inventory cases** in full and **45 of 50 fields** across those same cases. |
| Can we reuse a plan creation rule? | The [Odoo Community Association (OCA) Maintenance study](docs/evidence.md#plan-creation) confirms **6 of 6 creation fields on each of two fresh sites**. A separate blind test also confirms that the rule rejects an incompatible role. |
| Can we compare inspection controls before connecting to a site? | [Industrial quality research](docs/evidence.md#quality-manuals) draws on **30 documents** across Dynamics 365, IFS Cloud and ERPNext. The findings distinguish sampling, inspection decisions and stock restrictions. |

[![Studio shows screening decisions by outcome and origin for maintenance planning](assets/screenshots/screening.png)](assets/screenshots/screening.png)
*Studio records why research stops or continues. The chart distinguishes model judgments, memory, metadata and hypotheses.*

## How a mission learns

[![Scope the question, discover providers, trace sources, test with permission, compare and reuse or investigate gaps](assets/figures/mission.png)](assets/figures/mission.png)

A mission is a bounded investigation. GSF links a claim to the release it describes. For a native trial, it freezes the prediction before the provider acts and checks the resulting state independently. A later mission can evaluate an adopted rule without another model call when its conditions still hold.

## Guided tour

1. [Find a capability](docs/catalog.md) and [follow a source](docs/discovery.md) from a business question to a testable claim.
2. [Inspect the agents](docs/agents.md) and [review memory and model choices](docs/memory.md) to see who made a decision and why.
3. [Check qualification](docs/qualification.md) and [review costs and permissions](docs/governance.md) before relying on a result.
4. [Walk through Studio](docs/studio.md) or [trace execution and verify Runtime results](docs/architecture.md).

<details>
<summary>Why an unchanged stock balance matters</summary>

A warehouse needs proof that an operator confirmed a count. Both systems can leave the quantity unchanged while only one commits a transaction. The [stock comparison](docs/cases.md#stock) shows how that difference changes the acceptance test.

</details>

## Live demo

Developed by **Marco Marano** — software architect and hands-on engineer focused on agentic AI, distributed systems, semantic knowledge engineering and enterprise platforms.

[Invite Marco to demonstrate GSF](mailto:m.marano2k14@gmail.com?subject=Generic%20Semantic%20Factory%20demo). Bring a business rule your integration depends on and follow it from source to decision.
