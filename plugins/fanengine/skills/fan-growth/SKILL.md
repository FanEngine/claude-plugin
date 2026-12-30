---
name: fan-growth
description: "Use for 'how many new fans', 'where are new fans coming from', 'is my list growing', 'where are my fans', 'how well do my followers convert': new fans over time and by source, fans by location, fans captured per account, and follower conversion."
---


# Fan growth

A fan's `created_at` is when FanEngine first recorded them. Fans from a spreadsheet import are all dated the day of the import, so a month with a sudden, unusually large count is usually an import rather than real growth. Point that out instead of reporting it as growth.

- New fans per period: group fans by `created_at` bucketed by month (week for recent trends).
- New fans by source: group fans by `first_source`, filtered on `created_at` for the period. Each fan counts once, under the first place FanEngine saw them, and keeps that source when they turn up elsewhere later (a follower who gives an email in a DM flow stays a follower). describe_schema lists the values. Sources ending in `_follower` or `_file` came from uploaded files and are dated the day of the upload, so report them on their own line. The first sync after connecting a tool or turning on comment collection (`circle`, `stripe`, `shopify`, `tixr`, `kit`, `*_comment`) can also date existing people to that day: call a one-time spike in one of these the connection, not growth. For Instagram as a whole, give `instagram_comment` and, next to it, `dm_flow` (usually Instagram, but the source doesn't record which app the DM came from), with uploaded Instagram files apart. `email_file` and `unknown` mean the original source isn't known; say so instead of guessing. A blank source is a fan FanEngine hasn't labeled yet: show it as "not labeled yet" so the parts add up.
- Growth of a specific program (newsletter, paid tier): use memberships instead; see the audience-and-programs skill.
- Fans per account: aggregate `fan_account` grouped by `account_or_site.identifier`, filtered on `kind` (`captured_via` for fans an account's flow or site captured, `follows` for fans seen in its follower export) and on `first_observed_at` for a period. For current followers add `unfollowed_at` `is_null`.
- New followers by the day they followed: aggregate `fan_account` with `kind` `follows`, filtered and grouped on `followed_at` (recipe below). `followed_at` comes from the follow date in the creator's follower files, so it's empty for follows no imported file dated, and for fans from files without a follow date column. Never use `first_observed_at` for this: for follows it's the date of the file, not of the follow. Day buckets are UTC days. For one day in the creator's own time zone, filter `followed_at` from that midnight to the next with the zone's offset (e.g. `2026-12-17T00:00:00-08:00` for Pacific) instead of bucketing. The counts include people who have since unfollowed; add `unfollowed_at` `is_null` for only those still following.
- Follower churn (who unfollowed, new followers, renamed handles): list_follower_changes, for accounts whose follower exports are imported as full lists. Without export_id it lists each full list with its counts; with export_id it returns the fans behind them. No lists means no full list was imported yet, so unfollows can't be known.
- Follower conversion (fans captured ÷ followers): the numerator is fans first captured via an account in the period (the recipe below). The denominator is that account's follower count at the start of the period, from list_follower_snapshots with `as_of` set to the start date. Instagram and YouTube counts are collected daily once data collection is approved (YouTube rounds counts of 1,000 and up down to their first three digits, so 1,234 shows as 1,230); the rest are recorded by hand on different dates. So check each row's date and `stale` flag, and name any account with no snapshot rather than treating it as zero followers.
- Location: `state` and `country` are only as complete as the data that was imported. A blank group means no location on file; mention it if it's a large share.

## Recipes

The dates in these recipes are placeholders, not defaults: replace every date with the period the user asked about. If they gave no period, drop the date filter or state the period you chose. Keep the shape; raise `limit` if a wider range could return more rows.

### How many people followed my accounts each day last week?

Call `aggregate` with:

```json
{
  "entity": "fan_account",
  "filters": [
    {
      "field": "kind",
      "op": "=",
      "value": "follows"
    },
    {
      "field": "followed_at",
      "op": ">=",
      "value": "2026-12-11"
    },
    {
      "field": "followed_at",
      "op": "<",
      "value": "2026-12-18"
    }
  ],
  "group_by": [
    "account_or_site.identifier",
    "followed_at:day"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "order_by": {
    "field": "followed_at_day",
    "dir": "asc"
  },
  "limit": 100
}
```

Days are UTC. If every count is zero or the account is missing, no imported follower file for it had a follow date column.

### How many new fans did I add each month?

Call `aggregate` with:

```json
{
  "entity": "fan",
  "filters": [
    {
      "field": "created_at",
      "op": ">=",
      "value": "2026-01-01"
    }
  ],
  "group_by": [
    "created_at:month"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "order_by": {
    "field": "created_at_month",
    "dir": "asc"
  },
  "limit": 36
}
```

Ordered oldest first, so a long range with a low limit drops the newest months; keep the limit above the number of months.

### Where did my new fans come from last week?

Call `aggregate` with:

```json
{
  "entity": "fan",
  "filters": [
    {
      "field": "created_at",
      "op": ">=",
      "value": "2026-12-21"
    },
    {
      "field": "created_at",
      "op": "<",
      "value": "2026-12-28"
    }
  ],
  "group_by": [
    "first_source"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 30
}
```

Give connected tools and pages first, then uploads (names ending in _follower or _file) as their own line, then unknown and not labeled yet.

### Which states do most of my fans live in?

Call `aggregate` with:

```json
{
  "entity": "fan",
  "group_by": [
    "state"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 15
}
```

Use country instead of state for international audiences.

### How many fans did each of my accounts capture?

Call `aggregate` with:

```json
{
  "entity": "fan_account",
  "filters": [
    {
      "field": "kind",
      "op": "=",
      "value": "captured_via"
    },
    {
      "field": "first_observed_at",
      "op": ">=",
      "value": "2026-01-01"
    }
  ],
  "group_by": [
    "account_or_site.identifier"
  ],
  "metrics": [
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ],
  "limit": 20
}
```

Add account_or_site.platform as a second group_by to tell same-named handles apart. For follower conversion, divide by each account's follower count from list_follower_snapshots.
