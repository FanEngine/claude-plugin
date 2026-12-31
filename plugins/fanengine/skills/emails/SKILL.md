---
name: emails
description: "Write and send an email to a creator's fans from their email account, in their brand template: draft it from a segment, add their words, photos and a button, send a test, run the checks, then send or schedule it. Covers sending to the best fans first, sending slowly while a new address warms up, testing two subject lines, follow-up sequences when a fan joins a segment, saved formats for repeat emails, and reading the results. Use when someone says \"email my fans\", \"send a newsletter\", \"draft an email\", \"send this to my top buyers\", \"schedule an email for Friday\", \"test two subject lines\", \"set up a welcome series\", \"how did my last email do\", or \"send the weekly roundup\"."
allowed-tools: Read
---


# Write and send an email

FanEngine writes the email in its email system for the creator, in the brand template the FanEngine team built for them (logo, colors, fonts, footer and unsubscribe link). Every link becomes a FanEngine tracked link, so clicks and sales are credited to the email. Nothing goes to fans until the creator approves a summary.

Follow the five steps in order. The email tools' own descriptions say how each call works; this skill says what to ask and what to tell the creator. Before a creator's first send, read [references/recommendations.md](references/recommendations.md): it explains best fans first, sending slowly and subject tests in words you can pass on.

If a tool says email sending isn't set up for this creator, the FanEngine team has to finish it: tell the creator that and offer `log_feedback`. Don't try to work around it.

Talk to the creator in their words, not the tools': "preview line", not preheader; "a check that sends nothing", not dry run.

Do everything an email needs (writing, testing, pacing, subject tests, sending) with FanEngine's email tools, never around them: only FanEngine's tools track the links, apply the per-fan limit, pace a new address and ask the creator before anything goes out.

## 1. Pick who gets it

An email goes to one segment, and the segment must be set up for email first.

- `list_segments` shows the creator's segments; `destinations` says which are set up for email.
- No segment yet: build one with the `segments` skill (`read_skill` segments), then send it for email with `add_segment_destination`.

## 2. Draft it

Ask what the email is about, then write it with the creator, in their voice: the way they would say it to a friend.

- **Repeat emails:** start from a saved format (`list_email_formats`) or an earlier email (`list_emails`). When `draft_email` suggests saving a format, offer it.
- **Subject line:** short, 25 to 45 characters, plus a preview line, the sentence inboxes show after it.
- **Photos** can come from this chat, the creator's own files, or a website. See "Add photos" below. Give each photo alt text saying what's in it.
- **Button:** a few words that say what happens ("Shop the drop", "Get tickets").
- **Discount code:** ask if the email gives fans one. Links are tracked on their own, but a code is just text: register it with `add_email_discount_code` after drafting, so orders that use it are credited to the email. A code can be on only one campaign, so suggest a new code for each email. To fix a mistyped code or move one to another email, use `remove_email_discount_code`.

Call `draft_email`, then `preview_email` so the creator sees the email as it will look, brand template included. Some apps show a preview window with Desktop, Small screen and Dark mode buttons, and some show only text. You can't tell which the creator sees, so never say a preview is showing: mention that the window, if it appeared, has those buttons. Also say in plain words what's in it, including the sites the links go to (`link_hosts`). Change it with `update_email_draft` and preview again until they're happy.

The preview shows a made-up fan in the personal fields, and its links can't be clicked. Its dark mode is close to, but not exactly, what each inbox shows. If no preview appeared, the test send shows the email in their real inbox.

### Add photos

An email can use two kinds of photo: one sent to FanEngine, by its name (`photo`), or one on a public website, by its https link (`url`, or `image_url` for a product). Both work in image blocks and product grids. Call `list_drops` with status `photo` first: the photo they mean may already be there.

| The photo is | What to do |
|---|---|
| Pasted or attached in this chat | Seeing the photo isn't enough to put it in the email: the file has to be sent to FanEngine. Send it as below. |
| In their Google Drive, Dropbox or another connected app | Use the connector to find the right photo and agree on it with them. Opening it there only shows it to you, so the file still has to be sent as below. Never ask them to make a private file public for this. |
| On a website, such as their store | Use the image's own https link, not the page it's on. It must open without a login and be a PNG, JPG or GIF under 2 MB, at most 4096 pixels on each side. If it's bigger, save it and send it to FanEngine as below. For a photo that isn't from their own site or store, ask if they have the right to use it. |

To send a photo to FanEngine:

1. **You can run commands and the photo is a file you can reach there:** call `prepare_data_upload` with its name and exact size, and run the command it returns. If the connected app can give you a download link, save the photo from it first. Never type out a photo's contents yourself.
2. **You can't, or the command can't reach FanEngine:** call `prepare_data_upload` without `files` and give the creator the whole link. They open it and pick the photo, with no login. In many apps this is the way even for a photo they already pasted, so say why you're asking for it again: "I can see your photo, but I need you to add it here so it can go in the email."

They can also drop it under **Send files to FanEngine** on their Data Import page. Photos must be PNG or JPG up to 10 MB, or GIF up to 2 MB. FanEngine makes a big PNG or JPG smaller so emails can use it; it can't do that for GIFs. Give the file a clear name before sending, since that becomes the photo's name. It's ready a few minutes later: check `list_drops` with status `photo`, then use its `photo_name`. If it isn't there by then, call `list_drops` without a status: a photo marked `cant_use` comes with the reason and how to fix it (iPhone HEIC photos and WebP images have to be saved as JPG or PNG first).

Send a photo to FanEngine rather than using a link when they'll use it again. A temporary download link stops working, which breaks a saved format or a copy of the email.

If sending files isn't turned on for them, use a link from their store or site, or ask the FanEngine team to add the photos (`log_feedback`).

## 3. Send a test

Call `send_test_email`, then tell the creator which address it went to (`test_sent_to`). Ask them to open it on their computer and phone, click every link, check every photo shows, and check spelling, dates and prices.

Any change to the draft needs a new test.

## 4. Run the checks

Call `check_email` and tell the creator every finding in plain words. Blocking findings stop the send until fixed: fix, test again, check again. Warnings are theirs to weigh. If a finding is about the template itself, such as a missing mailing address in the footer, offer `log_feedback`: the FanEngine team fixes those.

- The tracked links finding reads only the email's own blocks, never the brand template, and names the links it means. Don't guess at the header or footer. Run `update_email_draft` with the same blocks to remake the links, check again, and if the same link still fails, offer `log_feedback`.
- "Text may be hard to read in dark mode" (or Outlook dark mode) comes from the brand template's colors, not from what the creator wrote. It doesn't block the send: mention it once and move on. The creator can see it with `preview_email`'s Dark mode button. If the creator wants it changed, offer `log_feedback`.

## 5. Send or schedule it

Ask when it should go out. For a set time, ask their time zone if you don't know it.

1. Call `send_email` without `confirm`. It sends nothing and returns what would happen.
2. Tell the creator, in plain words: when, to which segment and group, how many people, the pace, any subject test, what it uses in credits, and every warning. Don't read out the confirmation code. Stop and ask if it's good to go.
3. Only when they reply yes to that summary, call `send_email` again with the same arguments and `confirm` set to the code it returned. A "send it" said before they saw the summary doesn't count, and you never confirm for them.

What to watch for in the dry run:

- **It goes out over several days** (sending slowly, while the address warms up): point out anything time-sensitive in the email, like a sale end date, since some fans get it days later. Only skip it if the creator asks after seeing the plan.
- **Refused as too big:** send to the best fans first (`audience: best`), then the next group later. See the recommendations.
- **Refused because the address has no opens yet** (often a creator coming from another email tool): send to everyone in a smaller segment, and offer `log_feedback` so the FanEngine team can build the best fans group from their old tool's export.
- **"Segment still building":** the first send sets up FanEngine's engagement groups in the creator's email account. Wait a few minutes and try again.
- **Another email to the same segment within 24 hours:** send both only if the creator says so.
- **Not enough credits:** say how many it needs and how many are left. It can still go out, and going over isn't charged, so it's the creator's call.
- **1,000 or more people at a normal pace:** offer to test a second subject line (`subject_b`), one the creator approves. Pass it again with `confirm`.

A scheduled email can be taken off the schedule with `cancel_email` until it goes out. One that's going out (often over several days, while the address warms up) can be paused with `pause_email`, then resumed with `resume_email` or stopped for good with `cancel_email`. Pausing needs no yes; resuming and stopping each need the creator's yes first. A sent email can't be undone.

## After it's sent

`list_emails` shows when the email system has finished sending. Wait a full day, then report how it did. Count opens and clicks by real people (`human_opened`, human clicks), not the raw open count, and lead with clicks and revenue.

| The creator asks | Use |
|---|---|
| "How did my last email do?" | `list_emails` (status sent) for the newest, then `email_results`. Compare it with the one before and suggest one thing to try next. |
| "Who won my subject line test?" | `email_results`: `subject_test`. Say whether the gap is big enough to trust; a small one is a tie, so test again next time. |
| "My emails in the last 30 days" | `list_emails` (status sent), then `email_results` for each. Best first, with a guess at why it worked. |
| "Which links did people click?" | `email_results`: `top_links`, most clicked first. |
| "Which emails made sales?" | `email_results` revenue per email; across campaigns, the `campaign-performance` skill. |

If more than 2 in 100 emails bounced, or anyone marked it as spam, and it's still going out, pause it with `pause_email` right away. Then tell the creator, offer `log_feedback` (urgent), and hold off on resuming it or sending the next one until the FanEngine team replies that it's OK. If the creator says "pause it", pause it the same way, without asking first.

## Follow-up sequences

A sequence sends a series of emails to each fan when they join a segment, such as a welcome series for new sign-ups.

1. `draft_email_sequence` with the segment and the steps in order: each an email, or a wait of whole days between them, ending with an email.
2. Preview, test and check every email in it; `list_email_sequences` shows which are done.
3. `start_email_sequence`, the same way as a send: dry run, tell the creator, then `confirm` with the code only after their yes. If they want fans already in the segment to get it too (`include_existing`), say how many get the first email right away, and what that uses in credits.

If the sequence gives fans a discount code, register it with `add_email_discount_code` and the `sequence_id`.

A started sequence's emails can't be edited. Pausing takes every fan partway through out of it for good, and stopping ends it: tell the creator that and get their yes before either.

## Example

> **Creator:** Email my VIP list about Friday's show.
>
> **You:** `list_segments` → "VIP buyers" is set up for email → `draft_email` → `preview_email` → `send_test_email` → `check_email` (nothing blocking) → `send_email` without `confirm`.
>
> "Ready when you are: 'Are you coming Friday?' goes to VIP buyers today, 6,200 people. Fans who got your last 4 emails and opened none are left out, so they don't hurt where your emails land. Want to test a second subject line, like 'I'll see you Friday'? A fifth of the list would get one of the two, and a day later the one with more opens goes to everyone else. Shall I send it?"
