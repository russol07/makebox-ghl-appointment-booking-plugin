# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_calendars_get_getcalendars_8039c35a`**: list calendars with their ID, active state, visit length and team members

- `groupId`

**`ghl_calendars_get_getcalendarevents_820b182b`**: read appointments in a period; times are milliseconds as text, and one of `calendarId`, `userId` or `groupId` is needed

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getblockedslots_ef5f9fb9`**: read blocked time in a period; same fields as for appointments

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getfreeslots_b6bc53e2`**: read free start times of one calendar, at most 31 days; dates are milliseconds as numbers

- `calendarId*`
- `startDate*` number
- `endDate*` number
- `timezone`
- `userId`
- `duration` number

**`ghl_calendars_get_getappointment_3a2ddf89`**: read one appointment, before and after a change

- `eventId*`

**`ghl_calendars_get_getnotifications_4ed30264`**: see which messages a calendar sends to the customer by itself, with their text

- `calendarId*`
- `isActive` boolean
- `limit` number

**`ghl_contacts_post_searchcontacts_421bca85`**: find a contact by name, email or phone; in `body` send `query`, `page` and `pageLimit`

- `body*` object

**`ghl_contacts_get_getcontact_4470314e`**: check phone, email, time zone and do-not-disturb of one contact

- `contactId*`

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: see all appointments of one contact

- `contactId*`

**`ghl_conversations_get_searchconversations_4b1b2a69`**: see the last message of one contact

- `contactId`
- `limit` number

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read the last messages of one thread

- `conversationId*`
- `limit` number

**`ghl_users_get_getuser_e827a925`**: turn a user ID from a calendar or a visit into a team member's name

- `userId*`

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_calendars_post_createappointment_fe6debca`**: book one appointment

- In `body`: `title`, `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `description`, `address`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId*`, `locationId*`, `contactId*`, `startTime*`, `endTime`

**`ghl_calendars_put_updateappointment_b570d3c9`**: move one appointment or change its status

- `eventId*`
- In `body`: `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId`, `startTime`, `endTime`
- Send only what [changing appointments](changing-appointments.md) lists. Never send `address`, `meetingLocationType`, `meetingLocationId`, `overrideLocationConfig`, `rrule` or `ignoreDateRange`: they can change the meeting place or the series, or skip a check.

**`ghl_contacts_post_createcontact_a82b38f4`**: add a new customer who is not in the CRM yet

- In `body`: `firstName`, `lastName`, `email`, `locationId*`, `phone`

**`ghl_conversations_post_sendanewmessage_87590caf`**: send one approved SMS or email about a visit

- In `body`: `type*` SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat|InternalComment, `contactId*`, `appointmentId`, `html`, `message`, `subject`, `status*` delivered|failed|pending|read

**`ghl_calendars_post_createblockslot_74bf036a`**: block time in one calendar

- In `body`: `title`, `calendarId*`, `locationId*`, `startTime`, `endTime`

**`ghl_calendars_put_updateblockslot_ebdeb4b7`**: change the hours of one block

- `eventId*`
- In `body`: `title`, `calendarId*`, `locationId*`, `startTime`, `endTime`
- Never send `assignedUserId`. A block of one person is not changed from here.

**`ghl_calendars_delete_deleteevent_581c6bfe`**: remove one block; these steps cancel visits, they do not delete them; send an empty `body`

- `eventId*`
- `body*` object
