---
name: set-up-hvac-company
description: Set up a heating and cooling company in the CRM step by step, or check what is still missing, from company details, technicians, arrival windows and services to fields, pipelines, tags and automations. Use when an HVAC owner says set up my company, get me started, is my CRM ready, what is missing, or update our phone, service area, hours note or booking link.
---

# Set up the company

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing your setup are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

One round at a time. Something should work after the first one.

## Read what is there

`get_location_summary`, then calendars (`ghl_calendars_get_getcalendars_8039c35a`), fields (`ghl_locations_get_getcustomfields_60f91da9`, `model: "all"`), custom values (`ghl_locations_get_getcustomvalues_66c4104c`), tags (`ghl_locations_get_gettags_296aa530`), pipelines (`ghl_opportunities_get_getpipelines_5e945698`) and automations (`list_workflows`). Compare with [the setup](../../references/trade-setup.md) by meaning, not by exact name.

## Show

A short checklist: ready, to fill in, missing. Then only the next round, with **at most five questions in the whole answer**, all in one numbered list at the end. No question mark stands above that list: a value that looks like a sample, the account name and the safety line are things to check, written as statements. One thing per question: "what are your real name, phone and link?" is three.

1. **Company:** name, office phone, the email that gets office notices, service area, time zone, cancellation hours, what callers should do after hours.
2. **Visits:** technicians, working days, arrival windows, which services, their own prices or "price after a visit".
3. **Links:** booking, maintenance booking, reviews, and their own privacy and terms pages.
4. **Customers:** fields, pipelines and tags that are missing.
5. **Automations:** which are on, which are drafts, in which order to switch them on. Right under them always stand these two sentences: "A draft sends nothing; only you switch it on, in Automation, after a test to yourself. Texts in the United States need a registered number; until then use email."

## Change

After a yes, following [before any change](../../references/approval.md):

- A custom value that exists: `ghl_locations_put_updatecustomvalue_c0d1f56b` with `name` and `value`. A missing one: `ghl_locations_post_createcustomvalue_b8d9df49`. A new value shows at once in every message that uses it. Never guess a value.
- A missing field of text, number or date: `ghl_locations_post_createcustomfield_39b17a1a` with `name`, `dataType` and `model`. The type cannot be changed later. **A field with a list of choices is added by hand** in Settings, Custom Fields: the tool has no place for the choices. Give name and choices to copy.
- A missing tag: `ghl_locations_post_createtag_d47f9d4b`. A missing pipeline: `ghl_opportunities_post_createpipeline_09217198` with `stages` in order.
- Calendars, technicians' logins and opening hours are set in GoHighLevel, Settings. Give the exact values: two hours for a visit, a break after it, how late one may book. Do not create a calendar here.

Read each list again and tick off what you see there.

## Automations

You do not switch them on here. Say for each what it sends and when, and that the owner opens it in Automation, sends a test to themselves, and publishes it. First come its texts and helpers, both listed in [the setup](../../references/trade-setup.md). Order: visit confirmation, reminders, new request and missed visit first; estimates and reviews some days later; seasonal reminders and plan renewals last, after somebody looked at the list of customers.

Before a customer list is imported, seasonal reminders and renewals are off, or everybody gets a message at once.

Two things only the owner can do first: the business email in Settings, Business Profile, because without it notices to the office are skipped, and their own sending domain in Settings, Email Services, because without it emails often land in spam.

## Safety text

Check that the request form and the booking page carry the safety line from [safety](../../references/trade-safety.md). You cannot see them from here: give the text and tell the person to check both.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: ask the questions of round one and give a setup sheet to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
