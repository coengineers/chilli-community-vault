# What I learnt: epic 6, staging

## What we built

A private copy of my app online at chilli-community-app-staging.chilli-community.workers.dev, with its own members and data, and every journey tried there.

## How it works

Cloudflare runs the app. Hosted Supabase keeps its members and data, apart from my computer's. Stripe stays in test mode. Every change waits for my yes, and each version is written down so I can go back.

## What I learnt

- Staging has its own data, so nothing from my computer went online.
- Some things only break online, like the link in a sign-in email.
- I signed in to Cloudflare and Supabase once in my browser and pressed Allow. Claude Code did the rest.

## What broke and how we fixed it

The first sign-in email linked back to my computer, not to staging. Claude Code set the staging address as the app's own address and sent it again. It worked.

## Screens

https://chilli-examples-test.pages.dev/week-19/

## Next: epic 7

Hardening: members' data kept private and slow pages fixed, before real members arrive.

Done test passed on Tuesday 10 November 2026, at the staging address.
