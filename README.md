# GripGrams for Claude

GripGrams is a health app for Android, iPhone and the web: tasks and medicine reminders, gym routines and workouts, meal plans and a food log. This plugin lets Claude read your account and plan or log in it for you. What Claude saves shows up in the app.

## Try asking

- "Set up my evening routine: stretch at 9:30 PM and read for 20 minutes, every day."
- "Make me a 4-day upper/lower split and save it as routines."
- "Plan vegetarian dinners for next week, around 600 kcal each."
- "Log two boiled eggs and a coffee for breakfast."
- "How was my protein this week?"

## Set up

1. Get a GripGrams account at [gripgrams.com](https://gripgrams.com) or in the app.
2. Install the plugin. In Claude Code you can also install it from this repo:

   ```
   claude plugin marketplace add Adhikram/gripgrams-plugin
   claude plugin install gripgrams@gripgrams-plugin
   ```
3. Connect: Claude opens a gripgrams.com page. Sign in, check what Claude may do, and choose **Allow**. In Claude Code, start this with `/mcp`.

## What is inside

- **A connection** to `https://mcp.gripgrams.com/mcp`, GripGrams' own server. You sign in on gripgrams.com, so Claude never sees your password.
- **One skill, `gripgrams-planner`**, that tells Claude how to plan carefully: ask before it saves, confirm by name before it deletes, and write down medicines only as you said them.

There are no hooks and no scripts.

## Medicines

GripGrams records the medicines, doses and times you give it. It does not recommend or change any, and this plugin is told not to give medical advice. Check what was saved, and ask your doctor or pharmacist about the medicine itself. A new reminder starts ringing after you next open GripGrams on your phone with notifications allowed.

## Your data

- What Claude reads from your account, medicines included, goes to Anthropic as part of your chat.
- Claude can also act for people who joined your household from their own app.
- To stop access, open **Profile, Connected apps** in GripGrams and disconnect Claude.
- [Privacy policy](https://gripgrams.com/privacy/) · [Terms](https://gripgrams.com/terms/)

## Help

[gripgrams.com/support](https://gripgrams.com/support), or open an issue here. Never put health details in an issue: this page is public.

MIT license for the files in this repo. The GripGrams app and server are not part of it.
