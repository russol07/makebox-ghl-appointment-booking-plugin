---
name: book-appointment
description: Book an appointment in a GoHighLevel calendar for an existing or a new customer, after approval. Use when someone says book, schedule, put in the calendar, make an appointment, sign up or add a visit for a named person at a date or time.
---

# Book an appointment

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so booking is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find out

- **Who.** `ghl_contacts_post_searchcontacts_421bca85` with `query` set to the name, email or phone, `page: 1`, `pageLimit: 10`. Several people fit: show them with the last digits of the phone and ask. Nobody fits: say so, and offer to add the person as a new contact with the name and the phone or email they give.
- **What.** The calendar, as in [calendars and times](../../references/calendar-times.md).
- **When.** Read the free times of that day with `ghl_calendars_get_getfreeslots_b6bc53e2`. If the person chose a team member, add their `userId`. The wanted time has to be in the list. If it is not, say so and offer the three nearest free times. Do not book beside it silently.
- **Already booked?** `ghl_contacts_get_getappointmentsforcontact_57add2cd`. A coming appointment in the same calendar: show it and ask whether to move it or to add a second one.

"Tomorrow" and "Friday" become a full date in the location's time zone. If "Friday" can mean two days, ask.

## Show

Follow [before any change](../../references/approval.md) and [changing appointments](../../references/changing-appointments.md). In one small table: customer with the last digits of the phone, calendar, weekday, date, start and end with the time zone, team member if one was chosen, status. Below it: what the customer will receive and that automations may start. A new contact is a line of its own. Then one question: book this?

## Book

After the yes, and only for what was shown:

1. New customer: `ghl_contacts_post_createcontact_a82b38f4` with `locationId`, name, and phone or email. Take the ID from the answer.
2. `ghl_calendars_post_createappointment_fe6debca` with `locationId`, `calendarId`, `contactId`, `startTime`, `endTime` and `title`. Add `assignedUserId` only if the person chose someone. Set `appointmentStatus: "confirmed"` only if the customer agreed to this time; otherwise leave it out, so the calendar's own rule applies.
3. Read it back with `ghl_calendars_get_getappointment_3a2ddf89`.

A refusal because the time was just taken: read the free times again and ask. Never try the next time on your own, and never repeat a booking whose result is unclear; read the customer's appointments first.

## Answer

Booked, checked in the calendar: who, when, status. If it is `new`, say that it still waits for confirmation. Field names: [tools](../../references/tools.md).

Not signed in: put the booking together from what the person wrote, ready to enter by hand, and do not say that it is booked.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
