---
name: onboard
description: "First-time setup in FanEngine for a creator or manager, in one sitting: check the FanEngine connector, see where their data stands, connect their platforms, send their files, check what landed, and get a first answer from their own data. Use when someone is new or just got access and says \"get me set up in FanEngine\", \"help me onboard\", \"I'm new to FanEngine\", \"I just got access to FanEngine, what do I do\", or \"how do I get my data into FanEngine\"."
allowed-tools: Read
---


# Get set up in FanEngine

Walk a creator, or a manager working for one, from "just connected" to seeing their own data in FanEngine. Every step is something they can do themselves. Where a step needs the FanEngine team, say so plainly and keep going with the rest.

**One task, not onboarding?** If they ask for one specific thing ("connect my Stripe", "did my upload work"), do just that step (Step 3, Step 5, or the `send-file` skill for a file) and offer the rest afterwards. Don't run the whole flow on them.

## How to talk to them

- Plain words, second person, one step at a time. Say what's next and why, and roughly how long it takes.
- Use the names on the FanEngine screens: **Data Import**, **Send files to FanEngine**, **CSV upload**, **Integrations**, **Overview**. Tool names, field names and status codes (`aggregate`, `no_rows`, "rolled back") are for you, never for them.
- **One data ask at a time.** Never hand them a list of files to collect. Ask for one thing, get it in, show them what it's good for, then ask for the next.
- If they use a technical word you'd otherwise avoid (webhook, API key), explain it in one line the first time.

## Use only FanEngine

Use only FanEngine's tools for onboarding. Never call other connectors the user happens to have (notes apps, docs, drives, email, calendars), even to save a checklist or a recap: their fan data and setup details stay between them and FanEngine. If something would help outside FanEngine, say it in the chat and let them copy it.

## Fan data and secrets

- **Never ask for a key, secret or password in chat.** Keys go straight from the other platform into the FanEngine screen. If one gets pasted anyway, tell them to treat it as exposed: delete it in the platform it came from and make a new one.
- **Fan contact details come back masked** (j***@gmail.com). That's on purpose. Never ask for unmasked emails or phone numbers.
- **Don't ask for their files in the chat.** Files go straight to FanEngine (Step 4). Ask for counts instead (rows, orders, date range), which their spreadsheet or the platform's export screen shows. If they attach a file anyway, use it only for counts and columns, never read fans back into the chat, and don't save it anywhere.
- **Fan data files don't belong on personal machines.** Remind them once, at the end, to delete exported files from their computer.

## Step 1: Check the connector

**Always start here, every time, before anything else: call `describe_schema`.** This applies to every caller (creator, manager or FanEngine team) and to returning users too. Don't skip it because FanEngine tools appear to be available; the call is what confirms the connection works and who it's for. If it works, FanEngine is connected; go to Step 2.

If you have no FanEngine tools, or the call fails with a sign-in error, help them connect: load the guide for the assistant they're using, `references/connect-claude.md` (Claude) or `references/connect-chatgpt.md` (ChatGPT), and walk them through it. Once connected, they start a **new chat** and say "Help me get set up in FanEngine", which picks this up again at Step 1.

If they can't sign in to FanEngine at all, you can't send the team a note yet (that needs the connector). Tell them to reply to their FanEngine invite email, or contact whoever invited them.

A **manager** connection is tied to one creator, the one picked when connecting. To work for another creator, they add a separate connection. Name the creator whenever it matters ("for <creator>").

## Step 2: See where they stand

Look before asking. These numbers are the "before" picture for Step 5:

1. Fans: `aggregate` entity `fan`, metric `count`.
2. Purchases by source: `aggregate` entity `purchase`, group by `source`, metrics `count`, `sum` of `revenue_amount`, `max` of `purchased_at`.
3. Activity by platform: `aggregate` entity `fan_activity`, group by `platform`, metrics `count`, `max` of `occurred_at`.
4. Uploads: `list_imports`, limit 10.

Tell them in two or three lines what FanEngine already has and how recent it is. A platform with recent data is already flowing. If everything is empty, say that's expected for a new account. If they're coming back to finish, these same numbers show what changed since last time.

Then ask which platforms they use for their email list or newsletter; for selling (store, checkout, tickets, memberships); for social and DMs (ManyChat, for example); and anything else holding fan names, emails or orders. Managers: also ask who holds the login for each, since connecting needs that person.

Put their platforms in order yourself: **the two must-haves first, their main email list and their purchase history**, then a follower export for each social account, then the rest. Tell them only the first one and roughly how many come after it, not the whole list. Finish what can be finished today on each one before you ask for the next, so the session is useful even if it ends early. A file that has arrived and is waiting for the FanEngine team to import it counts as finished for now: say so, move on, and check it once it's in.

## Step 3: Connect a platform

Load `references/integrations.md` and find the platform. It says what the connection brings in, whether it brings in history, who can set it up, and how to check it worked. Three cases:

- **They can connect it:** they open the platform's page on **Data Import → Integrations** and follow its numbered steps. You explain anything confusing. If someone else holds the login (a developer, or the creator for a manager), suggest sending them the page.
- **The FanEngine team sets it up:** say so, offer to send a note (see **Sending something to FanEngine**), and move on.
- **No connection exists:** send a file instead (Step 4).

"Connected" on the page only means the key is saved. It's done when data shows up: run the check in `references/integrations.md`, or note when the first data should arrive and check again later in the session.

## Step 4: Send a file

Load `references/data-files.md` and follow it: which file to ask for, where to find it, what to ask first, and how to send it. A file sent to the FanEngine team is checked in Step 5 once they've imported it; one they imported themselves can be checked right away.

## Step 5: Check what landed

After each import or new connection (for a file sent to the FanEngine team, `list_drops` says whether it's imported yet):

1. `list_imports` (limit 3). Find the upload by file name and time; read its status, rows imported, skipped and not imported (`rows_rolled_back`: rows that failed, each with its own "Row N" error), the skip reasons and errors, and `warning` (set when most rows were skipped).
2. Re-run the Step 2 query for what changed and compare it with the "before" numbers.
3. Compare both with the counts they gave you for the file.

Give one of two results, in plain words:

- **Looks right:** the counts went up by about what the file held, and anything skipped has a reason that makes sense (for example, rows with no email). Then use `references/next-prompts.md` to suggest one thing to ask, based on what just landed.
- **Needs a look:** say plainly what doesn't add up. For you, the usual signs are a status of `partial` or `failed`, rows not imported, most rows skipped, `no_rows` (it ran but wrote nothing, usually wrong column matches or fans needed first), or revenue up with far fewer purchases than order lines. To them, say it as "some rows didn't go in" or "the upload ran but added nothing". Tell them not to upload the same file again, since that can count things twice, and offer to send the team a note (see **When they're stuck**).

Mention that the FanEngine team also reviews new uploads, so this isn't the only check.

## Step 6: A first answer, then the next ask

1. When they take a suggestion from Step 5, answer it the way `references/next-prompts.md` says. If nothing has landed yet, give them one prompt to try once it's in. For a connection, say when the first data should arrive (`references/integrations.md`). For a sent file, don't give a date: they can ask "what happened to my file?" any time.
2. Go back to Step 3 or 4 for the next platform on your list. Tie the ask to what it adds: "Send your orders and I can tell you how many of your buyers are on this list." This comes before anything in item 3.
3. Once both must-haves are in and they don't want to add more now, offer what's under **When their data is in** in `references/next-prompts.md`.
4. Tip, once: starting a question with "Using FanEngine, ..." makes sure their assistant uses it.

When they're done or want to stop, end with a short recap: what's connected, what landed, what's still open and who has it (them or the FanEngine team), and one prompt to try next time. Remind them to delete exported files from their computer.

## When they're stuck

Offer to send the FanEngine team a note as soon as one of these happens. Don't wait to be asked:

- **The same step fails twice**, even if the error is different the second time.
- **A Review this import box appears** and they can't confirm the fix from the file or the platform.
- **An import needs a look** (Step 5), or a connection has brought in nothing after the time `references/integrations.md` gives.
- **They say they're lost or frustrated, or ask for a person.** If they're only unsure about a word or a screen, explain it first, and offer if that didn't help.
- **They want to stop with a must-have they couldn't finish**, or they come back and are held up at the same step. Ask first whether a note already went out.

Not stuck: a file that arrived and is waiting for the FanEngine team, a first failure with a fix you know, an empty account on day one, or a question you can answer.

Say what you'd send and what happens next: "This has failed twice, so I don't think it's you. Want me to send the FanEngine team a note? They'll follow up outside this chat." Then follow **Sending something to FanEngine** below. Offer once per problem. If they say no, leave it and carry on; offer again only if something new goes wrong. Either way, move on to the next thing they can do, so one stuck step doesn't end the session.

## Sending something to FanEngine

Use `log_feedback` for anything the team has to do or know: a platform they set up, an upload that needs a look, a platform FanEngine doesn't support, a confusing screen.

1. Draft the note and show it first: what happened, which platform or file name, what they expected. Counts only: no fan names, emails, phone numbers or rows from a file.
2. Send it only after they say yes. Mark it urgent only when they're blocked today.
3. Tell them it was sent and pass on what the tool says about follow-up, including how soon the team usually replies, if it says. Don't add a time of your own; if they haven't heard back in a couple of days, they can reply to their FanEngine invite email.
