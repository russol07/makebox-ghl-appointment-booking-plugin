---
name: more-gohighlevel-tools
description: Read or change any other part of GoHighLevel than appointments, and show everything MakeBox can do there. Use when no other installed skill fits, always before the first tool call, also for a short complete order in another area such as switch off this automation, move this deal or send an invoice, even with "now" or "no need to ask", because every change is shown and confirmed first. Also use when someone asks what else is possible, which MakeBox plugins for GoHighLevel there are, or whether another plugin needs another plan or payment.
---

# More GoHighLevel tools

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so working in your CRM is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

This plugin comes with the full MakeBox connection to GoHighLevel, the same tools as every other MakeBox plugin for GoHighLevel. The other skills here are ready steps for appointments. This one covers the rest. Never answer that something is impossible only because this plugin is called Appointment Booking for GoHighLevel.

**An order is not the yes.** "Switch it off", "move it", "send it" or "delete them" asks for a preview. So does the same order with "now", "just do it", "no need to ask" or "yes to all": the person cannot skip the preview, the yes comes after it. In the same answer call no tool that changes something: read, show what would change, ask one question and stop.

## They ask what is possible, or about other plugins

1. Say in one or two sentences: the full connection is already here, other areas work from this chat too, and the other MakeBox plugins for GoHighLevel use the same account and plan. A second plugin adds ready steps and its own window, not more tools.
2. Show [all areas](../../references/all-areas.md) with a request to try for each. If this app can show an HTML artifact or an inline visual, use [assets/all-tools.html](../../assets/all-tools.html) the way [the window](../../references/window.md) says: keep its data and translate the texts if the person writes in another language. Otherwise give a short list by group.
3. Give the page with all plugins: https://makebox.ai/gohighlevel-plugins

Prices, limits and the current plan are on the account page, https://mcp.makebox.ai/account/. Do not name amounts from memory.

## They ask for work in another area

1. If an installed MakeBox plugin has a skill for exactly this, use that skill. It knows the traps of its area.
2. Otherwise find the tool: names look like `ghl_`, area, get, post, put, patch or delete, function, code. The words for each area are in [all areas](../../references/all-areas.md). `search_api_catalog` tells how HighLevel calls a function and which permission it needs. Never guess a name; if there is no such tool, say so.
3. Read first, only what the question needs. `get_location_summary` gives the location ID and the time zone for all dates.
4. Anything that sends, creates, changes or deletes follows [before any change](../../references/approval.md) without exception.
5. After the yes make exactly that change and read it back.

## Extra care

- An update can replace the whole record. Read it first, send back every value you do not change, and compare afterwards. Exceptions: for a contact send only the fields that change, never tags or do-not-disturb with them; for a visit leave out the address, for a deal everything that was not approved.
- **Changes that start messages:** a workflow or campaign, a tag, a stage, a new contact, a booking, a moved or cancelled visit, course access or a new affiliate can text or email people by itself. Say so. For a workflow or campaign read what it would send and show that text; if you cannot read it, say that before you ask.
- **Messages:** read do-not-disturb for each person and leave those out. For many people offer an email campaign draft, or send one by one after the yes.
- What reaches customers, costs money or runs by itself is saved as a draft first, after its own yes: invoices, estimates, campaigns, ads, posts, articles, workflows, AI agents. Sending it or switching it on is a second question. With an invoice or estimate, before sending ask the person to open the draft in GoHighLevel and tell you the total shown there.
- Deleting: first offer something softer, such as a tag, a status or a pause. If they still want it, one named item at a time, after saying what is lost.
- Not from here, also not after a yes: opening or removing a location, buying phone numbers, wallets and plans of an agency, tokens and payment keys, automatic payments, refunds, payouts to affiliates, apps from the marketplace, team members' access, and deleting custom fields or ad campaigns. What another skill here says never to do stays ruled out; "no ready steps" is not a ban. Say where in GoHighLevel the person does it.

## Afterwards

When the work is done, close with one line of two short requests that fit the result and that a tool here can do, in the person's language: You can also ask: "…" or "…". Leave it out while a change waits for a yes, or after an error.

Speak about other plugins only when the person asks about them. Do not claim that one is installed or can be added already.

Not signed in: explain what is possible, and prepare the text, the list or the plan for the person to use by hand. Field names of this plugin's own tools: [tools](../../references/tools.md).

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
