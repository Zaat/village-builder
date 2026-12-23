# Development process

How Village Sim is built, verified, and released. The game source lives in the artifact builder's tree; this repo holds the public static build (`index.html`, playable at https://zaat.github.io/village-builder/), docs, and the project record.

## Tracking

- **Issues** are the work queue: every bug, finding, and idea is filed with evidence. Labels: `bug`, `enhancement`, `balance`, `verification`, `playability`, `playtest` (from live play), `documentation`, `question`.
- **Milestones** are the release train. Queued issues are assigned to the milestone that will close them.
- **ROADMAP.md** is the plan: vision, current state, Done history, Next backlog, Declined (kept with reasons so they are not re-proposed).
- **CHANGELOG.md** is the shipped record, one dated entry per release.

## Definition of done, by issue type

- **Bug**: reproduction recorded, fix verified, regression check added.
- **Balance**: pace-lab or fixture-soak evidence in the issue before close. Balance changes ship in their own verified pass so cause and effect stay attributable.
- **Playability**: before/after captures attached (phone width and desktop).
- **Verification**: evidence linked — a capture or run record, not an assertion.
- **Enhancement**: design recorded in `docs/` when the decision is non-obvious; verified headlessly and, where it changes feel, by live play.

## Release checklist

1. Build verified: `bun tools/test.ts` (the standard gate — every check suite, golden test rebaselined deliberately only when behaviour genuinely changes, bot player, typecheck; `--all` adds the pace-lab calibration and age climb), scripted captures (`bun tools/captures.ts`, phone + desktop) reviewed, soak on a copy of a real save where the change touches the simulation. Mature-town checks branch from the save-point fixtures (`tools/fixtures/`, regenerated deliberately when sim behaviour moves) instead of simulating the climb; see `tools/README.md` in the source tree.
2. Saved villages preserved exactly — no reset, no forced state, visible history intact.
3. Public static copy refreshed (`index.html`) and attached to the GitHub Release as the downloadable package (`village-sim-vX.Y.Z.html`, runs locally from disk).
4. CHANGELOG entry dated; ROADMAP synced (current state, Done, Next).
5. GitHub Release created with changelog notes; issues closed with references; milestone completed.
6. Screenshots refreshed when the look changes.
7. ETA and usage logged.

## Standing design rules

- No arbitrary limits or pacing as workarounds — limits come from the town's actual state (folk, buildings, stores, trade). Exceptions only where unavoidable or temporary.
- No town is ever hard-blocked by a scarce resource; resources must not yo-yo between overgrowth and zero.
- Visible history: a building keeps the look of the age it was built in until renovated.
- Diagnostics live inside the app; verification does not depend on reading save files from outside.
- Bigger batched releases are preferred — verification dominates build time — except changes needing clean attribution (economy balance), which ship separately. Standing rule: put as much as makes sense into the current or next release, including folding into a running build when it does not force retesting or muddy attribution.
