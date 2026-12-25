---
name: handle-no-shows
description: List GoHighLevel customers who missed their appointment, note who came and who did not, and write a message to rebook them. Use when someone asks about no-shows, missed appointments, who did not come or show up, wants to mark a visit as showed or no-show, or win back people who missed a visit.
---

# Handle no-shows

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading past visits is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

The visits of the period, the last seven days if none is given, as in [calendars and times](../../references/calendar-times.md).

- `noshow`: did not come.
- `new` or `confirmed` with a time in the past: **not noted**. Nobody wrote down what happened. This is not a no-show.
- `showed`: came. `cancelled`: was called off, not a no-show.

For each no-show look at `ghl_contacts_get_getappointmentsforcontact_57add2cd`: a coming visit that is not cancelled means they are booked again. Count how often this customer missed a visit before, from the same list.

## Answer

First line: how many no-shows out of how many visits that took place or should have, and how many are not noted. With fewer than 20 visits give counts, not a rate. Then:

- **Missed, no new date:** name, date, service. These come first.
- **Missed, already booked again:** name and the new date. No message needed.
- **Not noted:** name and date. Ask the person who came. Never fill this in yourself.

## Write

For those without a new date, one short message each: sorry we missed you, one easy question about a new time. No blame, no fee unless the person says there is one, no invented free times. Offer times only from `ghl_calendars_get_getfreeslots_b6bc53e2`. Read the last messages of each person first with `ghl_conversations_get_searchconversations_4b1b2a69` and `ghl_conversations_get_getmessagesbyconversationid_e1747e1b`. Leave out people with do-not-disturb on (`ghl_contacts_get_getcontact_4470314e`), people who asked to stop, and people whose last message has the status `opt_out`; name them. If somebody already wrote about the visit, answer that instead.

A customer who missed several visits: suggest a call or a deposit rule as a question to the owner, not in the message.

## Act

Two separate questions, each with its own list and yes, following [before any change](../../references/approval.md):

- Marking `showed` or `noshow` with `ghl_calendars_put_updateappointment_b570d3c9`. Say first that a no-show status can start an automation that writes to the customer, as in [changing appointments](../../references/changing-appointments.md).
- Sending the messages with `ghl_conversations_post_sendanewmessage_87590caf`: `type: "SMS"`, `contactId`, `message`, `status: "pending"`. No phone but an email: `type: "Email"` with `subject` and `html`. If an automation will write to the same person, do not send a second message.

Read the visits and threads back and report what is there. Field names: [tools](../../references/tools.md). Not signed in: write the messages from a pasted list.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
