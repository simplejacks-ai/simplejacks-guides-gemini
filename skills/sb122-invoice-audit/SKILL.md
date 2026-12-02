---
name: sb122-invoice-audit
description: Compare California software invoices with the buyer’s prior quote or binder, identify billing differences and prepare draft correspondence and accrual records. Use quote review for an unsigned offer or AP triage for a spending ledger.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Match the invoice to the buyer’s vendor record. If the agreement changed and both versions are available, call `reconcile_binder` and use the updated vendor record.
2. Call `audit_vendor_invoice` with the actual invoice dates, charges, credits and tax billed. Preserve the stated rate source and any unresolved facts.
3. Report the invoice-level differences and return the tool’s draft correspondence and accrual CSV when requested. Leave external correspondence with the user for review.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.
