# Appointment Booking for GoHighLevel

Your GoHighLevel calendar in the chat: what is booked, what is free, and one place to change it.

## What you can do

- **See the day or the week.** Every visit with its time, customer and whether it is confirmed.
- **Find free times.** Real free times from your calendar, ready to offer to a customer.
- **Book, move and cancel.** Say who and when. You see the exact change before it happens.
- **Confirm tomorrow's visits.** Who confirmed, who did not, and a short text for the rest.
- **Deal with no-shows.** Who did not come, who has no new date, and a message to rebook.
- **Block time off.** Close hours or days, with a warning about visits already in them.

## Try it

- "What is on my calendar this week?"
- "Find three free times on Thursday or Friday for a haircut."
- "Book Maya Rowe for Tuesday at 11."
- "Block Friday afternoon, I am at the dentist."

## The window in the chat

A week calendar with your visits and free times. Pick a free time, or open a visit to move or cancel it. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Looking at the calendar and finding times change nothing. After you approve the person, the date and the time, Claude books, moves or cancels one appointment at a time and reads it back. It also sends confirmation and rebooking texts or emails, marks who came, adds a new customer, and blocks or opens time, always after your yes. One yes can cover a list you have seen. Booking, moving and cancelling can send messages to the customer, from your calendar settings or from your automations. A message that went out cannot be taken back, and texts may cost money at your phone provider. A cancelled appointment stays in the calendar as cancelled; it is not deleted.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/ghl/mcp`. The same connection has more tools than this plugin uses, for other parts of GoHighLevel, also ones that send, change and delete. The skills here do not use them, and Claude is told to show you every change and ask first.

## What you need

A MakeBox account with your GoHighLevel location connected. Without it Claude can work out free times and write messages to customers from a schedule you paste.

Sign in once: in Claude open Customize, Connectors, makebox-ghl, Connect. In Claude Code use `/mcp`, choose `makebox-ghl`, then Authenticate. Signing in does not start a plan; working with your CRM needs one. Then connect your location in your account with its Location ID and a Private Integration Token. Enter the token only there, never in the chat. Your account: https://mcp.makebox.ai/account/

This plugin is part of MakeBox for GoHighLevel and uses the same account as the other MakeBox plugins for GoHighLevel. Choose this one for visits and calendars. For whole conversations use Conversations & SMS. For to-dos and reminders use Task Manager.

## Data

Every request and every answer passes through the MakeBox server, including message texts and contact details, with the access you gave your location. Claude asks only for what the task needs. What Claude reads, such as names, phone numbers and emails of customers, their visits with the notes on them, and the last messages about a visit, becomes part of your conversation with Claude. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://mcp.makebox.ai/account/privacy-ghl.html) and [terms](https://mcp.makebox.ai/account/terms-ghl.html).

## Good to know

Free times come from the opening hours, notice period and visit length set in each GoHighLevel calendar. Building new calendars and booking pages is not part of this plugin. Calendars connected from outside GoHighLevel count only as far as GoHighLevel shows them.

Help: https://mcp.makebox.ai/account/support-ghl.html

MakeBox is independent and is not endorsed by HighLevel. Compatibility and feature availability depend on the underlying agency and provider settings.
