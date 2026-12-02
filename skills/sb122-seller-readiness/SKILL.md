---
name: sb122-seller-readiness
description: Review a software vendor’s California customer portfolio, product mix, nexus and collection readiness, and deliver the seller workpaper in Workbook Studio. Use buyer quote review when the question concerns the purchaser’s cost.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Use `sb122_intake_diagnostic` when the seller needs help assembling records. With a prepared dataset, go directly to `evaluate_seller_readiness`.
2. Supply the evidenced nexus facts, SKU records and customer sourcing data. Report unresolved certificate, address and collection facts and preserve the cited authority’s status.
3. Return the seller package’s `workbookStudio.openUrl` and `desktopFileUrl`. Use its setup instructions for a file-based handoff if either link is unavailable.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.
