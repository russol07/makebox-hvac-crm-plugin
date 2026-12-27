# The setup these skills expect

MakeBox CRM with the HVAC template has these names. Another GoHighLevel location can have its own. **Use what is there.** Match by meaning, show the match once, and do not add a second field, tag or pipeline for the same thing. Nothing here is needed to answer from pasted text.

**Calendars:** Service visit, Maintenance visit, Estimate visit (each two hours, which is the arrival window, with a break after it), Installation day (whole day). The first three are in one group, "Book a visit", with one booking page; Installation day is not in it, people from the office book it. The calendars are **active from the first day**: hours, technicians and windows come before the booking link is shared.

**Contact fields:** Property type, System type, Fuel, System age (years), Brand and model, Last maintenance, Next maintenance due, Maintenance plan, Plan renewal date, Visit notes, Preferred contact, How did you find us, When do you need us, What is going on, Offers and news.

**Deal fields:** Job type, Priority, Problem in customer's words.

**Custom values:** Company name, Office phone, After hours note, Booking link, Maintenance booking link, Review link, Service area, Cancellation hours, Visit fee note, License number, Owner first name, Privacy link, Terms link. They arrive empty. An empty one is a question to the owner, never a text you make up.

- **Booking link:** every location has its own. The owner copies it in Calendars, at the group "Book a visit"; Maintenance booking link is the page of the calendar "Maintenance visit". Never build it from the company name and never take it from another location. The owner opens it once before it is saved.
- **Privacy link and Terms link:** the company's own pages, shown under the request form. If there are none, say that they are needed before customers get the form, and that you do not write legal texts.

**Pipelines:**

- Service jobs: New request, Contacted, Visit booked, Work done, Invoice sent
- Estimates: Estimate visit booked, Estimate to write, Estimate sent, Approved, Installation booked
- Maintenance: Due, Reminder sent, Booked, Done

Won, lost and abandoned are statuses of a deal, not stages.

**Tags:** hvac-new, hvac-customer, hvac-urgent, hvac-maintenance-due, hvac-no-show, hvac-review-asked, hvac-no-marketing. `hvac-booked` is set and removed by the automations while a visit is ahead: do not change it by hand.

**Request form:** "Request service". Two separate boxes: messages about the request and visits, and "Offers and news". Who leaves the second one empty gets `hvac-no-marketing` from the automation New request: no review requests, seasonal reminders or offers. Messages about their own visit still go out.

## Automations

All arrive switched off, in the folder "HVAC by MakeBox". **Before one is switched on, the texts it uses must be filled in.** An empty one leaves a hole in the message:

| Automation | Needs |
|---|---|
| 1. Visit confirmation | Company name, Office phone, Cancellation hours |
| 2. Visit reminder | Company name, Office phone |
| 3. New request | Company name, Office phone, Booking link, After hours note |
| 4. Missed call text back | Company name, Booking link, and a registered number |
| 5. Estimate follow-up | Company name, Office phone |
| 6. After the visit: review request | Company name, Office phone, Review link |
| 7. Seasonal maintenance reminder | Company name, Office phone, Maintenance booking link |
| 8. Maintenance plan renewal | Company name, Office phone |
| 9. Missed visit | Company name, Office phone, Booking link |

New request, Estimate follow-up, Maintenance plan renewal and Missed visit also write to the office, at the email in Settings, Business Profile, and add a task. If that email is empty, the notice is skipped. A task for a customer without an assigned person may be skipped too. Until the company's own sending domain is connected (Settings, Email Services), emails can land in spam: the owner looks there after the first test.

Three helpers come with them, also switched off. They send nothing, and the others need them:

| Helper | What it does | Switch on together with |
|---|---|---|
| Helper A: Visit booked | Marks that a visit is ahead, stops the wait in New request and the seasonal reminders | 1, 2, 3, 7 |
| Helper B: Visit cancelled | Stops the reminder and takes the mark off | 1, 2 |
| Helper C: Visit finished | Takes the mark off and moves the job: Work done, Done, or Estimate to write | 1, 6 |

What to know before switching on: the reminder goes out one day before the visit, at the hour of the visit. A customer with two visits ahead who cancels or finishes one also loses the mark, and by cancelling the reminder for the other: look at such customers by hand. Estimate follow-up starts when a deal is moved to Estimate sent; nobody moves it there but a person or you after a yes.

## Reading a field

`ghl_locations_get_getcustomfields_60f91da9` with `model: "all"` gives the ID, name and type of each field. A contact carries `customFields` as pairs of `id` and `value`; match them by ID. An empty field is "not recorded", not "none".

## Not stored anywhere

Door, gate and alarm codes, places of keys, card numbers, health of people in the home. If a customer sends one, do not copy it into a field, a note or a summary.
