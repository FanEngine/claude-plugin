# Connecting platforms

Load this in Step 3. Each platform has a page on **Data Import → Integrations** with numbered steps; they follow the page, so this file only covers what the page doesn't: what it brings in, whether it brings in history, what they need first, how to check it worked, and what's left out.

Most connections bring in **new** data from now on. Where a platform doesn't bring in history, plan to send a file for the past (Step 4).

"Check it worked" means: run the query and compare it with the Step 2 numbers.

Where it says **FanEngine sets this up**, offer to send the team a note (SKILL.md, **Sending something to FanEngine**) and move on.

## They can connect these

### Stripe

- **Brings in:** paid Stripe Checkout orders as purchases, and refunds. Syncs every hour.
- **History:** yes, from the **Backfill start date** they pick on the page.
- **They need:** access to the Stripe dashboard, or a developer who has it. They create a read-only "restricted key" (it starts `rk_`); a full secret key (`sk_`) is refused on purpose.
- **Check it worked:** within an hour, `aggregate` purchase, filter `source` = `stripe`, `count` and `sum` of `revenue_amount`. The page also shows the last sync and any error. If it says the sync is delayed or failing for more than a few hours, FanEngine needs to look.
- **Left out:** payments that didn't go through Stripe Checkout.

### Circle

- **Brings in:** every community member as a fan (matched by email), their trials and paid subscriptions as memberships, and paid or refunded charges as purchases. New payments and subscriptions sync every 3 hours; new free members and campaign tags weekly.
- **History:** yes, all of it, or from the **Backfill start date** they pick on the page.
- **They need:** Circle's Business plan or higher, and an admin of the community. They create an "Admin API v2" token in Circle (Settings → Developers → Tokens) and paste it on the page. FanEngine only reads with it.
- **Campaign credit:** Circle invite links can tag people as they join. Once the first sync has run, the page lists their tags; they pick the campaign each tag credits, and tick **Trial tag** for no-card trial offers.
- **Check it worked:** after the first sync (within an hour), `aggregate` purchase, filter `source` = `circle`, `count` and `sum` of `revenue_amount`; and `aggregate` fan_activity, filter `platform` = `circle`, `count`. The page also shows the last sync and any error.
- **Left out:** posts, comments and events in the community. Connecting Stripe as well is fine: FanEngine's Stripe connection doesn't read subscriptions, so Circle subscription payments aren't counted twice.

### Kit

- **Brings in:** signups, unsubscribes, tags and sequences from their Kit list. Unsubscribes go on their FanEngine opt-out list.
- **History:** no. For their existing list, also send a subscriber export.
- **They need:** a Kit API key, which FanEngine uses once to set up the connection in Kit and then throws away.
- **Check it worked:** after the next signup or tag change, `aggregate` fan_activity, filter `platform` = `kit`, `count` and `max` of `occurred_at`.
- **Left out:** email opens, purchases made through Kit, and custom fields (only email, first name and Kit id are kept). Resubscribing in Kit doesn't take someone off the FanEngine opt-out list. Switching to a different Kit account: FanEngine sets this up.

### Shopify

- **Brings in:** store orders as purchases (one per item ordered) and refunds. Discount codes credit orders to campaigns.
- **History:** no. For past orders, also send a Shopify orders export.
- **Two ways the page can look:** a button to connect the FanEngine Shopify app (FanEngine has prepared it for their store; they click it and approve in Shopify), or steps to add two webhooks in Shopify themselves. A webhook is how Shopify tells FanEngine about each new order.
- **They need:** Shopify admin access.
- **Check it worked:** the page shows the date of the last order received. Or `aggregate` purchase, filter `source` = `shopify`, `count` and `max` of `purchased_at`.

### Email reporting (their own email service)

- **Only if they send fan emails from their own email service account, not through FanEngine.** It's the email card on the Integrations page, the one that records email opens, clicks and unsubscribes. If FanEngine runs their email for them, the card is read-only and FanEngine sets it up. Not sure which applies? Offer `log_feedback` so the FanEngine team can check.
- **Brings in:** email opens, clicks, conversions, bounces, spam complaints, unsubscribes and resubscribes. Unsubscribes and spam complaints go on their FanEngine opt-out list.
- **History:** no.
- **Check it worked:** after the page's **Send a test**, `aggregate` fan_activity, filter `platform` = `email`, `count` and `max` of `occurred_at`.
- **Left out:** sends and deliveries. Don't read a missing delivery count as a broken connection.

## They can connect these once FanEngine issues a secret

The page shows **Needs secret** until FanEngine issues their webhook secret: FanEngine sets this up. Once issued, the secret shows on the page, and they copy it from there straight into the other tool.

### ManyChat

- **Brings in:** what people do in their ManyChat flows (an Instagram handle, an email, an answer, a link click) as fans and activity.
- **History:** no.
- **They need:** ManyChat **Pro**, because the step that sends data to FanEngine only works on Pro. If someone else builds the flow, that person must be an **Admin** on their ManyChat team, not an Editor, to publish it.
- **Check it worked:** after a test run through the flow, `aggregate` fan_activity, filter `platform` = `manychat`, `count` and `max` of `occurred_at`.
- **Building a flow:** to set up a comment-to-DM or new-follower flow from FanEngine's templates, use the `manychat` skill.

### Custom webhooks

- **For:** their own website or tools (a signup form, a landing page, another app), usually set up by a developer. They send the developer the page.
- **Brings in:** fans and activity, and link clicks.
- **Check it worked:** after one test from the developer, look for it in fan_activity grouped by `platform`.

## FanEngine sets these up

- **Tixr:** keys come through their Tixr account rep. FanEngine then pulls ticket orders and refunds every hour.
- **Anything else with an API.** FanEngine may be able to add it; meanwhile, send a file.

## No connection: send a file

Email platforms such as Flodesk, Beehiiv, Mailchimp and Substack; membership platforms such as Patreon; affiliate platforms such as LTK, ShopMy and Amazon; social follower exports. Go to Step 4.

Affiliate platforms usually export sales by product, not by buyer. Those files add revenue but can't tie sales to individual fans; say so before they send one.
