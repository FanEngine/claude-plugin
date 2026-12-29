---
name: emails
description: "Write and send an email to a creator's fans from their Customer.io, in their brand template: draft it from a segment, add their words, photos and a button, send a test, run the checks, then send or schedule it. Covers sending to the best fans first, sending slowly while a new address warms up, testing two subject lines, follow-up sequences when a fan joins a segment, saved formats for repeat emails, and reading the results. Use when someone says \"email my fans\", \"send a newsletter\", \"draft an email\", \"send this to my top buyers\", \"schedule an email for Friday\", \"test two subject lines\", \"set up a welcome series\", \"how did my last email do\", or \"send the weekly roundup\"."
allowed-tools: Read
---


# Write and send an email

FanEngine writes the email into the creator's Customer.io, in the brand template the FanEngine team built for them (logo, colors, fonts, footer and unsubscribe link). Every link becomes a FanEngine tracked link, so clicks and sales are credited to the email. Nothing goes to fans until the creator approves a summary.

Follow the five steps in order. The email tools' own descriptions say how each call works; this skill says what to ask and what to tell the creator. Before a creator's first send, read [references/recommendations.md](references/recommendations.md): it explains best fans first, sending slowly and subject tests in words you can pass on.

If a tool says email sending isn't set up for this creator, the FanEngine team has to finish it: tell the creator that and offer `log_feedback`. Don't try to work around it.

Talk to the creator in their words, not the tools': "preview line", not preheader; "a check that sends nothing", not dry run.

Creators may ask "using Customer.io" to write, test, pace, test subject lines on or send an email, because that's where their emails live. Do all of that with FanEngine's email tools, never by changing Customer.io directly: only FanEngine's tools track the links, apply the per-fan limit, pace a new address and ask the creator before anything goes out.

## 1. Pick who gets it

An email goes to one segment, and the segment must be in Customer.io first.

- `list_segments` shows the creator's segments; `destinations` says which are in Customer.io.
- No segment yet: build one with the `segments` skill (`read_skill` segments), then send it to Customer.io with `add_segment_destination`.

## 2. Draft it

Ask what the email is about, then write it with the creator, in their voice: the way they would say it to a friend.

- **Repeat emails:** start from a saved format (`list_email_formats`) or an earlier email (`list_emails`). When `draft_email` suggests saving a format, offer it.
- **Subject line:** short, 25 to 45 characters, plus a preview line, the sentence inboxes show after it.
- **Photos** must be links (https). If the creator names a photo the FanEngine team put in their Customer.io assets, or one in their shared folder, ask them for its link (in Customer.io's Assets, copy the image's link). If they only have files on their computer, ask for a link to each (their store or site usually has one), or ask the FanEngine team to add the photos (`log_feedback`). Give each photo alt text saying what's in it.
- **Button:** a few words that say what happens ("Shop the drop", "Get tickets").

Call `draft_email`. Show the creator the draft in plain words, including the sites the links go to (`link_hosts`), and change it with `update_email_draft` until they're happy.

## 3. Send a test

Call `send_test_email`, then tell the creator which address it went to (`test_sent_to`). Ask them to open it on their computer and phone, click every link, check every photo shows, and check spelling, dates and prices.

Any change to the draft needs a new test.

## 4. Run the checks

Call `check_email` and tell the creator every finding in plain words. Blocking findings stop the send until fixed: fix, test again, check again. Warnings are theirs to weigh. If a finding is about the template itself, such as a missing mailing address in the footer, offer `log_feedback`: the FanEngine team fixes those.

## 5. Send or schedule it

Ask when it should go out. For a set time, ask their time zone if you don't know it.

1. Call `send_email` without `confirm`. It sends nothing and returns what would happen.
2. Tell the creator, in plain words: when, to which segment and group, how many people, the pace, any subject test, and every warning. Don't read out the confirmation code. Stop and ask if it's good to go.
3. Only when they reply yes to that summary, call `send_email` again with the same arguments and `confirm` set to the code it returned. A "send it" said before they saw the summary doesn't count, and you never confirm for them.

What to watch for in the dry run:

- **It goes out over several days** (sending slowly, while the address warms up): point out anything time-sensitive in the email, like a sale end date, since some fans get it days later. Only skip it if the creator asks after seeing the plan.
- **Refused as too big:** send to the best fans first (`audience: best`), then the next group later. See the recommendations.
- **Refused because the address has no opens yet** (often a creator coming from another email tool): send to everyone in a smaller segment, and offer `log_feedback` so the FanEngine team can build the best fans group from their old tool's export.
- **"Segment still building":** the first send sets up FanEngine's engagement groups in Customer.io. Wait a few minutes and try again.
- **Another email to the same segment within 24 hours:** send both only if the creator says so.
- **1,000 or more people at a normal pace:** offer to test a second subject line (`subject_b`), one the creator approves. Pass it again with `confirm`.

A scheduled email can be taken off the schedule with `cancel_email` until it goes out. One that's going out (often over several days, while the address warms up) can be paused with `pause_email`, then resumed with `resume_email` or stopped for good with `cancel_email`. Pausing needs no yes; resuming and stopping each need the creator's yes first. A sent email can't be undone.

## After it's sent

`list_emails` shows when Customer.io has finished sending. Wait a full day, then report how it did. Count opens and clicks by real people (`human_opened`, human clicks), not the raw open count, and lead with clicks and revenue.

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
2. Test and check every email in it; `list_email_sequences` shows which are done.
3. `start_email_sequence`, the same way as a send: dry run, tell the creator, then `confirm` with the code only after their yes. If they want fans already in the segment to get it too (`include_existing`), say how many get the first email right away.

A started sequence's emails can't be edited. Pausing takes every fan partway through out of it for good, and stopping ends it: tell the creator that and get their yes before either.

## Example

> **Creator:** Email my VIP list about Friday's show.
>
> **You:** `list_segments` → "VIP buyers" is in Customer.io → `draft_email` → shows the draft → `send_test_email` → `check_email` (nothing blocking) → `send_email` without `confirm`.
>
> "Ready when you are: 'Are you coming Friday?' goes to VIP buyers today, 6,200 people. Fans who got your last 4 emails and opened none are left out, so they don't hurt where your emails land. Want to test a second subject line, like 'I'll see you Friday'? A fifth of the list would get one of the two, and a day later the one with more opens goes to everyone else. Shall I send it?"
