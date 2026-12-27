---
name: follow-up-hvac-estimates
description: Find heating and cooling estimates without an answer, say which to call about first, and write a short fitting message for each, sent only after approval. Use when an HVAC company asks about open or unanswered estimates or quotes, who has not decided, what is still out there, chase the estimates, or which were accepted but not booked.
---

# Follow up on estimates

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your estimates and sending messages are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

**Danger first.** Any message, note or request that mentions gas, carbon monoxide, smoke or people feeling sick at home: [safety](../../references/trade-safety.md) before anything else.

## Read

1. Estimates of the last 90 days as in [reading estimates](../../references/reading-estimates.md), or the period they name.
2. For those that are sent or viewed: the last messages with `ghl_conversations_get_searchconversations_4b1b2a69` (`contactId`) and `ghl_conversations_get_getmessagesbyconversationid_e1747e1b`, 10 customers at most in one round.
3. The contact with `ghl_contacts_get_getcontact_4470314e` for do-not-disturb and tags.

Two open estimates for one customer are often options for one job, repair or replacement. Treat them as one job and write one message. Do not add the two totals.

## Sort

1. **Accepted, nothing booked:** check with `ghl_contacts_get_getappointmentsforcontact_57add2cd`. These come first.
2. **The customer asked something** and waits for you.
3. **No heat or no cooling** is behind it: a call today is better than a message.
4. **Runs out within seven days.**
5. **Viewed or sent, no answer,** oldest first.
6. **Drafts** that nobody sent.

Leave out who said no, who asked to stop, who already got three messages about it without an answer, and who heard from you in the last two days. Name them with the reason.

## Answer

The first sentence names whom to contact first, and an accepted estimate without a date goes before every open one. Then how many are open and for how much, one currency at a time. Then the groups: customer, job, total, sent on, last contact. Then the messages, from [messages](../../references/trade-messages.md), each about their own job and with one question.

No discount, no financing, no "prices go up", no fear about an old system. "Valid until" is a fact and may be named. If the customer wrote that it is too expensive, show that to the owner and ask what they can offer.

## Send

After the yes, following [before any change](../../references/approval.md) and [send and check](../../references/send-and-check.md). For a call instead: `ghl_contacts_post_createtask_7a13d5a7` with the job in the title. If an estimate automation is running for them, the customer can get two messages: look with `list_workflows` for a published one and say so before you ask.

Do not work out why somebody declined. Say what they wrote, or "no reason given".

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: sort a pasted list the same way and write the messages ready to copy.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
