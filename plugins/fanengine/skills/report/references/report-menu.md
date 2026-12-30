# Report menu

Load this in Step 3. Each report says what it answers, what data it needs (match it against Step 2), a suggested schedule, and a prompt template. Fill in everything in [brackets]; leave the rest as written.

Pick by business:

- **Sells products, merch or a checkout:** Daily sales pulse, Weekly sales recap, Second order tracker, Monthly best customers.
- **Sells tickets to shows or events:** Ticket sales pace, then the Weekly sales recap.
- **Growing an audience or a list:** Weekly fan growth, Follower growth.
- **Running a launch, drop or campaign:** Launch tracker, plus Email engagement if their email platform reports to FanEngine.

## Sales

### Daily sales pulse

- **Answers:** How did yesterday go?
- **Needs:** live sales (a source with orders in the last few days).
- **Schedule:** every day, early morning.

```
Using the FanEngine connector, give me my daily sales pulse for [business] for yesterday (midnight to midnight, [time zone]). Include:
1. Orders, revenue, average order value and number of buyers, compared with the same day last week (change in % and $).
2. Top 3 products by revenue.
3. Which discount codes and FanEngine links drove orders, with orders and revenue for each.
4. Any single order over [$ amount].
Start with a 3-line summary, then the details. If yesterday had no orders, say so in one line and show the last 7 days instead.
Counts and totals only. Don't include customer names, emails, phone numbers or addresses.
[Caveats]
```

### Weekly sales recap

- **Answers:** Is the business growing, and what's selling?
- **Needs:** live sales.
- **Schedule:** Monday morning.

```
Using the FanEngine connector, give me my weekly sales recap for [business] for last week (Monday to Sunday, [time zone]). Include:
1. Orders, revenue, average order value and number of buyers, compared with the week before and with the average of the 4 weeks before that.
2. New vs returning, compared with the week before: new buyers are those whose first order was in the week; returning buyers are all of the week's buyers minus the new ones. Buyers with no customer record are in neither group; say so if that leaves a gap.
3. Top 5 products by revenue and by number of buyers.
4. Top discount codes and FanEngine links by revenue.
5. Revenue by day, the best day, and anything unusual (a spike, a drop, a product that suddenly sold more).
Start with a 3-line summary of what changed and why it matters, then the tables.
Counts and totals only. Don't include customer names, emails, phone numbers or addresses.
[Caveats]
```

### Second order tracker

- **Answers:** Are first-time buyers coming back, and who's due to reorder?
- **Needs:** sales history going back at least 3 months.
- **Schedule:** Monday morning.

```
Using the FanEngine connector, show me how well [business] turns first-time buyers into repeat buyers, as of today ([time zone]):
1. Of the buyers whose first order was [30] to [90] days ago, what share have placed a second order? Compare with last week's report if you have it (an older group has had longer to reorder, so don't compare windows).
2. Roughly how many buyers placed their second order last week (Monday to Sunday): buyers with exactly 2 orders whose latest order was last week. Say it's an estimate, since it misses anyone who has already ordered a third time.
3. How many buyers are due to reorder: at least 1 order, and their last order was [55] to [75] days ago.
4. Buyers with 1, 2, and 3 or more orders (leave out buyers with 0 orders).
End with one suggestion for a reorder email or offer.
Counts and totals only. Don't include customer names, emails, phone numbers or addresses.
[Caveats]
```

### Monthly best customers

- **Answers:** Are my best customers growing or slipping away?
- **Needs:** sales history going back at least 9 months. With less, At risk and Lapsed stay empty; say so.
- **Schedule:** first Monday of the month.

```
Using the FanEngine connector, group [business]'s buyers by how recently they last ordered, how many orders they've placed and how much they've spent, as of today. Put each buyer in the first group that fits:
- Champions: 3 or more orders, last order within 6 months
- Loyal: 2 or more orders, last order within 9 months
- New: one order, placed within the last 90 days
- Fading: one order, placed 90 days to 9 months ago
- At risk, high spend: last order 9 or more months ago, spent [$ high] or more
- Lapsed: everyone else (at least 1 order, last order 9 or more months ago)
Leave out anyone with 0 orders. For each group, show the number of buyers, their total spend and average spend. If you have last month's report, compare with it; otherwise say the change can't be measured yet. Also show where Champions live (top 5 states or countries). End with one action for the group that needs attention most.
Counts and totals only. Don't include customer names, emails, phone numbers or addresses.
[Caveats]
```

## Tickets and live events

### Ticket sales pace

- **Answers:** How fast is each show selling?
- **Needs:** ticket sales (a ticketing source), and show dates set (check `list_events` for shows with no date; FanEngine sets those).
- **Schedule:** every day while tickets are on sale.

```
Using the FanEngine connector, give me ticket sales pace for [shows, or "my upcoming shows"] as of yesterday ([time zone]). For each show:
1. Tickets sold and revenue yesterday, compared with the day before and with the same number of days before the show for [a past show to compare with, or skip].
2. Running total of tickets and revenue, and days until the show.
3. Tickets by ticket type, and the top discount codes.
Start with a 3-line summary: which show is ahead, which is behind. If a show has no date in FanEngine, list it and skip its days-before-show numbers.
Counts and totals only. Don't include buyer names or contact details.
[Caveats]
```

## Audience

### Weekly fan growth

- **Answers:** Is my audience growing, and where are new fans coming from?
- **Needs:** fans arriving regularly (recent new fans), and ideally clicks or signups.
- **Schedule:** Monday morning.

```
Using the FanEngine connector, give me my weekly fan growth for last week (Monday to Sunday, [time zone]):
1. New fans, compared with the week before and the 4-week average.
2. New fans by where they were first seen (first_source), with fans from uploaded files and unknown ones listed apart. Point out a one-time jump from connecting a tool instead of calling it growth.
3. Fans captured by each of my accounts and pages. This can include people I already had, so it won't add up to new fans.
4. Clicks on my FanEngine links by platform.
5. How many of my buyers are on my email list, and how that changed.
End with one takeaway about which channel is growing fastest.
Counts only. Don't include fan names or contact details.
[Caveats]
```

### Follower growth

- **Answers:** Are my social accounts growing or losing followers?
- **Needs:** follower counts recorded more than once (`list_follower_snapshots`).
- **Schedule:** weekly.

```
Using the FanEngine connector, show follower counts for each of my social accounts: the latest count and its date, the change since about a week earlier, and the trend over the last 8 weeks. Flag any account that lost followers. Compare follower growth with new fans in FanEngine over the same period, to show how well followers turn into fans I can reach.
Counts only.
[Caveats]
```

## Campaigns and launches

### Launch tracker

- **Answers:** Which posts, links and codes are working while the launch is live?
- **Needs:** FanEngine tracked links or discount codes for the launch, and live sales.
- **Schedule:** every day from [start date] to [end date].

```
Using the FanEngine connector, give me my [launch name] tracker for yesterday and as a running total since [start date] ([time zone]):
1. Clicks on the launch links, by link and by platform.
2. New fans and signups from the launch's flows or pages.
3. Orders and revenue credited to each launch link and discount code.
4. Total orders and revenue for the day, so I can see how much the tracked links explain.
End with the best and worst performing link or post, and one suggestion for what to push today.
Counts and totals only. Don't include customer names or contact details.
[Caveats]
```

### Email engagement

- **Answers:** Are my emails landing and getting clicks?
- **Needs:** email activity in FanEngine (an email platform reporting opens and clicks).
- **Schedule:** Monday morning.

```
Using the FanEngine connector, summarize last week's email engagement (Monday to Sunday, [time zone]): opens, clicks, unsubscribes and spam complaints, by campaign where known, compared with the 4-week average. Flag any campaign with unusually high unsubscribes or complaints.
Counts only. Don't include subscriber names or emails.
[Caveats]
```

## Alert clause

For "tell me only when something's off", replace the report's summary line with:

```
Compare each number with its average over the previous 4 [days / weeks]. If nothing moved more than [25]%, reply with one line: "Nothing unusual." Otherwise list only the numbers that moved, how much, and the most likely reason from the data.
```

## Caveats

Add the ones that apply to their data as the prompt's last lines, so every run says them:

- Revenue is gross: refunds aren't taken out. A net figure (revenue minus refunds on non-affiliate sales) is available if they ask.
- Link revenue only counts orders FanEngine could credit to the link. Discount codes fill some of the gap.
- Imported sales history is dated by its import file. One-time imports of totals (snapshots) aren't real sales in that period; leave them out of period comparisons.
- Product numbers can be partial if an import only kept one product per order.
- A buyer's order count and first order leave out imported lifetime totals (snapshots), but their last order date and total spend include them. Items bought together count as one order, and refunded orders still count.
- Instagram and YouTube follower counts update daily once data collection is approved. Other platforms' counts are only as frequent as they're recorded. YouTube rounds counts of 1,000 and up down to their first three digits (1,234 shows as 1,230), so a small drop after an exact count isn't lost subscribers.
- Ticket counts from a file with no quantity column count one ticket per row.

## Not available yet

Say so plainly if they ask, and offer to send FanEngine a note:

- **Revenue split between new and returning buyers.** Buyer counts work; splitting revenue by them doesn't yet.
- **Average days between orders**, and **what a buyer bought last** (for example, reorders broken down by product).
- **Low-stock or inventory alerts.** FanEngine doesn't receive inventory.
- **Abandoned carts.**
- **Subscription metrics** (subscribers, churn, recurring revenue), unless their subscription platform's members are imported as a program.
- **Lists of individual customers** in a scheduled report. Reports stay counts and totals.
