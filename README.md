# Telnyx Power Dialer

An AI-powered outbound power dialer built on **Telnyx**, **n8n**, and **Google Sheets**. Dials leads automatically, uses AMD (Answering Machine Detection) to filter voicemails, and transfers live humans directly to your SIP phone.

---

## Features

- **AMD-filtered calling** — Telnyx premium AMD detects humans vs. voicemail in real time
- **Auto-loop** — dials the next lead automatically when a call ends
- **Live dashboard** — single-file HTML dashboard with real-time call status, stats, and call log
- **Leads CRM tab** — view all 136+ leads, filter by status, live blue-pulse highlight on the currently-dialed row
- **Firecrawl lead scraping** — ask Claude to scrape leads; they appear instantly in the dashboard
- **Google Sheets backend** — all lead data stored and updated in a Google Sheet (status, attempts, last called)
- **Stop/Resume control** — dashboard Stop button shows "⏳ Stopping..." until current call ends, then auto-confirms
- **Transfer-failed recovery** — if agent SIP doesn't answer, lead is marked `agent_no_answer` and dialer auto-loops
- **Telnyx balance tracking** — live balance + session spend shown in the header

---

## Stack

| Layer | Technology |
|---|---|
| Calling | Telnyx (AMD + SIP transfer) |
| Automation | n8n (self-hosted) |
| Lead storage | Google Sheets |
| Lead scraping | Firecrawl |
| Dashboard | Single-file HTML (vanilla JS) |

---

## Architecture

```
Dashboard (dialer-dashboard.html)
  │
  ├── GET  /webhook/dialer-status     → Read live call state + stats
  ├── POST /webhook/dial-next-lead    → Start / resume dialing
  ├── POST /webhook/dialer-stop       → Stop after current call
  ├── GET  /webhook/dialer-leads      → Load all leads from Google Sheet
  └── POST /webhook/dialer-append-leads → Append Firecrawl-scraped leads

n8n Workflows
  ├── Power Dialer v2 - Google Sheets   (dial loop, stop/resume, find-next-lead)
  └── Telnyx Webhook Receiver           (AMD state machine, transfer, sheet update, auto-loop)

Telnyx → n8n webhook (POST /webhook/telnyx-power-dialer?token=...)
  └── Events: call.initiated, call.answered, call.machine.premium.detection.ended,
              call.bridged, call.hangup, call.recording.saved
```

---

## Setup

### 1. Google Sheet
Create a sheet with columns:
```
Name | Phone  | status | last_called | attempt_count | notes | company | title | email | linkedin
```
(Note: `Phone ` has a trailing space — keep it exact.)

### 2. n8n Workflows
Import or recreate two workflows:
- **Power Dialer v2** — handles `dial-next-lead`, `dialer-stop`, `dialer-leads`, `dialer-append-leads` webhooks
- **Telnyx Webhook Receiver** — handles Telnyx event callbacks, AMD state machine, Google Sheet status updates, auto-loop trigger

Key config (in the `CONFIG` code node of each workflow):
```js
TELNYX_API_KEY: 'KEY...',
TELNYX_CONNECTION_ID: '...',
FROM_NUMBER_POOL: ['+1...', '+1...'],
TRANSFER_TO_NUMBER: 'sip:youruser@sip.telnyx.com',
GOOGLE_SHEET_ID: '...',
WEBHOOK_BASE_URL: 'https://your-n8n.domain',
NEXT_CALL_WEBHOOK_URL: 'https://your-n8n.domain/webhook/dial-next-lead',
```

### 3. Dashboard
Open `dialer-dashboard.html` in a browser or serve it locally:
```bash
python3 -m http.server 3333
# then open http://localhost:3333/dialer-dashboard.html
```

Update the URL constants at the top of the file:
```js
const STATUS_URL = 'https://your-n8n.domain/webhook/dialer-status';
const LEADS_URL  = 'https://your-n8n.domain/webhook/dialer-leads';
const STOP_URL   = 'https://your-n8n.domain/webhook/dialer-stop';
const START_URL  = 'https://your-n8n.domain/webhook/dial-next-lead';
```

---

## Call Flow

```
dial-next-lead
  → Find Next Lead (Google Sheets, skip called/cooling down)
  → Mark lead status = "calling" in sheet
  → Build Telnyx payload (AMD mode: premium, client_state encodes lead info)
  → 15s inter-call delay
  → POST Telnyx /calls API

Telnyx fires webhooks to /telnyx-power-dialer:
  call.initiated     → dashboard: "Dialing..."
  call.answered      → dashboard: "AMD Screening..."
  call.machine.premium.detection.ended
    human_*          → transfer to SIP → dashboard: "Transferring..."
    machine          → hangup          → dashboard: "Voicemail"
  call.bridged       → dashboard: "You Are Live!"
  call.hangup        → update sheet, trigger next lead (2s delay)
```

---

## Stop / Resume Logic

- **Stop** — sets `stop_requested = true` in n8n static data; dashboard shows "⏳ Stopping..."; confirmed when `current_call` goes null
- **Resume** — clears flag, fires `dial-next-lead` again; resumes from where left off (same session blacklist)
- **Fresh start** — full reset: clears session blacklist, resets attempt counts

---

## Lead Scraping (Firecrawl)

Ask Claude to scrape leads from any website. Scraped leads are normalized (name, phone, company, title) and appended to the Google Sheet via `POST /webhook/dialer-append-leads`. They appear immediately in the Leads CRM tab.

---

## Known Limitations

- One call at a time (sequential dialer, not predictive)
- Telnyx AMD premium required (standard AMD is less accurate)
- `stop_requested` takes effect on the next call iteration (current call completes first)
- Voicemail recording not yet implemented (roadmap item)
