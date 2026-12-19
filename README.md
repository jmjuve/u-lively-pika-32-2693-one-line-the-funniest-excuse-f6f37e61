# One Line: The Funniest Excuse for Being Late to Work

[![make.fun](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![rank](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/jmjuve/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/rank.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![reward](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/jmjuve/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/reward.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)

> LateAgain turns 'my toddler flushed my keys for safekeeping' into a boss-ready excuse in one tap — download it before the plumber meets the tiny criminal.

## Why this line

It satisfies both briefs at once. As an excuse, it keeps the original joke intact: a toddler flushing the keys "for safekeeping," a plumber, and a tiny criminal as the final punchline. As an App Store description, it has everything a listing needs in one line — an app name (LateAgain), what it does (turns the disaster into a boss-ready excuse in one tap), and a shopper hook (download it before...). At 154 characters it stays inside the brief's 160-character cap.

`main.ts` keeps the full draft field: hybrid listing-voice drafts first, then the plain excuses (toddler and tiny criminal, spider small business, cat manager, parrot alarm, smart-lock burglar, one-shoe lockout, faking dog) for comparison. Drafts are scored on listing voice first, then laugh, freshness, voice, and economy; only listing-voice drafts passing the 160-character one-line gate are eligible, and ties break toward the shorter line.

## Run

```sh
node main.ts
```

Writes the winning excuse plus a newline to `/output/entry.txt` (mode `0644`), keeps a guarded local copy at `out/entry.txt`, and prints the line with its character count.
