---
name: block-time-off
description: Block hours or days in a GoHighLevel calendar so nobody can book them, change a block or remove it, after approval. Use when someone says block, close or take off time, I am away, on vacation, holiday, sick, lunch break, or asks to open blocked time again.
---

# Block time off

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so blocking time is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find out

- **When.** Full dates and hours in the location's time zone. "Friday afternoon" is from noon to the end of the opening hours: say the hours you take. A whole day is 00:00 to 00:00 of the next day.
- **Where.** A block belongs to one calendar. Someone who works in several calendars needs one block in each. Read the calendars and their `teamMembers` as in [calendars and times](../../references/calendar-times.md) and name the ones you will block.
- **Only one person of a shared calendar is away.** That cannot be done from here: this block closes the calendar, not one person. Say so and who else works in it. Offer a calendar that has only this person in `teamMembers`, or let them enter their time off in GoHighLevel. Block the shared calendar only if it should be closed for everyone.

## Look at what is already there

For each of these calendars read the period:

- `ghl_calendars_get_getcalendarevents_820b182b`: visits that are not cancelled. **A block does not move or cancel them.** List them by name and time before you ask, and offer to move or cancel them as a separate step.
- `ghl_calendars_get_getblockedslots_ef5f9fb9`: the same time may already be blocked. Then say so and add nothing.

## Show and ask

Calendar, title, start and end with the time zone, number of blocks, visits inside. The title can be seen by the team, so suggest a neutral one such as "Not available" when the reason is private. One question: block this?

## Do

After the yes, following [before any change](../../references/approval.md), once per calendar and stretch:

- New: `ghl_calendars_post_createblockslot_74bf036a` with `locationId`, `calendarId`, `title`, `startTime` and `endTime` as ISO dates with the offset.
- Other hours: `ghl_calendars_put_updateblockslot_ebdeb4b7` with the ID of the block and the same fields. A block with an `assignedUserId` belongs to one person: do not change it here, it could become a block for the whole calendar. The person changes it in GoHighLevel.
- Open the time again: `ghl_calendars_delete_deleteevent_581c6bfe` with the ID of that block and an empty `body`. First make sure the ID comes from the list of blocks, not of visits. It removes the block for good; a new one can be made at any time.

Then read the blocks again and compare. Lunch or a day off every week is better set in the opening hours of the calendar in GoHighLevel; say so instead of making many blocks.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: list the blocks to enter by hand and write a message for customers whose visits are affected.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
