# ManyChat connector rules

Lessons from building FanEngine's templates through ManyChat's connector. ManyChat's own guides (`manychat_guide_get`) are the authority on payload shapes; these are the FanEngine-specific gotchas. The steps themselves are in SKILL.md.

## Gotchas

- **One account at a time.** Every write lands in the account picked in Step 5. If the conversation switches accounts, confirm again before writing.
- **Drafts only.** Saving never publishes. Publish, stop or delete only when they explicitly ask.
- **The bot field listing shows values,** including the webhook secret once it's set. Use the IDs `set_manychat_webhook_secret` returns instead, and never set `fe_secret` with the bot field tools.
- **A never-published flow is replaced on every edit.** Send the whole graph from `build_manychat_flow`. After a failed save, send the whole corrected graph again, never one node.
- **ManyChat can silently drop actions** it doesn't recognize when saving. That's why Step 7 reads the automation back.
- **IDs come from the account.** Never invent a field or tag ID, and create missing fields before building, or the webhook can't save `fan_engine_id`.
- **The new-follower trigger can't be added through the connector.** They add it in ManyChat.
- **Interest answers are shared across flows.** `fe_interest` is one field per ManyChat account, so a fan who answered any interest question there skips the next one, and the earlier answer is sent with their email. Use the same answer words across a creator's flows so the counts line up.
- **Answer words go into FanEngine as written, in lowercase.** Keep them plain: `build_manychat_flow` refuses quotes, backslashes and braces in a saved answer.

## When it doesn't work

Tell them the "What to say" column in your own words.

| Symptom | Likely cause | What to say |
|---|---|---|
| ManyChat says "Upgrade to publish automations with an External Request" | Not on ManyChat Pro, or the person who connected ManyChat isn't an Admin on that account's team | "Your ManyChat plan needs to be Pro (Settings → Billing), and you need to be an Admin under Settings → Team." |
| The comment didn't trigger the DM | The comment was a reply to another comment, was edited, was on a post outside the trigger's scope, or the commenter's DMs are closed | "Comment on the post itself, not as a reply, and don't edit it. Check the DM didn't land in message requests." |
| No DMs at all | Instagram isn't connected to that ManyChat account, or the flow isn't published | "Check Settings → Instagram in ManyChat, and that the automation shows as live." |
| The DM arrived but nothing in FanEngine | The flow isn't published, or the webhook key or creator ID field is wrong | Run `set_manychat_webhook_secret` again and check `fe_creator_id` matches the creator's FanEngine ID. "I've refreshed the connection; try one more test comment." |
| The fan showed up but no click | They opened the link from somewhere other than the DM button, or the link was edited by hand | "Tap the button in the DM itself; copying the link skips the tracking." |
| The first DM never arrived for the test account | The test account doesn't follow the creator; Instagram may hold a comment-reply DM to a non-follower | "Follow the account from your test profile, then comment again." |
| The DM doesn't show up on Instagram on the web | Instagram's website may not show these DMs | "Open the Instagram app on your phone; it shows there." |
| The email ask never came (link + email) | Less than 6 hours have passed, or ManyChat already had their email (then it's skipped, and FanEngine still gets it) | "It's sent 6 hours after the first DM, unless we already have your email. Check back then." |
| The interest question never came | They didn't tap the link, and 6 hours haven't passed; or the fan already answered an interest question in another flow, so it was skipped | "If you don't tap the link, the question comes 6 hours later. A fan who already answered one isn't asked again." |
| The email ask never came (link + interest + email) | The question is still unanswered and 4 hours haven't passed, or ManyChat already had their email (then it's skipped, and FanEngine still gets it) | "It comes right after you answer, or 4 hours later if you don't." |
| The answer isn't in FanEngine | The answer step's webhook failed, or the fan answered before the flow was published | Look at the test fan's activities with `get_fan` for a ManyChat entry with step `interest`; answers are stored in lowercase, so look for the lowercase word. |
