# What I learnt: epic 4, payments and access

## What we built

£8 a month by card through Stripe, in test mode. A new member pays and This week opens. When they cancel, This week and the weekly post close.

## How it works

Stripe takes the payment and tells the app. The app opens or closes access when Stripe's message arrives, not when the member lands back on the page. In test mode no real money moves.

## What I learnt

- Test mode let me pay with a test card, so I could try it all without spending anything.
- My test key stays in a settings file on my computer. It is never on GitHub or on a page.
- Access follows Stripe's message, so a member never gets in without paying.

## What broke and how we fixed it

Back from Stripe, the page looked locked for a few seconds before the payment came through. Claude Code made it wait and say "Payment received, opening This week".

## Screens

https://chilli-examples-test.pages.dev/week-17/

## Next: epic 5

Test every feature end to end on my computer, and check two members are kept apart.

Done test passed on Monday 2 November 2026, on my own computer.
