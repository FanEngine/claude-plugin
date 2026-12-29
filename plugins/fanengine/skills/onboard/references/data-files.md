# Uploading data files

Load this in Step 4. Files go in at **Data Import → CSV upload**.

## What to export

- **Email list:** the full subscriber export from their email platform, including unsubscribed people if offered (FanEngine keeps opt-outs on its own list).
- **Purchase history:** order exports from their store, checkout or ticketing platform, as far back as they have. Skip it for a platform already connected with history (Stripe with a backfill date).
- **Anything else** holding fans or sales: membership or paid newsletter exports, affiliate sales reports, follower exports, past signup or giveaway lists.

A good export is a **CSV** (not a PDF, summary or screenshot), **row-level** (one row per person, or one per item ordered, not totals by month), **untrimmed** (keep the emails and names; FanEngine needs them to match people across platforms), and **complete** (upload every part if the platform splits it).

## Before they upload

Ask for the counts (rows, unique orders, date range) from their spreadsheet or the export screen. Step 5 compares against them.

Things worth fixing first:

- Orders: if there are about as many rows as orders but orders have several items, the export holds one row per order and item lines will be lost. Ask for an export with one row per item.
- Extra lines above the header row, a totals row at the bottom, or money written as text ("$1,234.00").

## The upload screen

1. They drag the file onto **CSV upload**. FanEngine guesses what's in it from the file name and columns.
2. **What's in the file:** options for **Fans**, **Purchases**, **Products**, **Programs**, **Memberships**, **Followers**, **Clicks** and **Activity**. Only the ones turned on get written. An orders export usually needs **Fans** and **Purchases**; an email list needs **Fans**, plus **Memberships** to tie everyone to the list. A common miss is leaving one off, so only fans get written.
3. **Columns:** each file column gets matched to a FanEngine field. Check email, name, order id, date and amount. Clear anything marked as blocking and read the warnings: "no order ID" means uploading the same file again would count orders twice.
4. **Settings**, depending on what's turned on:
   - **Purchase source:** the platform the orders came from.
   - **Sales type:** **Direct** for their own sales, **Affiliate** for commissions on another company's sales (then match the commission column too).
   - **Money values are in:** **Dollars (19.99)** or **Cents (1999)**.
   - **Program:** which list or membership the people in the file belong to.
   - **Account** and **Date the list was exported:** for a follower export. Tick **This file is the full follower list** when it's the account's complete export: FanEngine then compares it with the last full list and records unfollows, new followers and renamed handles. Map a **Fan: Follow date** column if the export has one (renamed handles need it), and match fans by handle, not email.
5. They import and wait for the result: **Import complete**, **Import complete, but most rows were skipped**, **Import partially complete**, or **Import failed**, with a line per type showing rows imported, skipped and any errors, and a list of why rows were skipped.

## Stop rules

Stop, and don't click through, when:

- A **Review this import** box appears before importing. FanEngine spotted a risk, such as orders that may already be in FanEngine or amounts that look 100 times too large. Read it together. Fix it only if they can confirm the fix from the file or the platform (for example, the platform says its export is in cents, so switch to **Cents**). Otherwise don't import; offer to send the team a note.
- The result is **Import partially complete** or **Import failed**, or most rows were skipped. Don't upload the same file again: part of it may already be in, and a second upload can count it twice. Go to Step 5, then offer to send the team a note.

Past uploads are under **View import history** on the CSV upload page.
