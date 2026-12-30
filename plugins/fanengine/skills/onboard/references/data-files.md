# Getting data files in

Load this in Step 4. The `send-file` skill does the sending; this file helps them pick the right exports.

## What to export

- **Email list:** the full subscriber export from their email platform, including unsubscribed people if offered (FanEngine keeps opt-outs on its own list).
- **Purchase history:** order exports from their store, checkout or ticketing platform, as far back as they have. Skip it for a platform already connected with history (Stripe with a backfill date).
- **Anything else** holding fans or sales: membership or paid newsletter exports, affiliate sales reports, follower exports, past signup or giveaway lists.

A good export is a **file from the platform** (CSV, Excel or ZIP; not a PDF, summary or screenshot), **row-level** (one row per person, or one per item ordered, not totals by month), **untrimmed** (keep the emails and names; FanEngine needs them to match people across platforms), and **complete** (every part, if the platform splits it).

## Before it goes in

Ask for the counts (rows, unique orders, date range) from their spreadsheet or the export screen. Step 5 compares against them.

For orders: if there are about as many rows as orders but orders have several items, the export holds one row per order and item lines will be lost. Ask for an export with one row per item.

## Send it

Call `read_skill` for `send-file` and follow it from its Step 3, since Steps 1 and 2 are done. The file goes to the FanEngine team as it is, and they import it, so nobody has to match columns. If sending files isn't switched on for the account, that skill covers the **CSV upload** screen, where they import it themselves.

Two rules to keep in mind either way:

- If they import it themselves and a **Review this import** box appears, or the result isn't **Import complete**, stop and follow the stop rules in that skill. Never click through.
- Never send or upload the same file twice to fix a problem. It can count things twice.

A sent file changes nothing until the team imports it. Say that, note it in the recap as waiting on the FanEngine team, and carry on with the next step instead of waiting.
