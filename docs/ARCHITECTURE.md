# Architecture

## Orchestration model

A single n8n workflow hosts an **AI Agent** that acts as the orchestrator. The agent receives a Telegram message, reasons over conversation history with Google Gemini, and decides which tool to invoke. Tools are the only way the agent touches the outside world — knowledge, storage, and alerts are all tool calls.

```
   Telegram Trigger ──▶ AI Agent (Luna) ──▶ Send Telegram Message
                          │  │  │
              Chat Model ─┘  │  └─ Tools
           Google Gemini     │
                     Simple Memory
                     (session state)

   Tools:
   ├── company_database  → Google Docs  (get: live menu / offers / hours)
   ├── customer_data     → Google Sheets (append: validated lead row)
   ├── calls_sheet       → Google Sheets (append: callback queue item)
   └── support_team_email→ Gmail        (send: HTML VIP/complaint summary)
```

## Node breakdown

| Node | Role |
|---|---|
| Telegram Trigger | Watches for incoming messages to the registered bot |
| AI Agent (orchestrator) | Persona "Luna"; evaluates history, decides tool use, formats replies |
| Google Gemini Chat Model | Intent parsing and natural-language generation |
| Simple Memory | Maintains session state across multiple messages |
| `company_database` (Google Docs) | Live restaurant info — menu, specials, branches, hours |
| `customer_data` (Google Sheets) | Appends structured guest lead (name, mobile, branch, party size, city, age) |
| `calls_sheet` (Google Sheets) | Callback queue for the outbound team |
| `support_team_email` (Gmail) | Immediate HTML notification to management for VIP bookings / complaints |
| Send Telegram Message | Delivers the final response to the guest |

## Design decisions

- **Live knowledge over hardcoded data.** The menu lives in a Google Doc the AI reads every turn, so non-technical managers update offers by editing a document — no redeploy, never stale.
- **Agent + tools over a scripted flow.** Gemini decides *when* to fetch data or escalate, so novel phrasings ("I want iftar for 4, any offers?") are handled without new branches.
- **Structured capture at the source.** The agent validates each field before writing, so the CRM sheet stays clean.
- **Escalation as a first-class output.** VIP handling is a dedicated Gmail tool, not an afterthought.

## Privacy note

The production workflow processes real customer contact data (names, mobile numbers). Credentials, bot tokens, and any screens showing personal data are excluded from this repository; only architecture and product views are published.
