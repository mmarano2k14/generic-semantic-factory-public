[GSF home](../README.md) · [Business cases](cases.md) · [Evidence](evidence.md) · [Studio](studio.md)

# Can two providers share an operation?

Search **Maintenance** in Business Catalog. Open **Maintenance Planning**, then look for the plan entity and its creation operation. The Providers view connects that question to the relevant implementation and release.

[![Maintenance leads to planning, the plan entity, creation and OCA Maintenance](../assets/figures/catalog.png)](../assets/figures/catalog.png)

The shared catalog organizes business families and capabilities. A provider candidate is a lead. Historical records describe earlier investigations. A qualified operation adds a tested effect under specific conditions. A family can exist without a recorded provider.

[![Provider Knowledge groups ERPNext and OCA Maintenance records by release](../assets/screenshots/provider-knowledge.png)](../assets/screenshots/provider-knowledge.png)
*Provider Knowledge keeps original release groups visible even when several names help readers find the same product.*

The Odoo Community Association (OCA) supplies the maintenance modules shown here.

## Map the effect before the field

Canonicalization gives different provider terms a shared business meaning. For an inventory integration, map the product and location first. Then specify the unit and whether the quantity field represents a final value or a signed movement. A count sets the balance. An adjustment by a delta adds that delta to the opening value.

[![For the same unchanged count Grocy predicts rejection and Odoo predicts a commit](../assets/figures/mapping.png)](../assets/figures/mapping.png)

The [conditional comparison](evidence.md#stock-reuse) shows why the mapping also needs preconditions and exceptions. If the consumer requires a new audit entry, preserve the provider variant even when final quantities agree. When a prerequisite is unknown, withhold the dependent effect. Earlier verified effects can still stand on their own.

---

[Back to GSF](../README.md) · [Request a live demo with Marco Marano](../README.md#live-demo)
