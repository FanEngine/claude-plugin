# Scheduling a report

Load this in Step 6. The schedule lives in their own assistant; FanEngine doesn't send reports itself. Every scheduled run uses the FanEngine connector, so it must be connected in the place the task runs.

## The steps, in any assistant

1. Make sure the FanEngine connector is on.
2. Create a new scheduled task.
3. Paste the prompt exactly as written.
4. Set the schedule shown with it, then save.
5. Run it once right away, or wait for the first run, and check that numbers come back.

## Where to find scheduled tasks

Names and menus change; if what they see doesn't match, ask what their screen shows rather than guessing.

- **Claude (web, desktop, Cowork):** scheduled tasks, where their plan includes them.
- **Claude Code:** `/schedule` sets up a scheduled task (a routine) from the terminal.
- **ChatGPT:** scheduled tasks, where their plan includes them and the FanEngine connector works in them.

If their assistant has no scheduled tasks, or a scheduled run can't reach FanEngine, they can save the prompts somewhere handy and paste one in each Monday. It still saves them building the report each time.

## Delivery

- **In the assistant:** the default. The task's result appears there, and most assistants can notify them when it runs.
- **Slack, email or text:** only if their assistant has that connector set up. Add a last line to the prompt, for example "Post the result to #my-reports in Slack" or "Email the result to me". Check where it lands on the first run.

## When a run fails

- **Sign-in error:** the FanEngine connector needs reconnecting in that assistant.
- **"Too many requests" or a usage limit:** FanEngine meters connector use. Spread the schedules out or run fewer reports.
- **Empty or odd numbers:** run the prompt by hand and compare with the FanEngine dashboard. If it still looks wrong, send FanEngine a note.
