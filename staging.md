# Staging

## The staging address

chilli-community-app-staging.chilli-community.workers.dev. Private: for my tests, not for members.

## What runs where

| Part | On my computer | On staging |
|---|---|---|
| The app | localhost, in Docker | Cloudflare |
| Members and data | Supabase in Docker | Hosted Supabase, its own project |
| Payments | Stripe, test mode | Stripe, test mode |
| Sign-in emails | Nobody | Only addresses I own |

Staging has its own data. Nothing is copied from my computer.

## How a change gets to staging

1. Claude Code shows the change and asks.
2. I say yes.
3. It puts the app on staging and applies any database change.
4. It tries every journey in testing.md at the staging address.
5. It writes down the version, so I can go back to it.

## Checks passed

Every journey in testing.md, at the staging address, on Tuesday 10 November 2026. The sign-in email failed first and passed after the fix in what-i-learnt-epic-6.md.
