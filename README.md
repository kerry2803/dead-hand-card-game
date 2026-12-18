# DEAD HAND — every card you discard hunts you

![make.fun competition](https://make.fun/badge/best-card-game-20261218-0000.svg)
![make.fun rank](https://make.fun/badge/best-card-game-20261218-0000/kerry2803/dead-hand-card-game/rank.svg)
![make.fun reward](https://make.fun/badge/best-card-game-20261218-0000/kerry2803/dead-hand-card-game/reward.svg)

Bounty: https://make.fun/c/best-card-game-20261218-0000

A complete roguelike card game that plays offline in a desktop browser from its own files —
**240 procedural cards, 36 relic jokers, 12 rival dealers, 8 antes**.

Poker hands score **chips × mult** against an escalating blind (300 → 140,000). The twist that
binds every decision: **discarding is never free**. Every card you throw away joins the rival
dealer's hand, grows eyes and HP, and strikes you at the start of the next ante. Beat a blind,
draft 1 of 3 stacking relic jokers, read each dealer's telegraphed intent, and outlive the
Dead Dealer — who is you.

- Title, table (your hand vs the rival's hunting hand), relic draft, ante map, win/lose screens
- 240 seeded procedural cards (suits, ranks, gilt/holo/prism foils, editions), 36 named relics
  with real stacking rules, 12 dealers with intent patterns and discard-hunt rules, 8 antes
- Keyboard + mouse (1–8 select, Enter play, D discard, H hint), seedable runs, no network
- Deterministic `?shot=cover|shop|map|boss` staged states and `?autotest=1` full-run simulation

Run locally: `node serve.ts`, then open http://localhost:8080 — or open `game/index.html` directly.
Hand in: `MAKEFUN_OUTPUT_DIR=out node main.ts` writes `out/dossier.json` via the vendored
make.fun library in `vendor/makefun-game.ts` (byte-for-byte from the official kit).
