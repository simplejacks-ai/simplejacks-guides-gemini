---
name: sb122-ap-stack-triage
description: Triage a California buyer’s accounts-payable or general-ledger software spending from CSV and prepare a multi-vendor workpaper. Use invoice audit for an individual disputed charge.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Pass the supplied CSV text to `triage_ap_csv`. Read the work queue and identify the vendor agreements needed to resolve the highest-impact unknowns. Preserve each unverified classification.
2. For portfolio totals, pass the supported vendor records to `evaluate_client_stack`. Report the missing rates and allocation assumptions together with the result.
3. To produce a workbook, pass the reviewed records to `generate_workpaper_package`. Return its Studio link and desktop file link with the rule version used.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.
