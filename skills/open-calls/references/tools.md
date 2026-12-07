# Tool guide

The input and result lists give the advertised top-level fields. The connection supplies types, nested fields and bounds. Some older fields are offered for compatibility and can be named or refused.

Share the returned call link as-is in the placement receipt, live updates, and final result whenever it is available.

Recording consent fields are legacy compatibility inputs. Omit them from new requests and preserve them when retrying the exact approved request.

Money: on the earlier pricing every field whose name ends in micro or usd is null. Under the Middle pricing plan, `estimate_call` fills per_minute_micro, maximum_micro and maximum_usd, the wallet of `get_workspace` fills balance_micro, held_micro and available_micro, and balance (in `get_account`, `estimate_call` and `check_calls`) lists the free trial left, the plan's minutes left this period and the balance in micro-dollars. The minute fields stay as they are.

### `get_workspace`
Read account availability, history, saved contacts or usage on an older connection.

**Inputs** `detail`, `call_history`, `library`, `usage`

**Result fields** `minutes`, `balance_seconds`, `minutes_checked`, `plan`, `number_proven`, `can_place_calls`, `calls_locked`, `live_call_id`, `languages`, `input_notes`, `live_call_ids`, `calls_on`, `calls_at_once`, `calling_enabled`, `next_action`, `next_step`, `callback`, `recording_default`, `capabilities`, `wallet`, `recent_calls`, `call_history`, `library`, `usage`

Each call in recent_calls and call_history includes result_url and links.call for opening that call.

### `estimate_call`
Check the maximum minutes for one destination on an older connection.

**Inputs** `phone_number`, `mode`, `max_duration_minutes`, `max_attempts`, `handoffUserId`, `recipient`, `objective`, `preferred_language`, `call_context`, `contactId`, `contactVersion`, `taskId`, `taskVersion`, `researchQuestions`, `appointmentPlan`, `voicemailPlan`, `resultDelivery`, `translationStyle`, `admin_voice_test`, `userLanguage`, `recording`, `recording_consent`, `announce_recording`, `allowQuestions`

**Result fields** `minutes_a_minute`, `minutes`, `balance_seconds`, `most_minutes`, `uses_at_most`, `input_notes`, `maximum_duration_seconds`, `maximum_micro`, `maximum_usd`, `minimum_charge_micro`, `minimum_charge_usd`, `per_minute_micro`, `balance`

### `make_call`
Place one approved call on an older connection.

**Inputs** `recipient`, `phone_number`, `objective`, `mode`, `preferred_language`, `max_duration_minutes`, `idempotency_key`, `speaking`, `allowQuestions`, `handoffUserId`, `userLanguage`, `schedule`, `followUpCallId`, `useSavedContext`, `max_charge_micro`, `max_attempts`, `recording`, `announce_recording`, `recording_consent`, `call_context`, `contactId`, `contactVersion`, `taskId`, `taskVersion`, `researchQuestions`, `appointmentPlan`, `voicemailPlan`, `resultDelivery`, `translationStyle`, `admin_voice_test`, `context`, `conversation_id`

**Result fields** `call_id`, `status`, `mode`, `stop_after_minutes`, `message`, `source`, `input_notes`, `calls_on`, `result_url`, `links`

### `call_business`
Place one approved call through the older business alias.

**Inputs** `recipient`, `phone_number`, `objective`, `mode`, `preferred_language`, `max_duration_minutes`, `idempotency_key`, `speaking`, `allowQuestions`, `handoffUserId`, `userLanguage`, `schedule`, `followUpCallId`, `useSavedContext`, `max_charge_micro`, `max_attempts`, `recording`, `announce_recording`, `recording_consent`, `recipient_permission`, `recipient_time_zone`, `call_context`, `contactId`, `contactVersion`, `taskId`, `taskVersion`, `researchQuestions`, `appointmentPlan`, `voicemailPlan`, `resultDelivery`, `translationStyle`, `admin_voice_test`, `context`, `conversation_id`

**Result fields** `call_id`, `status`, `mode`, `stop_after_minutes`, `message`, `source`, `input_notes`, `calls_on`, `result_url`, `links`

### `get_call`
Read one older call by ID.

**Inputs** `call_id`, `wait_ms`, `liveAudio`, `feedback`

**Result fields** `call_id`, `mode`, `status`, `title`, `words`, `question`, `questions`, `result`, `outcome`, `failed`, `minutes_used`, `seconds_used`, `source`, `input_notes`, `objective_completed`, `result_url`, `links`, `audit`

### `respond_to_call`
Send the person's words or end the call on an older connection. Follow the connection’s stated availability for joining.

**Inputs** `call_id`, `action`, `idempotency_key`, `conversation_id`

**Result fields** `call_id`, `message`, `input_notes`

### `cancel_call`
End the named call at once on the person's request through the older connection.

**Inputs** `call_id`

**Result fields** `call_id`, `message`

### `show_open_calls`
Find the active call on an older connection or read one by ID.

**Inputs** `call_id`, `view`, `wait_ms`, `liveAudio`

**Result fields** `call_id`, `mode`, `status`, `title`, `words`, `question`, `questions`, `result`, `outcome`, `failed`, `minutes_used`, `seconds_used`, `source`, `link`, `message`, `input_notes`, `other_calls_on`, `objective_completed`, `result_url`, `links`, `audit`

### `preview_call`
Show a fictional example without signing in or placing a call.

**Inputs** `language`

**Result fields** `mode`, `real_call_made`, `charged_usd`, `charged_minutes`, `notice`, `example`, `illustrative_receipt`, `website`

### `get_calling_preferences`
Read the saved language and account call settings.

**Inputs** None

**Result fields** `preferences`, `phoneVerified`, `call_settings`, `message`

### `save_calling_preferences`
Change the saved language on request.

**Inputs** `preferences`, `billing`, `onboarding`

**Result fields** `preferences`, `phoneVerified`, `call_settings`, `message`

### `compare_calls`
Place a two-to-five-call comparison with an approved execution policy.

- Set executionPolicy.maxParallel to 1–3. The default is 1.
- executionPolicy.successCount counts calls with the terminal result done. When it is reached, only waiting calls are skipped. Calls already started continue. A completed inquiry may establish that no table is available. To stop only after a suitable answer, use sequential approved actions and inspect the actual answer before placing another call.
- For minute approvals, give every child its approved maxMinutes and set maxTotalMicro to 0 to record that there is no separate approved dollar amount. Zero leaves the usual minute charges in effect. Pass through an already approved legacy amount verbatim. Use the sum of the children's maxMinutes as the ceiling and leave pack pricing out of the calculation.
- Use the figures returned by `check_calls` when describing holds for the proposed calls. A comparison stop rule gives no guarantee of reduced holds.

**Inputs** `calls`, `maxTotalMicro`, `idempotency_key`, `executionPolicy`

**Result fields** `comparison_id`, `policy`, `budget_note`, `stopped_at`, `stop_reason`, `rows`, `terminal`, `input_notes`

### `get_comparison`
Read results, waiting calls and the stop reason for a comparison.

**Inputs** `comparison_id`

**Result fields** `comparison_id`, `policy`, `budget_note`, `stopped_at`, `stop_reason`, `rows`, `terminal`

### `get_assistant`
Read settings for the assistant that answers the person's number.

**Inputs** None

**Result fields** `available`, `number`, `configuration`, `incoming_calls_only`, `version`, `minutes_a_day`, `minutes_today`, `message`, `availability`, `number_status`, `subscribed`

### `update_assistant`
Apply the approved incoming settings with the version from the read.

**Inputs** `version`, `configuration`

**Result fields** `available`, `number`, `configuration`, `incoming_calls_only`, `version`, `minutes_a_day`, `minutes_today`, `message`, `availability`, `number_status`, `subscribed`

### `plan_assistant_setup`
Read the setup checklist for the answering assistant.

**Inputs** None

**Result fields** `checklist`

### `read_assistant_source`
Read a page of the account's answering-assistant notes.

**Inputs** `source_id`, `offset`

**Result fields** `source_id`, `version`, `published`, `content`, `next_offset`, `source`

### `save_assistant_source`
Save approved content to the account's answering-assistant notes.

**Inputs** `source_id`, `title`, `content`, `published`, `version`

**Result fields** `source_id`, `version`, `published`, `message`

### `delete_assistant_source`
Clear the notes following explicit approval.

**Inputs** `source_id`, `version`

**Result fields** `source_id`, `version`, `deleted`

### `get_assistant_resources`
Read the assistant's source metadata and available connections.

**Inputs** None

**Result fields** `sources`, `connections`

### `list_assistant_actions`
Read completed caller messages and notes saved for the person.

**Inputs** None

**Result fields** `actions`

### `prepare_assistant_action`
Save a note inside Open Calls on request.

**Inputs** `action`, `request_key`

**Result fields** `action`

### `get_account`
Check the account and whether it can place calls.

**Inputs** None

**Result fields** `minutes`, `balance_seconds`, `minutes_checked`, `can_place_calls`, `why_not`, `number_proven`, `plan`, `calls_on`, `calls_at_once`, `languages`, `balance`

### `check_calls`
Check the exact proposed set without dialing.

**Inputs** `calls`

**Result fields** `calls`, `uses_at_most_in_all`, `minutes_left_after`, `can_place_all`, `calls_on`, `places_free`, `balance`

### `place_calls`
Place the exact approved set once with one key.

**Inputs** `calls`, `idempotency_key`

**Result fields** `calls`, `calls_on`, `message`

Each call in calls includes result_url and links.call for opening that call.

### `get_calls`
Read active calls together or fetch selected results and words.

**Inputs** `call_ids`, `include_words`, `limit`, `before`, `words_from`

**Result fields** `calls`, `calls_on`, `next_before`

Each call in calls includes result_url and links.call for opening that call.

### `answer_call`
Send the person's own words as an answer or a note.

**Inputs** `call_id`, `question_id`, `text`, `idempotency_key`

**Result fields** `call_id`, `sent_as`, `message`

### `end_call`
End an exact call on request, with a goodbye by default.

**Inputs** `call_id`, `now`

**Result fields** `call_id`, `state`, `message`

### `join_call`
Ring the person's verified number onto an eligible call on their explicit request.

Ask the person to confirm this answered call before sending `confirmed: true`. For other supported calls, omit `confirmed`. The first join may omit the key. If the reply is unclear, reuse the original key if supplied. For a new explicit join after successful hand-back, send a fresh key. An unanswered callback cannot be retried with a fresh key.

**Inputs** `call_id`, `idempotency_key` (optional for the first join), `confirmed` (required and true for answered incoming calls)

**Result fields** `call_id`, `message`
