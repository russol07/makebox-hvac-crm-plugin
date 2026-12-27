---
name: plan-hvac-maintenance
description: Find customers due for a spring cooling check or fall heating check, spread them over free weeks, invite them after approval, and keep track of yearly maintenance plans and renewals. Use when an HVAC company asks about tune-ups, seasonal maintenance, slow season, filling the calendar, who has not been serviced, service agreements, memberships or plan renewals.
---

# Plan seasonal maintenance

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your customers and sending invitations are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

**Danger first.** Any message, note or request that mentions gas, carbon monoxide, smoke or people feeling sick at home: [safety](../../references/trade-safety.md) before anything else.

## Who is due

1. Fields as in [the setup](../../references/trade-setup.md): Next maintenance due, Last maintenance, Maintenance plan, Plan renewal date.
2. `ghl_contacts_post_searchcontacts_421bca85` with `filters: [{"field": "customFields.<field id>", "operator": "range", "value": {"gte": "<first day>", "lte": "<last day>"}}]` and `pageLimit: 100`. If this filter is refused, use `"operator": "exists"`, read the pages and pick the dates yourself. Say how many you read out of how many.
3. Nobody has a date: say so. Offer to look at past visits in the maintenance calendar, as in [calendars and times](../../references/calendar-times.md), and to fill in dates with the skill for finishing visits. Do not invent dates.

Leave out who has a coming maintenance visit (`ghl_contacts_get_getappointmentsforcontact_57add2cd`), do-not-disturb, `hvac-no-marketing`, and who was invited in the last 14 days. Name the number for each reason.

## How many to invite

Count free windows per technician in the weeks they want to fill: call the free times once for each `userId` of the maintenance calendar and add them up. One call for the whole calendar counts a time once, even when three technicians are free. Invite in groups, never more people than there are free windows, plan members first, then the longest without a check. Season and months: [the trade](../../references/trade-facts.md).

## Show

A plan by week: how many are due, how many windows are free, whom to invite. Then one text for each group from [messages](../../references/trade-messages.md), with a real window or the maintenance booking link. No warning that a system will fail, no promised savings, no price the owner did not give.

A mailing to more than 50 people is an email campaign: prepare the list and the text and go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md), saved as a draft first.

If the seasonal reminder automation is published (`list_workflows`), it may invite the same people. Say so before you ask.

## Send

After the yes, following [before any change](../../references/approval.md) and [send and check](../../references/send-and-check.md), first 10, then a look at the result. Tag the invited ones with `ghl_contacts_post_addtags_da5c7870` and `hvac-maintenance-due` only if that was in the preview; a tag can start an automation.

## Maintenance plans

List members, plan, renewal date and whether this season's check is done or booked. First those who paid for a check and have none.

Renewal within 30 days: a task for the owner with `ghl_contacts_post_createtask_7a13d5a7`, and a friendly notice as text. Price, terms, automatic renewal and cancelling come from the company's own agreement; quote it or ask. You do not charge, renew or cancel a plan, and you give no legal advice about it.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: make the plan from a pasted customer list and write the texts.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
