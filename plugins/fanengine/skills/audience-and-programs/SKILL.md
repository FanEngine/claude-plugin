---
name: audience-and-programs
description: "Use for 'how engaged is my audience', 'how many paid members do I have', 'who are my biggest spenders', 'am I losing members', 'how many of my buyers are on my list': engagement segments, members per program, new and lost members, buyers on and off the email list."
---

<!-- Generated from fanengine-next-app (src/app/api/mcp/_lib/skills) by `npm run skills:export`. Edit it there, not here. -->

# Audience and programs

- **Engagement segments** are score bands describing engagement right now, not a trend, and not purchase status (see fanengine-basics). To count paying fans, count distinct fan_id on purchases instead.
- **Members** are memberships with status `active`. `ended` and `opted_out` are history: use them for churn and unsubscribes.
- **Churn needs more than one snapshot.** For import-fed programs (a Substack or Patreon member export), FanEngine only learns that someone left when a later import no longer includes them. Before answering any "am I losing members", "has anyone unsubscribed", or "is everyone still subscribed" question, run the snapshot check recipe below. If a program's memberships were all last seen on one day, there has been only one import: say churn can't be measured yet (it will be after the next import), and offer what you can answer (current members, signups over time). Never report "no one has left" from a single snapshot. Programs fed by signups (landing pages, webhooks) record each member as they join, so this check doesn't apply to them.
- A fan can be in several programs, so member counts across programs can add up to more than the fan count. Say so if you show a total.
- Memberships imported from a spreadsheet without their own start dates are dated the day of the import, so a big one-month jump in new members is usually an import.
- **Buyers and the email list**: pass `membership` to aggregate (`has: true` = on the list, `has: false` = not on it yet; describe_schema has the rules).
  1. Find the list first: run the free-programs recipe below. If exactly one free program is plausibly the email list, use it. If there are several (a newsletter, a free community, a free course), ask the creator which they mean rather than counting them all.
  2. Filter on that program's exact `program.name`, and name it in the answer ("312 of your buyers are on your Weekly Letter list").
  3. Count buyers with count_distinct on fan_id; plain count is purchases.
  4. "Not on the list" includes people who unsubscribed or left. Say so, and offer to split them out with a status filter (`ended`, `opted_out`).
  5. Anonymous buyers (no fan record) are in neither count, so on + not on can be fewer than all buyers. Count them with a `fan_id` `is_null` filter on purchase if the creator wants the full picture.
- **Contact coverage**: to count fans with (or without) an email, phone, or social handle, filter that field with `not_null` (or `is_null`). Values stay hidden; only the count comes back.
- **Biggest spenders**: call list_fans, which returns fans ordered by total revenue by default (contact details masked). Show a handful; don't dump the list.

## Recipes

The dates in these recipes are placeholders, not defaults: replace every date with the period the user asked about. If they gave no period, drop the date filter or state the period you chose. Keep the shape; raise `limit` if a wider range could return more rows.

### How is my audience split by engagement segment?

Call `aggregate` with:

```json
{
  "entity": "fan",
  "group_by": [
    "segment"
  ],
  "metrics": [
    {
      "fn": "count"
    },
    {
      "fn": "avg",
      "field": "fan_score"
    },
    {
      "fn": "sum",
      "field": "total_revenue"
    }
  ],
  "limit": 10
}
```

sum_total_revenue shows which segments the money comes from: lifetime revenue, same definition as purchase revenue_amount (gross of refunds).

### How many active members does each program have, free vs paid?

Call `aggregate` with:

```json
{
  "entity": "membership",
  "filters": [
    {
      "field": "status",
      "op": "=",
      "value": "active"
    }
  ],
  "group_by": [
    "program.is_paid",
    "program.name"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 30
}
```

### How many new members did a program get each month?

Call `aggregate` with:

```json
{
  "entity": "membership",
  "filters": [
    {
      "field": "started_at",
      "op": ">=",
      "value": "2026-01-01"
    }
  ],
  "group_by": [
    "started_at:month",
    "program.name"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "order_by": {
    "field": "started_at_month",
    "dir": "asc"
  },
  "limit": 60
}
```

Add a program.name filter for a single program.

### How many snapshot imports has FanEngine seen for each program? (run before any churn question)

Call `aggregate` with:

```json
{
  "entity": "membership",
  "group_by": [
    "program.name",
    "last_seen_at:day"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "order_by": {
    "field": "last_seen_at_day",
    "dir": "asc"
  },
  "limit": 100
}
```

Each import stamps the members it sees with that day. One distinct day for an import-fed program means a single snapshot, so churn is unknown. Several days means later imports happened and ended counts are meaningful. A blank day means memberships that never came from an import.

### Am I losing members? (ended and opted-out memberships per program; only after the snapshot check)

Call `aggregate` with:

```json
{
  "entity": "membership",
  "filters": [
    {
      "field": "status",
      "op": "in",
      "value": [
        "ended",
        "opted_out"
      ]
    }
  ],
  "group_by": [
    "program.name",
    "status"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 40
}
```

Only meaningful for programs the snapshot check shows were imported more than once (or that collect signups directly). Zero here after a single snapshot means unknown, not no churn. Otherwise compare against active counts for a rough churn share per program.

### Which of my programs could be my email list? (run before any buyers-on-my-list question)

Call `aggregate` with:

```json
{
  "entity": "membership",
  "filters": [
    {
      "field": "status",
      "op": "=",
      "value": "active"
    }
  ],
  "group_by": [
    "program.is_paid",
    "program.name"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 30
}
```

Programs with their active member counts; the free ones (program_is_paid false) are the email-list candidates. Use the exact program_name in the recipes below.

### How many of my buyers are on my email list?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "membership": {
    "has": true,
    "filters": [
      {
        "field": "program.is_paid",
        "op": "=",
        "value": false
      }
    ]
  },
  "metrics": [
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ]
}
```

As written this counts buyers in ANY free program, which is only right when the creator has one. Replace the filter with {field: 'program.name', op: '=', value: '<the list>'} from the recipe above. Add a purchased_at or source filter to narrow the buyers (e.g. recent Shopify buyers).

### How many of my buyers aren't on my email list yet?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "membership": {
    "has": false,
    "filters": [
      {
        "field": "program.is_paid",
        "op": "=",
        "value": false
      }
    ]
  },
  "group_by": [
    "fan.segment"
  ],
  "metrics": [
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ],
  "limit": 10
}
```

Identified buyers with no active membership in the list: the people to invite, including anyone who unsubscribed. Swap in the list's program.name as above. Grouped by segment so the creator can see who to start with; drop the group_by for one total.

### How many of my fans have a phone number?

Call `aggregate` with:

```json
{
  "entity": "fan",
  "filters": [
    {
      "field": "phone",
      "op": "not_null"
    }
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ]
}
```

Swap phone for email, instagram_handle, tiktok_handle, or youtube_handle; use is_null for fans without one.
