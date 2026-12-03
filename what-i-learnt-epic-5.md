# What I learnt: epic 5, test every feature

## What we built

A test for every feature in my PRD, each tried from start to finish as a member would, and a check that two members are kept apart. Every result is in testing.md.

## How it works

The app now runs its own tests after every change. They sign in as two members: one never sees the other's ticks or private files. The weekly post is shared on purpose, so both see it.

## What I learnt

- Writing the feature list first showed me what I had forgotten: signed-out visitors.
- A test that runs itself after every change is cheaper than finding a problem later.
- Shared and private have to be written down, or a test cannot check them.

## What broke and how we fixed it

A photo over 10 MB stopped the weekly post with no message. Claude Code made the app say the photo is too big, and the test passed on the re-run.

## Screens

https://chilli-examples-test.pages.dev/week-18/

## Next: epic 6

Staging: a private copy of my app online, tested there.

Done test passed on Thursday 5 November 2026, on my own computer.
