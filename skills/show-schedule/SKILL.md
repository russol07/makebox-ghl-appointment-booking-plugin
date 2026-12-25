---
name: show-schedule
description: Show the GoHighLevel calendar for today, tomorrow or this week with each visit, customer, time and status. Use when someone asks what is on my calendar, my schedule, my appointments or bookings, who is coming, or wants a week view.
---

# Show the schedule

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your calendars is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. The time zone, the active calendars and the dates in milliseconds, as in [calendars and times](../../references/calendar-times.md). No period given: today, or the rest of this week if they say "calendar" without a day.
2. `ghl_calendars_get_getcalendarevents_820b182b` for each calendar.
3. `ghl_calendars_get_getblockedslots_ef5f9fb9` for the same period, so closed hours are not mistaken for free ones.
4. Free times only if the person asks for them or you show the window: `ghl_calendars_get_getfreeslots_b6bc53e2`.

## Work out

Sort by date and time. Count visits that take place: `new` and `confirmed`, and `showed` for days that have passed. Cancelled ones and no-shows get their own line. Look for things that need a hand:

- a visit that is `new`, so not confirmed yet;
- two visits of the same team member at the same time;
- a visit inside blocked time;
- a visit in the past that still says `new` or `confirmed`: nobody noted whether the customer came.

## Answer

One line first: how many visits, on which days, and what needs a hand. Then the week in [the window](../../references/window.md) if this app can, else a list by day: time, customer, calendar, status in words. A day without visits stays in the list as empty.

Give names only, no phones or emails. Notes in an appointment are for the team; mention one only if it matters for the visit, such as an address or a door code the person asked for.

Then one offer that fits what you found, for example to confirm tomorrow's visits. A choice sent from the window is a wish, not the yes: go on as in [changing appointments](../../references/changing-appointments.md).

Field names: [tools](../../references/tools.md). Not signed in: put the pasted schedule in the same order and point out the same things.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
