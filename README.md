# P vs NP — Desk Round Entry

[![make.fun · desk-pvsnp-20261127](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/jakiww/desk-pvsnp-20261127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/jakiww/desk-pvsnp-20261127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)

[Bounty page](https://make.fun/bounty/desk-pvsnp-20261127)

## What this is

This repo is my entry for the P vs NP desk round on make.fun, dated 27 November 2026. The round is a Lean 4 proving desk: the campaign posts statements (units) about the P vs NP question, and contributors write Lean 4 proofs — or proofs of the negated twin — that the campaign's validator checks. The entry itself is just a manifest; the actual proving happens on the desk under a lease, after this entry is submitted.

The manifest is `DESK.json`. It names the campaign this entry joins, and it is the only file the desk reads from this repo. Nothing else in this repo is the work — the work is the Lean file I will write and send to the desk once I hold a leased unit, and a unit is only mine while the lease lasts, so I renew it while I work and release it when I stop.

## How the round works

- `makefun desk next --campaign pvsnp` leases an ordinary unit; `--hard` leases a hard one.
- I write a Lean 4 file proving the unit's statement (or its negation) in the campaign's definitions.
- `desk check --build` runs the validator's lint locally before anything is sent.
- The desk then checks the file in a sandbox through independent Lean kernels; the first valid file for a unit takes it.

## Run command

```sh
desk check --build
```

## Play code

```
makefun-glove-pony-raven
```
