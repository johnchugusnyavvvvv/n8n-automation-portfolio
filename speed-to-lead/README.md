# Speed-to-lead: AI reply to every website lead in under a minute (n8n)

An n8n automation for a small service business. A website form sends a request, AI scores it as **hot / warm / cold**, the customer gets a **personal email**, the lead is saved to **Google Sheets**, and the owner gets a **Telegram alert for hot leads only**. If AI fails, the customer still gets a standard reply, and every error is logged and reported.

Demo business: *Summit Home Repair, Austin TX*. This is a fictional company with test data.

![Workflow](images/workflow.png)

## What it does

```
Website form
  → Webhook (n8n)
  → Clean and check the lead (required fields, email format, honeypot)  → 400 if invalid
  → Reply 200 to the form (under 1 s)
  → LLM: score (hot/warm/cold) + reason + email subject + email body (structured JSON)
  → Gmail: personal reply to the customer
  → Google Sheets: new row in "Leads"
  → Telegram: alert to the owner, hot leads only
```

**Error handling**

| Step fails | What happens |
|---|---|
| AI | Standard reply is sent, row saved as `unscored`, error logged |
| Gmail | Row saved with `Reply sent: failed`, error logged |
| Google Sheets | Hot-lead alert still sent, error logged |
| Telegram | Error logged |
| Unexpected crash | Error workflow catches it and logs it |

"Error logged" means the `Log lead automation error` sub-workflow writes a row to the `Errors` sheet and sends a Telegram message to the owner. Network steps retry automatically before they count as failed. If Google access itself expires, the sheet cannot be written, but the Telegram message still arrives.

## Tested in the demo

- Form confirmation: under 1 second.
- Email + sheet row + Telegram alert: 12–23 seconds after submit (3 normal runs). One later run took about 3 minutes because the test laptop was out of memory; run n8n on a server with enough RAM.
- 3 sample requests (emergency leak, AC replacement this month, painting "maybe next year") scored hot / warm / cold as expected.
- Forced AI failure and forced Google Sheets failure: the lead was not lost, the error was logged and reported.
- Requests at the same moment: 20 of 20 test rows were saved. The regular Google Sheets node kept only 1 row of 5 while n8n reported success, so the workflows write through the Google Sheets API (`values:append` with `INSERT_ROWS`). Google allows 60 writes per minute per user; above that, the write fails with a visible error after the retries.

## Files

| File | What it is |
|---|---|
| `workflows/speed-to-lead-main.json` | Main workflow: Score and reply to website leads |
| `workflows/log-lead-error.json` | Sub-workflow: writes errors to the sheet and alerts in Telegram |
| `workflows/crash-alert.json` | Error workflow for unexpected crashes |
| `demo-site/index.html` | Demo website with the request form (open with `?demo=hot`, `?demo=warm` or `?demo=cold` to prefill) |

## Setup

1. **Google Sheet** with two tabs:
   - `Leads`: Received at, Lead ID, Name, Email, Phone, Service, Timeline, Message, Score, Reason, Reply sent, Telegram alert
   - `Errors`: Time, Step, Error, Lead email, Execution ID, Workflow
   - Keep the columns in this order: values are written by position, not by header name.
2. **Credentials in n8n:** OpenAI (or any OpenAI-compatible provider via Base URL), Gmail OAuth2, Google Sheets OAuth2, Telegram API.
3. **Import in this order** and replace the placeholders:
   1. `log-lead-error.json`: set `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`.
   2. `crash-alert.json`: set `YOUR_LOG_ERROR_WORKFLOW_ID` (ID of step 1).
   3. `speed-to-lead-main.json`: set the sheet ID, chat ID and both workflow IDs.
4. Open every node that uses a credential and select yours (they are marked `REPLACE_ME`).
5. Set the model in the two LLM nodes (the demo uses `openai/gpt-4.1-mini` through an OpenAI-compatible provider; with OpenAI directly, use `gpt-4.1-mini`).
6. Activate the three workflows, then point the form at `https://<your-n8n>/webhook/summit-lead`.

Test with curl:

```bash
curl -X POST http://localhost:5678/webhook/summit-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Maria Lopez","email":"you+test@gmail.com","phone":"(512) 555-0142","service":"Plumbing","timeline":"Emergency, today","message":"Water is dripping through the kitchen ceiling. Can someone come today?"}'
```

## Before you go live

This is a demo. The form webhook is public, and AI-written replies go to the address typed in the form, so add protection before real traffic:

- a CAPTCHA (for example Cloudflare Turnstile) checked in n8n before the AI step;
- a rate limit per IP and per email address, so nobody can use the form to send mass email;
- a check on the AI reply (length, no links), or fixed templates per score.

Already in place: required-field and email checks, a honeypot field, length limits, form text saved to Google Sheets as plain text (not formulas), and escaped text in Telegram messages.

## Built with

n8n 2.50 (self-hosted), OpenAI-compatible LLM, Gmail API, Google Sheets API, Telegram Bot API.

---

Need something like this for your business? I build n8n and AI automations for small businesses: lead handling, chatbots, data sync. Contact me through my profile.
