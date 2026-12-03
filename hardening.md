# Hardening

## Security checks

| Check | First result | After the fix |
|---|---|---|
| Member B opens member A's ticks or private files | Refused | Refused |
| Someone signed out opens This week or the weekly post | Sign-in page | Sign-in page |
| A member who cancelled opens the weekly post | Saw the post | Locked out |

Checked as two members, on my computer and then on staging, on Friday 13 November 2026.

## Speed check

| Page | Before | After |
|---|---|---|
| Home | 1.1 seconds | 1.1 seconds |
| This week | 3.8 seconds | 1.6 seconds |
| The weekly post | 2.4 seconds | 1.5 seconds |

On a phone-speed connection. The limit is 2.5 seconds.

## What we fixed

1. The weekly post now checks membership, as This week does. A cancelled member is locked out.
2. Recipe and post photos are made smaller as they are saved, so pages load faster on a phone.

Both fixes were checked again on staging.

## Still to watch

Photo sizes, as members post more.
