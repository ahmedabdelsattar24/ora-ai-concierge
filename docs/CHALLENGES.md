# Challenges & Limitations

## Challenges resolved

| Challenge | Resolution |
|---|---|
| **Rigid "keyword bot" trap** — scripted bots fail when queries deviate | n8n AI Agent powered by Google Gemini reads intent dynamically and preserves multi-turn memory |
| **Stale information** — hardcoded menus need a developer to update | `company_database` queries a live Google Doc every turn; non-technical managers edit a doc, answers are always current |
| **Human transcription / logging errors** — misspelled names, mistyped numbers during a rush | Luna gathers details sequentially and validates each field before writing clean rows to Google Sheets |
| **Delayed VIP confirmation** — callbacks lost for hours | Gmail escalation pushes a complete customer summary to management the moment a booking/callback is requested |
| **After-hours lead loss** — branches close at 1:00 AM | 24/7 automated coverage captures late-night inquiries and reservations |

## Limitations

- **Single channel.** This build is Telegram-only; other messaging channels are a roadmap item.
- **Manually maintained knowledge base.** The Google Doc must be kept current by staff (the tradeoff for zero-code updates).
- **No live table/POS integration.** Bookings are captured and queued for staff, not reconciled against real-time table availability.
- **Escalation depends on staff action.** The system alerts instantly; closing the loop still requires a human to act on the alert.
- **PHI/PII handling.** The workflow collects real customer contact data; credentials and any personal-data screens are excluded from this repository.

## Lessons

- An **agent + tools** design absorbs natural-language variety that a scripted flow cannot — the same workflow handled "book iftar for 4, any offers?" without a dedicated branch.
- Putting the **knowledge base in a document** the AI reads live turned content updates into a non-technical, zero-deploy task — the single biggest operability win.
