---
name: sb122-ap-stack-triage
description: Triage a California buyer’s accounts-payable or general-ledger software spending from CSV and prepare a multi-vendor workpaper. Use invoice audit for an individual disputed charge.
---

Use the Simple Jacks California software-tax connector for this workflow.

1. Pass the supplied CSV text to `triage_ap_csv`. Read the work queue and identify the vendor agreements needed to resolve the highest-impact unknowns. Preserve each unverified classification.
2. For portfolio totals, pass the supported vendor records to `evaluate_client_stack`. Report the missing rates and allocation assumptions together with the result.
3. To produce a workbook, pass the reviewed records to `generate_workpaper_package`. Return its Studio link and desktop file link with the rule version used.

For transaction ledgers, report the period, charges, credits and net spend. Annual spend stays pending until the customer supplies an annual basis. Preserve explicit false and zero values. Pass each original normalized vendor row through to the workbook, including its source evidence.

Report the returned `rule_set_version` and `law_as_of`, including the scope of the source snapshot. Identify proposed authority and the missing facts that could change the amount. If a tool omits a date or version, say which one is unavailable.

Educational estimate, not tax or legal advice.


Use `prompts/list` and `prompts/get` to load a task prompt with its task inputs. Public chapters, FAQs, source records and public workbook files are discoverable through `resources/list` under `simplejacks://guides/ca-software-tax/`. Numbered resource parts must be concatenated in order and checked against their shared document digest. Never treat those public resources as private workpaper grants.

`notes` and `document_text` are convenience fields for user-provided, unparsed material. Extract candidate structured facts, confirm uncertainties with the user, and obtain the tool's required inputs before calculating. The server does not infer facts or change a tax result from this text. Unknown choices remain unknown. Material is echoed request-locally and is excluded from calculation inputs and generated private artifacts. Summary gives its byte count; `detail:"full"` returns exact contents. Follow any digest-bound continuation without truncating material. Do not claim a parsed document, verified address, current-law determination or credentialed review merely because text was supplied.
