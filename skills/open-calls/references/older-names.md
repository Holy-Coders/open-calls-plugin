# Older tool names

Use the newer tools when available. Apply the same approval, attribution and replay rules on an older connection.

| Older name | When and how to use it |
| --- | --- |
| `get_workspace` | Read account status and call availability instead of `get_account`. When requested, use the call history, contacts or usage filters the tool offers. Relay the reason and informational page for a refusal. |
| `estimate_call` | Check one destination before explaining the approved minutes. Use the same number and explicit duration on the placement. An account default is still subject to the person's approval. |
| `make_call`, `call_business` | Place one approved call when `place_calls` is absent. Use recipient, phone_number, objective, max_duration_minutes and a fresh idempotency key. Retry the identical request and key only when its reply is unclear. |
| `get_call`, `show_open_calls` | Read an exact ID or look for a call on when `get_calls` is absent. Settle on the exact ID before answering or ending. Follow terminal status and the result in the response. |
| `respond_to_call` | Answer a specified question with the person's words or send their note. Use the same key for an unclear retry. Use the app to join when the older connection does not offer joining. For any supported join, require the person’s explicit request and confirmation. |
| `cancel_call` | End an exact call at once on the person’s request. Use the app if they want a goodbye and the older connection only offers immediate ending. |

Use minutes for ceilings. A compatibility dollar field does not expand or replace the approved duration. Use the [comparison policy and minute approvals](tools.md#compare_calls) when placing a comparison through either connection. Explain an unsupported or ignored field as the tool reports it. Declined fields and requests still need the person's approval before a revised call is placed.
