---
name: report
description: "Set up recurring reports from a creator's FanEngine data: pick reports that fit their business and the data they have, write each one as a ready-to-run prompt, run it once now, and schedule it in their own assistant (daily, weekly or monthly). Use when someone says \"set up a report\", \"send me my numbers every Monday\", \"I want a daily sales report\", \"automate my reporting\", \"schedule a weekly report\", or \"alert me when sales drop\"."
allowed-tools: Read
---

<!-- Generated from fanengine-next-app (src/app/api/mcp/_lib/skills) by `npm run skills:export`. Edit it there, not here. -->

# Set up FanEngine reports

Help a creator, or a manager working for one, set up reports that run on their own: a daily pulse, a weekly recap, a monthly look at their best fans. Each report is a prompt their assistant runs on a schedule with the FanEngine connector, so the numbers are always fresh and nobody rebuilds anything.

Offer only reports their data can answer today. A report that comes back empty every week teaches them to ignore it.

## How to talk to them

- Plain words, one step at a time. Use the names on the FanEngine screens, never tool or field names.
- Recommend starting with two or three reports. More can come once those feel useful.
- Fan contact details are masked by FanEngine, and reports never include them: counts and totals only.

## Step 1: Check the connector

Call `describe_schema`. If it fails or there are no FanEngine tools, they need to connect first: point them to FanEngine's setup skill (`onboard`) and stop.

## Step 2: See what data they have

Run these to learn which reports are possible:

1. Fans: `aggregate` entity `fan`, metric `count`, plus `max` of `created_at`.
2. Sales: `aggregate` entity `purchase`, group by `source`, metrics `count_distinct` of `order_id`, `sum` of `revenue_amount`, `sum` of `quantity`, `max` of `purchased_at`.
3. Activity: `aggregate` entity `fan_activity`, group by `platform`, metrics `count`, `max` of `occurred_at`.
4. Clicks: `aggregate` entity `click`, metric `count`, `max` of `clicked_at`.
5. If sales come from a ticketing platform: `list_events`. If they ask about followers: `list_follower_snapshots`.

A source with data in the last few days is live. One whose newest date is weeks old came from a one-time upload, so a daily or weekly report on it will show nothing new. Say so.

## Step 3: Pick the reports

Ask what they want to keep an eye on, and what decisions the numbers should help with (a launch, a restock, which posts to repeat, who to invite to something). Then load `references/report-menu.md` and propose two or three reports that match their business and their data. For each, say in one line what it answers and when it would run.

If something they want isn't possible yet, say so plainly and why (the menu's **Not available yet** list), and offer to send FanEngine a note with `log_feedback` (show the note first, send only after they say yes). Don't build a report around data that isn't there.

## Step 4: Write each prompt

Fill in the report's template from the menu with their details: their business name, time zone, the days and times, thresholds (for example what counts as a big order), and the links, codes or shows to watch. Keep the template's shape:

- Starts with "Using the FanEngine connector".
- Names the exact period in their time zone ("yesterday, midnight to midnight"; "last week, Monday to Sunday").
- Compares with the period before, and with the average of the 4 before that, so a change stands out.
- Opens with a 3-line summary, then the details.
- Says what to do on an empty period (one line, then the last 7 days instead).
- Ends with "Counts and totals only. Don't include customer names, emails, phone numbers or addresses."
- Lists the caveats that apply to their data (from the menu), so a scheduled run doesn't overstate anything.

If they want alerts instead of digests, add the menu's **Alert clause**: the report stays quiet unless a number moves past a threshold.

## Step 5: Run it now

Run each prompt yourself, in this conversation, and show the result. This proves the numbers come back and lets them adjust the wording before anything is scheduled. If a number looks wrong or empty, fix the prompt now. If the data itself looks wrong, offer a note to FanEngine.

## Step 6: Schedule it

Load `references/scheduling.md` and walk them through setting up each prompt as a scheduled task in their assistant. Give each prompt in its own copyable block, with its schedule underneath. Space schedules a few minutes apart.

Delivery: if they want it in Slack, email or text, and their assistant has that connector, add one line to the end of the prompt ("Post the result to #my-reports"). Otherwise the result appears in their assistant, which can notify them.

## Step 7: Wrap up

List what's set up: each report, when it runs, and where it goes. Suggest they look again in two weeks and drop anything they don't read. Remind them not to export customer lists to their own computer.
