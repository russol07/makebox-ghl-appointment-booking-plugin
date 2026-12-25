# Calendars and times

## Which calendar

`get_location_summary` gives the time zone. Then `ghl_calendars_get_getcalendars_8039c35a` once per conversation: use calendars with `isActive: true`. Each has a name, an `id`, the visit length (`slotDuration` with `slotDurationUnit`) and `teamMembers`. That list has only user IDs: when it matters who a visit belongs to, `ghl_users_get_getuser_e827a925` gives the name, once per ID.

- Booking or free times: the calendar the person named. Only one active: use it and say its name. Several fit: ask which one.
- Schedule: every active calendar, one or two calls at a time. More than ten: ask which ones.

## Dates in the calls

Calendar reads take milliseconds since 1970, UTC. Do not guess them. Work them out from the day number:

| First day of | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026 | 20454 | 20485 | 20513 | 20544 | 20574 | 20605 | 20635 | 20666 | 20697 | 20727 | 20758 | 20788 |
| 2027 | 20819 | 20850 | 20878 | 20909 | 20939 | 20970 | 21000 | 21031 | 21062 | 21092 | 21123 | 21153 |
| 2028 | 21184 | 21215 | 21244 | 21275 | 21305 | 21336 | 21366 | 21397 | 21428 | 21458 | 21489 | 21519 |

1. Day number = the first day of the month + the day − 1. For 29 December 2026: 20788 + 28 = 20816.
2. Day number × 86400000 is midnight UTC: 1798502400000.
3. Midnight at the location: add 3600000 for each hour the zone is behind UTC, take it off for each hour ahead. Use the offset of that day, and work out the start and the end separately: summer time can begin or end between them.

Then check: the dates in the answer have to be the days you asked for. If they are not, correct the sum and read once more.

## Appointments

`ghl_calendars_get_getcalendarevents_820b182b` with `calendarId`, `startTime` and `endTime` as text. Skip rows with `deleted: true`. `cancelled`, `noshow` and `invalid` do not take up time; show them apart. Any other status, such as `completed` or `active`: show it on its own line and do not count it as came or missed until the person says what it means. Blocked time comes from `ghl_calendars_get_getblockedslots_ef5f9fb9` with the same fields.

The title often holds the customer's name. When it does not, read the contact once.

## Free times

`ghl_calendars_get_getfreeslots_b6bc53e2` with `calendarId`, `startDate` and `endDate` as numbers, at most 31 days apart, and `timezone` of the location. Without `userId` the list is for the whole calendar: a time can be free for one team member and taken for another. When the visit belongs to one of them, add their `userId`. The answer has one key per date with `slots`, a list of start times. `traceId` is not a date. Only `traceId` in the answer means that there is no free time in this period.

Offer only times from this list. Never work out a free time from gaps between appointments: the calendar also has opening hours, breaks and a notice period.

Show times the way the person does, always in the location's time zone, with the weekday and the date. If the customer's `timezone` is another one, add their time too.
