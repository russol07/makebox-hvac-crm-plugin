---
name: write-hvac-estimate
description: Write a heating and cooling estimate from a technician's notes, with the company's own prices and, if wanted, repair and replacement as separate options, save it as a draft and send it after approval. Use when an HVAC company says estimate, quote, bid or price for an AC, furnace, heat pump, mini-split, duct or repair job, change the estimate or send it, also when they paste notes and ask for a price.
---

# Write an HVAC estimate

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your price list and saving or sending estimates are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Notes that mention gas, carbon monoxide or smoke: [safety](../../references/trade-safety.md) first.

## Prepare

1. Lines, prices, dates and customer as in [writing an estimate](../../references/writing-estimates.md). A price comes from the person or from their products, nowhere else.
2. What the trade needs and what must stay a gap: [the trade](../../references/trade-facts.md), under Estimates. Model, size, warranty, rebate and stock are never filled in by you.
3. Options are separate estimates, "Option A: repair" and "Option B: replacement", because the customer can accept only a whole one. Say so. One option only: one estimate.

Begin with what is known; mark the rest "price needed" and ask in one short list.

## Show

As the customer will read it: company, customer, job address, each line with quantity, price and sum, what is not included, total, tax note, valid until. For options a small comparison above: what each includes and its total. Do not recommend one unless the technician's note does; then quote it.

## Save

A missing price stops this step. The estimate also needs the customer's name, email and phone: if one is missing, ask, never make one up. After a yes, following [before any change](../../references/approval.md), `ghl_invoices_post_createnewestimate_5dc8f3cb` once per estimate with the approved lines, `liveMode: true`, `discount` with `value: 0` if there is none, `frequencySettings` with `enabled: false` and an empty `schedule`. Leave out `sendEstimateDetails` and `autoInvoice`. Read it back as in [reading estimates](../../references/reading-estimates.md) and compare customer, lines and total.

**Change:** accepted or invoiced ones stay as they are; write a new one. Else show now and after, then `ghl_invoices_put_updateestimate_7b339f6d` with every value you read. Never send `sendEstimateDetails`.

## Send, a step of its own

1. Read it again. Stop at a line without a price, a date that is over, or a status that is already accepted or declined.
2. Check the customer with `ghl_contacts_get_getcontact_4470314e`: email or phone, do-not-disturb.
3. Show recipient with the end of the email or phone, lines, total, valid until, channel. Ask which total GoHighLevel shows for it and wait. Only if it is the same, ask: send it?
4. After that yes `ghl_invoices_post_sendestimate_d8d63a3f` with `action` `email`, `sms` or `sms_and_email`, `liveMode: true` and `userId`: `assignedTo` of the contact, or `ghl_users_get_searchusers_d32a172a` with the `companyId` from `ghl_locations_get_getsubaccountformerlylocation_6999e859`.
5. Read the status. Sent cannot be taken back. Unclear: do not send again.

Two options go out one after another, both named in the same question.

**Stage:** if the customer has a job in the Estimates pipeline (`ghl_opportunities_get_searchopportunity_467c06fa` with `contactId`), offer in the same question to move it to Estimate sent with `ghl_opportunities_put_updateopportunity_0aaf7cd3`, and say that this can start follow-up emails. Without it the follow-up automation does not begin.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give the estimate as a clean table, ready to copy, in the customer's language.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
