[GSF home](../README.md) · [Business cases](cases.md) · [Evidence](evidence.md) · [Studio](studio.md)

# Where does the work run?

Studio is a React and TypeScript application built with Next.js. It uses a Python application programming interface (API) built with FastAPI. PostgreSQL stores mission state, evidence references, decisions and budget records. Local workers claim queued work and write back progress.

[![Studio connects to the Factory API and persistent storage, with separate permissions for models, native sites and Runtime](../assets/figures/architecture.png)](../assets/figures/architecture.png)

## Follow the boundaries

| Boundary | What crosses it | Control |
| --- | --- | --- |
| Studio to Factory | Business scope and confirmed choices | The server checks the selected revision and permissions |
| Workers to sources | Allowed page or release requests | Source policy, pinned identity and read limits |
| Workers to models | Selected evidence for an approved task | [Model selection](memory.md), grants and reservations |
| Workers to native sites | Authorized synthetic operations | Isolated Docker environments, role checks and independent readback |
| Evidence to consumers | Findings, conditions and exceptions | Project scope and applicability checks |

Architects compare provider behavior to select an implementation. Integration teams turn verified effects into acceptance tests. Studio preserves the origin of historical records from VERIDYRA. Publishing findings and changing a provider’s data each require explicit permission.

## Choosing where to run a qualification

Catalog research runs on local workers. For a new qualification using retained evidence, teams can keep execution within GSF using **Standalone** or select **Deterministic AI Runtime** for a governed transfer. Runtime requires an authorized execution profile and separate confirmation of the transfer. Each mission retains its execution mode.

GSF defines the business question, selects the evidence and checks the returned result. Runtime handles admission, dispatch and execution of the submitted steps according to their dependencies.

## Reading execution receipts

An execution receipt ties a request to a recorded outcome. An architect reviewing a result can trace four distinct events.

| Event | Evidence to inspect | Decision it supports |
| --- | --- | --- |
| Admission | Acceptance of the submitted request and its queue record | Identify the accepted work |
| Distribution | Dispatch record for the request | Trace the handoff to the execution service |
| Execution | Worker and step records, including dependencies | Establish which steps ran |
| Completion | Terminal status and the result read back by GSF | Compare the returned result with Standalone |

## Demonstrated results

- **Runtime result parity.** For an individual qualification calculation, GSF retrieved the completed Runtime result and verified an exact match with Standalone. The readback used zero model calls and zero public source reads.
- **Local replay.** GSF verified all 14 stages of a retained workflow locally, using the stored evidence with zero model calls and zero public source reads.
- **Governed transfer.** For the broader workflow, seven linked receipts trace the request through preparation, queueing and admission. A subsequent status check recorded a dispatch signal.

For an integration decision that depends on the computed value, use the completion receipt and the result comparison. For an operational audit of the handoff, use the admission and distribution records.

---

[Back to GSF](../README.md) · [Request a live demo with Marco Marano](../README.md#live-demo)
