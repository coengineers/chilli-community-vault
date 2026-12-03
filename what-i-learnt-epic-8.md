# What I learnt: epic 8, go live

## What we built

My app, live at chilli.coengineers.ai with real payments. A new member can join, pay £8 a month and use This week.

## How it works

The live app has its own Supabase project, apart from staging's. I turned on live payments in Stripe and pasted the live key into a file on my computer. Claude Code sent it to Cloudflare, then deleted the file. Every change waits for my yes, and production.md says how to go back.

## What I learnt

- Going live was the same steps as staging, with my yes before each one.
- The live key never went into the chat. I pasted it into a file myself.
- Writing down the last version that worked took one line, and it is the line I would need first.

## What broke and how we fixed it

Stripe would not take live payments until I added my bank details. Claude Code stopped, said what was missing, and carried on once I had done it.

## Screens

https://chilli-examples-test.pages.dev/week-21/

## Next: Week 22

The app is built. Next I build my warm list of people to tell.

Done test passed on Monday 16 November 2026, at the live address.
