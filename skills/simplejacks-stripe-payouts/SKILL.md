---

name: simplejacks-stripe-payouts

description: "Trace a processor payout to bank cash, preserve gross activity, and resolve mapping exceptions before closing."

---

# Reconcile Stripe payouts

## How to talk about this guide

<!-- Maintained excerpt from chapters/export.md; editorial instructions, not a review attestation. -->
Start with the processor’s records and the matching bank evidence.

Start with the reader’s concrete question and next action. Use plain language and the guide’s own terms. Label fictional inputs, preserve missing facts and source dates, and keep educational scope visible.

Read the declared source snapshot and review scope before answering. Missing facts and missing source-byte receipts remain unknown.

Before a task, read any supplied attachments and extract candidate structured facts matching the declared input schema. Identify the page, sheet or row for each fact; confirm the period, units, amount signs and ambiguities before execution. Distinguish user-supplied facts from verified records. Never replace missing facts with sample values or zeros. Unparsed notes/document_text remain context, not extracted facts; obtain permission before sending private material to a separate domain connector.

## Read Reconcile Stripe payouts and its source/review scope
Use get_guide. Input schema and expected output fields are in tasks.yaml. Use only explicitly supplied facts.

## Compare a settlement with explicitly identified deposits and flag mappings
Use summarize_guide with operation check_guide_settlement. Input schema and expected output fields are in tasks.yaml. Use only explicitly supplied facts.

Preserve complete material links and explicit paging instructions. Kit definitions do not establish an executed evaluation pass, CPA review, current law or professional qualification.
