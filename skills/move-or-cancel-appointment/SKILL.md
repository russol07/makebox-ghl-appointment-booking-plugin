---
name: move-or-cancel-appointment
description: Move a GoHighLevel appointment to another time or cancel it, after approval, with a free time checked first. Use when someone says reschedule, move, change, push back, postpone, cancel or call off a visit, booking or appointment, or passes on that a customer cannot come.
---

# Move or cancel an appointment

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing appointments is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find the right one

By customer: `ghl_contacts_post_searchcontacts_421bca85` with `query`, then `ghl_contacts_get_getappointmentsforcontact_57add2cd`. By time: the appointments of that day, as in [calendars and times](../../references/calendar-times.md).

Look only at coming visits that are not cancelled. More than one fits: show them with date, time and calendar, and ask which one. Never take the nearest one silently. Then read it with `ghl_calendars_get_getappointment_3a2ddf89` for the status, the series and the calendar.

## Move

1. The new time has to be free for the same team member: `ghl_calendars_get_getfreeslots_b6bc53e2` for that day, with `userId` set to the `assignedUserId` of the visit if it has one. No time given: offer three.
2. Show before and after: customer, calendar, team member if the calendar has several, old date and time, new date and time, time zone. The length stays the same.
3. After the yes `ghl_calendars_put_updateappointment_b570d3c9` with `eventId`, and in `body` the new `startTime` and `endTime`, and `calendarId`, `title`, `assignedUserId` and `appointmentStatus` as you read them. Add `ignoreFreeSlotValidation: true` only if booking over something was approved. Nothing else: an `address` or another meeting place sent back can replace the place or the video link.

## Cancel

1. Show customer, calendar, date and time, and that the visit will be marked as cancelled and stay in the history. Ask once whether to offer a new time instead, if the person did not say.
2. After the yes the same tool with `eventId` and in `body` only `appointmentStatus: "cancelled"`.

Several at once, for example a sick day: show the whole list with the number, get one yes for the list, then go one by one.

If the person wants no automations, both also send `toNotify: false`. For both, say before the yes what the customer will receive and that automations may start, and read the visit back afterwards, all as in [changing appointments](../../references/changing-appointments.md) and [before any change](../../references/approval.md).

## Answer

What changed, checked in the calendar, with the old time next to the new one. Then a short message to the customer ready to copy, if the calendar sends none. Give a reason only if the person gave one.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the message to the customer and list the change to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
