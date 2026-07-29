# ORA AI Concierge (Luna)

**An AI-powered virtual concierge and workflow-automation system** for a multi-branch restaurant (ORA Kitchen & Grill). "Luna" handles customer inquiries, guides reservations end-to-end, captures structured lead data, and escalates VIP bookings to staff — 24/7, on Telegram, orchestrated in **n8n** with **Google Gemini**.

> **Portfolio note:** Technical case study & architecture documentation. No workflow secrets, API tokens, or personal customer data are published. All figures are product/architecture views; demo screens containing personal contact details are intentionally excluded.

> **Context:** Graduation project — ORA Kitchen & Grill (Sheikh Zayed / Arkan Plaza & New Cairo / 5A Waterway branches).

![Luna — AI Virtual Concierge overview](assets/screenshots/luna-concierge-overview.png)

---

## 1. Problem Statement

Manual reservations created operational bottlenecks and guest friction.

| Pain point | Impact |
|---|---|
| **Time & effort** | Staff spent excessive hours on phone calls instead of serving in-house guests |
| **Data errors** | Manual entry of booking details led to missed reservations and lost customer preferences |
| **Repetitive inquiries** | Customers repeatedly asked about offers, menu prices, and hours — delaying actual bookings |
| **Coverage gap** | Branches run 12:00 PM–1:00 AM; late-night inquiries and reservations were missed entirely |

## 2. Solution Overview

**Luna**, a 24/7 automated hospitality assistant:

- **Instant service** — answers menu, pricing, and offer questions directly from a live company knowledge base.
- **Seamless booking** — guides customers through reservation step-by-step.
- **Smart data collection** — securely logs customer details (name, mobile, branch, party size, city, age, preferred call days) for future sales.
- **Direct escalation** — instantly notifies staff of new VIP reservations or special requests.

**Design philosophy:** a *generative* agent, not a rigid keyword bot — it understands intent, holds multi-turn context, and reads live data so answers are never stale.

## 3. Architecture

![n8n architecture — trigger to resolution](assets/screenshots/n8n-architecture.png)

```
  Telegram (guest)
        │  message
        ▼
  Telegram Trigger ──▶ n8n AI Agent (orchestrator) ──▶ Telegram reply (guest)
                          │        │        │
             Chat Model ──┘        │        └── Tools ───────────────┐
          Google Gemini            │                                 │
                          Simple Memory                              ▼
                        (session context)         ┌───────────────────────────────┐
                                                  │ company_database (Google Docs) │ live menu/offers/hours
                                                  │ customer_data   (Google Sheets)│ append lead row
                                                  │ calls_sheet     (Google Sheets)│ callback queue
                                                  │ support_team_email (Gmail)     │ VIP/complaint alert
                                                  └───────────────────────────────┘
```

## 4. Workflow

1. **Trigger** — guest messages the Telegram bot; Telegram Trigger fires.
2. **Orchestrate** — the n8n AI Agent (persona "Luna") evaluates history and decides which tool to call.
3. **Understand** — Google Gemini supplies intent parsing and natural response generation; Simple Memory preserves multi-turn state.
4. **Gather** — Luna collects details one at a time (name → mobile → branch → party size), validating each.
5. **Ground** — for menu/offer/hours questions, `company_database` reads a live Google Doc, so answers reflect the current menu with no code change.
6. **Log** — on booking intent, `customer_data` appends a validated lead row; `calls_sheet` queues a callback.
7. **Escalate** — `support_team_email` sends an HTML summary (customer info + conversation summary) to management for VIP bookings/complaints.
8. **Reply** — the formulated response is sent back to the guest's Telegram chat.

Whole runs complete in seconds — a live execution logged **"Succeeded in 6.204s"** with every node green:

![n8n execution succeeded in 6.204s](assets/screenshots/execution-success.png)

## 5. Tech Stack

![Integrated technology stack](assets/screenshots/tech-stack.png)

| Layer | Technology | Purpose |
|---|---|---|
| User interface | Telegram (Bot API) | Guest-facing chat channel |
| Orchestration | n8n | Workflow automation, AI Agent, tool routing |
| Brain | Google Gemini (Chat Model) + Simple Memory | Intent, natural language, multi-turn context |
| Knowledge | Google Docs (`company_database`) | Live menu, offers, hours — editable by non-technical staff |
| Data collection | Google Sheets (`customer_data`, `calls_sheet`) | Structured leads + callback queue |
| Alerts | Gmail (`support_team_email`) | Instant staff notification (HTML summary) |

## 6. Screenshots

> **Note:** Images are product/architecture views only. Live-demo screens containing personal contact details (mobile numbers, emails, bot tokens) are intentionally **not** published.

- `assets/screenshots/luna-concierge-overview.png` — Luna concierge product overview.
- `assets/screenshots/tech-stack.png` — Integrated multi-platform stack.
- `assets/screenshots/n8n-architecture.png` — n8n graph: trigger → AI Agent + tools → outputs.
- `assets/screenshots/execution-success.png` — Successful end-to-end run (6.204s, all nodes green).
- `assets/demo/walkthrough.md` — Narrated reservation flow (synthetic).

## 7. Results & Impact

- **24/7 availability** — captures late-night inquiries and reservations the phone line would miss (zero lead leakage).
- **Offloads up to ~80%** of repetitive front-of-house telephone traffic (hours, location, pricing, standard offers).
- **Clean CRM pipeline** — every interaction logs validated lead data (no misspelled names or mistyped numbers), ready for outbound sales.
- **Proactive VIP retention** — high-value bookings escalate to management in real time.
- **Fast** — full agent-plus-tools execution in ~6 seconds.

## 8. Challenges & Limitations

| Challenge | Resolution |
|---|---|
| Rigid keyword-bot trap | n8n AI Agent + Gemini reads intent dynamically and keeps multi-turn memory |
| Stale menu/offer info | `company_database` queries a live Google Doc every turn — non-technical staff edit a doc, no code change |
| Human transcription/logging errors | Luna gathers details sequentially and validates before writing clean rows to Sheets |
| Delayed VIP confirmation | Gmail escalation pushes a complete customer summary to management instantly |

**Limitations:** single-channel (Telegram) in this build; Google Doc knowledge base is manually maintained; no payment/POS integration; escalation depends on staff acting on the alert.

## 9. Future Roadmap

1. **Multi-channel** — add WhatsApp/Instagram entry points to the same agent.
2. **Two-way calendar/table management** — check live table availability instead of queuing a callback.
3. **Analytics** — dashboards over the captured lead/booking data (peak times, conversion, offer performance).

## 10. References

- n8n workflow automation — https://n8n.io
- Google Gemini API (Google AI Studio).
- Telegram Bot API — https://core.telegram.org/bots/api

---

**About (repo description):** n8n + Google Gemini virtual concierge automating restaurant reservations, FAQs, and lead capture on Telegram — technical case study.
