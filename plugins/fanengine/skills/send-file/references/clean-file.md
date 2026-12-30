# Cleaning a file first

Only when they asked for it. The FanEngine team can work with raw exports, so say that cleaning is optional.

You need to be able to open the file with code, on their computer or as an attachment. If you can't, send it as it is instead.

## 1. Check it

Work on the file with code and print only column names, counts and totals. Never print rows, emails, phone numbers or names.

- Every file: rows, columns, date range, unique emails, rows with no email.
- Orders: unique orders, item lines, and the revenue total. About as many rows as orders, when orders usually hold several items, means item lines are missing. Ask for an export with one row per item.
- Affiliate reports: the sales total and the commission total, kept apart.
- Follower exports: how many handles, and whether there's a follow date.

Compare with the counts they gave you, and with what FanEngine already has. Say whether this file will **add new rows, update earlier ones, or count something twice**.

## 2. Propose the changes

Show one table with a row per column: the column name, what it becomes in FanEngine, and what you'd do (keep, reformat, split out, leave out, or "FanEngine can't take this yet"). Usual fixes:

- Remove extra lines above the header row and a totals row at the bottom.
- Write dates as YYYY-MM-DD.
- Turn money written as text ("$1,234.00") into plain numbers. Say whether amounts are dollars or cents, and how you know.
- Put phone numbers in one format.
- Split a full name into first and last.
- One row per item ordered.

Never guess a value that isn't in the file, and never drop rows without saying how many and why.

## 3. Rebuild it once they agree

Save a new CSV next to the original, and leave the original alone. Name it for the platform, what it holds and the period, for example `shopify_orders_2026-11.csv`. Check that the row count and money total match the original, except for the changes they agreed to. If they don't match, stop and say so.

The clean file goes only to them and to FanEngine.

## 4. Send it

Call `prepare_data_upload` as in **Just send it**, with these on the file:

- `proposed_setup`: how to import it. Column names only, never rows. If you know the import's own names, use this shape and the team's import form fills itself in: `{ "entities": ["fans", "purchases"], "mappings": { "Total": "purchases.amount" }, "settings": {} }`. Otherwise say it in your own words: the platform, what each row is, and which column is which.
- `note`: what you changed, in a sentence or two, with the counts, dollars or cents, and direct or affiliate sales.
- `replaces_drop_id`: only when the original was already sent. Get it from `list_drops`.

If you can't run commands, they send the clean file themselves on **Data Import**. If the original was already sent and shows as **Received** or **Can't use**, they click **Send a cleaned version** next to it, so the team doesn't import both. Otherwise they drop it at **Send files to FanEngine**: write them a line for **What is it?** with the platform, what you changed and dollars or cents. An upload link works too, but it can't carry a note or the setup.

Then go back to Step 4 of the skill.
