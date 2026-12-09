# Connect FanEngine and ManyChat

Load this when a connector is missing, sign-in fails, or `set_manychat_webhook_secret` says no ManyChat API key is connected. It takes about 10 minutes once, at claude.ai on a computer. After that, everything also works in the Claude desktop and mobile apps. Say that up front, before they start.

## What they need

- A Claude plan with room for two custom connectors: the Free plan allows one, so Pro, Max, Team or Enterprise.
- Their FanEngine login (the email their invite went to).
- A ManyChat account on **Pro**, connected to their Instagram and enabled for ManyChat's AI connector (in beta). If ManyChat's sign-in says access denied, it isn't enabled yet: offer to ask FanEngine to request it with `log_feedback`, and say they can come back to this chat once it's on.

## 1. FanEngine connector

1. In claude.ai, open **Customize → Connectors**, click **+ Add**, then **Add custom connector**.
2. Name it `FanEngine` and paste `https://app.fanengine.ai/api/mcp`.
3. Keep the suggested settings, click **Continue**, then **Add**.
4. Click **Connect**, sign in with their FanEngine login, and approve.

## 2. ManyChat connector

1. Same place: **+ Add → Add custom connector**.
2. Name it `Manychat` and paste `https://mcp.manychat.com/mcp` (exactly, no slash at the end).
3. Keep the suggested settings, click **Continue**, then **Add**.
4. Click **Connect**, log in to ManyChat and click **Allow**.

On a Team or Enterprise plan, only the workspace owner can add connectors: they add both once under **Organization settings → Connectors**, then each person clicks **Connect** and signs in with their own login.

## 3. ManyChat API key (in FanEngine)

FanEngine uses this key to put its webhook key into their ManyChat account, so nobody copies it by hand.

1. In ManyChat, go to **Settings → API** and copy the API key (generate one if there isn't one).
2. In FanEngine, open **Data Import → Integrations → ManyChat** (`https://app.fanengine.ai/dashboard/creator/data/integrations/manychat`), paste it under **Connect your ManyChat API key**, and click **Connect**. Paste it only there, never into the chat.
3. FanEngine shows the ManyChat account it connected to. It must be the account they picked in Claude; if not, they paste the key from the right account.

## Turn both on in the chat

Start a new chat, click **+** in the message box, open **Connectors** and switch on FanEngine and Manychat. When Claude asks to use a tool, click **Allow**.

## When it doesn't work

| What they see | What to do |
|---|---|
| Neither tool shows up in the chat | Start a new chat and switch both connectors on under **+ → Connectors**. |
| ManyChat sign-in says access denied | The ManyChat account isn't in the AI connector beta yet. Offer to ask FanEngine with `log_feedback`. |
| FanEngine says the key belongs to another creator | That ManyChat account is already connected to a different creator in FanEngine. Offer to ask FanEngine with `log_feedback`. |
| ManyChat didn't accept the key | Copy it again from **Settings → API**, with no spaces. |
| FanEngine says no webhook secret has been issued | FanEngine issues it once per creator. Offer to ask with `log_feedback`; they come back once it's issued. |

In Claude Code: `claude mcp add --transport http manychat https://mcp.manychat.com/mcp`, then `/mcp`, pick `manychat`, **Authenticate**. FanEngine comes with the FanEngine plugin.
