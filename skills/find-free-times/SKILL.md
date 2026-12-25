---
name: find-free-times
description: Find free appointment times in a GoHighLevel calendar and turn them into an offer for a customer. Use when someone asks when am I free, for open slots, availability or the next opening, wants a few times to send to a client, or has to answer a customer who asks when they can come, also when they only paste that message with their own free or working hours.
---

# Find free times

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading free times is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Know what is needed

The calendar or service, the period, and any wish such as "after 3 pm" or "not Monday". No period given: the next seven days. Ask only if two calendars fit and the choice changes the times.

## Read

As in [calendars and times](../../references/calendar-times.md): `ghl_calendars_get_getfreeslots_b6bc53e2` for the calendar and the period. For one team member add `userId` from `teamMembers`. For another visit length add `duration`, only if the calendar has that length in `durationOptions`.

No free time in the period: say so, then look at the next seven days once. Do not say why it is full unless you read the appointments and blocks and saw it.

## Choose

Filter by the wish, then offer three times at most, on different days or at different parts of the day. Say how many more there are. If nothing fits the wish exactly, say that and give the nearest ones; do not bend the wish silently.

## Answer

The times with weekday, date and time zone. Then, if they are for a customer, a short message ready to copy, in the customer's language: the times, one question, no more than three sentences. No price and no promise that is not in what you read. Free times change, so do not write that a time is reserved.

Show the week in [the window](../../references/window.md) if this app can and the person wants to choose. One picked time together with a named customer leads to booking, with its own yes as in [before any change](../../references/approval.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md).

Not signed in: work from the hours and visits the person sent. A visit has to fit fully into a free stretch: with 2 to 4 pm free and a one-hour visit the last start is 3 pm. Say that the times come from their message, not from the calendar.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
