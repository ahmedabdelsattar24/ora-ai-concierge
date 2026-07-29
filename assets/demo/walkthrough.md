# Walkthrough (synthetic reservation)

> All data below is synthetic. No real customer information is used.

1. Guest messages the Telegram bot: "hi".
2. Luna welcomes them and asks for name → mobile → branch → party size, one at a time.
3. Guest: "I want to make a reservation for iftar — any offers and the menu for 4?"
4. Luna calls `company_database` (Google Doc) and returns the current Iftar set menu + offers accurately.
5. Guest confirms date, time, and demographics.
6. Background: a validated lead row is appended to `customer_data`, a callback is queued in `calls_sheet`, and an HTML VIP summary is emailed to staff.
7. Luna sends a friendly Telegram confirmation.

_Product and architecture screenshots live in `../screenshots/`. Live-demo chat screens containing personal contact details are intentionally not published._
