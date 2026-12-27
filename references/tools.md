# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`get_location_summary`**: name, ID and time zone of the connected location

- No fields.

**`get_workspace_status`**: check once whether the connection works

- No fields.

**`ghl_calendars_get_getappointment_3a2ddf89`**: read one appointment, before and after a change

- `eventId*`

**`ghl_calendars_get_getblockedslots_ef5f9fb9`**: read blocked time in a period; same fields as for appointments

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getcalendarevents_820b182b`**: read appointments in a period; times are milliseconds as text, and one of `calendarId`, `userId` or `groupId` is needed

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getcalendars_8039c35a`**: list calendars with their ID, active state, visit length and team members

- `groupId`

**`ghl_calendars_get_getfreeslots_b6bc53e2`**: read free start times of one calendar, at most 31 days; dates are milliseconds as numbers

- `calendarId*`
- `startDate*` number
- `endDate*` number
- `timezone`
- `userId`
- `duration` number

**`ghl_calendars_get_getnotifications_4ed30264`**: see which messages a calendar sends to the customer by itself, with their text

- `calendarId*`
- `isActive` boolean
- `limit` number

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: see past and coming appointments of the contact

- `contactId*`

**`ghl_contacts_get_getcontact_4470314e`**: read one contact with its fields and tags

- `contactId*`

**`ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`**: find a contact by exact email or phone

- `email`
- `phone`
- `limit` integer

**`ghl_contacts_post_searchcontacts_421bca85`**: find customers by name, phone or email, or by a field; in `body` send `locationId`, `page`, `pageLimit` and `query` or `filters`

- `body*` object

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read the last messages of one thread

- `conversationId*`
- `limit` number

**`ghl_conversations_get_searchconversations_4b1b2a69`**: find who waits for an answer, or the last message of one customer

- `contactId`
- `query`
- `sort` asc|desc
- `startAfterDate`
- `limit` number
- `lastMessageDirection` inbound|outbound
- `status` all|read|unread|starred|recents
- `sortBy` last_manual_message_date|last_message_date|score_profile

**`ghl_invoices_get_getinvoicesettings_5cce1b91`**: read the usual estimate title, terms, days until it expires and business details

- `altId*`
- `altType*` location

**`ghl_invoices_get_listestimates_55b9e215`**: list estimates by status, date, customer or name; also the way to read one estimate back

- `altId*`
- `altType*` location
- `startAt`
- `endAt`
- `search`
- `status` all|draft|sent|accepted|declined|invoiced|viewed
- `contactId`
- `limit*`
- `offset*`

**`ghl_locations_get_getcustomfields_60f91da9`**: list the custom fields of contacts and deals; `model: "all"` gives both

- `model` contact|opportunity|all

**`ghl_locations_get_getcustomvalues_66c4104c`**: list the custom values with what they hold now

- No fields.

**`ghl_locations_get_getsubaccountformerlylocation_6999e859`**: read the business name, address and company ID of this location

- No fields.

**`ghl_locations_get_gettags_296aa530`**: list the tags of this location

- No fields.

**`ghl_opportunities_get_getpipelines_5e945698`**: list pipelines with their stages and stage IDs

- No fields.

**`ghl_opportunities_get_searchopportunity_467c06fa`**: list jobs by pipeline, stage, status or customer

- `status` open|won|lost|abandoned|all
- `page` number
- `limit` number
- `pipelineId`
- `pipelineStageId`
- `contactId`

**`ghl_products_get_listpricesforaproduct_47169f15`**: read the prices of one product

- `productId*`
- `limit` number

**`ghl_products_get_listproducts_a475b141`**: find a product or service by name

- `limit` number
- `offset` number
- `search`

**`ghl_users_get_getuser_e827a925`**: turn a user ID from a calendar or a visit into a team member's name

- `userId*`

**`ghl_users_get_searchusers_d32a172a`**: find the team member it is sent from

- `companyId*`
- `query`
- `limit`

**`list_workflows`**: list the workflows of this location

- No fields.

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_calendars_post_createappointment_fe6debca`**: book one visit

- In `body`: `title`, `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `description`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId*`, `locationId*`, `contactId*`, `startTime*`, `endTime`

**`ghl_calendars_put_updateappointment_b570d3c9`**: move one appointment or change its status

- `eventId*`
- In `body`: `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId`, `startTime`, `endTime`
- Send only what [changing appointments](changing-appointments.md) lists. Never send `address`, `meetingLocationType`, `meetingLocationId`, `overrideLocationConfig`, `rrule` or `ignoreDateRange`: they can change the meeting place or the series, or skip a check.

**`ghl_contacts_post_addtags_da5c7870`**: add one approved tag to one customer

- `contactId*`
- In `body`: `tags*` [string]

**`ghl_contacts_post_createcontact_a82b38f4`**: add a new customer

- In `body`: `firstName`, `lastName`, `email`, `locationId*`, `phone`, `address1`, `city`, `state`, `postalCode`

**`ghl_contacts_post_createnote_37aa274d`**: add the visit note to one customer

- `contactId*`
- In `body`: `userId`, `body*`, `title`, `color`, `pinned` boolean

**`ghl_contacts_post_createtask_7a13d5a7`**: add the next step as a task on the contact

- `contactId*`
- In `body`: `title*`, `body`, `dueDate*`, `completed*` boolean, `assignedTo`

**`ghl_contacts_put_updatecontact_2a40756a`**: save the job address or the system details of one customer

- `contactId*`
- In `body`: `address1`, `city`, `state`, `postalCode`, `customFields` [{id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value}]
- Never send `tags` or the do-not-disturb fields here: they replace what is there. Leave out every other field that was not approved, with one exception: with `additionalEmails` always send the current main `email`, and with `additionalPhones` the current main `phone`. Compare the whole record afterwards.

**`ghl_conversations_post_sendanewmessage_87590caf`**: send or schedule one message to one contact

- In `body`: `type*` SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat|InternalComment, `contactId*`, `html`, `message`, `subject`, `replyMessageId`, `threadId`, `scheduledTimestamp` number, `emailReplyMode` reply|reply_all, `status*` delivered|failed|pending|read

**`ghl_invoices_post_createnewestimate_5dc8f3cb`**: create a draft estimate; nothing goes out yet

- In `body`: `altId*`, `altType*`, `name*`, `businessDetails*` {logoUrl, name, phoneNo, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, website, customValues:[string]}, `currency*`, `items*` [{name*, description, productId, priceId, currency*, amount*:number, qty*:number, taxes:[{_id*, name*, rate*:number, calculation, description, taxId}], automaticTaxCategoryId, isSetupFeeItem:boolean, type:one_time|recurring, taxInclusive:boolean, attachments:[string]}], `liveMode` boolean, `discount*` {value:number, type:percentage|fixed, validOnProductIds:[string]}, `termsNotes`, `title`, `contactDetails*` {id*, name*, phoneNo*, email*, additionalEmails:[{email*}], companyName, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, customFields:[string]}, `issueDate`, `expiryDate`, `sentTo` {email*:[string], emailCc:[string], emailBcc:[string], phoneNo:[string]}, `frequencySettings*` {enabled*:boolean, schedule*:{executeAt, rrule:{…}}}

**`ghl_invoices_post_sendestimate_d8d63a3f`**: send one estimate, or send it again

- `estimateId*`
- In `body`: `altId*`, `altType*`, `action*` sms_and_email|send_manually|email|sms, `liveMode*` boolean, `userId*`, `sentFrom` {fromName, fromEmail}, `estimateName`

**`ghl_invoices_put_updateestimate_7b339f6d`**: correct an estimate; never send `sendEstimateDetails`, it can send the estimate to the customer

- `estimateId*`
- In `body`: `altId*`, `altType*`, `name*`, `businessDetails*` {logoUrl, name, phoneNo, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, website, customValues:[string]}, `currency*`, `items*` [{name*, description, productId, priceId, currency*, amount*:number, qty*:number, taxes:[{_id*, name*, rate*:number, calculation, description, taxId}], automaticTaxCategoryId, isSetupFeeItem:boolean, type:one_time|recurring, taxInclusive:boolean, attachments:[string]}], `liveMode` boolean, `discount*` {value:number, type:percentage|fixed, validOnProductIds:[string]}, `termsNotes`, `title`, `contactDetails*` {id*, name*, phoneNo*, email*, additionalEmails:[{email*}], companyName, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, customFields:[string]}, `issueDate`, `expiryDate`, `sentTo` {email*:[string], emailCc:[string], emailBcc:[string], phoneNo:[string]}, `automaticTaxesEnabled` boolean, `frequencySettings*` {enabled*:boolean, schedule*:{executeAt, rrule:{…}}}, `autoInvoice` {enabled*:boolean, directPayments:boolean}
- If the read gives them, send back unchanged: `estimateNumber`, `meta`, `estimateNumberPrefix`, `userId`, `attachments`, `miscellaneousCharges`, `paymentScheduleConfig`, `estimateStatus`. Never send `sendEstimateDetails`: it can send the estimate to the customer.

**`ghl_locations_post_createcustomfield_39b17a1a`**: add one field for contacts or deals

- In `body`: `name*`, `dataType*` TEXT|LARGE_TEXT|NUMERICAL|PHONE|MONETORY|CHECKBOX|SINGLE_OPTIONS|MULTIPLE_OPTIONS|FLOAT|TIME|DATE|TEXTBOX_LIST|FILE_UPLOAD|SIGNATURE|RADIO|URL|DATE_TIME|USER|RICH_TEXT, `placeholder`, `textBoxListOptions` [{label, prefillValue} | {label, prefillValue}], `position` number, `model` contact|opportunity

**`ghl_locations_post_createcustomvalue_b8d9df49`**: add one custom value

- In `body`: `name*`, `value*`

**`ghl_locations_post_createtag_d47f9d4b`**: add one tag to the list

- In `body`: `name*`

**`ghl_locations_put_updatecustomvalue_c0d1f56b`**: change one custom value; send both `name` and `value`

- `id*`
- In `body`: `name*`, `value*`

**`ghl_opportunities_post_createopportunity_fd51538f`**: add one job from a request

- In `body`: `pipelineId*`, `locationId*`, `name*`, `pipelineStageId`, `status*` open|won|lost|abandoned|all, `contactId*`, `assignedTo`

**`ghl_opportunities_post_createpipeline_09217198`**: add one missing pipeline with its stages

- In `body`: `name*`, `stages*` [{name*, position:number, showInFunnel:boolean, stageWinProbability:number}], `showInFunnel` boolean, `showInPieChart` boolean, `useOpportunityProbability` boolean, `locationId*`, `colorRenderMode` dot|bg-tint|none

**`ghl_opportunities_put_updateopportunity_0aaf7cd3`**: move one job to another stage or mark it won

- `id*`
- In `body`: `pipelineId`, `pipelineStageId`, `status` open|won|lost|abandoned|all
- Leave out `status` and `customFields` unless the person approved a change of them, and compare the whole deal afterwards.
