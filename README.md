# FanEngine for Claude

The official FanEngine plugin for Claude. It connects Claude to your FanEngine account and adds FanEngine skills for creators, managers and their teams:

- **Onboarding:** connect your platforms, upload your data and check that it landed.
- **Reports:** answer questions about your fans, revenue, campaigns and promotions, and set up recurring reports.
- **Segments and emails:** build fan segments, and draft, test and send emails if the FanEngine team has set up email for you.
- **ManyChat campaigns:** set up a comment-to-DM campaign in your own ManyChat account.

This plugin is for FanEngine clients. You need a FanEngine account, and the plugin uses the FanEngine connector at `https://app.fanengine.ai/api/mcp`. The first time a skill uses it, Claude asks you to sign in to FanEngine.

## Install in Claude Code

1. Add the marketplace:

   ```
   /plugin marketplace add FanEngine/claude-plugin
   ```

2. Install the plugin:

   ```
   /plugin install fanengine@fanengine
   ```

3. Turn on auto-update so you get new and changed skills as they ship: run `/plugin`, open **Marketplaces**, pick `fanengine`, and choose **Enable auto-update**.

Skills run as `/fanengine:<skill>`. Start with `/fanengine:onboard`.

## What it connects to and what it can change

- The plugin is made of instructions (Markdown) and one connector, FanEngine. It has no hooks or scripts, and the ManyChat skill also uses ManyChat's own connector, which you add and sign in to yourself.
- Through the connector, Claude can read your FanEngine data. Fan email addresses, phone numbers and last names are masked; social handles, locations and purchase totals are shown. Each connection sees one creator's data only.
- When you ask, Claude can also make changes, including: draft campaigns, accounts, tracked links and discount codes; segments, and sending one to your email platform; email drafts and follow-up sequences, which go out only after you confirm them; putting FanEngine's webhook key into your ManyChat account; and asking the FanEngine team to delete a fan's data.
- If you ask it to send FanEngine a file, Claude either downloads FanEngine's upload script from app.fanengine.ai and runs it on your computer, or gives you a temporary link to drop the file in. If you ask it to clean a file first, it saves the clean copy next to the original. Delete the copies you don't need from your computer once they've arrived.
- FanEngine records each request: the tool, its inputs with contact details masked, and how many records came back or why it failed. It doesn't receive your conversation. If something doesn't work, Claude may send the FanEngine team a short note about it, and tells you when it does. See the [privacy policy](https://www.fanengine.ai/privacy-policy).

To disconnect, remove FanEngine under Claude's connectors, or in FanEngine under Settings, AI Connector.

## Support

Questions or problems: email support@fanengine.ai.

## License

MIT. See [LICENSE](LICENSE).
