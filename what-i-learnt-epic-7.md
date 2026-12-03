# What I learnt: epic 7, hardening

## What we built

Two fixes before real members arrive: a cancelled member can no longer open the weekly post, and the slowest page loads in under two seconds. Both checked on my computer and again on staging.

## How it works

Every page that shows members' things now checks the member has paid, the same way. Photos are made smaller as they are saved. The checks are in hardening.md.

## What I learnt

- The member check found something my feature tests missed: cancelling closed This week but not the weekly post.
- Big photos, not code, made the slowest page slow.
- Fix member data first, then speed.

## What broke and how we fixed it

A member who cancelled could still open the weekly post. Claude Code made the post check membership like This week, and the re-check passed on staging.

## Screens

https://chilli-examples-test.pages.dev/week-20/

## Next: epic 8

Production: the app live at Chilli's own address.

Done test passed on Friday 13 November 2026, on staging.
