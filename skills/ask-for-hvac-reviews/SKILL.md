---
name: ask-for-hvac-reviews
description: Ask every heating and cooling customer with a finished visit for an honest review, once, and write calm replies to reviews they paste. Use when an HVAC company says ask for reviews, get more Google reviews, who can we ask, text them the review link, or how do I answer this bad review.
---

# Ask for reviews

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading finished visits and sending review requests are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Who

1. Visits with the status came, in the last 14 days or the period they name, as in [calendars and times](../../references/calendar-times.md).
2. The contact with `ghl_contacts_get_getcontact_4470314e`: do-not-disturb, tags. Leave out `hvac-review-asked` and `hvac-no-marketing`.
3. The review link from `ghl_locations_get_getcustomvalues_66c4104c`. Empty: ask for it, never build one.
4. An open problem: read the last messages with `ghl_conversations_get_searchconversations_4b1b2a69` and `contactId`. If the customer waits for help, help comes first; ask them later like everybody else.

**Ask everybody who may be written to, not only the happy ones,** and give nothing for a review: no discount, gift or prize draw. Google does not allow choosing only happy customers or paying for reviews. If the person asked for either, the answer opens with that, see below. Never write a review for a customer.

## Show

**Only happy customers, a discount or a gift was asked for? Then the first line of the answer is:** "Google does not allow asking only happy customers or giving anything for a review, so this asks everyone, with no reward." This line comes before the count, the table and "nothing has been sent". Dropping the discount without a word is not enough: the owner would add it by hand.

Then: how many visits, how many to ask, who is left out and why. The text from [messages](../../references/trade-messages.md), the channel, the link, and the tag for those who were asked. If the review automation is published (`list_workflows`), these people may be asked already: say so.

## Send

After the yes, following [before any change](../../references/approval.md) and [send and check](../../references/send-and-check.md). Then the tag `hvac-review-asked` with `ghl_contacts_post_addtags_da5c7870` for those it was sent to, if the preview named it.

## Reply to a review

Two to four sentences: thank them, name what they wrote, say what happens next, give the office phone. For a bad one: no excuse, no argument, no details about their home, system or bill, no offer in exchange for changing it. If it mentions gas, carbon monoxide or smoke, tell the owner to phone the customer today and read [safety](../../references/trade-safety.md).

Give the reply to copy. It is posted by the owner where the review stands.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the request and the reply from what was pasted.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
