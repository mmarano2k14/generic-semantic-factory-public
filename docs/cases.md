[GSF home](../README.md) · [Business cases](cases.md) · [Evidence](evidence.md) · [Studio](studio.md)

# Three integration decisions

## Stock

**Should the warehouse send a count or a movement?** Imagine 76 kg on hand and an entry of 64 kg. An absolute count sets the balance to 64 kg, a change of −12 kg. A receipt adds 64 kg, bringing the balance to 140 kg. This arithmetic illustrates the choice.

[![From 76 kg, counting 64 kg yields 64 kg while adding 64 kg yields 140 kg](../assets/figures/quantity.png)](../assets/figures/quantity.png)

For a Grocy inventory count, preserve the counted value and its unit. Check the product, location, opening balance and role before evaluating the rule. Read back both the resulting balance and the transaction record.

Now consider a **hypothetical unchanged count** evaluated with historical rules. The operator enters 476 kg against 476 kg on hand.

| Predicted effect | Grocy 4.5.0 | Odoo 18.0 |
| --- | --- | --- |
| Final balance | 476 kg | 476 kg |
| Quantity change | None | None |
| Decision | Rejected | Accepted |
| Operation state | Unchanged | Committed |
| Audit trace | Unchanged | New entry |

If confirmation is mandatory, a balance check alone can silently miss a rejected count. Carry the five checks into the Odoo acceptance test. Verify its own release, role, location, unit and audit requirements before adopting the mapping. [Review the comparison and the separate Grocy study](evidence.md#stock-reuse).

## Maintenance

**Can the planner create a preventive plan for this equipment?** In the Odoo Community Association (OCA) module, the interval is a number of periods. Its declared default is one. A weekly plan therefore needs the weekly unit as well as the interval. Keep the first due date with the request.

Check the company, the creator’s role and whether the equipment and maintenance kind already identify a plan. In the studied creation workflow, GSF compares the provider’s acknowledgement with the saved plan. It checks linked requests separately. A valid plan does not by itself prove that future requests appear on schedule.

A later mission reopens the adopted creation rule and checks its conditions. In the separate blind test, the rule enforces the role restriction before provisioning a site for that control. A scheduler can reuse the first occurrence as input to a separately qualified generation rule. [Review the creation results and blind test](evidence.md#plan-creation).

## Industrial quality

**Can an equipment inspection close with a failed line?** In the tested OCA equipment profile, the inspector records one passing criterion and one defect. The provider records success on the first line and failure on the second. The authorized owner closes the request. A separate reader checks the equipment link, both line states, the closing author and the time. The restricted role cannot perform the protected change.

For a maintenance dashboard, keep the failed line visible even after closure. A closed request alone cannot establish that the equipment passed or that corrective action occurred. [Check the native inspection scope](evidence.md#equipment-inspection).

### A separate purchasing decision

For incoming goods, ask when the system can restrict stock. The product manuals describe different control points.

| Product | Documented mechanism | Integration question |
| --- | --- | --- |
| Microsoft Dynamics 365 Supply Chain Management | Item sampling, quality orders, optional review and conditional quarantine on receipt | Which receipt conditions trigger quarantine? |
| IFS Cloud | Control plan revisions, work centers, acceptance sampling and control charts | Which plan revision governs this operation? |
| ERPNext | Inspection prerequisites for receipts or deliveries and configurable stop or warning behavior | Can the user submit the transaction? |

Use these [documentary findings](evidence.md#quality-manuals) to choose separate tests for submission and quarantine. These checks address goods receipts, a separate process from equipment inspection.

---

[Back to GSF](../README.md) · [Request a live demo with Marco Marano](../README.md#live-demo)
