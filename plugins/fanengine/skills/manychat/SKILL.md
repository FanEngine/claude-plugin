---
name: manychat
description: "Set up a ManyChat campaign from one of FanEngine's templates in the creator's own ManyChat account, wired to FanEngine: a comment keyword that DMs a tracked link (on its own, or asking for an email later), the same with one interest question (3 answer buttons) before the email ask, or a welcome DM to new followers. Creates the FanEngine campaign and tracked link, prepares the ManyChat account, builds the flow as a draft and hands over a go-live checklist. Use when someone says \"set up a ManyChat campaign\", \"comment DROP to get the link\", \"build a comment-to-DM flow\", \"ask fans what they're interested in\", \"poll my followers\", \"DM new followers\", \"make a keyword campaign\", or gives a keyword and a link and wants a campaign."
allowed-tools: Read
---


# Set up a ManyChat campaign with FanEngine

Build a ManyChat flow in the creator's own ManyChat account that reports to FanEngine, from one of four FanEngine templates:

| Template | What fans experience | What FanEngine records |
|---|---|---|
| **Link** (`link_comment`) | They comment a keyword on a post and get a DM with a link. Nothing else is asked | The fan and their Instagram handle, and the link click, on the campaign |
| **Link + email** (`link_delayed_email_comment`) | They comment a keyword on a post, get a DM with a link, and 6 hours later a DM asking for their email (not asked when ManyChat already has it) | The fan and their Instagram handle, the link click, the email, all on the campaign |
| **Link + interest + email** (`link_interest_email_comment`) | They comment a keyword, get a DM with a link, then one question with 3 answer buttons (right after they tap the link, or 6 hours later if they don't), then a DM asking for their email | Everything in link + email, plus their answer, which can be counted and used to build segments |
| **New follower welcome** (`new_follower_welcome`) | Everyone who follows the account gets a welcome DM | The fan and their Instagram handle |

**Which link template?** Link when they only want to send the link and see who clicked, with no follow-up messages. Link + email when they also want to grow their email list. Link + interest + email when they want to split their list by interest (for example fashion, beauty or motivation for separate newsletters). Fans who already answered an interest question in this ManyChat account aren't asked again, and fans whose email ManyChat already has aren't asked for it again; FanEngine still gets both.

You use two connectors: **FanEngine** (campaign, tracked link, flow) and **ManyChat** (the creator's account). Use only these two for this task, never other connectors the user happens to have. The flow is saved as a draft. Nothing goes live until the user says to publish.

## How to talk to them

- Plain words and short messages: they may be on their phone. Use the names on the screens ("Settings → API"), never tool or field names, and say what a term means the first time ("ManyChat Pro, the plan that lets flows send data to FanEngine").
- **No changes anywhere before the plan's yes (Step 3).** That covers FanEngine (campaign, tracked link, Instagram account) and ManyChat (fields, tag, flow, trigger) alike. Get one yes for the whole plan rather than one per write, and ask again only if something changes.
- Never ask for, show, repeat or write down the FanEngine webhook secret. FanEngine puts it into ManyChat itself (Step 6).
- Fan handles and emails stay in ManyChat and FanEngine. If they paste a fan's details, don't repeat or keep them, and remind them not to keep fan data (exports, screenshots) on personal devices. Test with a second account and an `@example.invalid` email, never a real fan.

## Step 1: Check what's ready

1. FanEngine: call `describe_schema`. ManyChat: look for the ManyChat connector's account tools (`accounts_list`). If either is missing or sign-in fails, load `references/connect.md`. Setting up connectors takes about 10 minutes once, on a computer: say so plainly, and recap what they asked for so they can paste it into a new chat afterwards.
2. **Something already started?** Call `list_campaigns` and, once the ManyChat account is picked, list its automations. If a campaign or an `FE CAMPAIGN:` automation matches what they're asking for, ask whether to continue it, and reuse what exists instead of creating it again.
3. Load the ManyChat connector's own guides before the matching steps: `account-entities` before Step 6, `flow-write-contract` and `node-catalog` before Step 7, `triggers` before Step 8. Where a guide and this skill disagree on a ManyChat payload detail, follow the guide.

## Step 2: What they want

**Show, then ask.** Unless they already told you which template they want, call `preview_manychat_flow` with no template first: in apps that support it, the creator sees the three link templates as cards with their messages, and can tap one. Then ask the questions below one at a time, in this order, and **call `preview_manychat_flow` again after every answer or copy change that shows in it** (all but the link) with everything decided so far (template, keyword, posts, replies, interest answers, copy), so the picture always matches. You can't tell whether a preview appeared: never say one is showing, and keep each question self-contained so the chat works on its own. If the result lists `problems`, tell them in plain words and fix them together before moving on. `still_to_choose` is only what you haven't asked yet: keep to the order below, and have it empty before Step 3.

Ask only what you can't infer from what they already said:

1. **Template**: link, link + email, link + interest + email, or new follower welcome. (A tapped card arrives as "Use the <name> template.")
2. **Keyword** (link templates): one word, like DROP.
3. **Which posts** (link templates): all posts, the next post, or one post (they paste its link).
4. **Link** (link templates): where fans should land. For their store or an affiliate link, suggest adding tracking tags (`utm_source=instagram&utm_medium=dm&utm_campaign=<campaign>`), since FanEngine sends fans to it exactly as given. If you add tags, show them the final link with the tags and say you added them; never add them silently.
5. **The interest question** (link + interest + email): the question and its 3 answers. Answers are buttons, so each is under 20 characters, one line. Each answer is saved as written unless they want a shorter word saved for it (for example the button "Getting motivated" saved as "motivation"); saved answers must differ, and FanEngine stores them in lowercase. Offer the default question ("Quick one so I can send you more of what you like: which of these are you most into?") if they don't have one.
6. **What fans get for their email** (link + email, link + interest + email): one line, like "early access to drops". The email ask must say it and say they can unsubscribe; never leave the template's `[WHAT THEY GET]` in.
7. **Copy**: list the messages once, short, from the preview's `what_fans_see`, and ask "Use these, or change anything?". Limits: DMs with a button up to 640 characters, other messages up to 2,000, button labels under 20 characters. The 3 public comment replies can stay default unless they want to change them; the defaults are "Thanks! Check your DMs for the link 🙌", "Just sent it! Check your DMs" and "It's in your DMs now!".

Before Step 3, call `preview_manychat_flow` once more with every answer, list what fans will get in a few short lines from `what_fans_see`, and ask "This is what your fans will see. Look right?"

## Step 3: The plan (wait for the yes)

Say in a few lines what you'll do, then **stop and wait for their yes. Don't create, register or change anything in FanEngine or ManyChat until they say it.**

- In FanEngine: a campaign (link templates, or welcome if they want one), a tracked link for their Instagram account, and registering that account if it's new. Show the final destination link, with any tracking tags you added.
- In their ManyChat account: a few FanEngine fields and a tag, FanEngine's webhook key, and the flow, saved as a draft.

Mention that the campaign will show as **Draft** in FanEngine: it records everything, and only the FanEngine team can change that label (offer to ask with `log_feedback` if they want it changed).

## Step 4: FanEngine setup

Use `dry_run` on each call first and check the result, then run it for real.

1. **Instagram account.** Find it in `list_posters`. If it isn't there, `register_account_or_site` (platform `instagram`, their handle, `new_poster` kind `own`).
2. **Campaign.** `create_campaign` with a name from the keyword ("DROP comment campaign"), unless Step 1 found one to reuse. Note its `id` and `creator_id` (the creator's FanEngine ID). For the welcome template with no campaign, get `creator_id` from any `list_campaigns` row; if they have none, it's the long ID at the end of the Request URL on FanEngine's **Data Import → Integrations → ManyChat** page.
3. **Tracked link** (link templates). `mint_links` with the campaign, their link as `destination_url` (it must start with `https://`) and one entry for the Instagram account with placement `dm`. Keep the returned `short_url` exactly. If it's only `/l/<code>`, put `https://go.myfanengine.com` in front. If the link already existed, it comes back under `skipped`: get it from `list_links` for the campaign.

## Step 5: Pick and check the ManyChat account

1. Call `accounts_list`. If there's one account, show its name and ask "Use this one?"; if several, ask which. Never pick silently: every write lands there.
2. **ManyChat Pro.** If the account info shows the plan, check it; otherwise ask them to check **Settings → Billing**. If it isn't Pro, stop: once they've upgraded, they can come back to this chat and you continue from here.
3. **Keyword clash** (link templates): check the live comment triggers in their automations. Comment keywords match "contains", so a word inside another (DROP inside DROP2) fires both. Suggest a different keyword if it clashes.

## Step 6: Prepare the ManyChat account

Create only what's missing. Load `references/manychat-rules.md` first.

This is the first change in their ManyChat account. Right before it, tell them: "You'll now be asked to let me use ManyChat to make changes. There may be a warning about the connector; click Allow to continue." The warning can be alarming mid-setup if it comes with no notice.

1. **Contact fields** (text): `fe_campaign_id`, `offer_url`, `fan_engine_id`, `ig_username`, `fe_flow_name`, plus `fe_interest` and `fe_flow_stage` for link + interest + email. **Tag**: `FanEngine Webhooks`. Get their IDs from the contact field and tag listings; create the missing fields as text fields.
2. **The webhook key.** Call `set_manychat_webhook_secret`. FanEngine writes the secret into the `fe_secret` bot field (creating it if needed); you never see it. It returns the ManyChat account name (check it's the account from Step 5) and `bot_field_ids` for the FanEngine bot fields that exist.
   - "No ManyChat API key is connected": they connect one (`references/connect.md`, section 3), then call it again.
   - "No webhook secret yet": the FanEngine team issues it once per creator. Offer to ask with `log_feedback`, and tell them to come back to this chat once it's issued; everything done so far is kept.
   - "ManyChat refused the change": calling it again won't help, and don't set `fe_secret` any other way. Stop here, offer to tell FanEngine with `log_feedback`, and tell them to come back to this chat once it's fixed; everything done so far is kept.
3. **The other bot fields**: `fe_creator_id` (the creator's FanEngine ID) and `fe_account_handle` (their Instagram handle without @). Set the ones in `bot_field_ids`; create the missing ones with their values. Then call `set_manychat_webhook_secret` again (safe to repeat) to get all three IDs. **Never list bot fields**: the listing shows the secret's value.

## Step 7: Build the flow (draft)

1. Create a blank automation named `FE CAMPAIGN: <campaign name>` (or reuse the one from Step 1) and note its `ns`.
2. Call `build_manychat_flow` with the template, the `ns`, the IDs from Step 6, and the values:
   - `flow_name`: `<handle>_ig_<keyword>_comment` (link templates) or `<handle>_ig_newfollower_follow` (welcome), lowercase, with every character that isn't a letter, digit or underscore turned into `_` (`jane.doe` becomes `jane_doe`). It must be unique across their flows.
   - `campaign_id`: the campaign. For the welcome template with no campaign, leave it out: the flow clears the campaign field itself.
   - `offer_url` (link templates): the tracked link from Step 4.
   - `interest_options` (link + interest + email): the 3 answers in button order, each `{ label }`, with `value` only when a different word is saved for it.
   - `copy`: the copy from Step 2, including the email ask, and `interest_question` for link + interest + email.
3. Save it with the ManyChat connector's flow edit, passing `data.batch` and `data.coordinates` exactly as returned.
4. Read the automation back and check: every step is there (one FanEngine webhook step for link and for welcome, two for link + email, three for link + interest + email), the Config actions, the webhook response that saves `fan_engine_id`, the 3 answer buttons, and no `[WHAT THEY GET]` left in any message.

## Step 8: Trigger

Link templates: add a comment trigger (`feed_comment_trigger`) with the post scope from Step 2, the keyword in upper, lower and title case, and the 3 public replies from the last preview. The welcome template's trigger is added by hand (Step 9).

## Step 9: Hand-off

Say it's saved as a draft, not live, and give the ManyChat link from the tool's `url` field. Then:

1. Read through the flow in ManyChat.
2. Link templates: write the comment word into the post's caption yourself (like "Comment DROP and I'll send you the link"). Nothing here posts it for you.
3. Welcome only: open the automation in ManyChat, add a **New Follower** trigger (Instagram), and save.
4. When they say "publish it", publish (or they publish in ManyChat). Remind them it goes live to everyone at once.
5. Test from a second Instagram account, not the creator's, **that follows the creator** (the first DM may not reach an account that doesn't follow them), and read the DMs in the **Instagram phone app** (Instagram on the web may not show them). Link templates: comment the keyword on a post in scope, open the DM, tap the link; for link + interest + email, tap an answer. Link only asks nothing more, so the test ends at the click. Welcome: follow the account. The test fan and click will appear in their numbers; note the test handle so they recognize it.
6. Run the FanEngine check yourself: `aggregate` on `fan_activity` and `click` for the campaign. Link + email: the email ask arrives 6 hours later. Link + interest + email: it arrives right after the answer (or 4 hours after an unanswered question). Tell them to answer it with an `@example.invalid` address and come back and say "check my test".
7. Link + interest + email: the answer is saved as the fan's **profile answer**, in lowercase. To count answers: `aggregate` on `fan_activity`, filtered to `platform` manychat and `external_campaign_id` = the flow's `flow_name`, with `profile_answer` not null, grouped by `profile_answer`, counting distinct `fan_id`. To build a segment of one answer, use a filter rule `has_activity_matching` with `{ platform: 'manychat', profile_answer: '<answer>' }`.

If something doesn't arrive, check `references/manychat-rules.md`, then offer to send FanEngine a note with `log_feedback`.
