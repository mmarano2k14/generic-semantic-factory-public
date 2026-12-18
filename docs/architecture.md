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

Architects use comparisons to select a provider. Integration teams use verified effects to define acceptance tests. Studio displays historical records originating in VERIDYRA. The captured settings show its importer disabled. A historical record grants no authority to publish or change another system.

## What does a Runtime receipt establish?

Catalog research stays on local workers. For new qualifications of retained evidence, Standalone keeps the work in Factory. Choosing Deterministic AI Runtime (AI stands for artificial intelligence) requires a separate transfer confirmation and an authorized profile. Existing missions keep their original selection.

- **Admission** records acceptance of the request. A queue entry identifies work waiting for distribution.
- **Distribution** records dispatch. A worker assignment and actual execution require their own observations.
- **Execution** requires evidence that the intended steps ran with their dependencies.
- **Completion** requires a terminal outcome and a readable result. GSF compares that result with the corresponding Standalone computation.

A narrow qualification calculation has a completed Runtime readback matching Standalone. A separate offline replay verifies the retained sequence locally. For the broader transferred workflow, the available history supports admission and a dispatch indication. Worker placement and terminal output remain unverified for that run.

> [!NOTE]
> A saved preference, an admitted request and a verified result answer three different questions. Inspect the receipt for the operation you intend to rely on.

---

[Back to GSF](../README.md) · [Request a live demo with Marco Marano](../README.md#live-demo)
