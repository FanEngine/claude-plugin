---
name: revenue-breakdown
description: "Use for 'how much did I make', 'what sells best', 'which program earns the most': revenue over time, by program, and by product. For revenue per campaign, use campaign-performance."
---

<!-- Generated from fanengine-next-app (src/app/api/mcp/_lib/skills) by `npm run skills:export`. Edit it there, not here. -->

# Revenue breakdown

All revenue is gross (refunds not deducted), summed from `purchase.revenue_amount` (commission on affiliate sales; see fanengine-basics).

- **Program revenue** only covers purchases linked to a program membership (typically paid tiers and courses imported with their program). A blank program means "not linked to a program": usually one-off product sales and store orders, but also any import that wasn't tied to a program. Break those down by product instead. Free programs have no revenue; for free vs paid member counts use the audience-and-programs skill.
- **Snapshot revenue**: platforms imported as member snapshots record lifetime-to-date totals stamped with the import date, so they show up as one big month rather than real monthly sales. If a monthly series has a suspicious spike, check the split by attribution type (the `snapshot` share) before explaining it.
- For "this month vs last month", run one query grouped by month rather than two.
- For revenue by discount code, see the campaign-performance skill.

## Recipes

The dates in these recipes are placeholders, not defaults: replace every date with the period the user asked about. If they gave no period, drop the date filter or state the period you chose. Keep the shape; raise `limit` if a wider range could return more rows.

### How much revenue did I make each month?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "filters": [
    {
      "field": "purchased_at",
      "op": ">=",
      "value": "2026-01-01"
    }
  ],
  "group_by": [
    "purchased_at:month"
  ],
  "metrics": [
    {
      "fn": "sum",
      "field": "revenue_amount"
    },
    {
      "fn": "count"
    }
  ],
  "order_by": {
    "field": "purchased_at_month",
    "dir": "asc"
  },
  "limit": 36
}
```

count is the number of purchase records. To check for snapshot imports distorting a month, add attribution_type as a second group_by.

### Which programs make me the most money?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "group_by": [
    "program.name"
  ],
  "metrics": [
    {
      "fn": "sum",
      "field": "revenue_amount"
    },
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ],
  "limit": 20
}
```

count_distinct_fan_id is the number of paying fans. The blank group is purchases not linked to a program; use the product recipe for those.

### What are my best-selling products?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "group_by": [
    "product.name"
  ],
  "metrics": [
    {
      "fn": "sum",
      "field": "revenue_amount"
    },
    {
      "fn": "count"
    }
  ],
  "limit": 10
}
```

Group by product.category instead for a coarser view (merch vs coaching vs affiliate).
