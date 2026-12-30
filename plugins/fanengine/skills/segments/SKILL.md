---
name: segments
description: "Build a segment of a creator's fans in FanEngine: from rules (big spenders, top 10% of buyers, people who clicked a link but never signed up, past buyers who haven't bought in 90 days, fans with an email) or from a hand-picked list of emails (friends and family, VIPs). Covers dynamic segments that stay current versus fixed snapshots, checking a segment's size and a masked sample, uploading a list without pasting emails into the chat, and sending a segment for email, for an email campaign or broadcast. Use when someone says \"make a segment\", \"build an audience\", \"who clicked but didn't sign up\", \"win back lapsed buyers\", \"my top spenders\", \"upload my friends and family list\", \"freeze this list\", or \"send this segment to my email\"."
---


# Build a segment

A segment is a named group of the creator's fans. It doesn't send anything by itself: campaigns and email tools use it as an audience. To email it, send it for email first (step 5).

## 1. Pick the kind

| Kind | Use when | How it's kept |
|---|---|---|
| **Dynamic** (default) | "everyone who..." should keep matching as fans change | FanEngine refreshes it every hour |
| **Static** | a fixed list as of today, e.g. a one-off send | Members change only when you take a new snapshot (`snapshot_segment`) |
| **Uploaded list** | the creator already has the emails (friends and family, VIPs, a partner's list) | Always static |

If the creator doesn't say, use dynamic for rules and say so. To freeze a dynamic segment into a fixed list, call `snapshot_segment` with `freeze: true`.

## 2. Build from rules

Call `describe_schema` once and read the filter rules note under write tools: it lists every rule and its operators. Rules are ANDed: a fan must match all of them. Then call `create_filter_segment` with a clear name. Dry-run first (`dry_run: true`) when the request is ambiguous, and confirm the rules with the creator in plain words before creating.

Common requests, as rules:

| The creator says | Rules |
|---|---|
| "Big spenders, $200 or more" | `{feature: "total_revenue", op: "gte", value: 200}` |
| "My top 10% of buyers" | `{feature: "revenue_percentile", op: "lte", value: 10}` |
| "Bought before but not in 90 days" | `{feature: "days_since_last_purchase", op: "gte", value: 90}` |
| "Clicked the link this week but didn't sign up" | `{feature: "clicked", op: "exists", value: {within_days: 7}}` and `{feature: "has_activity_matching", op: "not_exists", value: {type: "signup"}}` |
| "Clicked this campaign's link" | `{feature: "clicked", op: "exists", value: {campaign_id: "<id from list_campaigns>"}}` |
| "Fans we can email" | `{feature: "has_email", op: "eq", value: true}` |

Notes:

- Ids (campaigns, links, accounts) come from `list_campaigns`, `list_links` and `list_posters`. Never guess one.
- `within_days` counts back from now in whole days. YouTube comment dates are approximate (YouTube only shows ages like "1 year ago"), so on YouTube comments it can match fans whose comment is really older; say so when a segment depends on it.
- "Top X%" ranks the creator's buyers by lifetime revenue. Fans who never bought are never in it. Buyers tied at the cutoff are all in, so "top 10%" can come out a little over 10%; `preview_segment`'s `percentile_check` shows the share it actually matched.
- Revenue is lifetime revenue in the creator's currency, before refunds are taken out.
- A segment doesn't need emails. Only say a fan "can be emailed" when they have one.
- Limits: 20 rules a segment, 50 rule-based segments that update every hour, 200 hand-picked or uploaded lists. Past one, the tool says so; suggest reusing or deleting an old segment, or `log_feedback` to ask for more.
- Once a segment is the audience or trigger of a campaign that's past draft, or is set up for email, only the FanEngine team can change its rules or freeze it. The tool says so: create a new segment for the change, or offer `log_feedback`.

## 3. Upload a hand-picked list

Never ask the creator to paste emails into the chat, and never read the file's contents into the conversation.

1. Ask for the file's local path. It can be a CSV (comma, semicolon or tab separated) with an email column, or a text file with one email per line. FanEngine finds the email column by its header ("Email", "E-mail address" and the like) or, with no such header, the column holding the most emails. At most 2 MB and 25,000 emails; for a bigger list, keep only the email column or split it.
2. Get its size in bytes: `wc -c < "<path>"` (macOS, Linux), or `(Get-Item "<path>").Length` in PowerShell.
3. Call `prepare_segment_upload` with the segment's name and `size_bytes`.
4. Run the returned `curl_command`, putting the file's path in place of `PATH_TO_FILE` inside the quotes. On Windows, use `windows_command`. Don't echo the token. The link works once, for 15 minutes.
5. Report the counts from the response in a sentence:
   - `fans_matched`: emails FanEngine already had.
   - `fans_created`: emails it didn't have, now new fans.
   - `invalid_lines`: lines with no usable email, left out.
   - `not_added`: valid emails that still couldn't be saved as a fan. Usually 0; if not, say how many and offer `log_feedback`.

Limits: 5 links waiting at once, 20 uploads a day, and 50,000 new fans a day from uploads. If an upload fails, its partial segment is removed, so upload again with a new link. `list_imports` shows uploaded lists as "Segment list".

Uploading means running a command on their computer. If you can't (on a phone or in a web browser, usually), say the list has to be uploaded from a desktop app that can run commands, such as Claude Code or Codex, or sent to the FanEngine team (offer `log_feedback`).

## 4. Check it

Call `preview_segment`. It returns:

- `member_count`: how many fans are in the segment.
- `with_email`: how many of them have an email.
- A short sample with masked contact details.

Tell the creator the size in a sentence ("412 fans, 380 with an email"). If the count looks wrong, revisit the rules before anyone uses the segment.

`preview_segment` adds a note when a dynamic segment hasn't had its first hourly update yet (its count is 0 until then) or its last update failed.

`list_segments` lists every segment with its size and whether it's dynamic or fixed (at most 200; `truncated` means older ones were left out). A `last_refresh_error` there means the last update stopped partway: a dynamic segment retries on its own within the hour, a fixed list needs `snapshot_segment` again, and rules that can't be evaluated need `update_filter_segment`. If it keeps failing, offer `log_feedback`.

## 5. Send it for email

When the creator wants to email the segment, call `add_segment_destination` with its `segment_id`. Dry-run first (`dry_run: true`): it checks the creator's email is set up and changes nothing.

What happens:

- FanEngine creates a matching segment in the creator's email account, named "FanEngine: <segment name>", and keeps it in step: every hour, and right away when a fan qualifies for a dynamic segment through a sign-up or ManyChat.
- Only fans with an email who haven't opted out of email are sent. Fans without an email stay in the FanEngine segment.
- The response's `to_send` says how many fans are already in the creator's email account and how many are new to it.
- FanEngine's email plan includes a set number of profiles, so a push of more than 50,000 new profiles, or any push once the creator has added 150,000 new profiles this month, waits for FanEngine's approval (`waiting_for_approval` says so). Fans already in the email account still go. Tell the creator it's waiting and that the FanEngine team has been told. If it's urgent, offer `log_feedback`.
- A fan who opts out of email, or is deleted from FanEngine, leaves the email segment within minutes.

Then the segment can be the audience of an email: draft one with the `emails` skill (`read_skill` emails). Change the segment in FanEngine.

`list_segments` shows each segment's `destinations` with their status, member count and any `last_sync_error`.

To stop, call `remove_segment_destination`. If an email campaign, broadcast or other segment still uses it, nothing changes and the response says how many: it has to be taken out of those first (offer `log_feedback` if the creator needs the FanEngine team's help). Otherwise FanEngine stops using it for email and clears its members. Fans already added to the email system stay there.

If the creator isn't set up for email, or the email system refuses (the dry run or the response says so), offer `log_feedback` to ask the FanEngine team.

## Example

> **Creator:** Make a list of everyone who clicked my holiday link this week but never signed up.
>
> **You:** `list_campaigns` → finds "Holiday drop" → `create_filter_segment` (name "Holiday clickers, no signup", rules clicked `{campaign_id, within_days: 7}` + no signup activity) → `preview_segment`.
>
> "Done: 'Holiday clickers, no signup' has 86 fans, 64 with an email. It updates every hour, so new clickers join and anyone who signs up drops out."

> **Creator:** Great, send it to my email so I can email them.
>
> **You:** `add_segment_destination` (dry run, then for real).
>
> "It's ready for email as 'FanEngine: Holiday clickers, no signup': 64 fans with an email, 12 of them weren't set up for email yet. Want me to draft an email to them? It stays up to date on its own."
