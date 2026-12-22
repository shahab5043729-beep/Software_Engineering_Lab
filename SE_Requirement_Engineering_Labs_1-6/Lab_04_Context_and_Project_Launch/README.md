# Lab 4 — Context, scope and project launch

## A. UniRide context and scope
The context diagram source is `uniride_context.puml`. It shows one system boundary, six outside parties and directional labelled data flows. Render and commit its SVG when the local PlantUML setup is available.

**In scope:** seat booking/cancellation; fee status; trip start/end reporting; bus location and delay notices; passenger lists for gate security; route/allotment management; demand reports.

**Out of scope:** route optimisation; vehicle maintenance; driver payroll; building a payment gateway.

**Assumptions:** buses/drivers can provide trip status; accounts can supply an authorised fee-status record; transport office maintains route and bus details.

**Constraints:** mobile data may be intermittent; hosting and support must fit university infrastructure and budget; transport and privacy rules apply.

## B. Own semester project proposal — E-commerce Management System
**System and problem:** A small-store E-commerce Management System will help a retailer manage product listings, customer orders, stock availability and order status. The current process may rely on separate messages, paper notes or manual stock checks; confirm the actual process with the store stakeholder before treating this as a finding.

**Actor types:** customer, store administrator, stock handler, delivery courier, payment provider and store owner.

**Two reachable stakeholder roles:** a local store owner/manager and a customer who has purchased from a small retailer. Contact and agreement status: **[TO COMPLETE — do not claim agreement until confirmed]**. At least one stakeholder must be outside the class.

**Expected conflicts:**
- Store owner wants confirmation only after stock/payment verification; customer wants quick confirmation and may want a temporary reservation.
- Customer wants minimal sharing of contact/delivery details; courier needs enough information to deliver.

**First-release scope — in:** product catalogue; customer account; cart and order creation; stock checks; payment status through an existing provider; order updates and administration.

**Out:** building a payment gateway; courier fleet management; advanced recommendations; supplier manufacturing.

**Assumptions:** the store has a maintained product/price list; the payment provider supplies transaction status; the courier can receive delivery assignments.

**Constraints:** payment-provider interface/rules; applicable consumer-protection and privacy obligations; limited time and budget for the first release.

The E-commerce context diagram source is `ecommerce_context.puml`; it contains six outside parties and labelled directional flows. Render and commit its SVG when possible.

**Pending evidence:** actual stakeholder agreement, approved proposal, and any real interview or survey work. These have not been claimed as complete.
