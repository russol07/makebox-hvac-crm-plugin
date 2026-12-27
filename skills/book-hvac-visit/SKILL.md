---
name: book-hvac-visit
description: Book, move or cancel a heating and cooling visit in the right calendar with an arrival window, technician and address, after approval. Use when an HVAC company says book, schedule, send a technician, move, reschedule or cancel a service call, AC repair, tune-up, maintenance, estimate visit or installation for a named customer.
---

# Book or move a visit

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing your calendar are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

A sign of danger in the request: [safety](../../references/trade-safety.md) first, no booking instead of 911.

## Find out

- **Customer:** `ghl_contacts_post_searchcontacts_421bca85` with `query`. Several fit: show the last digits of the phone and ask. Then `ghl_contacts_get_getcontact_4470314e` for the address. Is this the address of the job? A rental or a business often has another one.
- **Kind of visit and calendar:** [the trade](../../references/trade-facts.md) and [calendars and times](../../references/calendar-times.md).
- **Window:** `ghl_calendars_get_getfreeslots_b6bc53e2` for that day, with `userId` if a technician was named. Offer up to three, as "Tuesday, 12 January, between 8 and 10 am". Not free: say so and offer the nearest. Never squeeze it in silently.
- **Already booked?** `ghl_contacts_get_getappointmentsforcontact_57add2cd`.

An installation needs an accepted estimate and a team. If you do not see one, ask.

## Show

Customer, job address, problem in their words, calendar, day, arrival window with the time zone, technician, and what the calendar sends by itself, as in [changing appointments](../../references/changing-appointments.md). Say that automations may start. For a move: now and after. One question.

## Do

After the yes, following [before any change](../../references/approval.md):

- **New:** `ghl_calendars_post_createappointment_fe6debca` with `locationId`, `calendarId`, `contactId`, `startTime`, `endTime` and `title` such as "No cooling, central AC". `assignedUserId` only if a technician was chosen. The start and end are the window. Put the problem, parking and pets in `description`; no codes, no health details.
- **Move or cancel:** `ghl_calendars_put_updateappointment_b570d3c9`, exactly as in [changing appointments](../../references/changing-appointments.md). Cancelling is a status; ask once whether to offer another day.
- **Address missing in the contact:** `ghl_contacts_put_updatecontact_2a40756a` with only the address fields, shown and approved with the visit.

Read the visit back with `ghl_calendars_get_getappointment_3a2ddf89`. An unclear answer: read the customer's appointments before anything else, never book twice.

**Stage:** if the customer has an open job (`ghl_opportunities_get_searchopportunity_467c06fa` with `contactId`), put the move into the same preview: Visit booked, Estimate visit booked, Booked for maintenance, or Installation booked, as in [the setup](../../references/trade-setup.md). After the yes: `ghl_opportunities_put_updateopportunity_0aaf7cd3`.

Work longer than the window: tell the person that the technician's next hours should be blocked in the calendar, and leave the visit's length as it is.

## Answer

Who, where, when "between … and …", technician, status. Then a confirmation ready to send from [messages](../../references/trade-messages.md), if the calendar sends none.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the visit as a card to enter by hand and the message to the customer. Do not say that it is booked.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
