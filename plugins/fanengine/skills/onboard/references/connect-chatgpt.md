# Connect FanEngine to ChatGPT

Load this when they're using ChatGPT and the FanEngine tools aren't available or sign-in fails (Step 1). When they're connected, they start a new chat and say "Help me get set up in FanEngine".

## What they need

- Their FanEngine login: the email their invite went to, and their password.
- About 5 minutes, on a computer.
- Before they connect, in ChatGPT's **Settings → Data controls**, make sure **Improve the model for everyone** is off. Otherwise what ChatGPT reads from FanEngine may be used to train future models.

## With the FanEngine plugin

If FanEngine is listed under **Plugins** in ChatGPT, use this. There's no address to paste.

1. Open **Plugins**, find FanEngine and install it.
2. When ChatGPT asks to connect FanEngine, sign in with their FanEngine login, accept FanEngine's terms if asked, and approve.
3. Start a new chat, type **@** and pick FanEngine.

On a workspace plan, an admin may have to allow the plugin first.

## In the ChatGPT desktop app

If FanEngine isn't listed, this works on any plan, unless their workspace blocks it.

1. Open **Settings → MCP servers** and click **Add server**.
2. Name it `FanEngine`, choose **Streamable HTTP** and paste `https://app.fanengine.ai/api/mcp`.
3. Save, then click **Restart**.
4. Click **Authenticate**, sign in with their FanEngine login, accept FanEngine's terms if asked, and approve.

## On chatgpt.com

Adding a server by address on the web is mainly for workspace plans.

- **Business, Enterprise or Edu:** an admin or owner (or an Enterprise or Edu member an admin has allowed) opens **Plugins**, clicks **+**, then **Add custom MCP server**. They name it `FanEngine`, paste the same address, choose OAuth if asked, accept the notice and click **Create as a plugin**. An admin or owner then publishes it to the workspace, and each person signs in with their own FanEngine login (accepting FanEngine's terms if asked).
- **Pro:** the same steps, but the connection can only read. Creating anything, sending files and sending the FanEngine team a note won't work, so the desktop app is the better choice.

Menus change; if what they see doesn't match, ask what their screen shows rather than guessing.

## When it doesn't work

| What they see | What to do |
|---|---|
| Sign-in fails | Use the email their invite went to. If they never set a password, or forgot it, use **Set or reset your password** on the FanEngine sign-in page. Still stuck: reply to the invite email. |
| It's installed in the workspace but they can't find it | An admin or owner still has to publish it to the workspace, or allow it for them. |
| ChatGPT answers without FanEngine | Start the question with "Using FanEngine, ...", or type **@** and pick FanEngine where ChatGPT offers it. When ChatGPT asks to confirm a FanEngine action, read it, then confirm. |
| A manager sees the wrong creator's data | Each connection is tied to the creator picked at sign-in. Disconnect, connect again and pick the right creator. |
| They want to stop ChatGPT reading their FanEngine data | Remove FanEngine in ChatGPT, then in FanEngine open **Settings → AI Connector** and click **Disconnect** next to the app under **Connected AI apps**. That cuts it off right away. |
