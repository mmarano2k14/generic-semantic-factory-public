# Generic Semantic Factory

**Autonomous business capability discovery, provider intelligence and evidence-grounded semantic learning.**

*From fragmented software knowledge to a reusable, continuously evolving semantic understanding of business systems.*

`Agentic AI` | `Multi-Agent Systems` | `Hybrid AI` | `Semantic Canonicalization`

`Executable Knowledge` | `Autonomous Learning` | `Active Development` | `Private Implementation`

## Vision

Enterprise software systems often implement similar business capabilities through very different data models, interfaces, rules and workflows. Knowing that two products support inventory management or quality inspection does not mean knowing whether they behave in the same way.

Generic Semantic Factory (GSF) is an AI-driven research and knowledge engineering platform designed to discover, investigate, compare and understand business capabilities across heterogeneous software providers.

Its purpose is not simply to retrieve information or generate an answer. It is to transform evidence into structured, persistent and reusable knowledge: what a system can do, under which conditions, through which operations, with which dependencies and with what observable consequences.

## Autonomous Learning Architecture

The platform is designed around a continuous, provider-neutral learning cycle:

```text
+---------------------------------------------------------+
|            01  Business domain and objectives           |
|           Business context and research goals           |
+---------------------------------------------------------+
                             |
                             v
+---------------------------------------------------------+
|       02  Capability and sub-capability discovery       | <---+
|          Operations, concepts and relationships         |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|            03  Autonomous provider discovery            |     |
|      Products, versions and documented capabilities     |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|         04  Deep documentary and source research        |     |
|        Official docs, APIs, code and dependencies       |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|        05  Behavioral learning and qualification        |     |
|    Conditions, state transitions and observed effects   |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|       06  Cross-provider semantic canonicalization      |     |
|        Common concepts, variants and divergences        |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|           07  Persistent executable knowledge           |     |
|         Evidence, memory and deterministic reuse        |     |
+---------------------------------------------------------+     |
                             |                                  |
                             v                                  |
+---------------------------------------------------------+     |
|         08  Gap analysis and follow-up research         |     |
|        Missing facts drive the next investigation       | -----+
+---------------------------------------------------------+

                  CONTINUOUS AUTONOMOUS LEARNING
```

Research missions coordinate specialized agents, retain evidence and identify the next useful investigation. Newly acquired knowledge can guide subsequent discovery, rather than requiring a new manually engineered research workflow for every provider.

## Core capabilities

| Area | Purpose |
| --- | --- |
| Capability discovery | Identify business capabilities, sub-capabilities, operations and relationships beyond initial product descriptions. |
| Provider intelligence | Discover relevant software products and versions, assess their suitability and investigate their documented behavior. |
| Deep research | Analyze official documentation, API contracts, source code, dependencies and upstream tests when available. |
| Behavioral learning | Represent typed inputs, preconditions, state transitions, dependencies and direct or indirect effects. |
| Evidence qualification | Distinguish documented claims, static code-derived hypotheses and independently observed behavior. |
| Semantic canonicalization | Identify shared business concepts while preserving provider-specific constraints, differences and unknowns. |
| Executable knowledge | Compile and reuse eligible behavioral knowledge for deterministic predictions and composition. |
| Persistent memory | Retain evidence, provenance, versioned knowledge, contradictions and research gaps across missions. |
| Governance | Control research scope, resource consumption, knowledge applicability and execution permissions. |

## Hybrid intelligence: knowledge first, models when needed

GSF combines local language models, frontier LLMs and deterministic software components.

```text
          +-----------------------------------------------------+
          |                  Business objective                 |
          +-----------------------------------------------------+
                                     |
                                     v
          +-----------------------------------------------------+
          |         Knowledge retrieval and gap analysis        |
          |          Persistent evidence-backed memory          |
          +-----------------------------------------------------+
                                     |
                 +-------------------+-------------------+
                 |                                       |
       Knowledge available                         Knowledge gap
                 v                                       v
+---------------------------------+     +---------------------------------+
|     Deterministic reasoning     |     |      Hybrid research agents     |
|   Typed rules and composition   |     |       Local Qwen inference      |
|       Semantic comparison       |     |     Frontier LLM arbitration    |
+---------------------------------+     +---------------------------------+
                 |                                       |
                 |                                       v
                 |                      +---------------------------------+
                 |                      |      Evidence qualification     |
                 |                      |       Applicability checks      |
                 |                      +---------------------------------+
                 |                                       |
                 |                                       v
                 |                      +---------------------------------+
                 |                      |       Persistent knowledge      |
                 |                      |     Validated facts and gaps    |
                 |                      |     Reuse in future missions    |
                 |                      +---------------------------------+
                 |                                       |
                 |                                       v
                 +-------------------+-------------------+
                                     |
                                     v
          +-----------------------------------------------------+
          |               Evidence-grounded result              |
          |     Supported conclusions and explicit unknowns     |
          +-----------------------------------------------------+
```

- **Local inference (Qwen):** bounded research, interpretation and structured knowledge proposals.
- **Frontier LLMs (OpenAI):** more complex reasoning, validation and arbitration when needed.
- **Deterministic engines:** typed evaluation, knowledge composition, semantic comparison and reuse of qualified rules.
- **Persistent evidence-backed memory:** enables subsequent missions to reuse prior learning instead of repeatedly asking a model to rediscover the same facts.

The objective is to improve knowledge coverage while reducing unnecessary inference, controlling costs and retaining traceability. Learning here means acquiring, validating and evolving external knowledge; it does not require retraining model weights.

## Beyond traditional RAG

A conventional retrieval system typically retrieves relevant passages to support a generated answer. GSF goes further by representing conditional business behavior, linking it to verifiable evidence and making eligible knowledge reusable by deterministic reasoning engines.

## Two real business-domain case studies

The following examples illustrate the knowledge GSF has actually acquired, rather than hypothetical product features. They demonstrate two different evidence levels: executable behavior grounded in historical native qualification, and documentary knowledge extracted from enterprise software documentation.

### 01. Inventory and stock management

**Business objective:** discover how different inventory systems implement stock counting, adjustments and transfers, and determine whether their operations are semantically interchangeable.

**Providers studied:** Grocy, Odoo, GreaterWMS and StockFlow.

GSF discovered that stock operations must be distinguished by their meaning, not merely by the fields they update. An absolute stock count sets a final quantity; a relative stock movement changes an existing quantity by a delta.

```text
                        STOCK MANAGEMENT
                               |
               +---------------+---------------+
               |                               |
        ABSOLUTE COUNT                  RELATIVE MOVEMENT
               |                               |
       +-------+-------+               +-------+-------+
       |               |               |               |
     Grocy           Odoo         GreaterWMS       StockFlow
       |               |               |               |
       +-------+-------+               +-------+-------+
               |                               |
       Qualified rules                Static source evidence
               |                               |
               +---------------+---------------+
                               |
              COMMON CONCEPTS + PROVIDER VARIANTS
```

**Concrete discovery: an inventory count without a quantity change.**

The following is a hypothetical input evaluated by rules previously qualified against native provider observations. It is not a new physical experiment.

```text
  Opening stock : 476 kg
  Counted stock : 476 kg
  Quantity delta:   0 kg

  +------------------------+--------------+--------------+
  | Behavioral axis        | Grocy 4.5.0  | Odoo 18.0    |
  +------------------------+--------------+--------------+
  | Final stock            | 476 kg       | 476 kg       |
  | Quantity change        | None         | None         |
  | Operation decision     | Rejected     | Accepted     |
  | Operation state        | Unchanged    | Committed    |
  | Audit trace            | Unchanged    | New          |
  +------------------------+--------------+--------------+

       SAME FINAL QUANTITY != SAME BUSINESS BEHAVIOR
```

The Factory identified a meaningful divergence: within the studied conditions, the same quantity can produce different operation and audit outcomes. This matters when an integration requires an accepted inventory confirmation even when no stock adjustment is necessary.

In addition, GSF independently discovered StockFlow, qualified its release documentarily and continued researching its C# sources. The investigation expanded to 20 files and produced five enriched operations, 13 typed input members, 11 documentary relationships and a structured hypothesis covering four relative stock effects. These source-derived hypotheses still require native qualification.

**Knowledge acquired:** conditional stock behavior, operation semantics, typed inputs, state transitions, audit effects and provider-specific variants. Six new hypothetical Grocy/Odoo comparisons evaluated 30 behavioral axes, retaining 24 agreements and six differences, with no new model calls.

### 02. Industrial quality management

**Business objective:** understand how industrial software manages inspections, sampling, acceptance criteria and the consequences of quality controls for production and inventory.

**Providers studied:** Microsoft Dynamics 365 Supply Chain Management, IFS Cloud and ERPNext.

GSF investigated official product documentation and discovered related business concepts implemented through different mechanisms. Microsoft Dynamics and IFS were nominated research targets; ERPNext was already known to the Factory.

| Business capability | Documentary knowledge acquired |
| --- | --- |
| Inspection workflows | Dynamics quality orders and approval workflows; ERPNext quality inspections. |
| Inspection planning | IFS control plans, revision validity and links to manufacturing operations and work centers. |
| Sample selection | IFS acceptance sampling and Dynamics item-sampling rules. |
| Stock restrictions | ERPNext inspection prerequisites for submitting stock receipts or deliveries; Dynamics conditional quarantine-order generation. |
| Quality decisions | ERPNext configurable stop/warn behavior; Dynamics optional review workflow before material release. |
| Statistical quality | IFS control-chart and capability-index concepts and related process references. |

**Concrete discovery: quality controls affect stock through different mechanisms.**

```text
                   QUALITY CONTROL OBJECTIVE
                              |
            +-----------------+-----------------+
            |                 |                 |
         Dynamics          ERPNext           IFS Cloud
            |                 |                 |
     Quarantine order   Inspection required  Control plan
     under configured   before submission   and sampling
     receipt conditions under conditions    configuration
            |                 |                 |
            +-----------------+-----------------+
                              |
                 DOCUMENTARY SEMANTIC MODEL
                              |
              Common concepts, distinct effects,
                 conditions and unresolved gaps
```

The Factory retained the distinction between preventing the submission of a stock transaction and generating a quarantine order after receipt. Both are relevant to the broader quality-control objective, but they are not the same business operation or an established behavioral equivalence.

**Knowledge acquired:** 30 admitted documents across the three providers, including 24 Dynamics documents, 22 of which were selected through automated follow-up research. IFS and ERPNext contributed 12 direct quality relationships, with six additional adjacent ERPNext relationships. Three two-source documentary comparison axes were established: sampling for IFS/Dynamics, and inspection decisions and stock restrictions for ERPNext/Dynamics. Ten IFS process references were also identified for subsequent investigation.

These commercial and open-source documentary findings preserve their source, conditions and uncertainty. They are not claims of independently observed native effects or certified interoperability.

**Why these examples matter:** GSF learns more than which products advertise a feature. It builds reusable semantic knowledge about what a capability means, how providers implement it, when it applies, what effects are supported by evidence and where further investigation is required.

## Research and validation highlights

The current development program has demonstrated the following within defined research and test scopes:

| Milestone | Result |
| --- | --- |
| Autonomous provider onboarding | StockFlow was discovered through public research, its release qualified documentarily, and source investigation continued automatically. |
| Enterprise software research | 24 Microsoft Dynamics 365 documents, one IFS Cloud document and five ERPNext documents acquired and verified. |
| Cross-provider comparison | Stock behavior compared across Grocy and Odoo; three additional documentary comparison axes established using Dynamics, IFS and ERPNext evidence. |
| Executable knowledge reuse | In a ten-case historical Grocy study, deterministic reuse produced nine fully correct cases and 45 correct fields out of 50. |
| Semantic reasoning | Six hypothetical stock comparisons evaluated across five behavioral axes; 24 agreements and six differences preserved. |
| Cross-domain learning | Reusable reasoning mechanisms exercised across stock movements, maintenance planning and quality inspections. |

These are scoped development results, not claims of universal provider coverage or production certification. Documentary acquisition is distinct from empirical qualification. Commercial products can be studied through permitted official documentation without access to proprietary source code.

## Technology stack

- **Backend:** Python, FastAPI, Pydantic, Uvicorn.
- **Frontend:** TypeScript, React, Next.js, Node.js.
- **Persistence:** PostgreSQL, structured knowledge and evidence registries.
- **AI:** local Qwen models, OpenAI LLM integration, hybrid reasoning and deterministic evaluation.
- **Research and execution:** specialized agents, asynchronous workers, durable mission state, isolated Docker-based provider experiments and independent verification.
- **Quality and observability:** pytest, typed contracts, provenance tracking, reproducible qualification studies and an administrative Studio.

## Industrial applications

GSF is designed as a reusable knowledge foundation for enterprise and industrial intelligence platforms, including VERIDYRA. Its semantic knowledge can support software capability assessment, ERP interoperability, data normalization, integration planning, business process analysis and evidence-grounded decision support.

## Project status

**Development version: 0.54.6.** The platform is under active development. Current priorities include broader autonomous discovery of commercial and open-source providers, deeper automated onboarding, continuous knowledge acquisition and expanded empirical qualification.

This repository is a public project overview. The implementation, private research data and operational configurations are not published here.

---

Developed by **Marco Marano** -- software architect and hands-on engineer focused on agentic AI, distributed systems, semantic knowledge engineering and enterprise platforms.

Open to technical discussions, collaborations and live demonstrations.
