# Getting data files in

Load this in Step 4. The `send-file` skill does the sending; this file helps them pick the right exports.

## How to ask

Ask for one file at a time, in this shape:

1. **The exact file:** "your full subscriber export from your email platform, as a CSV".
2. **Where to find it:** the menu path if you know it. If you aren't sure the path is current, say which kind of screen to look for (Export, Reports, Download your data) and let them tell you what they see.
3. **Why it matters:** one line on what they can ask once it's in.

## What to export

- **Email list:** the full subscriber export from their email platform, including unsubscribed people if offered (FanEngine keeps opt-outs on its own list).
- **Purchase history:** order exports from their store, checkout or ticketing platform, as far back as they have. Skip it for a platform already connected with history (Stripe with a backfill date).
- **Anything else** holding fans or sales: membership or paid newsletter exports, affiliate sales reports, past signup or giveaway lists.
- **Followers:** the follower list from each social account (below).

A good export is a **file from the platform** (CSV, Excel or ZIP; not a PDF, summary or screenshot), **row-level** (one row per person with an email or a social handle, or one per item ordered, not totals by month), **untrimmed** (keep the emails and names; FanEngine needs them to match people across platforms), and **complete** (every part, if the platform splits it). Dashboards, insights reports and media kits only show totals, so don't ask for them; if they offer one, say kindly that it can't be used and name the file that can. Affiliate sales reports are the exception: they rarely say who bought, but one row per sale or product with the commission is worth sending.

## Follower lists

One per account. It's the only way FanEngine learns about people who followed before today, and later exports show who unfollowed. Menu names change, so go by what they see.

**Instagram**

1. **Settings → Accounts Center → Your information and permissions → Export your information** (older versions say **Download your information**).
2. Create an export for the right account, to their device.
3. Choose **Followers and following** only. Nothing else is needed, and messages should stay out of it.
4. Set **Date range** to **All time**. Say this one out loud: a shorter range leaves out everyone who followed before it, and the file looks fine.
5. Set **Format** to **JSON**, then start the export. Instagram says when it's ready to download.

**TikTok**

1. **Profile → Menu → Settings and privacy → Account → Download your data**.
2. If it lets them choose what to include, pick only the part with their followers. Choose **JSON** as the file format.
3. Request it, then come back to the same screen to download it. It can take a few days, and it's only available for up to 4 days once it's ready.

**Other platforms:** not all of them let you export followers. Ask what the platform's export screen offers; if there's no list of handles, skip it.

**Sending it:** send the download as it is, without unzipping it. The FanEngine team needs three things with it: which account it's for, the day they exported it, and the date range they chose. Ask for the range rather than assuming, and call it the full list only if it was **All time** (TikTok's has no date range). Put these in the note. An upload link can't carry a note, so have them drop this file at **Data Import → Send files to FanEngine** and paste the details into **What is it?**. If they can only use a link, offer to pass the details on in a note to the team. Send the file one way only.

**Timing:** the platform can take a while to prepare the file. While something else is with the FanEngine team is a good moment to request it. Tell them to come back and say "my follower file is ready".

**A manager without the login:** write a short message with these steps for them to forward to the creator. Make the upload link when the file is ready, since it only lasts an hour.

If they can only use the **CSV upload** screen, it won't take this file: offer to ask the FanEngine team to switch on sending files.

**After it's imported,** compare the followers that went in with the number on their profile. A little lower is normal. Far lower usually means the date range wasn't **All time**: ask for a new export, and offer to tell the FanEngine team that the first one was partial.

## Before it goes in

Ask for the counts (rows, unique orders, date range) from their spreadsheet or the export screen. Step 5 compares against them. If they can't see them, that's fine; say the check will be rougher. For a follower list, ask only for the follower number on their profile today.

For orders: if there are about as many rows as orders but orders have several items, the export holds one row per order and item lines will be lost. Ask for an export with one row per item.

## Send it

Call `read_skill` for `send-file`. Follow its Step 3 to send the file and its Step 4 to see that it arrived, then come back to Step 5 of this skill. The file goes to the FanEngine team as it is, and they import it, so nobody has to match columns. If sending files isn't switched on for the account, that skill covers the **CSV upload** screen, where they import it themselves.

Two rules to keep in mind either way:

- If they import it themselves and a **Review this import** box appears, or the result isn't **Import complete**, stop and follow the stop rules in that skill. Never click through.
- Never send or upload the same file twice to fix a problem. It can count things twice.

A sent file changes nothing until the team imports it. Say that, note it in the recap as waiting on the FanEngine team, and carry on with the next step instead of waiting.
