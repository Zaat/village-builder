# Learnings from the Claude village-sim — adoption report for Village Sim

**For:** Village Sim, the web artifact in this chat (docs repo `Zaat/village-builder`), current version **v0.42.1** (28 Nov 2026).
**From:** the Claude village-sim project, public GitHub repo `Zaat/village-sim` (MIT, v0.41 shipped 28 Nov 2026, v0.42 being built), as described in `~/workspace/user/files/village-sim-profile-for-muze.md` (profile written 29 Nov 2026).

**Do not confuse the two projects.** The Claude project is a separate, deterministic, plain-JavaScript canvas game with its own versions, issues and CI. Nothing in this report attributes its features, versions or issues to this project. The direction of learning is one-way here: what *this* project could adopt from *that* one. The profile's "For Muze" framing is ignored — Muze is a different macOS app project; only the village-sim design lessons are extracted.

**Method:** compared feature by feature against this project's own feature summary (`village-sim-feature-summary.pdf`, v0.42.1) and its CHANGELOG/ROADMAP. Anything this project already has is excluded, even in a different form — unless the Claude version is clearly stronger in a specific, nameable way, in which case the difference is named. Sizes are rough: **small** = a single build or less, **medium** = about one release, **large** = multi-release or architectural. Nothing here is approved to build; Albert wants design discussed in words first.

## The two projects at a glance

| | This project (artifact, v0.42.1) | Claude project (Zaat/village-sim, v0.41) |
|---|---|---|
| Unit of simulation | Every villager an individual (~200–360 folk); the individual is the unit | ~160 focus villagers fully simulated; the rest as exact counts (3,000–4,100 people total) |
| Ages / progression | 9 ages, 31 crafts; capability-based — an age turns when Knowledge + Capabilities + Connections hold; nothing is paid | 11 ages, 148 techs in 8 branches; tree window; philosophy steers branches |
| Government | Elected council that learns and is scored; laws; regimes; **live model-inference deliberation** | Council decision engine: one routine (question + options + default + effect + recorded reason) → decision history |
| Economy | 8 resources as booked flows; claim-aware reserves; treasury + uncertain government projects | Energy ladder (wood→coal→electricity→oil→gas→nuclear→fusion) with finite deposits; survey crafts; 36-trade job market |
| World | One 96×64 valley, fresh per village | Six map types × 3 sizes; pre-start world preview |
| Scale evidence | Measured climbs to Space in 87/92 days; **performance at 200+ folk never measured** | ~1.1 ms/tick at 2,800 crowd; median 1.62 ms at ~4,000 people; frame budget 28 ms at 100× |
| Testing | Headless harnesses (age-climb, save-soak, Verify panel); before/after run pictures kept in Diagnostics | Golden determinism test; 57 headless suites (~16 min) + 32 page suites; pace lab (base vs candidate) |
| AI posture | Live deliberation is the headline feature; deterministic council runs regardless | Optional AI behind an off-by-default switch, capped, recorded; sim runs fully without it |

---

## Top five adoptable ideas

### 1. Crowd-as-counts scaling — with a hybrid, not a replacement (LARGE)

**What it is.** The Claude project fully simulates only ~160 "focus" villagers (near the camera, selected, notable, leaders) and keeps everyone else as exact counts per age group, with births, deaths, work shares, food use and housing computed as flows. People are promoted in and out of focus (up to 12 out, 2 in per day), conservation is tested (births + arrivals − deaths − leavers = population), and the figures drawn on the map come from the counts.

**What this project would gain.** This is the single biggest scaling lesson (see the deep dive below). This project simulates every villager individually and has never measured performance at 200+ folk; its towns top out around 240–360. Albert's growth direction is that the town should keep growing toward city numbers after the boom instead of stalling. Counts are how a town gets to thousands while the tick stays near 1 ms. It also unlocks the late game Albert wants: new problems that grow with size, instead of the sim running out of headroom just as the city gets interesting.

**How it maps.** **Do not replace individuals wholesale** — that would destroy this project's founding identity ("the individual is the unit; there is no abstract population output") and its best features (named villagers, biographies, chat, the repair spiral was found *because* individuals walk real tiles). The adoptable shape is a **hybrid with a threshold**: individuals up to roughly 300–400 folk, exactly as now; beyond that, additional folk become counts, with the same flows (food, housing, work shares) and conservation tests. Focus promotion already has an analogue here (the camera, the selected villager, leaders, notable callings). The threshold itself should come from measurement, not a round number — which is why the performance pass at 200+ folk (already in the unapproved backlog) comes first.

**What changes / is given up.** Above the threshold, new folk stop being named individuals with biographies and chat. That is a real loss of the game's character at city scale, and it needs Albert's explicit call — it changes what the game *is* past a certain size. The alternative (stay all-individual forever) caps the town at a few hundred and accepts that.

**Size:** large — new population model, focus promotion, conservation tests, count-drawn figures, migration of saves across the threshold.

### 2. One council decision routine: question + options + default + effect + recorded reason (MEDIUM)

**What it is.** In the Claude project, every important choice goes through *one* routine: a question, a list of options, a default chosen from the village's traits and mood, an effect to apply, and a recorded reason. The council (or the player in Play mode) answers. Results go into a decision history. One pattern gives variation (different villages decide differently), explainability ("why did we do that?"), and a single place for the player to take over.

**What this project would gain.** This project has two decision systems that do not share a shape: a deterministic council (plan, triage, labour, research pick) and live model deliberation that argues and decides. What it lacks is the uniform wrapper and the history. Every big decision here — age advance, a government project, a law, an expedition, a raid response — would become a legible, auditable event with its reason attached, instead of a log line the player never sees. It is also the missing takeover point: the player takes over *a decision*, not a whole system.

**How it maps.** It complements deliberation rather than replacing it. The routine is the record and the takeover point; the model can propose the options and the default (its deliberation output, framed as options), and the deterministic council supplies the default when no model call runs. The decision history lives in the Town panel next to the existing self-correction ledger and the treasury ledger — this project already keeps ledgers; this is one more, in the same idiom.

**What changes / is given up.** Nothing structural. The deliberation stays live and central. The work is framing: each existing big decision gets a question, options, a default rule, and a reason string, and the history view is built. The one thing to resist is turning the routine into a decision *table* that replaces deliberation — the Claude engine's default is table-driven; this project's default should be deliberation-driven, with the table as fallback.

**Size:** medium — one release, mostly framing + history UI + wiring the existing decisions through it.

### 3. Stateful concerns with responses, costs, cooldowns — and a scored council record (MEDIUM)

**What it is.** The Claude project's problems surface as concerns with visible states — needs attention, responding (with countdown), easing, resolved, did not work — each with listed responses that have costs and cooldowns, and a council record that scores the player. Silent failure is the enemy: every failure gets a visible, actionable state.

**What this project would gain.** This project has a concerns panel (health, mental health, work, unrest) and a coach that names the single most urgent blocker — but a concern here is a roll-up, not a stateful item the player answers. The Claude version closes the loop: a concern is raised, the player picks a response, the response costs something and takes time, the concern visibly eases or comes back as "did not work", and the council record scores how the player handled it. That is the honest-feedback loop this project values, extended from diagnosis to treatment. It also gives the coach something to point at: the coach names the blocker, the concern carries the responses.

**How it maps.** Builds directly on what exists: the concerns panel becomes the list, the coach's blocker becomes the top concern, and the responses map onto systems already built — post a work order, enact a law, fund a government project, set a research pursuit, spend treasury, adjust tax. Costs are the real costs of those actions (not invented ones); cooldowns reuse the coach's 6-day dismissal rhythm. The "did not work" state feeds the existing shortage-autopsy and lesson machinery.

**What changes / is given up.** The concerns panel grows from a display into an interaction surface — more UI, more states to maintain. The coach stays the single-line summary; it must not duplicate the concern list. Keep the number of live concerns small (the daily digest already caps at six lines for the same reason).

**Size:** medium — the panel, the state machine, response wiring, the scored record.

### 4. A pace lab: same-world base-vs-candidate comparison with graphs (SMALL–MEDIUM)

**What it is.** The Claude project runs the same world under a base model and a candidate model and reports the difference, with graphs over time. The profile's own lesson: "Measure first with graphs over time; most candidate 'fixes' did not help."

**What this project would gain.** This project already measures — the age-climb harness, save soaks, before/after pictures kept in Diagnostics — but it compares *different runs* (different seeds, different versions) rather than the *same world* under two models. The v0.42.0 pace miss is exactly what a pace lab catches before release: seed 5 reached Space in 44 days, faster than the 47 it was meant to slow, and the fix shipped anyway because the comparison was against the previous version's runs, not against the same world. A pace lab turns "the fix helped" from a claim into a diff.

**How it maps.** Extend the existing `tools/age-climb.ts` harness: run identical seeds under the current code and under a candidate change, and diff the trajectories (age days, population, stores, repair queue) with graphs in Diagnostics. The harness, the seeds and the Diagnostics report already exist; the new part is the A/B runner and the diff view. It also fits the unapproved-backlog item "richer analysis charts" — the pace lab's graphs are the first charts worth having.

**What changes / is given up.** Nothing in the game. This is tooling. The cost is harness work and the discipline to run it before shipping a balance change — which is the point.

**Size:** small–medium — a harness extension plus a Diagnostics diff view.

### 5. Land-value grid, desire-path roads, visible history (MEDIUM)

**What it is.** Three linked ideas from the Claude project. (a) A **land-value grid** (computed every 4×4 tiles, refreshed daily) drives density tiers, hamlets and suburbs. (b) **Desire-path roads** appear where people actually walk. (c) **Visible history**: buildings keep the look of the age they were built in, so towns grow in readable layers; parts are rebuilt, redeveloped, or left to decline.

**What this project would gain.** This is the "beauty when zoomed out" differentiator. This project already has districts, street grades (dirt → paved → cobbled → boulevards), amenity pressure scores and district hearts — but no land-value mechanism tying them together, no roads that follow use, and — the sharpest difference — its age restyles *overwrite* the old quarter's look (oldest-first upgrade to the new standard). The Claude version lets a player read a town's history in its streets. For a game whose ambition is a town growing into a metropolis, that readable layering is high value.

**How it maps.** (a) Land value slots into the existing city layer beside amenity pressure: a coarse grid, refreshed daily, driving density tiers and where the council zones the next district. (b) Desire paths are a small addition to the existing autonomous-road system: track foot traffic per tile, pave what is walked. (c) Visible history needs a design decision (see below), because it tensions with the approved restyle design.

**What changes / is given up.** (c) is the honest tension: the v0.14.0 restyle design upgrades buildings to the new age's standard with genuinely better stats, and the feature summary calls oldest-first incremental restyle a "steal this" idea. Keeping the built age's *look* while upgrading its *stats* is compatible — a Stone-age house can have Imperial hit points and still look Stone-age — but it changes the visual payoff of an age advance from "the whole quarter transforms" to "the new quarter arrives in the new style". That is Albert's call, not a technical one. Do not build (c) without asking; (a) and (b) can proceed independently.

**Size:** medium — (a) and (b) together are one release; (c) is a design decision plus a restyle rework.

---

## Scaling: the deep dive

This is the biggest lesson, and it has three layers: the model, the tactics, and the architecture that makes both testable.

**The model — counts instead of agents.** The Claude project's core move is refusing to simulate everyone. ~160 focus villagers get full detail; the rest are exact counts per age group, and everything about them (births, deaths, work shares, food use, housing) is a flow. Two properties make it trustworthy: **conservation is tested** (births + arrivals − deaths − leavers = population, as an automated check), and **focus promotion is bounded** (up to 12 out, 2 in per day), so the boundary between "person" and "count" moves slowly and observably. Measured cost: about 1.1 ms per tick at a forced crowd of 2,800; median 1.62 ms on late-age saves of about 4,000 people. Population reaches 3,000–4,100 (4,093 at year 242); 1,000 people arrive around year 28 on Gentle, 35–37 on Normal, after 40 on Harsh.

This project, by contrast, simulates every villager as an individual and has never measured performance at 200+ folk — it is an unapproved backlog item, and the standing P0 (a single ~1.1 MB JS asset, lazy Stats chunk not emitted) is about delivery, not simulation cost. The towns here reach 240–360 folk. The gap is not a small optimisation; it is a different population model. The hybrid in idea #1 is the honest adoption: measure first (the 200+ folk performance pass), then decide the threshold.

**The tactics — cheap wins that do not need the crowd model.** Each of these is adoptable on its own, in roughly increasing order of effort:
- **Stagger day jobs across ticks.** The Claude project runs day-level jobs (society, crowd, lives, stats, city, routes) at fixed ticks after the day turns, spreading cost instead of spiking it. This project takes the day's food in one lump at the morning reckoning — the "stores run out all at once" complaint from 26 Nov is the same shape of problem, in the player's experience rather than in CPU. Staggering the morning work is small and helps both.
- **Coarse grids.** Land value every 4×4 tiles, refreshed daily — not per tile, not per tick. Any daily field this project computes per tile is a candidate for the same treatment.
- **Route caching with an age limit, and a cap on path searches per frame.** This project has a path watchdog and stuck-wagon fixes; caching is the next step. Squared distances in hot loops (avoid the square root) belongs in the same pass.
- **A frame budget that drops ticks, not frames.** At 100× the Claude project holds a 28 ms frame budget and drops simulation ticks rather than frames. This project's speed slider goes to 32×; the equivalent is a budget that sheds sim work before it sheds responsiveness.
- **A static look at high speed.** At high multipliers, stop animating detail. Cheap, and it directly serves the "news is useless at high speeds" complaint already addressed by the daily digest.

**The architecture — sim separated from display.** The Claude project's simulation never touches the display; a separate browser-only layer draws it. That separation is what makes headless testing, the golden test and fast long runs possible. This project already has headless harnesses (`tools/age-climb.ts`, `tools/save-soak.ts`) that run the real simulation, so the boundary exists in practice — but it is not enforced as an architecture. The adoptable piece is to formalise it: the sim importable and runnable in Node with no DOM, and the display a layer over it. That is the precondition for the golden test (idea #8) and for fast batch runs. Size: medium, mostly discipline and a few boundary moves.

**What not to copy from the scaling story.** The Claude project's terrain canvas costs about 80 MB on large maps — a memory cost of its rendering approach, not a target. And its frame budget at ~3,900 people is *not yet measured* (planned for v0.43) — do not cite it as a measured result.

---

## The full ranked list

Ranked by value for this project divided by cost and risk. The top five are detailed above; the rest are one line each with their mapping.

| # | Idea | Size | Gain in one line |
|---|---|---|---|
| 1 | Pace lab (same-world A/B with graphs) | S–M | Catches fixes that do not help before they ship — the v0.42.0 miss, by construction. |
| 2 | One council decision routine + history | M | Every big decision legible, with its reason, and one takeover point. |
| 3 | Stateful concerns with scored responses | M | Closes the loop from diagnosis to treatment; kills silent failure. |
| 4 | Crowd-as-counts hybrid + performance tactics | L | Towns of thousands; the late game keeps giving new problems. |
| 5 | Land-value grid + desire paths (+ visible history, Albert's call) | M | Readable city growth; beauty when zoomed out. |
| 6 | Data tables over code (ages, buildings, parameters as rows) | M | A new age or building is a new row, not a code path; balance without code changes. |
| 7 | Scoped golden test + suite runner (see below) | M | Catches silent behaviour changes for free; needs the sim/display boundary. |
| 8 | Growth status card (slowed / halted / reversed + why) | S | One line that says why the town is not growing. |
| 9 | Per-automation Watch / Play toggles | M | Take over building, research or jobs separately; same world suits spectator and manager. |
| 10 | Knowledge recovery from ruins + teaching by neighbours | S–M | Loss stops being a pure penalty; neighbours gain a purpose beyond trade. |
| 11 | Pre-start world preview (traits list; map choice stays declined) | S–M | Informed founding without choosing a biome. |
| 12 | Time travel / undo (capped snapshots) | M–L | Recover from a bad decision or a near-fall without losing the village. |
| 13 | Outposts with their own councils | L | The next step of "beyond the valley"; late-game expansion. |
| 14 | Finite deposits + survey crafts (energy ladder staged after) | M, then L | Exploration matters; towns differ; late game gets new problems. |
| 15 | Factions, strife, secession | L | Late-game internal politics, grown from the existing feuds and regimes. |
| 16 | World comparison + death causes (folds into richer charts) | S–M | Turns the game into an instrument; the harness data already exists. |
| 17 | Optional-AI switch + cap + record (posture stays live-AI-first) | S | Determinism for testing, cost control, player choice. |
| 18 | Rumours as expedition triggers | S–M | A reason to send an expedition, not just a destination. |
| 19 | Estimates log (forecast vs actual per kind of work) | Trivial | Process tool for the build loop; costs nothing. |
| 20 | Spanish UI | S–M | Low priority; Albert sometimes messages in Spanish. |
| 21 | Compressed saves | S | Minor; state is ~1 MB and server-side. |
| 22 | Offensive campaigns / army by tech | L | Low priority — raids are on hold by Albert's word; defence already exists. |

**Notes on selected rows:**

- **#6 Data tables.** This project already has a single COSTS table (v0.15.0), but the per-step age asks (crafts 3/7/12/17/21/25/29/31, seats, flows, specialist counts, connections) and building stats are code. Extracting them into an age-definition table (and building/craft parameter tables) makes balance a data change and removes a whole class of "changed the ask in one place and not the other" bugs. Careful point: the asks are also read by the Ages panel and the headless harness, so the table must be the single source for all three. Do not confuse this with adopting the Claude *tech tree* — the table holds capability asks, not prices.
- **#7 Scoped golden test.** The full determinism test is addressed under "Do not adopt". What *is* adoptable is a scoped version: the deterministic parts of the sim (everything except live model deliberation) must hash identically across runs and engines for a fixed seed. This project already keeps the deterministic council running regardless of model calls, so the boundary exists. The golden test would cover sim-without-deliberation. It needs the sim/display boundary formalised first, a hash over a fixed-length run (the Claude version uses 30 days × six map types; this project has one valley, so 30 days × N seeds), and a rebaseline-once-per-release rule. One live caution: the Claude project's golden test is currently red — the math determinism check fails on main and on v0.39.3 (same seed, different worlds across engines). That shows both the value (it caught a real divergence) and the maintenance cost (a random comparator in a sort diverged Node and Chromium by day 12; engine differences are a standing hazard).
- **#8 Growth status card.** This project gates arrivals on a real two-day food surplus and drives demography from prosperity, but nowhere says in one place "growth is slowed because…". The Claude card names the state (slowed / halted / reversed) and the reason. Small, and it reuses the coach's blocker ranking.
- **#10 Knowledge recovery.** This project has knowledge loss (a tenth of the momentum bank, max 8) but no way back except re-earning it, and neighbours who trade but never teach. The Claude version recovers lost knowledge from ruins and teaches it via neighbours. Mapping: an expedition find or a ruined building can hold a "forgotten craft" that restores momentum toward a mastered craft, and a trade-linked neighbour that has mastered a craft can teach it (accelerating the pursuit). Constraint: crafts mastered are the Knowledge leg of the age system — teaching accelerates a pursuit, it must never *grant* a mastered craft, or the capability model leaks.
- **#12 Time travel / undo.** The Claude project has undo; this project has five save slots and export/import but no rewind. Implementation here is capped morning snapshots server-side (the state is large, ~1 MB, so the cap matters — e.g. last 10 mornings). Worth noting: the game-over screen already freezes the end state for viewing; undo would let a player rewind *from* near-death instead of only looking at it.
- **#14 Energy ladder.** This project's eight resources have nodes and discoveries but no energy system and no finite deposits. The ladder (wood → coal → electricity → oil → gas → nuclear → fusion) is a large new system; the staged adoption is finite deposits + survey crafts first (a scarce material needs a survey craft to recognise it — the Claude rule that makes exploration matter), with the energy ladder itself as a later step. The deposits must never gate an age by themselves — the capability model's rule is that terrain slows but never walls, and a flow can always be traded in.
- **#17 Optional-AI switch.** This project already runs the deterministic council with no model call, so the switch is cheap: a setting to turn deliberation off, a cap on model calls, and a record of what the model said. What is *not* adoptable is the posture — the Claude project's AI is off by default and the sim is the product; here live deliberation is the headline feature and stays on by default.

---

## Deliberately do NOT adopt

- **Full deterministic seeded replay.** Already declined for this project, and the decline stands: it conflicts with live AI deliberation, which cannot replay identically. The scoped golden test (#7) is the adoptable part; whole-game replay is not. Do not re-propose it.
- **Scenarios / challenge mode.** Declined 1 Nov 2026. The Claude project has scenarios; this project will not.
- **Bigger / choosable world — map-type and size choice.** Declined 1 Nov 2026. Six map types and three sizes stay out. The pre-start *preview* of the generated valley (#11) is separable and adoptable; choosing the map is not.
- **Pixel-art look.** Declined; this project chose layered vector art deliberately. The Claude project's canvas pixel art is a different aesthetic, not a lesson.
- **Crowd-as-counts as a wholesale replacement.** Would end the individual as the unit of simulation — the named villagers, biographies, chat, and the failure modes that were only findable because individuals walk real tiles. Only the hybrid (idea #1) is on the table.
- **The tech-tree price model for ages.** The Claude project's 148 techs unlock things, and ages there are a tree to climb. This project deliberately removed prices from ages (v0.41.0) after measuring that stock prices broke both small towns (banked peaks, jumped an age they could not support) and city-scale towns (break-even larders that could never hold a price). Do not regress. Data tables (#6) and the energy ladder (#14) are adoptable as *structure and content*; a price gate on an age is not.
- **AI as optional garnish.** The Claude project's AI sits behind an off-by-default switch because its sim is the product. Here the deliberation is the product's headline. The switch, cap and record (#17) are adoptable; the posture is not.
- **A fertility dial or any direct growth control.** Both projects agree here: growth is controlled indirectly (conditions, hardship, infrastructure), never by a dial. Not a difference, not an adoption — noted so nobody re-proposes it.
- **More techs as a goal.** 148 techs is a count, not a virtue. This project's 31 crafts are a deliberate scope; the table-driven structure is the lesson, not the number.

---

## What this project already does better (brief)

- **Capability-based ages.** Progression as a description of the town (seats staffed, material flowing, specialists practised), not a transaction. The Claude project still climbs a tech tree.
- **Live model deliberation.** The council genuinely argues and decides, in character, over live state. The Claude engine is a decision table with a default — uniform and explainable, which is why its *routine* is worth adopting, but the deliberation itself is richer here.
- **The individual as the unit.** Named villagers with biographies, family trees, chat with suggestion capture, and failure modes (door jam, repair spiral) that only exist because individuals walk real tiles.
- **Guarded self-correction.** A town that acts on its own hints under strict gates (4-day persistence, 6-day cooldown, dismissal respected, honest levers only, full logging, off switch). The Claude project has concerns; it has no equivalent of a town correcting itself.
- **Shortage autopsies and standing lessons.** Failure becomes institutional memory written into leaders, with policy following from it.
- **An honest game over.** A grace day, a cause read from the town's own books, a final record with names, and a frozen, explorable end state.
- **Measured pace in session terms.** Space in 87/92 days ≈ 2¼ hours at 1×, with before/after run pictures kept in Diagnostics — and a build that shipped a pace miss, owned it, and fixed it on the evidence.
- **Save preservation as a discipline.** Every release migrates the village forward; new rules credit veterans rather than un-meeting progress a standing town already earned.

---

## Suggested order (if Albert approves)

1. **First, the cheap measurement wins:** pace lab (#1 in the ranked list) and the 200+ folk performance pass (already in the backlog — it is the precondition for any scaling decision). Both are tooling; neither changes the game.
2. **Then the explainability pair:** the council decision routine (#2) and stateful concerns (#3). They share the same shape (a decision with a reason, a state with a response) and both build on ledgers and panels that already exist.
3. **Then the scaling decision:** measure, then choose the crowd hybrid threshold (#4) — or choose to stay all-individual and accept the cap. This is the one decision that changes what the game is, so it should not be folded silently into a release.
4. **After that, the city-readability work:** land-value grid + desire paths (#5), data tables (#6), and the scoped golden test (#7).
5. **Later, if the late game wants more:** outposts (#13), finite deposits + survey crafts (#14), factions (#15) — each a large system, each needing its own discussion first.

*Sources: profile `~/workspace/user/files/village-sim-profile-for-muze.md` (29 Nov 2026); this project's feature summary `village-sim-feature-summary.pdf` (v0.42.1); `CHANGELOG.md` and `ROADMAP.md` in `~/workspace/goals/village-sim/files/` (current to 28 Nov 2026). The Claude project's golden-test failure (math determinism check red on main and v0.39.3, 28 Nov 2026) is noted from the project's own CI reports.*
