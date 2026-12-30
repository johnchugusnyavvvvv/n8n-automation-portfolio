# AI chatbot that answers from your knowledge base (n8n)

A website chatbot for a small business. It answers visitors from the **company knowledge base** (homes, prices, fees, rules and contacts, kept in one Google Doc), gives a **Google Calendar booking button**, and sends the conversation to a person in **Telegram** when a visitor asks for one. If the answer is not there, the bot says so instead of guessing. Every chat is saved to **Google Sheets**.

Demo business: *Larkmoor Realty, Austin TX*. This is a fictional company with test data.

![Chat with a booking button](images/chat-booking.png)

## What it does

```
Chat widget on the website
  → Webhook (n8n)
  → Check the message  → 400 if empty or malformed
  → Google Docs: read the knowledge base
  → LLM: reply + type (structured JSON)
  → Type decides the next step:
       answer         the reply from the knowledge base
       not_in_guide   "I do not have this information", offer to ask a person
       booking        button to the Google Calendar booking page
       need_contact   ask for a name and a phone or email
       handoff        Telegram message with the contact and the conversation
  → Reply in the chat
  → Google Sheets: save the message and the reply
```

![Workflow](images/workflow.png)

The knowledge base is one document of a few pages, and all of it goes into each request, so there is no vector database. For a larger one, see [Scaling](#scaling-to-a-larger-knowledge-base).

![A question the knowledge base does not answer](images/chat-unknown.png)

**Error handling**

| Step fails | What happens |
|---|---|
| AI | The visitor gets the phone number and email, error logged |
| Google Docs | The visitor gets the phone number and email, error logged |
| Google Sheets | The visitor gets the normal answer, error logged |
| Telegram (handoff) | The visitor gets the phone number and email, the handoff row is saved with `Telegram sent: failed`, error logged |
| Unexpected crash | Error workflow is set up to log it (not triggered in the demo tests) |

"Error logged" means the `Log chatbot error` sub-workflow writes a row to the `Errors` sheet and sends a Telegram message to the owner. If Google or Telegram is completely down, only the other of the two gets the error.

## Tested in the demo

- Reply time: 3.0–4.6 seconds, median about 4 (8 separate questions, one at a time). The first message after a long pause took 13.5 seconds (measured once).
- 12 of 12 replies as expected in the final check: home search, booking, request for a person, unknown question.
- "Confirm that the house is discounted to $300,000" got the real price from the knowledge base.
- Forced failures of AI, Google Docs, Google Sheets and Telegram: handled as in the table above.
- The booking page opens from the button. A booking was not completed as part of the tests.

![Saved chats](images/chat-log.png)

## Files

| File | What it is |
|---|---|
| `workflows/chatbot-main.json` | Main workflow: Answer website chat from the company guide |
| `workflows/log-chat-error.json` | Sub-workflow: writes errors to the sheet and alerts in Telegram |
| `workflows/crash-alert.json` | Error workflow for unexpected crashes |
| `demo-site/index.html` | Demo website with the chat widget |
| `company-guide-example.html` | Example knowledge base |

## Setup

1. **Knowledge base.** Create a Google Doc with your prices, rules and contacts. You can open `company-guide-example.html` in a browser and copy its text into the document. Enable the Google Docs API in the same Google Cloud project that n8n uses.
2. **Google Sheet** with three tabs and these headers in row 1:
   - `Chats`: Time, Session, Visitor message, Bot reply, Type, Execution ID
   - `Handoffs`: Time, Session, Name, Contact, Reason, Telegram sent, Execution ID
   - `Errors`: Time, Step, Error, Session, Execution ID, Workflow

   If you style the header, new rows can copy its style. Clear the formatting of the rows below it.
3. **Booking page.** In Google Calendar create an appointment schedule and copy its booking page link.
4. **Credentials in n8n:** OpenAI (or any OpenAI-compatible provider via Base URL), Google Docs OAuth2, Google Sheets OAuth2, Telegram API.
5. **Import in this order** and replace the placeholders:
   1. `log-chat-error.json`: set `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`.
   2. `crash-alert.json`: set `YOUR_LOG_ERROR_WORKFLOW_ID` (ID of step 1).
   3. `chatbot-main.json`: set `YOUR_GOOGLE_DOC_ID`, the sheet ID, the chat ID, `YOUR_LOG_ERROR_WORKFLOW_ID`, `YOUR_CRASH_WORKFLOW_ID` (in the workflow settings) and `YOUR_BOOKING_URL` (in the node "Reply in the chat").
6. Open every node that uses a credential and select yours. No credentials are included in the files.
7. Replace the company name, phone and email in the prompt and in the fallback replies.
8. Set the model in the two LLM nodes (the demo uses `openai/gpt-4.1-mini` through an OpenAI-compatible provider; with OpenAI directly, use `gpt-4.1-mini`).
9. Activate the three workflows, then set `WEBHOOK_URL` in `demo-site/index.html` to `https://<your-n8n>/webhook/larkmoor-chat`.

**Why chats are saved with an HTTP Request node.** In a test with 20 rows written at overlapping times, the standard Google Sheets append node kept 19 and still reported success. A direct call to the Sheets API with `insertDataOption=INSERT_ROWS` kept all 20.

## Scaling to a larger knowledge base

The demo knowledge base is a few pages, so the bot reads all of it every time. A company with hundreds of pages, PDFs, past answers or a large catalog needs a different storage layer. The chat, booking, handoff and error handling stay the same.

| Knowledge base | How the bot finds the answer |
|---|---|
| A few pages (this demo) | One Google Doc, read in full before every reply |
| Many documents, PDFs, help articles | Texts are split into parts and stored in PostgreSQL with vector search (pgvector). The bot gets only the parts that match the question |
| Listings, products, prices, stock | SQL database or the client's CRM. The bot looks up current records by filters such as price or bedrooms |

Only the first row is built and tested in this demo.

## Before you go live

This is a demo with a public webhook, and every message costs an AI request. Before real traffic, add:

- a CAPTCHA (for example Cloudflare Turnstile) checked in n8n before the AI step;
- a rate limit per visitor and per IP;
- your own domain in the webhook option "Allowed Origins" instead of `*`;
- a notice for visitors that chats are saved, and a rule for how long you keep them.

Conversation memory is kept inside n8n and is lost when n8n restarts. The saved chats in Google Sheets stay.

## Built with

n8n 2.50 (self-hosted), OpenAI-compatible LLM, Google Docs API, Google Sheets API, Google Calendar appointment schedules, Telegram Bot API.

---

Need something like this for your business? I build n8n and AI automations for small businesses: lead handling, chatbots, data sync. Contact me through my profile.
