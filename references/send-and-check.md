# Send and check

After the yes, as in [before any change](approval.md). For each person call `ghl_conversations_post_sendanewmessage_87590caf` once with a `body`:

- SMS: `type: "SMS"`, `contactId`, `message`, `status: "pending"`.
- Email: `type: "Email"`, `contactId`, `subject`, `html`, `status: "pending"`. To continue a thread add `replyMessageId` or `threadId` from it.
- Instagram, Facebook, WhatsApp or live chat: only in a thread that already uses that channel, with `type` `IG`, `FB`, `WhatsApp` or `Live_Chat`. These channels limit how long after the lead's last message you may write; if HighLevel declines, say so and offer SMS or email.
- Later: add `scheduledTimestamp`, UTC time in seconds, worked out as below. Say the time in the location's time zone.

## Time as a number

Day number × 86400, plus the local time in seconds, plus 3600 for each hour the location is behind UTC on that date (minus if ahead). Day number of 1 January: 2026 is 20454, 2027 is 20819, 2028 is 21184; add the days since then. For a field in milliseconds, such as `startAfterDate`, multiply the result by 1000. Never schedule in the past.

## After sending

The answer has `messageId`, and sometimes a delivery status. `messageId` means accepted, not delivered. After the last message read each thread once with `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` and report by status:

- `delivered`, `read`, `opened`, `clicked`: arrived.
- `sent`, `pending`: on its way. Say that it is not confirmed yet.
- `scheduled`: waiting for its time. A message for later has to have this status. If it is `sent` or `delivered` instead, it went out at once: tell the person immediately.
- `failed`, `undelivered`: did not arrive; give the `error` text.
- `opt_out`: the person has opted out. Say so and do not write to them again on this channel.

Never send again because a status is unclear. A second message to a real person cannot be taken back.
