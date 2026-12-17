# n8n speed-to-lead automation demos

Three importable n8n workflows for a home-services business (HVAC, plumbing, roofing…), built by Mohamed Ahmaimou.

| Workflow | What it does |
|---|---|
| `01-missed-call-text-back.json` | When a call is missed or busy, the caller gets a text within seconds, the call is logged to Google Sheets and the owner gets an email. |
| `02-speed-to-lead.json` | A website lead arrives by webhook. The phone number is normalised, and if the consent box was ticked the lead gets an instant text and an AI voice call-back (Retell) within 60 seconds. Every lead is logged and the owner gets a summary. Leads without consent are logged only. |
| `03-quote-follow-up.json` | Open quotes get a follow-up text on day 2, 5 and 10. When the customer texts back, the quote is marked "replied" and the sequence stops. |

These are demo builds: every account ID, phone number and sheet ID is a placeholder. No credentials are included.

## Setup

1. In n8n: **Workflows → Import from file**, once per JSON.
2. Add credentials: Twilio, Google Sheets (OAuth2), Gmail (OAuth2), and for demo 2 a Header Auth credential for Retell (`Authorization: Bearer <key>`).
3. Replace the placeholders: `+15550000000` (Twilio number), the owner email address, `PASTE_SHEET_ID`, `PASTE_RETELL_AGENT_ID`.
4. Create a Google Sheet with three tabs and these header rows:
   - **Calls**: `received_at, caller, call_status, call_sid, action`
   - **Leads**: `received_at, name, phone, email, service, message, consent, action`
   - **Quotes**: `quote_id, customer_name, phone, service, amount, sent_at, status, followups_sent, last_followup_at, last_reply`
5. Point Twilio at the webhooks:
   - Call status callback → `/webhook/stl-missed-call`
   - "A message comes in" → `/webhook/stl-inbound-sms`

## Try it

```bash
# Missed call
curl -X POST https://YOUR-N8N/webhook/stl-missed-call \
  -d "From=+15551234567" -d "CallStatus=no-answer" -d "CallSid=CA-demo-1"

# Website lead
curl -X POST https://YOUR-N8N/webhook/stl-new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"John Smith","phone":"5551234567","service":"furnace repair","message":"No heat","consent":true}'
```
