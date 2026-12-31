# Connect FanEngine to Claude

Load this when they're using Claude and the FanEngine tools aren't available or sign-in fails (Step 1). When they're connected, they start a new chat and say "Help me get set up in FanEngine".

## What they need

- A Claude account. Any plan works.
- Their FanEngine login: the email their invite went to, and their password.
- The connector address: `https://app.fanengine.ai/api/mcp`
- Before they connect, in Claude's privacy settings (`https://claude.ai/settings/data-privacy-controls`), make sure **Help improve Claude** is off. Otherwise what Claude reads from FanEngine may be used to train future models.
- About 5 minutes, at claude.ai on a computer. Once added, it also works in the Claude desktop and mobile apps.

## Free, Pro or Max plan

1. In claude.ai, open **Customize → Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Name it `FanEngine` and paste the connector address.
4. Keep the suggested settings, click **Continue**, then **Add**.
5. Click **Connect**, sign in with their FanEngine login, accept FanEngine's terms if asked, and approve.

## Team or Enterprise plan

Only the workspace owner can add a custom connector.

1. They send the owner the connector address and ask them to add it as a custom connector named `FanEngine`.
2. Once it's added, they go to **Customize → Connectors**, find FanEngine, click **Connect**, and sign in with their own FanEngine login (accepting FanEngine's terms if asked).

## In Claude Code

The FanEngine plugin includes the connector. They run `/mcp`, pick `fanengine`, and sign in with their FanEngine login (accepting FanEngine's terms if asked).

## When it doesn't work

| What they see | What to do |
|---|---|
| No **Add custom connector** option | Probably a Team or Enterprise plan: ask the workspace owner to add it (above). |
| Can't add a second custom connector | The Free plan allows one. Remove the old one, or upgrade. |
| Sign-in fails | Use the email their invite went to. If they never set a password, or forgot it, use **Set or reset your password** on the FanEngine sign-in page. Still stuck: reply to the invite email. |
| Claude answers without FanEngine | Click **+** in the message box, open **Connectors** and switch FanEngine on, or start the question with "Using FanEngine, ...". When Claude asks to use a FanEngine tool, click **Allow**. |
| A manager sees the wrong creator's data | Each connection is tied to the creator picked at sign-in. Disconnect, connect again and pick the right creator. |
| They want to stop Claude reading their FanEngine data | Remove the connector in Claude, then in FanEngine open **Settings → AI Connector** and click **Disconnect** next to the app under **Connected AI apps**. That cuts it off right away. |
