[GSF home](../README.md) · [Business cases](cases.md) · [Evidence](evidence.md) · [Studio](studio.md)

# When can an integration rely on a prediction?

A source can suggest that a maintenance plan creates a request. Qualification asks which request, on what date, under which role and with what stored link.

[![Freeze a forecast, perform an authorized trial, read independently and compare before adoption](../assets/figures/qualification.png)](../assets/figures/qualification.png)

1. **Freeze the prediction.** Record the release, site conditions, role, input and expected effects before the provider runs. Keep observed results away from the predictor.
2. **Authorize the operation.** Check the permitted action and the remaining time, site and mutation limits. An isolated test site provides a witness, meaning an independent instance on which to reproduce the outcome.
3. **Observe the provider.** Use the native operation. Keep the acknowledgement separate from the stored result. A reader with independent access checks the affected records.
4. **Compare each required field.** Check direct changes, downstream links and metadata separately. A refusal can be correct when an incompatible role must leave state intact. The score counts only confirmed matches against all required fields.
5. **Decide on adoption.** Keep counterexamples with the original prediction. Adopt the rule only for the conditions that pass the required checks. A new mission reopens the program and tests its prerequisites again.

## How plan creation governs scheduling

In the [plan creation study](evidence.md#plan-creation), the integration needs the saved plan before it can reason about generated requests. A refusal stops the dependent forecast. When creation succeeds, GSF preserves the confirmed plan and evaluates request generation against its own evidence.

The same reasoning applies to [stock and inspections](cases.md). Teams can transfer the method of freezing predictions and reading effects independently. Each provider and operation needs its own evidence.

---

[Back to GSF](../README.md) · [Request a live demo with Marco Marano](../README.md#live-demo)
