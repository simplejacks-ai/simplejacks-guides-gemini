---
name: sb122-buyer-quote-review
description: Review a California software buyer’s quote or order form, estimate exposure using the supplied facts and prepare a buyer workpaper for Workbook Studio. Use invoice audit for an actual billing discrepancy and seller readiness for a vendor-wide review.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Call `review_software_quote` with the quoted amounts, term, seat locations, line items and contract terms the user actually supplied. Keep a supplied rate separate from a street-address lookup. If an address is available, use the returned lookup evidence or call `lookup_cdtfa_rate` once.
2. Report `quoteAssessment.annualTaxUsd`, the full-term amount when available, the rate source and the missing facts that could change either amount. Preserve the rule version and the status of the cited authority. An unreported law-as-of date stays unknown.
3. When the user requests the workbook, pass `portableQuoteRecord.vendor` to `generate_workpaper_package` in the vendors array. Give the returned Studio Web and desktop file links. If the server supplies file-workflow instructions instead, include those.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.
