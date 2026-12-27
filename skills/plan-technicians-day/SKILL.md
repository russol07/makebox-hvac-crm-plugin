---
name: plan-technicians-day
description: Show the visits of a day or week by technician with arrival windows, open windows and requests without a time, and write on the way or running late messages. Use when an HVAC owner or dispatcher asks for today's schedule, the board, who goes where, which technician is free, fit in one more job, a technician is sick, or tell the customer we are late.
---

# Plan the technicians' day

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your calendars and sending messages are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

**Danger first.** Any message, note or request that mentions gas, carbon monoxide, smoke or people feeling sick at home: [safety](../../references/trade-safety.md) before anything else.

## Read

1. Active calendars, time zone and dates, as in [calendars and times](../../references/calendar-times.md).
2. Visits with `ghl_calendars_get_getcalendarevents_820b182b` and blocked time with `ghl_calendars_get_getblockedslots_ef5f9fb9`, for each calendar.
3. Technicians' names with `ghl_users_get_getuser_e827a925`, once per ID.
4. Free windows only for what has to be placed: `ghl_calendars_get_getfreeslots_b6bc53e2`, with `userId`.
5. The address from the contact, `ghl_contacts_get_getcontact_4470314e`, only for the day being planned. Show street and town, no phone.

## Look for

- a visit without a technician, or not confirmed
- one technician in two places at one time
- an urgent request without a visit
- a visit without an address
- yesterday's visits that nobody marked

You cannot see traffic or driving time. Put visits in the same town or zip code next to each other as a suggestion and say what it is based on. No minutes.

## Answer

First line: how many visits, how many technicians, what needs a hand. Then the day in [the window](../../references/window.md) if this app can: a column per technician, and open requests to place. Otherwise a list by technician: window, customer, town, job, status.

A choice sent from the window is a wish. Check that each window is still free, show the changes as one list with their number, and go on as in [changing appointments](../../references/changing-appointments.md). Placing a request is a booking: use the skill for that.

**A technician is out:** list the visits, urgent ones first, propose for each another technician or another window from the free ones, and write the message to each customer. One yes for the shown list, then one by one with `ghl_calendars_put_updateappointment_b570d3c9`, each read back.

## Messages of the day

On the way, running late, new window: from [messages](../../references/trade-messages.md). Only when the person says that it is so; you do not know where a technician is. Show name, channel and text, wait for the yes as in [before any change](../../references/approval.md), then [send and check](../../references/send-and-check.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: make the same board from a pasted list.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
