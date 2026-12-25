# Changing appointments

Follow [before any change](approval.md). One appointment at a time.

## Say before the yes

- **Messages to the customer.** `ghl_calendars_get_getnotifications_4ed30264` with `calendarId` and `isActive: true` lists what this calendar sends by itself. Rows with `receiverType: "contact"` go to the customer: name the channel and the moment, for example "the calendar emails Maya when it is booked". Take the rows whose `notificationType` fits the change: `booked`, `confirmation`, `reschedule` or `cancellation`. Show their `subject` and `body` if they are filled; if there is only a `templateId`, say that you have not seen the text.
- **Automations.** A new booking, a new time or a new status can also start workflows in GoHighLevel. You cannot see them from the appointment, so say it in one sentence.
- **Quiet change.** If the person wants no automation, send `toNotify: false`. The documentation says only that automations do not run then. Do not promise that the calendar's own messages stop too.

## Status

`new` is booked and not confirmed, `confirmed`, `showed` came, `noshow` did not come, `cancelled`, `invalid`. Show the plain words, not the codes. Do not set `completed` or `active`; what they do is not documented.

## What to send

What GoHighLevel does with a field you leave out is not documented. So read the appointment right before the change and compare all of it afterwards.

- **New time:** the new `startTime` and `endTime`, and `calendarId`, `title`, `assignedUserId` and `appointmentStatus` as you read them.
- **New status:** only `appointmentStatus`.
- Leave out `address`: sending it can turn the meeting place into a custom address. If the visit has a place or a video link, check that it is still there after the change.

Cancelling is a status, not a deletion: the appointment stays in the history. If they still want it deleted, go on with [more GoHighLevel tools](../skills/more-gohighlevel-tools/SKILL.md).

## Times

`startTime` and `endTime` are ISO dates with the offset of the location on that day, for example `2026-12-29T11:00:00-05:00`. Mind the change to summer time. The end is the start plus the visit length of the calendar, unless the person gives another one.

A time that is not in the free times is refused. Offer the nearest free ones. Only if the person says plainly that they want to book over it, name what is in the way and, after the yes, send `ignoreFreeSlotValidation: true`.

## Repeating visits

When `isRecurring` is true or there is a `masterEventId`, ask: only this visit or the whole series? The event ID changes one visit, `masterEventId` the series.

## Check

Read it back with `ghl_calendars_get_getappointment_3a2ddf89` and compare date, time and status with what was approved, and the title, team member and place with what was there before. Keep the old time in the chat. Going back is a new change with its own yes and does not take back a message that was sent.
