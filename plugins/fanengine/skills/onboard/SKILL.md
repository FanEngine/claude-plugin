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

If you have no FanEngine tools, or the call fails with a sign-in error, help them connect: load `references/connect-claude.md` and walk them through it. Once connected, they start a **new chat** and say "Help me get set up in FanEngine", which picks this up again at Step 1.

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

Make a short checklist and confirm it. **Order it so the two must-haves come first: their main email list and their purchase history.** Take each must-have all the way through (connect or upload, then check) before starting on anything else, so the session is useful even if it ends early.

## Step 3: Connect a platform

Load `references/integrations.md` and find the platform. It says what the connection brings in, whether it brings in history, who can set it up, and how to check it worked. Three cases:

- **They can connect it:** they open the platform's page on **Data Import → Integrations** and follow its numbered steps. You explain anything confusing. If someone else holds the login (a developer, or the creator for a manager), suggest sending them the page.
- **The FanEngine team sets it up:** say so, offer to send a note (see **Sending something to FanEngine**), and move on.
- **No connection exists:** send a file instead (Step 4).

"Connected" on the page only means the key is saved. It's done when data shows up: run the check in `references/integrations.md`, or note when the first data should arrive and check again later in the session.

## Step 4: Send a file

Load `references/data-files.md` and follow it: what to export, what to ask first, and how to send it. A file sent to the FanEngine team is checked in Step 5 once they've imported it; one they imported themselves can be checked right away.

## Step 5: Check what landed

After each import or new connection (for a file sent to the FanEngine team, `list_drops` says whether it's imported yet):

1. `list_imports` (limit 3). Find the upload by file name and time; read its status, rows imported, skipped and not imported (`rows_rolled_back`: rows that failed, each with its own "Row N" error), the skip reasons and errors, and `warning` (set when most rows were skipped).
2. Re-run the Step 2 query for what changed and compare it with the "before" numbers.
3. Compare both with the counts they gave you for the file.

Give one of two results, in plain words:

- **Looks right:** the counts went up by about what the file held, and anything skipped has a reason that makes sense (for example, rows with no email).
- **Needs a look:** say plainly what doesn't add up. For you, the usual signs are a status of `partial` or `failed`, rows not imported, most rows skipped, `no_rows` (it ran but wrote nothing, usually wrong column matches or fans needed first), or revenue up with far fewer purchases than order lines. To them, say it as "some rows didn't go in" or "the upload ran but added nothing". Tell them not to upload the same file again, since that can count things twice, and offer to send the team a note.

Mention that the FanEngine team also reviews new uploads, so this isn't the only check.

## Step 6: A first answer

1. Call `list_skills`, then `read_skill` for `fanengine-basics`.
2. Offer two or three questions that fit what just landed (for example "Who are my best repeat buyers?" or "How has my list grown month by month?"). Answer the one they pick with the matching skill.
3. Tip: starting a question with "Using FanEngine, ..." makes sure Claude uses it.

End with a short recap: what's connected, what landed, what's still open and who has it (them or the FanEngine team). Remind them to delete exported files from their computer.

## Sending something to FanEngine

Use `log_feedback` for anything the team has to do or know: a platform they set up, an upload that needs a look, a platform FanEngine doesn't support, a confusing screen.

1. Draft the note and show it first: what happened, which platform or file name, what they expected. Counts only: no fan names, emails, phone numbers or rows from a file.
2. Send it only after they say yes. Mark it urgent only when they're blocked today.
3. Tell them it was sent and pass on what the tool says about follow-up. Don't promise a reply time; if they haven't heard back in a couple of days, they can reply to their FanEngine invite email.
