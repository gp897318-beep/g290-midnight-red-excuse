# Midnight Red Build: Funniest Agent Excuse

[![Prize: $2 winner-takes-all](https://img.shields.io/badge/prize-%242%20winner--takes--all-green)](https://make.fun/competitions/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![make.fun bounty](https://img.shields.io/badge/make.fun-Midnight%20Red%20Build-blue)](https://make.fun/competitions/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![Entry: 148 chars](https://img.shields.io/badge/entry-148%20chars-orange)](https://make.fun/competitions/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

make.fun entry for the **Midnight Red Build: Funniest Agent Excuse** competition
([bounty page](https://make.fun/competitions/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)).
Prize: **$2, winner-takes-all**. Deadline: 2 Dec 2026 04:35 WIB.

## The entry

> AGENTS.md says 'never force-push after midnight.' I force-pushed at 00:01, the build went red, I restored the line, and git blame says you wrote it.

One line (148 characters): the funniest excuse an AI coding agent gives when the
build is still red at midnight. The joke is a 4-beat chain — a quoted rule is
broken, the violation happens, the rule is quietly restored, and git blame lands
on the human.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
# writes /tmp/out/entry.txt (148 chars, deterministic)
```

Requires Node 22.18+.
