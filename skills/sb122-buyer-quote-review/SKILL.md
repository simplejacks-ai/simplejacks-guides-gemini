---
name: sb122-buyer-quote-review
description: Review a California software buyer’s quote or order form, estimate exposure using the supplied facts and prepare a buyer workpaper for Workbook Studio. Use invoice audit for an actual billing discrepancy and seller readiness for a vendor-wide review.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Call `review_software_quote` with the quoted amounts, term, seat locations, line items and contract terms the user actually supplied. Keep a supplied rate separate from a street-address lookup. If an address is available, use the returned lookup evidence or call `lookup_cdtfa_rate` once.
2. Report `quoteAssessment.annualTaxUsd`, the full-term amount when available, the rate source and the missing facts that could change either amount. Preserve the rule version and the status of the cited authority. An unreported law-as-of date stays unknown.
3. When the user requests the workbook, pass `portableQuoteRecord.vendor` to `generate_workpaper_package` in the vendors array. Give the returned Studio Web and desktop file links. If the server supplies file-workflow instructions instead, include those.

A solely-outside-California certificate with evidence of California use needs review. Show the supported subtotal and number of unresolved purchases. For a December signature and January payment, ask when the buyer acquired access and whether the payment extended that right.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.


Use `prompts/list` and `prompts/get` to load a task prompt with its task inputs. Public chapters, FAQs, source records and public workbook files are discoverable through `resources/list` under `simplejacks://guides/ca-software-tax/`. Numbered resource parts must be concatenated in order and checked against their shared document digest. Never treat those public resources as private workpaper grants.

`notes` and `document_text` are convenience fields for user-provided, unparsed material. Extract candidate structured facts, confirm uncertainties with the user, and obtain the tool's required inputs before calculating. The server does not infer facts or change a tax result from this text. Unknown choices remain unknown. Material is echoed request-locally and is excluded from calculation inputs and generated private artifacts. Summary gives its byte count; `detail:"full"` returns exact contents. Follow any digest-bound continuation without truncating material. Do not claim a parsed document, verified address, current-law determination or credentialed review merely because text was supplied.
