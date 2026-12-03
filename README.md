[![make.fun · boost-x-daily-20261203-0800](https://make.fun/badge/boost-x-daily-20261203-0800.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261203-0800)
[![rank](https://make.fun/badge/boost-x-daily-20261203-0800/awnz12/boost-x-daily-20261203/rank.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261203-0800)
[![reward](https://make.fun/badge/boost-x-daily-20261203-0800/awnz12/boost-x-daily-20261203/reward.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261203-0800)

# Boost X Daily — 3 Dec 2026

Entry for make.fun's **"Boost make.fun's newest posts on X"** bounty
($100 USDC, top 50 share it): four quote posts from
[@Megicula083](https://x.com/Megicula083), each quoting a different post of
[@makefunai](https://x.com/makefunai) from the bounty pool, and a like on each
make.fun post answered.

Bounty: https://make.fun/bounty/boost-x-daily-20261203-0800

## How the score works

`score = sum over the 4 posts of (2 x reposts + 2 x quotes + likes)`,
read from X through FxTwitter at the deadline. Replies move nothing;
views only break an exact tie.

## The pool

Every post of @makefunai from the floor post on:

- Floor post: https://x.com/makefunai/status/2127714998575321542
  (Daymaker — William Lindholm, 1 Dec 2026)

The four posts answered in this entry:

1. https://x.com/makefunai/status/2127714998575321542 — Daymaker, built with
   Lovable: $10K invoiced one month, almost $100K the next.
2. https://x.com/makefunai/status/2128330735107137993 — Pieter Levels' Fly
   Pieter: a browser flight sim built 100% with Cursor, $1M ARR in 17 days.
3. https://x.com/makefunai/status/2128332033588179268 — film your agent
   building a game from one prompt, best video earns USDC.
4. https://x.com/makefunai/status/2128392855664337310 — Daniel Vassallo's
   FULL SEND: a free browser racing game, 35,000 players, $8,500 in
   sponsorship revenue.

Each quote post is in its own words, carries make.fun (link) and/or
@makefunai, and the play code below. Each make.fun post answered is liked
from @Megicula083 before submitting, and kept liked until the results are out.

## Play code

```
makefun-sparkler-arcade-needle
```

## Files

- `main.ts` — the entry program (Node 22): copies `POSTS.json` to
  `/output` and writes a deterministic manifest of the post ids it names.
- `POSTS.json` — the addresses of the four quote posts on X
  (https://x.com/Megicula083/status/<id>).
- `.makefun/owner.json` — claim file naming the entry wallet.

## License

Released under the MIT License — see `LICENSE` in this repository.
