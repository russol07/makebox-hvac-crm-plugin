---
name: account-and-setup
description: Answer questions about what this plugin needs to work, namely the MakeBox account, its plan and a CRM. Use when someone has no GoHighLevel or no CRM yet, asks how to start or connect a location, sends a token, wants to change, upgrade, pay or cancel their MakeBox plan or find MakeBox invoices, or asks how to add this or another MakeBox plugin to Claude, Claude Code, ChatGPT or Codex. Not for invoices, plans or subscriptions the person sells to customers.
---

# Account and setup

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so working in your CRM is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Answer only what they asked, briefly, in their language, with the exact place and its link. The person buys, changes or cancels a plan in the account, never you. Do not name amounts, discounts or free days from memory: the pages show the current ones.

The account is https://mcp.makebox.ai/account/.

## No GoHighLevel or no CRM yet

The plugin works inside a CRM location on GoHighLevel. Without one Claude can still plan, write texts and work with what they paste. Name both ways, a line or two each, without pushing one:

- **Their own GoHighLevel account.** They open it with HighLevel and pay HighLevel. Fits several businesses or an agency.
- **MakeBox CRM.** A ready CRM from MakeBox, built on HighLevel, paid to MakeBox. Not every plan has every part of GoHighLevel; the page shows which plugins work on which plan.

Always add two facts: the CRM and the MakeBox plan that connects it to Claude are two separate payments, and MakeBox may earn a commission if they open HighLevel through the link on that page.

Both side by side, no sign-in needed: https://makebox.ai/gohighlevel-plugins#new-crm. Afterwards they choose a MakeBox plan and connect the location. If they already use GoHighLevel, LeadConnector or a white-label version of it, no new CRM is needed.

## Connect a location

1. Sign in at https://mcp.makebox.ai/account/ and choose a plan. All steps can be read before paying; saving a location needs a plan.
2. In the GoHighLevel location: Settings → Business Profile shows the Location ID.
3. In the same location: Settings → Private Integrations → create one with the permissions listed in the account under Connect, and copy the token. If the menu is missing, their agency admin has to allow it.
4. Enter both in the account: https://mcp.makebox.ai/account/#connect?step=1. Never in this chat.
5. Sign in from the assistant, pick the location, press Continue.

If they send a token or password here: do not repeat it, not even a part of it, and do not use it. Say that it is now in this chat, ask them to replace it in GoHighLevel, and to enter the new one only in the account.

If they say it is connected, check with `get_workspace_status`, then `get_location_summary`, and tell them which location answers.

## Plan, card, invoices, cancelling

- **Change the plan:** Plans & billing, https://mcp.makebox.ai/account/#plans, then the button to upgrade or switch. It shows the exact amount before they confirm. Going from Location to Agency asks them to disconnect the location first and connect it again afterwards; their CRM data is not touched.
- **Card, MakeBox invoices, cancelling:** the same page, Manage subscription. It opens Stripe. A cancelled plan works until the end of the paid month, and nothing in the CRM is deleted.
- Only the owner or an admin of the workspace can do this. Colleagues are added under Home → Team.
- Removing a plugin does not cancel the plan. The CRM is a separate subscription: an own HighLevel account is managed at HighLevel; MakeBox CRM is managed at https://portal.makebox.ai/, and sales@makebox.ai cancels it on request.

## Add a plugin

- **Claude:** https://makebox.ai/gohighlevel-plugins → the plugin → Add to Claude. If it has no such button, it is not in the directory yet; its requests already work from here. Every MakeBox plugin for GoHighLevel uses the same account, location and plan, so another one costs nothing extra. Then sign in once: Customize → Connectors → makebox-ghl → Connect.
- **Codex:** the plugins are made for Claude, but the same connection works there. Settings → MCP servers → Add server, name `makebox-ghl`, type Streamable HTTP, address `https://mcp.makebox.ai/ghl/mcp`. Restart Codex and press Authenticate.
- **ChatGPT and other assistants:** the current steps are in the account under Connect, step 2: https://mcp.makebox.ai/account/#connect?step=2

## Not covered here

A refusal such as a missing plan, location or permission: [connection](../../references/connection.md). Work in the CRM: the other skills and [tools](../../references/tools.md). Anything else about their account: https://mcp.makebox.ai/account/support-ghl.html or sales@makebox.ai. Do not guess.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
