# PRD: Chilli Community app
My PRD walkthrough: https://chilli-examples-test.pages.dev/week-13/

## Who it is for

Founding members of Windowsill to Plate: UK beginners who killed a chilli plant or never started. Up to 20 at first, at £8 a month.

## The problem

"Everyone says something different about watering, so I stopped." They want one clear thing to do each week, something to cook early, and not to feel daft when a plant struggles.

## What version 1 does

- This week: the week's recipe, a short video and one small job in one place, each ticked off.
- The weekly post: members share a photo of their plant and add a chilli to each other's.
- Payments and access: £8 a month gets you in, stopping takes you out.

Not in version 1: seeds or boxes by post, live sessions, chat, emails.

By hand: I write the recipe and the job, film the video, add each new week, and send invitations and refunds.

## What the base app already does

Sign-in and accounts, a profile, a Home screen, private file storage and the look settings. Nothing here is rebuilt.

## Epic 1: Building from the CoEngineers base app

- What it delivers: the base app on my computer, in my look and words.
- Done test: my app runs at its localhost link with my mark, colours and fonts, and I can make an account and sign in.
- Week: 14

## Epic 2: First journey

- What it delivers: This week. A signed-in member opens This week from Home and finds the week's recipe, video and job in one place, and ticks each off.
- Done test: signed in, on Home, I open This week and see the recipe, the video and the job, with my ticks still there after I sign out and back in.
- Week: 15

## Epic 3: Next journey

- What it delivers: the weekly post. A member adds a photo of their plant and a caption; other members see it and add a chilli.
- Done test: I post a photo with a caption, it shows at the top, and a second member can see it and add a chilli. This week still works.
- Week: 16

## Epic 4: Payments and access

- What it delivers: £8 a month by card, with test cards first. Paying lets a member in; cancelling takes access away.
- Done test: a test card payment gives a new member This week, and cancelling takes it away.
- Week: 17

## Epic 5: Test every feature

- What it delivers: every journey tried end to end on my computer, and members kept apart.
- Done test: every feature has a passing line in testing.md, and member B sees none of member A's ticks or private files; weekly posts are shared, as epic 3 says.
- Week: 18

## Epic 6: Staging

- What it delivers: a private copy of the app online, tested there.
- Done test: the app runs at its staging address and every journey passes there.
- Week: 19

## Epic 7: Hardening

- What it delivers: members' data kept private and slow pages fixed, before real members arrive.
- Done test: the check that members are kept apart and the speed check pass, and the fixes are checked again on staging.
- Week: 20

## Epic 8: Production

- What it delivers: the app live at Chilli's own address.
- Done test: a new member can join and use it at the live address, and production.md says how to go back.
- Week: 21

## How each epic is built

Session: Claude reads the epic and sums it up. Questions: up to two rounds. Goal: Claude shows what it will build and its done test, and I say yes. Run: Claude Code builds, tests and shows it running.
