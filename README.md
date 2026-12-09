# FanEngine for Claude

The official FanEngine plugin for Claude. It connects Claude to your FanEngine account and adds FanEngine skills for creators, managers and their teams:

- **Onboarding:** connect your platforms, upload your data and check that it landed.
- **Reports:** answer questions about your fans, revenue, campaigns and promotions, and set up recurring reports.
- **ManyChat flows:** set up FanEngine's common ManyChat flows in your own ManyChat account.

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

## Support

Questions or problems: email support@fanengine.ai.

## License

MIT. See [LICENSE](LICENSE).
