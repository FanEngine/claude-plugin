# Importing it themselves

They import a CSV of up to 50 MB at **Data Import → CSV upload**. It takes nothing else: save an Excel file as CSV first. It changes their data straight away, so check the setup before they click import.

## The upload card

Write a short card before they start, from the file's columns and what they told you:

- **What's in the file:** which types to turn on.
- **Columns:** which file column matches which FanEngine field.
- **Settings:** the ones below that apply.

## The upload screen

1. They drag the file onto **CSV upload**. FanEngine guesses what's in it from the file name and columns.
2. **What's in the file:** options for **Fans**, **Purchases**, **Products**, **Programs**, **Memberships**, **Followers**, **Clicks** and **Activity**. Only the ones turned on get written. An orders export usually needs **Fans** and **Purchases**; an email list needs **Fans**, plus **Memberships** to tie everyone to the list. A common miss is leaving one off, so only fans get written.
3. **Columns:** each file column gets matched to a FanEngine field. Check email, name, order id, date and amount. Clear anything marked as blocking and read the warnings: "no order ID" means uploading the same file again would count orders twice.
4. **Settings**, depending on what's turned on:
   - **Purchase source:** the platform the orders came from.
   - **Sales type:** **Direct** for their own sales, **Affiliate** for commissions on another company's sales (then match the commission column too).
   - **Money values are in:** **Dollars (19.99)** or **Cents (1999)**.
   - **Program:** which list or membership the people in the file belong to.
   - **Account** and **Date the list was exported:** for a follower export. **Is this the full follower list?** also needs an answer. Say yes only when it's the account's complete export: FanEngine then compares it with the last full list and records unfollows, new followers and renamed handles. Map a **Fan: Follow date** column if the export has one (renamed handles need it), and match fans by handle, not email.
5. **Before they click import,** go through the card with them. They can read out the settings, or share a screenshot of the settings and column matches. The screen shows a few rows from the file, so ask them to crop or cover those first. If anything differs from the card, fix it before going on.
6. They import and wait for the result: **Import complete**, **Import complete, but most rows were skipped**, **Import partially complete**, or **Import failed**, with a line per type showing rows imported, skipped and any errors, and a list of why rows were skipped.

## Stop rules

Stop, and don't click through, when:

- A **Review this import** box appears before importing. FanEngine spotted a risk, such as orders that may already be in FanEngine or amounts that look 100 times too large. Read it together. Fix it only if they can confirm the fix from the file or the platform (for example, the platform says its export is in cents, so switch to **Cents**). Otherwise don't import; offer to send the team a note.
- The result is **Import partially complete** or **Import failed**, or most rows were skipped. Don't upload the same file again: part of it may already be in, and a second upload can count it twice. Check what landed, then offer to send the team a note.
- The column matches or settings don't match the card, and you can't tell which is right.

Past uploads are under **View import history** on the CSV upload page. Then go to Step 5 of the skill: files imported this way don't show in `list_drops`.
