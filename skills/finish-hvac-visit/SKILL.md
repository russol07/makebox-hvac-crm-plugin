---
name: finish-hvac-visit
description: Record what happened at a heating and cooling visit, such as done, nobody home or needs an estimate, update the system details and the next maintenance date, and name the next step. Use when an HVAC technician or owner says the job is done, the customer was not home, here are my notes from the visit, or close today's visits.
---

# Finish a visit

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so saving visit results is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Notes that mention gas, carbon monoxide or smoke: [safety](../../references/trade-safety.md) first.

## Find

The visit by customer (`ghl_contacts_post_searchcontacts_421bca85`, then `ghl_contacts_get_getappointmentsforcontact_57add2cd`) or by day, as in [calendars and times](../../references/calendar-times.md). Read it with `ghl_calendars_get_getappointment_3a2ddf89`, the contact with `ghl_contacts_get_getcontact_4470314e`, the fields as in [the setup](../../references/trade-setup.md), and the open job with `ghl_opportunities_get_searchopportunity_467c06fa` and `contactId`.

## Turn the note into facts

Take only what the note says:

- **Result:** done, nobody home, more work needed.
- **System:** type, fuel, age, brand and model, letter by letter. An unreadable number stays a question.
- **Maintenance:** only if a check was done, Last maintenance is the day of the visit. The next date comes from the owner's rule or the customer's plan. No rule: propose the next spring or fall and ask.
- **Next step:** estimate, second visit, invoice, or nothing.

A technician's finding goes into the note as their words. Do not add a cause or a recommendation.

## Show

A table with now and after: status of the visit, each field, stage of the job, note, task. Say what may start: a visit marked as came can send the review request, nobody home can send the missed visit message, a stage can start its own. One question for all of it.

## Do

After the yes, following [before any change](../../references/approval.md), one after another:

1. Status with `ghl_calendars_put_updateappointment_b570d3c9`, only `appointmentStatus`: `showed` or `noshow`.
2. Fields with `ghl_contacts_put_updatecontact_2a40756a`, only `customFields` with `id` and `fieldValue` of the approved ones. No tags in this call.
3. Note with `ghl_contacts_post_createnote_37aa274d`.
4. Stage with `ghl_opportunities_put_updateopportunity_0aaf7cd3`: `pipelineId` and `pipelineStageId`. Marking a job as won is a separate line in the table.
5. Task with `ghl_contacts_post_createtask_7a13d5a7` for the next step.

Read visit, contact and job again. One refused: name it, go on only if the others do not depend on it.

Several visits at once: one table for all, one yes, then one by one.

## Answer

What is saved and what is not, and one next step: write the estimate, make the invoice, or book the second visit.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give a clean visit report and the list of fields to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
