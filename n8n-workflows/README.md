# n8n Workflows

Two workflows power the dialer. Import them via **n8n UI → Workflows → Import from file**.

---

## 1. `power-dialer-v2.json` — Power Dialer v2 - Google Sheets

**Webhooks exposed:**

| Method | Path | Purpose |
|---|---|---|
| POST | `/webhook/dial-next-lead` | Start / resume dialing (also handles `action: fresh`) |
| POST | `/webhook/dialer-stop` | Stop after current call (`action: stop/resume/fresh`) |
| GET  | `/webhook/dialer-leads` | Return all leads from Google Sheet as JSON |
| POST | `/webhook/dialer-append-leads` | Append Firecrawl-scraped leads to the sheet |

**Key nodes:**
- `CONFIG` — set your Telnyx API key, connection ID, FROM number pool, SIP transfer target, Google Sheet ID
- `Find Next Lead` — picks next pending lead (respects cooldown, session blacklist, stop flag)
- `Inter-Call Delay` — 15s pause between calls (reduce to speed up, increase to stay compliant)

---

## 2. `telnyx-webhook-receiver.json` — Telnyx Webhook Receiver - Production

**Webhook exposed:**

| Method | Path | Purpose |
|---|---|---|
| POST | `/webhook/telnyx-power-dialer?token=telnyx-dialer-9f2c7e4b1a6d3c8e` | Receives all Telnyx call events |
| GET  | `/webhook/dialer-status` | Dashboard polls this every 2.5s for live state |

**Key nodes:**
- `Process Webhook State Machine` — AMD state machine; decides transfer / hangup / no-action per event
- `Get Lead Info` — maps call outcome to final status (`voicemail`, `answered`, `agent_no_answer`, etc.)
- `GSheet: Update Status` — writes outcome back to Google Sheet
- `2s Delay Before Loop` — 2s buffer + transfer-failure gate before triggering next lead
- `Trigger Next Call` — POSTs to `dial-next-lead` to advance the loop

**Configure Telnyx webhook URL:**
```
https://your-n8n.domain/webhook/telnyx-power-dialer?token=telnyx-dialer-9f2c7e4b1a6d3c8e
```
Set this in your Telnyx connection's webhook settings.

---

## Import & Activate Order

1. Import `power-dialer-v2.json` → activate
2. Import `telnyx-webhook-receiver.json` → activate
3. Update `CONFIG` nodes in both workflows with your credentials
4. Set Telnyx webhook URL to point at `telnyx-webhook-receiver`
5. Open `dialer-dashboard.html` and click **▶ Start Dialer**
