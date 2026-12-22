# Age patch — design (per-age progress)

**Status:** design written Dec 7, 2026. Dispatch after v0.46.0 lands (the builder is busy on that slug until then). Versioned as a patch on the then-current release (v0.46.1 if v0.46.0 is live), renumbered at dispatch.

## Problem

Slot 3 raced Stone Age → Modern Age in ~164 days, ages falling one after another. Cause: the age checks are standing state (crafts mastered, seats standing/staffed, a rolling flow rate), so a strong town arrives with every step pre-satisfied. v0.42.1's in-age seasoning fixed this for the top two steps only.

## Decision — CONFIRMED by Albert, Dec 7

**Both**: a per-age production ledger **and** per-age research, running in parallel. They cover each other's leaks: trade can fill a ledger but can't do research; research alone can't be pre-satisfied either way.

- **Trade counts toward the ledger.** (Confirmed Dec 7.)
- **Slot 3 is the racing save / regression case.** (Confirmed Dec 7.)

## Why the alternative exists

The alternative is trade does *not* count — the ledger is purely what the town itself produced. It exists because trade could let a rich town buy its way through a ledger quickly, which would weaken the pacing. It was not chosen because Albert's standing rule (Nov 26) is that unlucky terrain must be able to advance by trading, and trade is not free: it costs goods and time, and the ledger amount is tied to real seat build/run needs, so buying the whole ledger is expensive. The ledger still paces because it must be earned *in-age* — nothing carries over from before the age turned.

## The two in-age gates

1. **Production ledger** — what the town has produced *since the age began*, of the age's key material (wood for Bronze, food for Iron, iron for Classical/Industrial/Modern/Space, stone for Imperial, gems for Future), including trade inflows. Amount tied to something real: the age's own seats' build-and-run needs, or scaled per folk — never a bare invented quota. The builder sets concrete amounts from pace-lab measurements and validates across six seeds.
2. **Research earned in-age** — scholars' new momentum since the age began (new crafts mastered or research points earned in-age), not the cumulative book. Near-term gate; per-age craft content proper rides v0.50.0 (more techs, stage 1).

## What stays

The existing standing checks (seats standing and staffed, a real flow rate) remain as capability conditions — the ledger and in-age research add the pacing the standing checks lack. No population requirements, no timers, no peak gates. Food never prices an age. A flow can be traded in, so terrain slows but never walls.

## Verification before it ships

- Pace lab across six seeds: the road to Space must be paced, not pre-satisfied, and never walled.
- Slot 3 as the regression case: its ages must not fall one after another.
- Saves preserved exactly — no reset, no age/path/law/tech changes.
- CHANGELOG.md and ROADMAP.md updated for the patch version.
