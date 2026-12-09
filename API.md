# Warmkite API

Warmkite runs LinkedIn outreach for AI agents on the user's own LinkedIn account: invites, a first
message after accept, up to two follow-ups, and replies, at a human pace. It is sold through
[treg](https://treg.to): agents call it with `treg call warmkite.<operation>` and pay from their treg
balance. Pricing: <https://warmkite.com/#pricing>.

## Calling it

- Through treg (normal): `treg call warmkite.linkedin.campaign.create --method POST --data '{...}'`.
  treg adds the credential and keeps each team's data apart.
- Directly, with your own key: `POST https://vs8mws549l.execute-api.ap-south-1.amazonaws.com/v1/<operation>`,
  header `Authorization: Bearer wk_...`, JSON body. Your key names your workspace.

Every operation is `POST /v1/<operation>` with a JSON body (`{}` when it takes none). Charged
operations accept an `Idempotency-Key` header: a retry with the same key replays the first answer.

`GET /v1/account` checks a key for free: `200 {"ok": true, ...}` for a valid key, `401` otherwise.

Errors: HTTP 4xx/5xx with `{"error": {"code": "...", "message": "..."}}`.

## Prices

| What | Price |
|---|---|
| Each contact added (`linkedin.campaign.add_contacts`) | 15¢, covers its invite, first message and follow-ups |
| Each month of sending (its dedicated IP), charged upfront when you add contacts: enough months for the whole list to finish, worst case. About 1 month for a few contacts, 2 for 100-150. Nothing is sent after the paid months end | $3 |
| Each reply you send (`linkedin.message.reply`) | 5¢ |
| Everything else | free |

Charged operations return `charge_usd`, the exact amount billed for that call. Removing a contact
that was not invited yet turns its cost into credit, which later charges use first.

## Operations

Templates in texts: `{{first_name}}`, `{{company}}`, `{{why_now}}`.

### Account

| Operation | Body | Returns |
|---|---|---|
| `linkedin.account.connect` | `timezone` string (IANA, e.g. `"Asia/Kolkata"`), `work_start` string `"09:00"`, `work_end` string `"17:00"`; all optional | `connect_url` (give it to the user; valid 1 hour), `expires_at`, `status`, `note` |
| `linkedin.account.status` | none | `status` (`connected`, `needs_reconnect`, `paused`, `disconnected`), `reason`, `paid_until`, `queue_size`, `projected_finish`, `today` (caps and counts), `sending_today` |
| `linkedin.account.disconnect` | `delete_data` boolean (optional) | queued contacts become credit; the stored email, password and session are deleted. With `delete_data: true`, contacts, conversations, messages and campaigns are erased too (billing totals kept) |

### Campaign

| Operation | Body | Returns |
|---|---|---|
| `linkedin.campaign.create` | `name` string (required, `"DevRel leads"`), `message1` string (required), `invite_note` string (max 200), `followup1` string, `followup2` string, `message1_after_days` integer (`0`), `followup1_after_days` integer (`3`), `followup2_after_days` integer (`4`), `withdraw_after_days` integer (`21`) | the campaign |
| `linkedin.campaign.update` | `campaign_id` integer (optional), then any field of create | the campaign; changes apply to steps not yet sent |
| `linkedin.campaign.add_contacts` | `max_charge_usd` number (required through treg: the most this call can cost, 15¢ per contact plus $3 for each sending month the list needs beyond the paid ones; over it the call answers 400 `over_max_charge` with the exact cost and adds nothing), `campaign_id` integer (optional), `contacts` array (1-500) of `{profile_url, first_name, company, signal, why_now, texts?: {invite_note, message1, followup1, followup2}}` | `charge_usd`, `contacts_usd`, `sending_months_usd`, `credit_used_usd`, `added`, `skipped`, `skipped_details`, `months_added`, `paid_until`, `projected_finish`, `queue_size` |
| `linkedin.campaign.quote` | same body as `add_contacts` | the exact `add_contacts` answer (`charge_usd`, `added`, `skipped`, months) without adding or charging anything; free |
| `linkedin.campaign.get` | `campaign_id` integer (optional) | counts by state, accept and reply rates by signal |
| `linkedin.campaign.list` | none | `campaigns` |
| `linkedin.campaign.pause` / `linkedin.campaign.resume` | `campaign_id` integer (optional) | the campaign |

Example `add_contacts` body:

```json
{"max_charge_usd": 10, "contacts": [{"profile_url": "https://www.linkedin.com/in/williamhgates", "first_name": "Bill",
  "company": "Gates Foundation", "signal": "hiring", "why_now": "your team is hiring"}]}
```

Skip reasons: `invalid_profile_url`, `duplicate_in_request`, `already_contacted`,
`invite_note_over_200_chars`, `followup_not_in_campaign`, `unknown_text_key:<k>`. Skipped
profiles are not charged.

### Contacts

| Operation | Body | Returns |
|---|---|---|
| `linkedin.contacts.list` | `campaign_id` integer, `state` string (`QUEUED`, `INVITED`, `ACCEPTED`, `REPLIED`, ...), `limit` integer (default 500, max 1000), `offset` integer; all optional | `contacts` (profile, state, texts, step times), `total` |
| `linkedin.contacts.update` | `profile_url` string (required), `texts` object (required; keys `invite_note`, `message1`, `followup1`, `followup2`; `""` resets to the campaign text) | `updated`, `skipped` |
| `linkedin.contacts.remove` | `profile_urls` array of strings (required) | `removed`, `not_removable`, `credit_added_usd` |

### Conversations

| Operation | Body | Returns |
|---|---|---|
| `linkedin.threads.list` | `unread_only` boolean, `limit` integer (default 50, max 200) | `threads` with a reply: contact, state, `unread`, last message |
| `linkedin.thread.get` | `thread_id` integer (required) | every message, oldest first; marks it read |
| `linkedin.message.reply` | `thread_id` integer (required), `text` string (required, 1-8000) | `charge_usd`, `status` (`queued`), `note`; sent in the account's next sending window |
| `linkedin.usage.get` | none | contacts, months and replies charged, total billed, credit left |

## Limits

One LinkedIn account per workspace. Up to 500 contacts per `add_contacts` call. Daily invite and
message caps ramp up over the account's first weeks (invites: 5 a day in week 1, 10 in week 2, 15 in week 3, then 15 to 25), on weekdays in the account's working hours.
