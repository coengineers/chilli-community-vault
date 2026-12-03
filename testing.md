# Feature tests

## Feature checklist

1. Create an account and sign in
2. Home shows this week's three things
3. This week: tick the recipe, the video and the job
4. The video plays, with captions
5. The weekly post: post a photo, add a chilli to someone else's
6. Pay £8 a month and get in
7. Cancel and lose access
8. Two members kept apart
9. Signed out: only the sign-in page

## How we test

Each feature has a test the app runs on itself, on my computer, as two members. Ticks and private files are private to each member. The weekly post is shared on purpose.

## Results

| Feature | Result | Date |
|---|---|---|
| Create an account and sign in | Passed | 5 Nov 2026 |
| Home shows this week's three things | Passed | 5 Nov 2026 |
| This week: ticks kept after signing out | Passed | 5 Nov 2026 |
| The video plays, with captions | Passed | 5 Nov 2026 |
| The weekly post | Passed after a fix | 5 Nov 2026 |
| Pay £8 a month and get in | Passed | 5 Nov 2026 |
| Cancel and lose access | Passed | 5 Nov 2026 |
| Member B sees none of member A's ticks or private files | Passed | 5 Nov 2026 |
| Signed out: only the sign-in page | Passed | 5 Nov 2026 |

## Fixed

The weekly post: a photo over 10 MB stopped with no message. It now says the photo is too big. Re-run: passed.

## Still open

Nothing.
