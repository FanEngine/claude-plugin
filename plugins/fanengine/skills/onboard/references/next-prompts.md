# What to try next

Load this the first time something lands and looks right, and use it after each import or connection. It turns "your file is in" into a question they can ask right away.

## How to offer it

1. Confirm what landed in one line, with the count: "Your store orders are in: 1,840 orders since March."
2. Offer **one** prompt from the matching table, written out so they can copy it, and offer to run it now. Mention a second only if they want another.
3. Fill in the prompt with their own store, list, show or account name. For a manager, use the creator's name instead of "my". Leave out fans' names and contact details.
4. When they say yes, answer it: `read_skill` for `fanengine-basics` (once per conversation), then the skill in the table.

**Check before you offer.** Only suggest a prompt whose "Needs" is met by what's in FanEngine now, from the counts you already have. A first question that comes back empty is worse than no suggestion. If nothing in the table fits and fans are in, use "How many fans do I have, and how many have an email?" (`audience-and-programs`).

If what they sent is still waiting to be imported, don't offer to run anything on it. You can give one prompt for later, and say it will work once the file is in. If something is broken, fix that first.

## Orders (store, checkout)

| Prompt | Needs | Answer with |
|---|---|---|
| Who are my top repeat buyers? | Buyers with 2 or more orders | `audience-and-programs`: `list_fans` in its default order (highest revenue first), keeping those whose `order_count` is 2 or more. Show a handful. Don't filter on `order_count`, which is slow for a big list |
| What are my best-selling products? | Product names in the file | `revenue-breakdown` |
| How much did I make each month this year? | Real order dates | `revenue-breakdown` |
| How many of last month's buyers were new, and how many came back? | Orders from before last month too | `fanengine-basics` (orders per buyer) |

## Affiliate sales

| Prompt | Needs | Answer with |
|---|---|---|
| Which products earned me the most commission? | Product names and commissions | `revenue-breakdown`, only affiliate sales |
| How much commission did I earn each month? | Sale dates | `revenue-breakdown`, only affiliate sales |
| Which affiliate platform pays me the most? | Two or more platforms in | `revenue-breakdown`, only affiliate sales, grouped by `source` |

Affiliate files usually don't say who bought, so don't suggest a question about buyers. Commission is before returns are taken out; say so with the answer.

## Followers

| Prompt | Needs | Answer with |
|---|---|---|
| How many people followed me each day last week? | Follow dates in the export, and an export from after that week | `fan-growth` |
| Who unfollowed me since my last export? | Two full follower lists for the same account | `fan-growth` |
| Do my followers or non-followers comment more? | Social comments switched on, with comments collected | `fan-comments` |

After a first follower export, say that unfollows show up from the second one on.

## Email list

| Prompt | Needs | Answer with |
|---|---|---|
| How many of my buyers are on my email list? | Orders with buyer emails, and the list saved as a program | `audience-and-programs` |
| Which buyers aren't on my email list yet? | The same | `audience-and-programs` (a count) |
| How many people joined my list each month? | The list saved as a program, with signup dates in the file | `audience-and-programs` |
| Where do most of my subscribers live? | The list saved as a program, with state or country in the file | `audience-and-programs`: fans on the list (the `membership` option, with the list's `program.name`), grouped by `state` |

If the list is in and orders aren't, the first prompt is the reason to send orders next.

## Members and paid subscribers

| Prompt | Needs | Answer with |
|---|---|---|
| How many active members do I have, free and paid? | Members in | `audience-and-programs` |
| Which membership earns me the most? | Payments tied to a program | `revenue-breakdown` |

Don't suggest "am I losing members" after one member export. It takes a second one to see who left.

## Tickets

| Prompt | Needs | Answer with |
|---|---|---|
| How many tickets have I sold for each show? | Orders tied to shows | `fanengine-basics` (tickets sold) |
| How fast is each show selling compared with my last one? | Two or more shows with dates set | `report` (ticket sales pace) |

## Comments, DMs and email activity

| Prompt | Needs | Answer with |
|---|---|---|
| What are people saying about my latest post? | Social comments switched on, with comments collected | `fan-comments` |
| Which ManyChat flow brought in the most people? | ManyChat activity with flow names | `aggregate` fan_activity, `platform` = `manychat`, grouped by `external_campaign_name`, distinct fans |
| Which campaign got the most opens and clicks? | Email opens or clicks credited to a campaign (Kit doesn't send these) | `campaign-performance` |

## When their data is in

For onboarding, once both must-haves are in and they don't want to add more now. Elsewhere, only if they ask what else they can do. Fans now match across platforms, so move from questions to action, one offer per message and in this order:

1. **A group of fans:** "Make a segment of buyers who haven't ordered in 90 days." Use the `segments` skill.
2. **An email to them:** "Draft an email to that segment." Use the `emails` skill. If email isn't set up for them yet, FanEngine sets it up: offer to send a note.
3. **A ManyChat flow:** "Set up a comment keyword that sends my link." Use the `manychat` skill. They need ManyChat Pro.
4. **A regular report:** "Send me my sales every Monday." Use the `report` skill.
