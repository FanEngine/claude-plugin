---
name: campaign-performance
description: "Use for 'did my launch work', 'which campaign drove the most sales or clicks': clicks, unique clickers, engagement, and revenue credited to each campaign."
---


# Campaign performance

Look at three things per campaign, in this order: reach (clicks), engagement (fan activity like email opens and clicks), and outcome (revenue credited to it).

- **Clicks** count every click, including repeats by the same fan. **Unique clickers** only counts known fans, and social links are usually anonymous, so unique clickers can be much lower than clicks. Say so if the gap is large.
- **Credited revenue**: `direct` (e.g. a discount code at checkout) plus `implied` (bought shortly after clicking the campaign's link). Implied is an estimate; mention that when it's most of the total.
- **Discount codes**: stored uppercase, so filter with uppercase values. Only Shopify, Stripe and Tixr orders using a code registered on a campaign (list_campaigns shows each campaign's codes) are credited `direct` at checkout; imported spreadsheet rows keep the code but are credited later, like any other import. One order can span several purchase rows, so count orders with count_distinct on `order_id`, not count.
- **Emails sent from FanEngine** each have their own campaign, named after the email. For one email, call email_results: it gives the email system's opens, clicks, bounces and unsubscribes together with FanEngine's clicks, sign-ups and credited revenue. The recipes below compare emails with every other campaign.
- To focus on one campaign, filter on `campaign.name` (use `like` with % for a partial name). Call list_campaigns only if the name is ambiguous.

## Recipes

The dates in these recipes are placeholders, not defaults: replace every date with the period the user asked about. If they gave no period, drop the date filter or state the period you chose. Keep the shape; raise `limit` if a wider range could return more rows.

### Which campaigns got the most clicks, and from how many fans?

Call `aggregate` with:

```json
{
  "entity": "click",
  "filters": [
    {
      "field": "clicked_at",
      "op": ">=",
      "value": "2026-01-01"
    }
  ],
  "group_by": [
    "campaign.name"
  ],
  "metrics": [
    {
      "fn": "count"
    },
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ],
  "limit": 15
}
```

count_distinct_fan_id is unique known clickers; anonymous clicks raise count but not this.

### Which campaigns drove the most revenue, and how was it credited?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "filters": [
    {
      "field": "campaign_id",
      "op": "not_null"
    }
  ],
  "group_by": [
    "campaign.name",
    "attribution_type"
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
  "limit": 30
}
```

Add direct and implied per campaign for its total.

### How much did each discount code bring in?

Call `aggregate` with:

```json
{
  "entity": "purchase",
  "filters": [
    {
      "field": "discount_code",
      "op": "not_null"
    }
  ],
  "group_by": [
    "discount_code"
  ],
  "metrics": [
    {
      "fn": "sum",
      "field": "revenue_amount"
    },
    {
      "fn": "count_distinct",
      "field": "order_id"
    }
  ],
  "limit": 30
}
```

count_distinct_order_id is the number of orders. Call list_campaigns to see which campaign a code belongs to.

### How did fans engage with a campaign (opens, clicks, signups)?

Call `aggregate` with:

```json
{
  "entity": "fan_activity",
  "filters": [
    {
      "field": "campaign_id",
      "op": "not_null"
    }
  ],
  "group_by": [
    "campaign.name",
    "type"
  ],
  "metrics": [
    {
      "fn": "count"
    },
    {
      "fn": "count_distinct",
      "field": "fan_id"
    }
  ],
  "limit": 40
}
```

Add a campaign.name filter to focus on one campaign. Activity types come from the connected tools (e.g. email opens and clicks).
