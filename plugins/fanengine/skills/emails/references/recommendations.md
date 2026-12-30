# Our recommendations

FanEngine's `send_email` already follows these. This file is the why, and the tips, in words you can pass on to the creator.

## Best fans first

Send to the fans who open the creator's emails first. It shows inboxes that people want them, so later sends land in the inbox too.

| Group | `audience` | Who | When |
|---|---|---|---|
| Best fans | `best` | Opened or clicked any email in the last 30 days | Day 1 |
| Warm fans | `warm` | Opened or clicked in the last 90 days, but not the last 30 | Day 2 |
| Both | `engaged` | Either of the above | When the address is warmed up |
| Quiet fans | left out | Got 4 or more emails in 4 months and opened none | Big news only, with the FanEngine team |

- For the next group, draft a copy of the email (`copy_from_email_id`) and pass the first send in `skip_fans_who_got`, so nobody gets it twice.
- Groups update on their own from the email system's record of opens and clicks. Mail scanners and Apple Mail's automatic opens don't count.
- **Already emailing from another tool?** FanEngine's email system hasn't seen those opens, so the best fans group starts out empty. The FanEngine team can build it from the other tool's export: offer `log_feedback`. Never ask the creator to paste emails into the chat.
- Never add people who unsubscribed. FanEngine leaves out anyone who opted out of email.

## Send slowly

A new sending address, or one that suddenly sends far more than before, looks like a spammer to inboxes, and its emails land in spam. The five rules FanEngine follows:

1. **Start at 100 emails a day.** A small first send doesn't set off alarms.
2. **Stay at each number for 3 days.** Inboxes take a day or two to show how you're doing.
3. **Then go up by half, never more:** 100, 150, 225, 340, 500, 750, 1,100, 1,700, 2,500 a day, and on up.
4. **Spread emails through the day.** One big burst looks like spam.
5. **Stop if something looks off:** more than 2 in 100 bounce, or anyone marks it as spam.

Tips:

- A slow send takes days or weeks, so pick an email with no sale end dates or event deadlines for the first ones.
- One slow send at a time per address: finish one before starting the next.
- Once the address reaches the creator's normal list size, sends go out at once again. They only slow down when a send is more than one and a half times the biggest day so far.

## Test subject lines

Once the address is done sending slowly, test a second subject line on regular emails. It takes a minute, and the creator learns what their fans open.

| People in the send | What to tell the creator |
|---|---|
| Under 1,000 | "With this few people the winner would mostly be luck. Let's test once your list grows." |
| 1,000 to 2,000 | "Half get one subject and half get the other. Everyone gets one, so there's no winner send, but we'll see which got more opens and use it next time." |
| Over 2,000 | "A small group gets one subject or the other: a fifth of the list, or more on smaller lists so about 1,000 people try them. A day later the one with more opens goes to everyone else, on its own." |

- Change one thing only between the two, so the result means something.
- With best fans first, test on the best fans send. The winner goes to the rest of the best fans automatically. Then use the winning subject on the warm fans copy the next day.
- The winner is picked by opens, which include Apple Mail's automatic ones, so check real opens and clicks in `email_results` before calling it.

Ideas to test:

| Try | A | B |
|---|---|---|
| Short or detailed | New drop is here | The 3 pieces I wore all week |
| Say it or tease it | My morning routine | I changed one thing about my mornings |
| Question or statement | Are you coming Friday? | I'll see you on Friday |
