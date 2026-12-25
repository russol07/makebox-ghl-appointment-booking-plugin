---
name: confirm-visits
description: Check which coming GoHighLevel appointments are confirmed, read what customers answered, and send a short confirmation text to the rest after approval. Use when someone asks who confirmed, wants to confirm tomorrow's appointments, remind the clients of a coming day now, or reduce no-shows.
---

# Confirm coming visits

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading visits and sending messages are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. The visits of the period, tomorrow if none is given, as in [calendars and times](../../references/calendar-times.md). Leave out cancelled ones.
2. For each visit that is `new`: the last messages with the customer, `ghl_conversations_get_searchconversations_4b1b2a69` with `contactId` and `limit: 1`, then `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 10`.
3. For each customer you want to write to: `ghl_contacts_get_getcontact_4470314e` for `dnd`, `dndSettings`, phone and email.

## Sort

- **Confirmed:** the status says so.
- **Said yes in a message, status still open:** offer to mark it as confirmed. A yes counts only if it answers this visit and came after it was booked. "Ok, but can we make it 4?" is not a yes.
- **Wants another time or cannot come:** goes on to moving or cancelling.
- **No answer yet:** gets a text.
- **Cannot be written to:** do-not-disturb is on, the customer asked to stop, the last message has the status `opt_out`, or there is neither a phone nor an email. Suggest a call.

A reminder may already go out by itself. Check once per calendar with `ghl_calendars_get_getnotifications_4ed30264`; if an active reminder to the contact exists, say so before you suggest a second one.

## Write

One SMS per customer, up to 160 characters, in the customer's language: business name, weekday, date, time, one question that can be answered with yes. Only facts from the appointment. No phone but an email: the same as a short email with a subject.

## Answer and act

First the count in each group, then the texts and the statuses to change. With the statuses say what the calendar sends when a visit is confirmed (`notificationType: "confirmation"`) and that an automation may start, as in [changing appointments](../../references/changing-appointments.md). Ask one question for the texts and one for the statuses. If one yes does not say which, ask. After the yes, following [before any change](../../references/approval.md):

- Text: `ghl_conversations_post_sendanewmessage_87590caf` with `type: "SMS"`, `contactId`, `message`, `appointmentId` and `status: "pending"`. An email: `type: "Email"` with `subject` and `html` instead of `message`.
- Status: `ghl_calendars_put_updateappointment_b570d3c9` with `appointmentStatus: "confirmed"`.

Read each thread and each visit once more. An accepted message is not a delivered one: say "sent, delivery not confirmed yet" when that is what the thread shows. Never mark a visit as confirmed because a text was sent.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the texts from the pasted list of visits.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
