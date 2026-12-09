---
name: promotion-sources
description: "Use for 'which partner or talent drove the most clicks', 'is Instagram or TikTok working better': clicks by poster, platform, and placement."
---

<!-- Generated from fanengine-next-app (src/app/api/mcp/_lib/skills) by `npm run skills:export`. Edit it there, not here. -->

# Promotion sources

This works for clicks on tracked short links (go.myfanengine.com/l/...), which know their poster, account, and placement.

- Older long-form links and clicks reported by other tools don't record a poster, so they show as a blank group. Mention the share if it's large; it isn't missing data.
- **Poster** is WHO (`poster.name`, `poster.kind`: own, talent, network, partner). **Account or site** is WHERE (`account_or_site.platform`, `account_or_site.identifier` for the specific handle). **Placement** is the spot (bio, post, story...).
- To see the registry of posters and their accounts, call list_posters.

## Recipes

The dates in these recipes are placeholders, not defaults: replace every date with the period the user asked about. If they gave no period, drop the date filter or state the period you chose. Keep the shape; raise `limit` if a wider range could return more rows.

### Which posters drove the most clicks?

Call `aggregate` with:

```json
{
  "entity": "click",
  "filters": [
    {
      "field": "link_id",
      "op": "not_null"
    }
  ],
  "group_by": [
    "poster.name"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 15
}
```

The link_id filter limits this to tracked short links, which are the clicks that know their poster.

### Which platforms and placements work best?

Call `aggregate` with:

```json
{
  "entity": "click",
  "filters": [
    {
      "field": "link_id",
      "op": "not_null"
    }
  ],
  "group_by": [
    "account_or_site.platform",
    "link.placement"
  ],
  "metrics": [
    {
      "fn": "count"
    }
  ],
  "limit": 30
}
```
