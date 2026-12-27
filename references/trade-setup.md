# The setup these skills expect

MakeBox CRM with the HVAC template has these names. Another GoHighLevel location can have its own. **Use what is there.** Match by meaning, show the match once, and do not add a second field, tag or pipeline for the same thing. Nothing here is needed to answer from pasted text.

**Calendars:** Service visit, Maintenance visit, Estimate visit (each two hours, which is the arrival window, with a break after it), Installation day (whole day, not open for online booking).

**Contact fields:** Property type, System type, Fuel, System age (years), Brand and model, Last maintenance, Next maintenance due, Maintenance plan, Plan renewal date, Visit notes, Preferred contact, How did you find us.

**Deal fields:** Job type, Priority, Problem in customer's words.

**Custom values:** Company name, Office phone, After hours note, Booking link, Maintenance booking link, Review link, Service area, Cancellation hours, Visit fee note, License number, Owner first name.

**Pipelines:**

- Service jobs: New request, Contacted, Visit booked, Work done, Invoice sent
- Estimates: Estimate visit booked, Estimate to write, Estimate sent, Approved, Installation booked
- Maintenance: Due, Reminder sent, Booked, Done

Won, lost and abandoned are statuses of a deal, not stages.

**Tags:** hvac-new, hvac-customer, hvac-urgent, hvac-maintenance-due, hvac-no-show, hvac-review-asked, hvac-no-marketing.

**Automations, all switched off at first:** Visit confirmation, Visit reminders, New request, Missed call text back, Estimate follow-up, Review request, Seasonal maintenance reminder, Maintenance plan renewal, Missed visit.

## Reading a field

`ghl_locations_get_getcustomfields_60f91da9` with `model: "all"` gives the ID, name and type of each field. A contact carries `customFields` as pairs of `id` and `value`; match them by ID. An empty field is "not recorded", not "none".

## Not stored anywhere

Door, gate and alarm codes, places of keys, card numbers, health of people in the home. If a customer sends one, do not copy it into a field, a note or a summary.
