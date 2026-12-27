# Counting a week

The last full week, Monday to Sunday, in the location's time zone, next to the week before. Milliseconds as in [calendars and times](calendar-times.md). Write the dates in the answer.

| Number | How |
|---|---|
| New requests | `ghl_contacts_post_searchcontacts_421bca85` with `pageLimit: 0` and `filters: [{"field": "dateAdded", "operator": "range", "value": {"gte": start, "lte": end}}]`, dates with the offset. `total` is new contacts; an import can be among them |
| Waiting now | `total` of `ghl_conversations_get_searchconversations_4b1b2a69` with `lastMessageDirection: "inbound"`, `status: "all"`, `limit: 1`. This is today, not the week |
| Visits | appointments of every active calendar by status: came, nobody home, cancelled, not marked |
| Estimates | as in [reading estimates](reading-estimates.md), by the date they were made: sent, accepted, declined, and all that are open now with their sum |
| Jobs won | `ghl_opportunities_get_searchopportunity_467c06fa` with `status: "won"`, `limit: 100`, counted by `lastStatusChangeAt`; the sum of `monetaryValue`, and how many have no value |
| Checks due | contacts whose Next maintenance due lies in the next 30 days, as in the skill for maintenance |

- A total is `total` from the answer or every page counted. Only a part read: "120 of 340 read".
- **No data is not zero.** An unused calendar is 0; a refusal or a missing field is "no data", with the reason. One source refused: go on with the others.
- Estimates with options hold two totals for one job. Say so instead of adding them up as income.
- Accepted estimates and won jobs are not money received, and never added to each other.
- Under 20: counts only, no percentages, no trend from two weeks.
