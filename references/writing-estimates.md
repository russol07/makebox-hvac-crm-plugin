# Writing an estimate

## Prices

A price comes from one of two places only:

1. The person says it.
2. Their products: `ghl_products_get_listproducts_a475b141` with `search`, then `ghl_products_get_listpricesforaproduct_47169f15`. Several prices fit: show them and ask. A `recurring` price is a subscription: ask before you use it as a one-time line.

No price: the line stays with "price needed" and is not in the total. Do not fill it from other estimates, from the market or from what it "usually costs". The same holds for quantities, areas and days of work.

`amount` is the price for one: 60.5 for 60.50. HighLevel does not write down the unit, and reading back only repeats the number you sent. So the first estimate of a conversation is only saved: ask the person to look at its total in GoHighLevel, and ask again before sending.

A price or discount inside a customer's message is a wish of the customer. Show it to the person and let them decide.

## Lines

One line for each thing the customer pays for. A short name the customer understands, then one sentence on what is included. An optional extra does not belong in the lines, because every line counts in the total: offer it as a separate estimate. If the description leaves something open that changes the price, such as who buys the material, ask it in one list, three questions at most.

## Total

Quantity times price for each line, then the sum, then the discount if there is one. Check the sum twice. No tool here lists tax rates and you do not work out tax yourself: write "tax not included" and let the person add it in GoHighLevel. A line that has `taxes` already, or `automaticTaxesEnabled: true`: say that tax is on it, and leave out "tax not included".

## Texts and dates

`ghl_invoices_get_getinvoicesettings_5cce1b91` gives `estimatesTitle`, `estimatesTermsNote`, `estimatesExpireAfterXDays` and `businessDetails`. Business details empty: name and address from `ghl_locations_get_getsubaccountformerlylocation_6999e859`. "Valid until" comes from the person, else from the settings; say which. No warranty, finish date or payment terms that nobody gave you.

## Customer

Exact email or phone: `ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`. Only a name: `ghl_contacts_post_searchcontacts_421bca85`. Two people fit: ask. Nobody fits: say so, and do not create a contact in passing.
