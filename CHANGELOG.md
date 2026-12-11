# Village Sim — Changelog

All notable changes to the village. Format follows Keep a Changelog: work in progress sits under `Unreleased` at the top, then dated releases, newest first. Each release is one build. The saved village is preserved across every release — no build resets it, changes its age, path, enacted laws, or unlocked techs.

Reference model for this file: village-claudia's `CHANGELOG.md` and `docs/releases/` (versioned releases with per-version notes).

## Unreleased

## v0.49.2 — 2026-12-11: Renovations eventually happen (the blocker diagnosis)

Albert, Dec 10: "We can still wait for renovations, we just want them to eventually happen if conditions allow for it — is there anything blocking it? Why won't it advance / renovate to it?" Diagnosis first, on headless copies of the real saves (`tools/slot3-diagnosis.ts`), then the fixes. Saves preserved exactly; no bulk restyle; faces still change only through worked renovations.

**The numbers.** Slot 3 (day 234, Space Age since day 203, 342 folk) was already **121 of 139 buildings Starlight Glass** — the Space look had arrived. The last 18 were houses and farms sealed inside dense blocks: their nearest open tile was an enclosed pocket no crew could walk to, or no open tile stood within the old three-tile scaffolding reach. Crews dispatched every morning, gave up on the path, and were dispatched again; a 40-day soak of the copy completed none of the final five. Slot 1 (day 1186, Imperial, 103 folk) was worse: **85 of 103 folk had no path to the plaza** — resource-node tiles blocked pathfinding outright, and 906 herb patches, 749 iron veins and 618 clay pits had fragmented the walkable map into pockets. Both builders were starving at the map's edge, the library site stood at 0% for seasons, 65 buildings were ruined, and the Exchange seat (2 gems, none in store, no mine standing) was protected by a materials reserve that also barred building the mine that would dig the gems.

- **Reachable scaffolding.** A renovation/repair crew's stand is now the nearest open tile it can actually walk to from the town's heart, the search widening ring by ring — scaffolding and ladders over neighbouring roofs and fields, however deep in the block the building stands. Ordinary building stands likewise choose a reachable ring tile over an enclosed pocket (Slot 1's library site was staked and struck on the same plot for seasons over a pocket stand tile).
- **Soft ground is walkable.** Herb patches, clay pits, iron-vein outcrops, berry bushes, saplings and scrap piles are walked through, not walled off. Trees, boulders, buildings and water still block; placement and stand tiles are unchanged, so nothing is built or worked from inside a node.
- **The scramble out.** A villager sealed inside a dense block or cut off at the valley's edge climbs out — through yards and over fences at a heavy per-tile cost, so ordinary routes always win — to reach food and bed, or to leave a blocked tile. Water still stops them.
- **Queues reconcile daily.** The renovation and upgrade queues were written only on an age advance, so a style earned without an age turning (Civic Stone as wisdom ripens, Starlight Glass on mastering Spaceflight in the Future Age) left buildings renovated to the previous style off the queue for good, and a stale campaign total barred re-queueing. Every morning both queues now reconcile with the town as it stands: a due building is always queued, oldest first.
- **Renovation dispatch answers to the stores, not the reserve.** The 2-wood + 1-stone bill is deliberate town work; holding it to the next age's seat reserve meant a town whose wood never rose above that reserve (Slot 1: 10 wood against a claim of 36) could never renovate at all. Crews dispatch when the materials physically stand in store. Trader sales and routine building still honour the claim. An unaffordable upgrade-queue head no longer freezes the queue behind it.
- **The seat's supply line is exempt from its own reserve.** Buildings that produce a good the unbuilt seats are short of (or the age's key material) rank with the seat in the plan walk and are not barred by its claim — the reserve guards the seat's materials from drift, never from the work that creates them.
- **Construction keeps a builder.** While a paid-for site stands open with nobody raising it, builders are not drafted to ruin repairs or pulled off by the council's upkeep order — ruin blight no longer starves construction outright.
- **The age's key material drafts hands.** In By-ability labour, while the next age's flow stands unmet, the town drafts its best hands to the work that makes that material flow, the way hunger drafts field hands. Slot 1 recovered its seats and ledger and then stood with iron flow at zero because every hand's best role was scholar, fisher or lumberjack.
- **The Ages panel says why.** The renovation and upgrade cards now name the actual wait — crews at work, materials wanting with the stores' real numbers, or the seat reserve where it still binds upgrades — and the stale "one crew at a time / one a day" copy is corrected to the parallel morning crew.

### Verification

`tools/v0492-check.ts` (new): a sealed house with a stale campaign total is queued by reconciliation and renovated within 30 days (2 in the run); soft ground walkable while placement still blocks; trees still block. On copies of the real saves: **Slot 3's queue drains 18 → 0 within 40 days, every standing building Starlight Glass**; **Slot 1's stranded folk fall 85/103 → 5/103**, and a 60-day soak clears the ruin blight (65 → 0), raises the Exchange and Library, and ends with **the Industrial step earned — every requirement met** (pop 103 → 258). Golden test rebaselined deliberately (walkability changes behaviour everywhere); determinism across fresh processes held on all three seeds. Typecheck clean (client and server).

## v0.49.1 — 2026-12-09: Top-bar fix (Albert's live report)

From Albert's screenshots on the Muse app (phone, Slot 1 Day 1047) and desktop (Day 1053): the top-bar cards were mostly empty space, the speed card a bare slider with no scale or marks, and the row overflowed with a card half-cut at the right edge. On desktop the labels showed but stopped at 4× (1×, 2×, 4× only) while the slider ran to 32× — the scale itself was incomplete, not just clipped.

- **The cards stop squeezing.** Top-bar cards now carry real pixel bases and wrap instead of squeezing below their contents, so nothing clips and the tall, mostly-empty cards are gone.
- **The speed control shows the whole scale.** One-tap chips — 1×, 2×, 4×, 8×, 16×, 32× — beside the fine slider, in both the top bar and the full-map bar.
- **"Focus map" is renamed "Full map"**, with a "✕ Show panels" exit — the name now says what it does, and the way back is visible.
- **Max speed was not lost.** The cap is 32× and it was never higher: v0.29.0 introduced the ¼×–32× slider, replacing the old 4× top gear; 32× has been the maximum ever since. The old "Max" chip was simply being clipped off the card, which is why it looked gone. One honest limit, recorded here: the loop caps real frame time at 0.1s, so on a device dropping below ~10fps the effective rate falls under the nominal 32× rather than spiralling.

### Verification

Audit pass, no clipped or unreachable controls, no console errors, mobile overflow 0. Probe-driven on phone: tapped 16× (readout and active chip updated, all chips visible), entered Full map, tapped Maximum speed — 32× readout and chip active and fully inside its card. An earlier probe caught the 32× chip still clipping in the full-map bar; fixed by giving that bar a definite width, then re-verified. Desktop capture shows one compact row with all six presets visible. Max-speed history checked against source (SPEED_MAX=32 unchanged) and the project changelog (v0.29.0). The saved villages are preserved exactly.

## v0.49.0 — 2026-12-09: More techs, both stages, plus the Space look

Step 8 of the adoption lot (merged Dec 7: was v0.50.0 + v0.51.0), with the Space look split into it by Albert on Dec 9 ("Yes, split it that way"). The saved villages are preserved exactly: no age, path, law, craft or store changes; the new state (deposits, techniques, power, teaching log, launch log) is one optional block created lazily only when something in it first matters, and every craft a saved town has mastered stays mastered — only the twelve new rows carry age gates and prerequisites.

### More techs, first stage — deposits, survey, recovery, teaching

- **The book grows 31 → 43 crafts.** Twelve new rows, each belonging to an age and standing on earlier crafts, so the book grows with the town instead of being one cheapest-first list from day one: Charcoal Burning (Bronze), Coal Surveying (Iron, on Geology), Printing & Pamphlets (Classical, on Writing), Steam Engines, Deep Surveying and Coal Power (Industrial), Electric Grid, Oil Power, Gas Power and Radiometry (Modern), Nuclear Power and Fusion Power (Future). Locked crafts show their reason in the research picker and the catalogue; the council only pursues what the town can actually take up.
- **Finite deposits, recognised by survey crafts.** Every valley's ground already holds its seams — coal in the hills, oil and gas under marsh and shore, uranium in the deep hills — derived from the land itself, so towns differ because their land differs. A seam is not on any map until prospectors with the right survey craft read it; then it stands on the map with a survey marker, sized by what is left. Deposits are finite and draw down as they burn. **A deposit never gates an age**: fuel can always be traded in for coin, so unlucky geology slows nothing that matters.
- **Knowledge recovery from ruins.** A ruined work or building holds a forgotten craft's leavings: prospectors recover it once per ruin as momentum toward the pursuit in hand — never as the craft itself.
- **Teaching by neighbours.** A trade-linked neighbour ahead of the town in age sends teachers; the pursuit quickens (twice as deep with Printing). Teaching accelerates — it caps a whisker short of mastery and never grants the craft, so the capability model cannot leak. The teaching log is shown in the Ages panel.

### More techs, second stage — the energy ladder, trials, proof

- **Wood → coal → electricity → oil → gas → nuclear → fusion, each step unlocking something real.** Charcoal: hotter fire, faster hand work and building. Coal: the **Powerworks** (Industrial, gated on Coal Power) — a staffed plant handing nearby buildings a **local daily power credit: capped, local, staffed, needing a reachable link, never stockpiled** (the Little Village flag, recorded before design). Unspent credit does not carry over; an unstaffed plant is a cold building. Electricity: wires — the credit reaches much further and powered libraries, schools and hospitals serve beyond their walls. Oil: richer fuel, keener powered markets, faster cars. Gas: clean heat, powered hospitals and bathhouses serve far more. Nuclear: a great daily credit and a powered Launch Pad counts down in half the time. Fusion: abundant credit, powered buildings mend themselves, shuttle cars fly. Fuel tiers climb 24 → 36 → 44 → 72 → 120 credit per plant; the link widens 16 → 28 → 42 tiles.
- **Field trials before proof (Little Village fold).** A technique is first trialled in the field by a named villager at a real site; the bounded evidence (last eight trials: date, actor, weather, season, result) goes on the record, and **"inconclusive" is an explicit outcome** — a ruined site, nobody to run it, or weather that spoiled the run proves nothing either way.
- **Applied techniques with proof.** Six techniques (clamp charcoal, the press room, steam winches, and coal/grid/fusion credit) are installed at a working site for a real bill once ready — craft mastered, site standing, two positive trials — and **proven by a counted threshold of completed uses**: buildings finished, crafts mastered, credit actually delivered. Readiness and proof are shown separately in the Ages panel, with Field trial and Install buttons; the council also works one step a morning on its own. Only the evidence requirement travelled from Little Village — its age thresholds are research lumps and were not copied.
- **The ladder re-mapped for the bigger book.** Craft asks at the top steps move 25/29/31 → 28/34/43 (the Future step asks the whole book); every step's ask is reachable from crafts available by that age. One wall the pace lab caught and this release fixes: a town that has mastered everything its age allows now earns in-age research by scholarship (previously only a town with the whole book mastered did), so the study gate paces and never walls.

### The Space look

- **Starlight Glass**, a Future/Space architectural tier above Civic Stone — pale glass walls, solar roofs, lit trim — gated on Spaceflight in the Future Age or beyond. It arrives the visible-history way: new buildings wear it at once, standing ones only through renovation, a substantial repair or an upgrade. **No bulk restyle on age advance**; a renovated Space town transforms gradually as renovations roll through, exactly as Albert decided Dec 7.
- **Space-age buildings and amenities**: habitat blocks (eighteen folk in stacked serviced homes), solariums (a garden under glass; mood and health in every season), and the orbital relay (talks to the satellites; research every day). The council's plan takes them up in the Space Age; all three are in the Build panel.
- **Flying shuttle cars**, the Space Age's vehicle: a villager facing a long walk hails one, it flies straight to them over the rooftops — no road needed — carries them to their errand and returns to the pad.
- **The Launch Pad is larger and louder**: footprint 4×3 → 5×4 (existing pads keep the footprint in their save), a bigger rocket and gantry with a pulsing countdown beacon, and launches surfaced — a published countdown and a launch log in the Ages panel, where rockets were periodic and satellites an invisible feed before.

### Verification

**Pace lab, six seeds** (the shipping rules, same harness and seeds as v0.46.1 — 2, 3, 5, 7, 11, 13 — cap 400 days, each run a fresh process's first world): **all six reach Space, day 100–130** (seed 2: 117, seed 3: 106, seed 5: 116, seed 7: 100, seed 11: 114, seed 13: 130), against the v0.46.1 gated climb's 91/113/106/105 with seeds 11 and 13 stalling on the council seat-siting watch item — both finish now. No step collapses (the shortest step on any seed is 3 days; Future → Space costs 9–29 days, the iron ledger and the whole-book ask the long poles) and none walls. The lab also caught this release's one real bug before it shipped: on seed 2 the town mastered everything Bronze allows by day 35, its pursuit went empty, and in-age research froze below the Iron step's ask — scholarship now counts whenever no craft is pursuable, and the climb resumes (Iron day 36). **Golden test: rebaselined deliberately.** The bigger book changes council research picks inside the 30-day window, so all three hashes moved; determinism across fresh processes held throughout, and the new baseline is committed with this release.

`tools/v049-check.ts` (new, 60+ checks): table counts and re-mapped asks with every step reachable; craft locks by age and prerequisite, mastered never locked, set-research refusing locked crafts with the reason; deposit candidates per kind, deterministic from the land, finite, recognised only by their survey craft; power as a staffed local credit with traded-in fuel when no seam stands, finite seams drawing down, unstaffed plants cold, fuel tiers and link radii; printing and oil effect hooks measured, not labelled; field-trial evidence bounded with date/actor/weather/season/result, install refused before readiness, bill drawn, proof by counted uses, readiness apart from proof; teaching banking momentum and capping at cost − 1; ruins yielding once; Starlight Glass gated, no bulk restyle on age advance, Space buildings standing and housing folk; pad countdown published and a launch on the record; a shuttle hailed, flying with a rider aboard; scholarship earning in-age research when every remaining craft is age-locked; saves round-tripping as a fixed point and a save stripped of the new fields loading, defaulting lazily and stepping with age and techs intact. Typecheck clean (client and server).

## v0.48.0 — 2026-12-09: World choice — survey the valley before you found it

Step 7 of the adoption lot (was v0.49.0 before the Dec 7 compression). Choosable world was declined on Nov 1 and reconsidered and approved on Nov 29 with the Claude project as a working example. The saved villages are preserved exactly: the choice applies to new foundings only, existing saves keep their valleys as saved, and no age, path, law or craft changes — the one new field (the world a village was founded in) is optional and older saves carry none.

### The pre-start preview

- **Before committing to a new village, the valley is surveyed.** The Town panel's founding section shows the candidate valley on a chart — terrain, forest, iron, the founding green ringed at its heart — with its measured traits: dry land, water, forest, hills, iron veins, berry bushes, clay pits, herb patches and crossings, read off the generated world itself, never off the label. A reroll surveys another valley of the chosen kind and size.
- **The previewed valley is the founded valley.** The candidate is a real generated world; founding (replacing the active slot, starting in an empty slot, or refounding after a fall) adopts that very world, and a fresh candidate is surveyed for the founding after. What was previewed is what is founded.

### A choosable world

- **Map types:** river valley (a river down one side with two bridges, two lakes, hills and marsh — the valley villages have always been founded in), lakeland (still lakes scattered through the country with marshy shores, no river), and island (one landmass in open water, a lake and a stream inland, hills for iron, shores on every side).
- **Sizes:** compact (72×48), classic (84×56) and grand (the full 96×64 chart). The chart itself stays 96×64 for every village, so every save ever made keeps its valley exactly; a compact or classic founding holds less land inside that chart, with open water beyond its shores. The preview shows the dry land each size actually holds, so the choice is made on measured ground.
- **The choice is recorded** on the world it founded and named in the founding section ("This village stands in a grand river valley"); saves from before world choice read as the river valley they are, and nothing is written back into them. Valley hints describe the land as it lies for each type. Newcomers and raiders land on the shore where a chosen world's coast falls short of the chart's edge, instead of never arriving.

### Generation guarantees

Every chosen world is generated under guarantees, then checked against them: no biome is a dead end (bridges or causeways exist where water must be crossed, so the dry country is one connected land and every resource node can be walked to), the founding green is clear and usable, iron is seeded to a floor, and forest, berry bushes, stone, clay and herbs all stand in the land — with trade, recycling and renewal as the way back when a vein or a wood runs out. The guarantee pass runs once at generation, never on a loaded save. One quiet repair rides along: clay, which the old valley sometimes seeded barely at all (0–3 pits in sampled foundings), now has a floor in every chosen world.

### The settler scorer (Little Village fold)

The preview shows the evaluation, not just the traits: an explicit settler score for the founding site — centrality (how near the green sits to the heart of the dry country), dry expansion room (buildable tiles within the first ring), walking access to food, wood and stone (the surveyor's walk from the green, in paces), and the resource nodes the founding footprint would displace — with a verdict in plain words. It judges the real generated state, so a reroll that moves the hills moves the score.

### Verification

`tools/world-choice-check.ts` (new): every map type at every size, 16 seeds each (144 valleys) — guarantees hold for all, preview traits match an independent recount, the scorer evaluates real state (and counts displaced nodes / out-of-reach food on a doctored valley), sizes hold more dry land as they grow, lakeland averages 4.4 inland lakes (grand), island is 35% water against the river valley's 4% (grand), a reroll produces a different valley, the same seed reproduces the previewed valley, chosen worlds round-trip through the save format, a legacy save is preserved exactly (age, path, laws, techs; no choice invented), and each of the nine combinations runs twelve days headlessly. The scoped golden test still matches its v0.47.0 baseline hash for hash — the legacy founding is unchanged, dice for dice — so no rebaseline was needed. `tools/v047-check.ts` passes whole; typecheck clean (client and server).


## v0.47.0 — 2026-12-09: Maintainability, provability, and player control

The merged release (was v0.47.0 + v0.48.0, compressed Dec 7), with the Space Age renovation and plan-queue fix Albert split into it on Dec 9 ("Yes, split it that way") — the Space look (futuristic style tier, Space-age buildings, flying shuttles) rides v0.49.0, not this one. The saved villages are preserved exactly: no age, path, law, craft or store changes; every new field lazily defaults.

### The Slot 3 numbers, and what they changed

Pulled headless from a copy of the save (`tools/slot3-diagnosis.ts`, new; the stored village untouched). Slot 3 as saved: day 220, Space Age since day 203, 342 folk, 137 buildings — **all 137 wearing Civic Stone**, built-era spread Stone 47 · Bronze 1 · Iron 8 · Classical 24 · Imperial 4 · Industrial 2 · Modern 20 · Future 24 · Space 7. One Launch Pad, standing. **Restyle queue 0, renovation-due 0, no building ever remodelled** — the Dec 7 diagnosis premise was partly overturned by the real numbers: there is no restyle backlog. The bottleneck is the **upgrade queue: 113 buildings behind the age's standard, draining at exactly 1.00/day** over a 30-day soak of the copy (113 → 83, renovations 0 in 30 days), in a town with 18 builders. Stores: wood 1460, stone 152, food 17, iron 389, gems 12. Wisdom 100, all 12 design concepts, insight 10586. Research 31/31 — Automobiles, Aviation and Spaceflight all unlocked. Vehicles: 1 train, 5 cars, 554 rides, 0 flights. Space program: 27 launched, 9 satellites.

### The renovation and plan-queue fix

- **A dedicated morning crew, parallel and scaled by the town.** `renovationCrewSize` = builders/3 + folk/150 (minimum one crew; Slot 3 gets 8). Each morning the crew dispatches that many renovations (oldest-first, each on its own building with its own hands, bills already promised to crews in the field counting against the stores) and completes that many age-standard upgrades (oldest-first, paid from stores). Faces still change only when renovation work finishes — no bulk restyle on age advance, visible history intact — and the renovation bill stays 2 wood + 1 stone on completion. On the Slot 3 copy the upgrade queue now clears 113 → 0 by day 237 (17 days, ~6.6/day, stores permitting) instead of 113 days.
- **District renovation orders.** The Town panel lists districts with work due; an order brings that district's due buildings to the head of the queues (oldest-first within the district) and dispatches crews at once.
- **Plan-queue starvation fixed at both ends.** Next-age seats jump to the head of the town plan (a starving town's farm still leads; a seat is never cut by the eight-entry cap), and a dedicated morning siting pass places missing next-age seats — with a whole-valley fallback scan when the usual ground fails — ahead of routine business. This is the starvation the v0.43.0 pace lab found on seeds 3 and 5, where the Launch Pad was never sited within 250 days. The pass stands down when construction is Player-led or building automation is held.

### Data tables over code

The age ladder's asks (`AGE_TABLE`), building parameters (`BUILDING_TABLE`: footprint, cost, district, craft gate, age gate, seat staff) and craft parameters (`CRAFT_TABLE`: affinity and bench materials folded in) are rows in data tables — one source for the game, the panels and the harness. `COSTS`, `BUILDING_UNLOCK`, `BUILDING_AGE`, `SEAT_STAFF`, `TECHS`, `TECH_AFFINITY` and `TECH_INPUTS` are derived from the rows. No behaviour change from the tables alone: `tools/v047-check.ts` pins the age asks and the load-bearing building rows (recycler's wood/clay/scrap with no stone, the Launch Pad's cost/gate/staff, the storage hut's empty cost) to their v0.46.1 values and checks every derived map against its table.

### Provability

- **The scoped golden test** (`tools/golden-test.ts`): the deterministic sim — everything except live deliberation — hashed over its full packed save for fixed seeds (11, 42, 97; 30 days), each run in a fresh process, twice per seed. Hashes must match across runs and the committed baseline (`tools/golden-baseline.json`), rebaselined once per release, deliberately. This is the groundwork the v0.51.0 static rebuild will be verified against. First baseline set this release; all three seeds deterministic.
- **The bot player** (`tools/bot-player.ts`): plays headlessly on a simple policy — builds from the plan head, picks the cheapest unmastered research, answers open concerns — and reports bugs (exceptions, invariant breaks), stalls (21 days without progress) and dead stretches (a week with no food in store). It catches broken things and dead stretches, not the feel of a session; that stays Albert's live play. Findings feed the queue.
- **The invariant suite** (`tools/invariants-check.ts`, Little Village fold): every morning of headless runs, physical custody (every carried load names its good, its owner is a living villager, a built storage hut stands to receive it back, loads within a pair of hands' capacity) and money reconciliation (treasury + purses + held project funds) are checked; cancellations settle exactly once (a second cancel reports already settled and moves no stores). The same reconciliation line shows in Diagnostics and the Town panel.

### Player control

- **The AI switch, cap and record.** Live deliberation and villager chat run through `aiAttempt`/`aiOutcome`: on by default (live-AI-first posture unchanged), a selectable daily attempt allowance (5 / 10 / 25, default 10), every attempt, refusal and outcome on a capped record in the Town panel. Failure turns AI off without retries; the unprompted daily deliberation stands down quietly while AI is off or the allowance is used up. The switch is what lets the golden test run with deliberation off.
- **Per-automation Watch/Play.** Building, research and jobs each toggle separately: building Play is Player-led construction, jobs Play is free-choice labour, research Play stops every automatic pursuit pick (council, standing pursuit, idea adoption, self-correction, deliberation) while the manual Town-panel picker remains the override.
- **The command boundary** (Little Village fold): control surfaces issue validated commands (`applyCommand`) carrying the control epoch; a command framed against a stale epoch is refused in plain words, a successful one bumps the epoch.
- **Time travel.** Morning snapshots in a capped ring (12 mornings, 8 MB of packed saves), captured as the day rolls over and before any advance; restoring keeps the later mornings, so the jump can be undone both ways. Snapshots live outside the world object and restore through the normal load path.
- **Advance-to with exact stops.** Next age step, election, next season, new year, craft mastered — day-based stops land exactly on the target morning, event stops are checked after every small slice; the run is chunked so the page stays alive, cancellable, and a digest of what changed is shown on arrival.
- **Compressed saves.** Lossless packing of the large arrays (sparse tiles, run-length terrain/roads/plaza/walls/road grade) in a `{packed: 1}` envelope; older plain saves still load; an import length guard (2,000,000 chars, the server slot's own bound) refuses oversize files before parsing, in plain words.
- **World comparison.** This town beside another slot's village, read from a copy: day, age, folk, buildings, crafts, treasury, stores, mood, condition, wisdom, renovation queues, and population trajectories side by side. Neither town is touched.
- **The knowledge catalogue** (Ages panel) reads the data tables directly: the age ladder's asks, every building's footprint/cost/district/gate, every craft's cost, affinity and bench.

### Verification

`tools/v047-check.ts` (tables pinned, control machinery, packed saves), `tools/golden-test.ts` (deterministic across fresh processes, baseline committed), `tools/invariants-check.ts` (seeds 11/42/97, 60 mornings each, zero failures) and `tools/bot-player.ts` (seeds 3 and 5 — the Launch Pad watch seeds — 60 days each, clean: no bugs, stalls or dead stretches; seed 3 Imperial Age, 233 folk, seed 5 Iron Age, 169 folk, both with all 31 crafts), the Slot 3 diagnosis and 20-day soak on a save copy (upgrade queue 113 → 0 by day 237; no bulk restyle; age, path, laws, techs and the Launch Pad untouched), typecheck clean (client and server). Saves preserved exactly — new fields lazily default, older plain saves load as saved.


## v0.46.1 — 2026-12-07: Per-age progress — every age asks for its own work

A patch on the age ladder, from Albert's observation racing Slot 3 (Stone to Modern in ~164 days, the ages falling one after another) and the design approved Nov 30 and confirmed Dec 7. The cause: every age check was standing state — crafts mastered, seats standing and staffed, a rolling flow rate — so a strong town that lingers arrives at each step with the whole checklist already met. v0.42.1's in-age seasoning cured the top two steps only. This patch generalises the cure to every step: two gates that can only be earned **inside the age the town stands in**, running in parallel so each covers the other's leak — trade can fill a ledger but cannot do research; study cannot conjure the key material. The saved villages are preserved exactly: no age, path, law, craft or store changes; the new counters open empty on load, so a standing town's current step counts its work from today.

### The two in-age gates

- **The production ledger.** Each step asks for its key material — wood toward Bronze, food toward Iron, iron toward Classical, Industrial, Modern and Space, stone toward Imperial, gems toward Future — **produced or traded in since the age began**, counted in a ledger that opens empty the morning an age turns. Trade counts, per the standing rule that unlucky terrain advances by trading: imports book into the ledger on the same stream the flow check reads. It is a tally of work, never a payment — the timber in the ledger is still in the store to spend, and food is counted as produced, never priced.
- **Research earned in the age.** Each step also asks for the scholars' **new momentum since the age began** — research points earned in the age, not the cumulative book of crafts. A town still climbing its book earns this as it masters crafts and barely notices the ask; a town that arrives with the book complete must still put its scholars to the age's own study. Scholarship counts even when nothing is left to pursue, so the gate paces a fully-learned town without ever walling it.
- **What stays.** The standing checks remain as capability conditions — crafts mastered, seats standing and staffed, the key material flowing at a real rate, specialists seasoned at the work (and, on the top steps, practised in the age itself), the trade link where the age arrived by road. No population requirements, no timers, no peak gates were added.
- **Amounts, from measurement.** The asks were sized from the pace lab's own numbers (`tools/per-age-measure.ts`, new this patch: six seeds under the standing rules, recording what each age actually produced and learned). Each ledger is roughly ten days of the production a working town sustains in that good at that age — wood 1200, food 1500, iron 300/300/350/500 up the ladder, stone 120, gems 6 (the Launch Pad's four and the Exchange's two — the age's gem works counted once) — the same scale as the seats' build-and-run stream. Each research ask is roughly the gross learning a town earns mastering the step's own crafts (600 in the Stone Age rising to 7000 toward Classical), gross running several times the banked price because momentum decays and the shelves cap what banks.
- **Visible where it matters.** The Ages panel's checklist gains the two rows with progress bars ("Wood produced or traded in since the Stone Age began — the age's own ledger", "Learning earned in the Stone Age — research since the age began, not the old book"); the coach names the gap and the honest ways to fill it when a town stalls on one; the advance refusal and the council's deliberation briefing speak of the ledgers too.

### Verified

- **Slot 3, the regression case.** The real save (Modern Age, day 165, 332 folk, the whole book mastered) played forward headlessly under both models (`tools/slot3-regression.ts`, new this patch). Under the old rules its remaining ladder fell in 13 days — Future on day 169, Space on day 178. Under the patch, the only unmet checks at load are the two new gates (and the top steps' seasoning), Future turns on day 175 after 10 days of the Modern Age's own work, and Space on day 202, 27 days after Future — the iron ledger the long pole. The ages no longer fall one after another, and nothing walls: the fully-learned town earns its in-age research by scholarship.
- **Pace lab, six seeds** (`pre-v0461` candidate — the gates lifted, everything else as it ships — against the shipping rules, cap 400 days). On the three seeds where both models finish, the gated climb is 11–16 days slower and no step collapses: seed 2 Space day 91 against 76 (mid-ladder steps 5–6 days against 1–3; Classical → Imperial 6 against 1 — the collapse the lab flags in the candidate), seed 3 113 against 102 (its weak-iron town spending 25 days on Iron → Classical, 16 of them ledger-bound — paced, not walled), seed 5 106 against 90. The other three seeds end in the council seat-siting stall the roadmap already watches (a seat building never raised for hundreds of days, the gates long since met): it takes the ungated candidate on seed 7 — where the gated town reaches Space on day 105 — and the gated towns on seeds 11 and 13, whose ungated twins finish. The stall is the council's plan-to-site frailty in both models, bypassed by raising the seat by hand; the gates' own binding time never exceeds 17 days on any step of any seed.
- **Mechanics pinned** (`tools/per-age-check.ts`, new, 15 checks): every step carries both asks; a fresh world's rows start at zero and unmet; production and trade-in book into the ledger and consumption does not; study books into in-age research; an advance resets both counters; a save stripped of the new fields loads at the same age and day with empty ledgers and steps on; a fully-learned town still earns in-age research; the advance refusal names the gap.
- Regression: `tools/explain-check.ts` passes whole; typecheck clean (client and server).

## v0.46.0 — 2026-12-07: City readability — land value, desire paths, visible history, finite services

Step 4 of the adoption lot: the city becomes readable — the forces that shape it (land value, walked paths, prepared services, households under one roof) are computed from the town's real state, drawn on the map as overlays, and reported per district. Its centrepiece is Albert's visible-history decision of Dec 7, refined three times in a minute and built as finally stated: **a building keeps the look of the age it was built in until it is renovated; renovations happen eventually, so the quarter transforms gradually, building by building.** The saved villages are preserved exactly — every new field is lazily defaulted on load, an older save gains no invented history (its buildings' built eras are derived from the age history the game already kept, by the same derivation the v12 tier migration used), and no age, path, law or tech changes.

### Visible history — the look changes only through a renovation

- **Era and remodel dates, per building.** Every building now records the era it was raised in (`builtEra`), the day and era of its last remodel, and how many remodels it has had. The building card shows the whole story: "Raised in the Imperial Age, and it still wears that age's look — last remodelled on day 412 into the Modern style."
- **Three honest ways to a new face — never a fourth.** A building's look changes only when work is done on it: (a) a **renovation** — a real work task with a crew, work points, and a cost (2 wood, 1 stone) drawn from the stores only when the work finishes, waiting a whisker short if the stores are short, exactly like repairs; (b) a **substantial repair** — a repair round that began at 75% condition or worse renovates as it mends (light patches change no face); (c) an **upgrade**, which restyles as it raises the standard. An age advance alone changes no face, ever: it queues the old quarter for renovation, oldest first, and a crew works the queue until the quarter has transformed — the Ages panel reports the renovation progress in place of the old instant "restyle".
- **Orderable.** Any outdated building's card carries **Renovate to the current style**; the Design panel's old "Retrofit oldest" is now **Renovate oldest** and dispatches the same crew instead of restyling instantly. The design tick's periodic retrofit dispatches a crew too. `design.retrofits` now counts completed renovations.

### Land value — a coarse grid, refreshed daily, driving density

- A 12×8 grid over the valley, refreshed every morning from the town as it stands: district hearts and the plaza, built mass, amenities, roads and shore raise a cell; marsh, rock, hills and sand lower it; mostly-water cells sit at the floor. Fixed 0–100 scale, so a cell means the same thing on day 10 and day 800.
- **Density follows value.** A house or tenement shell drawn on valuable ground (≥62) stands a storey taller, to a cap of four; the council's siting scores now favour tenements and houses on valuable land and steer farms off it. The **Land** overlay washes the grid over the map, amber on the valuable ground, slate on the cheap, with the number on each cell at closer zooms.

### Desire paths — roads where feet actually chose

- The traffic sampler now also books **desire**: a villager walking open ground (no road, no plaza, no node, no building) adds demand to that tile, capped per tile and in total like the traffic counts. Each morning the demand decays (×0.72), and up to three tiles at or past the paving threshold (18) are packed down into dirt roads — judged on the demand as the day closed, before the night's decay, so the overlay's promise holds: the **Desire** overlay shows the heat, and rings the tiles that are tomorrow's roads. The town log announces each paving, and the City panel counts the desire paths paved so far.

### Utilities — finite daily service capacity

- Every service building (hospital, apothecary, school, library, temple, bathhouse, theatre, well) now **prepares a finite capacity each morning**: a base amount, plus a per-steward contribution from the trade that keeps it (herbalists and doctors at the hospital, scholars at school and library, priests at the temple, generalists at baths, theatre and well — stewards are shared across posts of a kind), scaled by the building's condition, its standard, and whether its **upkeep was actually delivered** (herbs to the clinic, food to school and temple, wood to the baths — drawn from the stores each morning and booked in the diagnostics ledger). A ruined building serves nothing.
- The morning table is the town's real service state: the hospital's healing, the school's teaching, the temple's and apothecary's daily good are all scaled by coverage (0.45 + 0.55 × coverage) — a fully covered service works at full strength, an uncovered one at under half. The City panel lists every post with its capacity against demand, its stewards and its delivered upkeep; the **Services** overlay washes each post's coverage over the ground around it — green where capacity meets demand, amber where it strains, red where it falls short.

### Households — whole families, several to a roof

- The check the roadmap asked for: partnership formation was **never** gated on a detached house — couples pair where they stand. The gate was assignment: homes were handed out only the morning a building finished, one person into a house and a flat six into a tenement, so most folk stayed unhoused on paper under half-empty roofs. The adoption is a **morning housing round**: unhoused households — a villager, their partner, their unhoused children; households move whole or not at all — are packed best-fit into standing homes, fullest-fitting first, which fills tenements with several households before cottages. New buildings house the same way on completion. Leavers are skipped; children travel with their parents.

### District reports and the transit survey

- The City panel now reports **per district**: beds, residents (and how many are unhoused), employment (adults at work now, of the district's workers), local food (farms, ready crops), service coverage, and the average commute in tiles, home to workplace. Beds across districts reconcile exactly with the town's housing capacity.
- The **demand survey** rule, kept: the City panel's Getting around line is labelled **"Survey estimate — not ridership"** — long commutes (16+ tiles) × 2 journeys, plus station-to-station pairs × 2 where the valley line runs. Actual rides remain the railway's own count, in Machines & the Valley.

### Folded in from Albert's notes during the build

- **Selecting a villager takes the map to them.** Selecting anyone — People panel, a list, any card — now centres the camera on them, and the selected villager's marker is strengthened: the pulsing ring at their feet gains a bobbing marker over their head, findable in a crowd.
- **Resource chips answer taps.** Tapping a chip opens its detail card under the chip row: the stock, yesterday's ins and outs **by source** from the diagnostics ledger (with spoilage and the openly-booked unattributed line), today's flows so far, and for Coins the treasury's phase, trades and tax. Tapping the chip again, the card's close, or the map dismisses it.
- **Toolbars use their full width.** The top bar's groups now grow to fill each row (the speed slider stretches with its group), and the resource chips share each wrapped row evenly — the last row's chips grow to fill it; no row ends in dead space.
- **One "more map" control.** The map's own fullscreen button is gone — it overlapped Focus map on phones and did the same job worse (true fullscreen cannot run in an embedding frame or on iPhone Safari). Focus map is the single control; the hint strip takes the freed width.
- **Bottom safe area.** The shell's bottom padding now clears the Muse app's own bottom bar on phones (`max(6rem, env(safe-area-inset-bottom))`), so the last panel and the map controls are never hidden behind it.

### Verified

- Headless, through the real simulation (`tools/city-readability-check.ts`, new this release; **36 checks, all passing on seeds 7 and 42**): the land grid populates, dates itself and reads centre above wilds; density — the same house stands 3 floors on a 68-value cell against 2 on an 18-value cell; desire accrues from real walking (44 tiles in three days) and a tile pushed past the threshold is a road by morning; visible history end-to-end — two houses raised in Wattle & Timber, research moves the town to Timber Frame, a full day passes with **no face changed**, a renovation crew restyles the ordered house (remodel day and count recorded, built era kept) while its neighbour keeps the old look untouched; services prepare finite capacity dated today with coverage in range; district beds reconcile exactly with housing capacity; the housing round never splits a couple, and two households grown past any house's capacity land whole together in one tenement (15 residents, 3 households); the survey's arithmetic is exact; the save round-trip keeps the readability state and settles to a fixed point, and a save with the whole readability block stripped loads, steps on, and recomputes its grid with its buildings at honest defaults.
- One real bug the checks caught and this release fixes: desire paving judged demand **after** the night's decay, making the true threshold a hidden 18 ÷ 0.72 ≈ 25 while the overlay rang tiles at 18 — paving is now judged on the demand as the day closed, before decay.
- Regression: `tools/explain-check.ts` passes whole. `tools/controls-nodes-animals-check.ts` passes on seeds 3 and 21; on its default seed (and seed 99) its animal soak reports a rare deer stepping onto blocked ground — a sensitivity the tool's own header documents for the unmodified game on some seeds; no animal code changed in this release, and the readability systems do not touch animal movement. `tools/crowd-check.ts` (seed 11) passes whole under the new code — conservation exact, the hybrid tick still the cheaper tick (p50 57.0 ms vs 70.4 ms all-individual at 720 folk).
- Typecheck clean (client and server). The saved villages are untouched by the format: every new field defaults lazily on load.

## v0.44.2 — 2026-12-01: The layout pass — one slim top bar, the map keeps its height

A patch on Albert's notes on the v0.44.1 layout: he liked the new layout and the large village view, but it still took scrolling to reach, in wide-but-short windows (the Muse embed, a smaller browser window) the wide "mode" left the view a narrow strip dependent on the browser height, and the top was cluttered — too many outlines, resource names truncating unreadably on mobile and narrow views ("Sto…", "Sc…", "Coi…"), and top strips that scrolled sideways with hidden scrollbars so the age, the Riders warning and Tools sat off-screen without a cue. No sim changes, no save-format changes: every saved village is preserved exactly, every datum stays reachable, and every map interaction works as before.

### The top — eight blocks become one bar and a chip row

- **One slim top bar.** The day/season/weather/folk pill, the age button, the speed controls, the Tools toggle and the new Focus map toggle now share a single bar. On a narrow screen the bar wraps onto a second line instead of scrolling sideways — nothing sits off the end without a cue, and the age (with its path and the Riders warning) is always on screen. The day pill, the speed group and the resource cells have shed their outlines; a cell is outlined only when it is alerting.
- **Resources as dot + value.** The nine stores ride under the bar as borderless chips — a colour dot and the amount. The name joins only where the screen is wide enough to read it (560px and up); below that the name lives in the chip's accessible label and tooltip, where it was previously truncated into noise. Food's days-of-suppers and the coinage phase still ride along, and a shortage still turns its chip red.
- **Moved into their panels.** The coach's "Next step" (with its work-order button, its dismiss, and the self-correction watch line) and the growth status line now head the **Town** panel; the village news strip is gone from above the map — the Town panel's news section (daily highlights + the full log) already carries it whole. The "Found:" discoveries line (discoveries · town phase · mined · recycled) now sits at the head of the **Land & Craft** panel's Resources section. The first-days guide, the new-age notice and the game-over banner stay above the map — they are transient, and each is the moment it exists for.

### The map — height budget, overlays, Focus

- **A guaranteed height budget.** On desktop the shell is one screen tall; a window shorter than 680px now lets the shell grow past the screen instead — the content row takes a fixed 600px and the page scrolls — so the map is never crushed into a strip by a short window. On phones the map keeps its 74dvh with a 320px floor.
- **The below-map controls ride on the map.** The scroll pad (left edge), Centre / zoom / Cinematic (bottom-left) and the minimap (bottom-right) are overlays on the map frame, and the hint line — what the current tool or selection means, or the valley's geography — is a two-line strip along the map's top that opens in place to its full wording. The keyboard-shortcut line is gone from below the map; every shortcut is listed under Tools → ? Keys, as before.
- **Focus map.** A toggle in the top bar hides the top bar and the side panel and gives the map the whole screen — for the frames where true fullscreen cannot run. Unlike photo mode it keeps the speed controls and every camera tool, on a slim bar of its own (exit, day · age, speed), and the choice is remembered across reloads. Photo mode is unchanged.

### Verified

- Captures at desktop (1440×900) and phone (390×844): at desktop the eight-block header stack (~335px, map ~330px tall) is replaced by the bar and chip row with the map starting near the top and taking the screen's height; on the phone the age is on screen, the resources read as dot + value, and the hint strip clamps to two lines. Focus map engaged and released in the live page (map fills the screen, speed and camera tools kept), and the choice survives a reload. The moved coach, growth status and Found line were read in their new panels in the live page. The short-window rule (below 680px tall at desktop width, the content row holds 600px and the page scrolls) is verified in the shipped CSS — the capture harness offers no custom viewport size, so no short-window capture exists; Albert's live check in Muse is the real test there. The saved villages are untouched — nothing in this patch reads or writes the save format.

## v0.45.0 — 2026-11-30: The crowd hybrid — individuals to 450, counts past it

Step 3 of the adoption lot, and the release the queue paused for: Albert's scaling decision (Nov 30) — crowd hybrid past a threshold. Below the threshold every villager is an individual, exactly as the game has always been; past it, the town keeps its first 450 folk as individuals and carries the rest as **the crowd** — counts by life stage, with adult work shares by role — who still eat, work, are born, age, pass on and leave, and who step back into individual life whenever the town shrinks or the player focuses one. The saved villages are preserved exactly: every current save is below the threshold, and below the threshold the hybrid writes nothing at all — a small town's save carries no crowd block, byte-for-byte the game it was.

### The threshold — 450, and the evidence for it

- v0.43.0's performance pass measured the 0.4 s slice's p50 at 1.40 ms at 106 folk, 9.05 ms at 160, 11.22 ms at 221 and ~47–52 ms at 276–292 — superlinear, because the cost is `buildingAt` call volume fed by errand traffic (34.6% of villager-time blocked on routeless errands). Extrapolated, an all-individual town at 450 folk would pay roughly 130–160 ms per max-speed slice — far past what the slice itself can bear.
- Little Village — a far lighter simulation — qualified 512 fully individual residents and did not qualify its 1,024 pilot. 450 sits under that demonstrated ceiling with margin, above every town this game has measured (largest 292), and far above every saved village (largest 329 — Slot 3).
- The release's own paired measurement (under Verified) confirms the shape past the threshold: at 722 folk the hybrid tick costs ~82–84 ms against ~103 ms all-individual, per 0.4 s slice.

### Added — the crowd

- **Formation.** On the morning the town's true total passes 450, the reckoning settles the town back to 450 individuals and the rest become the crowd. Households cross whole or not at all — singles first, then couples, then families. The mayor, the council, archetype holders, the villager the player is living as, and anyone the player has in focus are never absorbed: focus is the boundary's rule, not an exception list. No trade is ever stripped below three working individuals. When the town shrinks back under the threshold, the crowd returns the same way, morning by morning, until everyone is an individual again.
- **Count flows, all real.** The crowd ages through the same year lengths individuals live (children → teens → adults → elders), its elders pass on at the town's own mortality, its children are born under the same gates individuals face (food, roofs, the prosperity floor), and the hungry leave when the food is gone. The crowd works: its food-line hands produce into the same ledger the diagnostics read ("The crowd's work — gardens, boats & helping hands"), its scholars add research, and in survival mode its supper is drawn and recorded like everyone else's. Every flow that used to read the individual count now reads the true total — supper, food prices, the food-days line, the birth gates, the council's plan, the statistics sample, the peak-population records, the game-over reckoning.
- **Conservation, exactly.** The town's books — arrivals (founders included) + births − deaths − departures — equal the held population, individuals plus crowd, to the person. The crowd keeps its own lifetime book (born / passed / left / promoted in / demoted out), and the Diagnostics tab shows the identity live in a new Crowd & scale block, beside the threshold and its evidence. One real leak the work found and fixed on the individual side: expedition arrivals joined the town without being booked as arrivals; they are now. Older saves predate the departures book, so an old town's identity may not balance — the diagnostics line says so plainly rather than dressing it up; a town founded today balances to the person.
- **Focus, both ways.** Crowd figures stand on the map around the plaza — up to sixty, drawn from the counts, each with a life stage and a trade read off the shares. Tap one and that person steps into focus as a full individual: a name, a role, a home, a life the town had been carrying as a count. The People panel's new **The crowd** section shows the stages, the work shares, the lifetime flows and the roofs shortfall, with a "Bring one into focus" button; a focused villager's card gains **Return to the crowd** for the way back. The mayor, the council and the callings refuse, in the sim's own answer style.
- **The numbers tell the truth everywhere.** The HUD population, the save-slot summaries, the deliberation briefing and the exports all count the whole town, and the People panel's stage counts include the crowd's bands.

### Verified

- Headless, through the real simulation (`tools/crowd-check.ts`, new this release; 18 checks, all passing on two seeds — 11 and 42): a small town gains no crowd state at all and its save carries no crowd block; a grown town crosses at 468 folk and settles at exactly 450 individuals; conservation holds on **every morning** of the growth and of a 30-day soak at up to ~722 folk; work shares sum exactly to the crowd's adults on every morning; the crowd's food work appears in the diagnostics ledger; supper feeds every mouth on all 30 soaked mornings; the statistics sample records the true total; a crowd town's crowd block survives serialisation byte-for-byte and the loaded save is a fixed point (the only load difference found is the loader's pre-existing lazy-default normalisation — buildings gaining `weaponTier`/`weaponCd` — unrelated to the crowd); the same save with the crowd block stripped loads untouched; focus steps a named villager out of the crowd and back with totals unchanged; the mayor refuses; and a 360-folk cull returns the town to 407 folk with the crowd at zero and conservation still exact.
- The perf pair, the same town both ways: at 722 folk the hybrid tick's p50 is **84.3 ms** (seed 11) / **81.8 ms** (seed 42) per 0.4 s slice against **103.4 / 103.2 ms** all-individual — the crowd carries 272 folk for the difference. Build-machine figures; the gap widens with size, because the individual curve is the superlinear one.
- Regression: `tools/explain-check.ts` (19 checks) and `tools/controls-nodes-animals-check.ts` (8 checks) pass whole under the new code.
- Load-identity checks on Albert's real saves with the new code: Slot 1 (day 861, Imperial, 71 folk) and Slot 3 (day 164, Modern, 329 folk) load **exactly as the slots report them**, serialise back to a fixed point, and never gain a crowd state. Save soaks (30 days each, copies only): Slot 3 grew 329 → 332 folk and 89 → 129 buildings, still all-individual; Slot 1 ran 71 → 67 folk, continuing the slow decline that town has been on — no game over in either.
- Typecheck and build clean.

## v0.44.1 — 2026-11-29: The inspection patch — one D-pad, a card for the land itself, and animals that walk around

A patch, not a step: the adoption queue stays paused at Albert's scaling decision, and this release is the three fixes his own inspection questions found — the scattered camera arrows and the baffling "Village" button, the resource nodes that could not be looked at (in a save running out of wood under a ring of visible trees), and the land animals drifting in straight lines over the rooftops. The saved villages are preserved exactly as they were; nothing in the save format changes — an animal's route is recomputed as it walks, never stored as anything an older save lacks.

### Changed — the camera controls are one pad, and Centre is called Centre

- **The four Scroll-map arrows are one 4-arrow D-pad** — the same grid the Live panel's inhabit pad uses, the same ±6-tile steps, the same per-direction names ("Scroll map up / left / down / right"). Still desktop-only, as the arrows were; phones never had them and lose nothing.
- **"Village" is renamed "Centre"** — because centring the camera on the map's middle is all it has ever done; nothing in the game depends on the button, and its old name promised a village screen it never opened. Its label now says what it does.
- **The Pan map toggle is removed — nothing needed it.** With no tool chosen, dragging the map already pans it (a press that travels pans; a press that doesn't is a tap — the two gestures were already told apart on release), and the keyboard arrows / WASD, pinch, the mouse wheel's zoom, and the minimap all move the camera without it. No flow depended on the toggle: it only repeated what the bare drag does, at the cost of a mode the player had to remember they were in. The geography its hint carried (the river, the two lakes, the hills, the marsh) moves into the no-selection hint under the map, so the words survive the button.

### Added — the land itself can be inspected

- **Tap a tree, rock or bush with no villager selected and it opens a card** — the building card's smaller cousin, in the same place beside the map, with the same warm outline drawn on the tapped tile. It says what the thing is, how much is left in it (the wood in a tree, the stone in a rock, the iron in a vein, clay, scrap — each stroke of work takes one), the berries or herbs standing on a bush or herb patch (which are never used up, and say so), whether a rock or vein is ore-bearing, and — for the question that prompted it — **whether a tree is a sapling or mature**, with the sapling's card saying plainly that it is about five days from timber and cannot be felled yet. Every standing node kind takes the card, not only the three that prompted it: iron veins, clay pits, herb patches and scrap piles are the same tap. With a villager selected the same tap stays an order, exactly as it always was — inspection is what the tap does when it isn't an order. Selecting a villager, a building or a caravan lets the card go; its Deselect button and Esc close it too.
- **The Land & Craft ground-counts line now leads with the forest**: trees standing and saplings growing stand at the head of "In the ground right now", ahead of the veins, pits, patches, piles and rocks — so the wood question ("trees all around, nothing to cut") has its answer on the panel that counts the ground: mature trees are timber, saplings are a promise, and the line now counts them separately. The node card repeats the two counts for the whole valley, so the answer is also there where the question is asked.

### Fixed — land animals walk around, like everything else that walks

- **Land animals route now.** A deer, rabbit, chicken, wolf, fox or boar walks to its target along a real route — the villagers' own BFS `findPath`, recomputed when the target tile changes, its final approach sliding along an obstacle the way the boats slide along a shore, and giving a spot up after a few seconds when no route can close on it (an unreachable target is wandered away from, not pushed against forever). Animal kinds and speeds are untouched, and the wood economy is untouched. **Birds keep the straight line**: flight over rooftops and rivers is theirs by design, and the headless check proves they still take it.
- Why they crossed rooftops before: animal movement never consulted the map at all — a straight line from where the animal stood to where it was going, drawn over whatever stood between. Villagers have always pathed around; now the wildlife does too. The one thing that can still put an animal on a blocked tile is the world changing under a standing one — a prospector's fresh clay pit dug on the tile a deer is grazing (found by the soak check on seed 21, forensically: the deer never moved; the pit arrived). The animal routes out on its next move; digging discoveries under wildlife is the discovery system's own behaviour and is not this patch's to change.

### Verified

- Headless, through the real simulation (`tools/controls-nodes-animals-check.ts`, new this release; 8 checks, all passing on three seeds — 7, 21, 42): a chicken sent across a built storage's footprint reaches the far side having stood on blocked ground **zero** times; a bird sent across the same footprint arrives having passed **over** blocked ground — flight unchanged; across a ten-day soak no land animal ever **walks onto** a blocked tile, the herds end the soak alive and moved (every tracked animal more than a tile from where it began), and the population holds; the ground counts read back exactly a direct tile count of trees and saplings; a world whose animals carry routes serialises and loads back whole, and a save with the route fields stripped — an older village — loads untouched and steps on, gaining routes as its animals next move.
- Two findings the checks surfaced and chased before shipping: on seed 7 the soak's rabbits and chickens are all eaten within a fortnight — reproduced **identically under the unmodified movement code**, so it is the valley's own predation, not the routing; and seed 21's one apparent crossing was the clay pit dug under a standing deer described above, not a walk-in. Both are recorded in the check's own comments so the next reader doesn't chase them again.
- Load-identity checks on Albert's real saves with the new code: Slot 1 (day 857, Imperial, 71 folk, 89 buildings, all 31 crafts, its five enacted laws, 24 animals, 339 trees standing) and Slot 3 (day 89, Stone Age, 157 folk, 38 buildings, all 31 crafts) load **exactly as saved** — day, age, folk, buildings, crafts and laws all as the slots report them — and serialise back whole.
- Save soaks (30 days each, copies only — the saves themselves untouched): Slot 1 grew 71 → 83 folk, repairs 11 → 9, the forest 339 → 352 trees with saplings 2 → 6, no game over. Slot 3 raced Stone → Industrial under the soak harness's auto-advance (its known shape), folk 157 → 197, repairs 4 → 0, forest 4 → 97 trees, no game over.
- Typecheck and build clean.

## v0.44.0 — 2026-11-29: The explainability pair, plus the small card — decisions on the record, concerns with states, growth in one line

Step 2 of the adoption lot, in the approved order (v0.43.0 landed this morning): the two explainability systems and the small card that rides the coach. The saved villages are preserved exactly as they were — the new state arrives lazily on load, its history recorded from today, never invented backwards.

### Added — one council decision routine (the record and the single takeover point)

- **Every big decision takes one shape.** What to build next (the council's plan walk and its shelter-first branch), a live deliberation's verdict, a government project proposal, an age turning, a survey — each is now framed as a **question, the real options, which of them is the default, what each option would do, and the reason the chosen one was taken**, and written into a decision history (kept to the last 24) in the Town panel's new **Council decisions — the record** section. Any entry can be replayed from its record: the options are listed with the default and the taken choice marked, and the reason stands beside them.
- **It sits alongside the live deliberation, not over it.** Deliberation stays the default-maker — its build/research choice is recorded as both the default and the choice, with its own rationale as the reason. The routine is the record everything is written into, whoever decided.
- **The standing decision is the single takeover point.** The next build the council will take — the town plan's head, with the two entries behind it as the other options, each costed — stands in the Town panel before the meeting acts. The player can **take it over**: at the next meeting the council raises the player's choice instead of its own (under the same honest guards — craft learned, stores holding the cost, a plot to stand on; if it cannot be raised that day, the takeover stays standing and the meeting does its routine business), and the record shows the takeover, who set it, and what the council's own default was. Handing it back is one tap. Government projects keep their own older takeover controls (approve / veto / replace / redirect) and now also land on this record.
- **Bridge surveys ride the routine as questions** (the Little Village fold, as a use case, no new scope): when a discovered resource's nodes run out — the honest trigger — a survey stands as a decision with four options (the hills for iron, the low ground for clay, the meadows for herbs, **across the bridge to the far bank**), each with its expected effect, the default being the resource the town has run out of. Ordering one posts a survey work order that carries the chosen focus, and the prospectors now walk the ground the decision named; the completion still marks whatever that ground holds.

### Added — stateful concerns with scored responses

- **A trouble that stands is now tracked.** The concerns roll-up has always reported the town's troubles fresh each morning; from today, a category that reads watch or serious (health, mental health, work, unrest) **arises as a tracked concern** carrying the observed problem as first seen, and moves through real states: **needs attention → responding (with a countdown) → easing → resolved**, or **did not work**. The tracked book sits at the head of the Realm panel's Concerns section, above the roll-up it builds on — the roll-up, the coach, the work orders and the ledgers are untouched.
- **Responses cost something real and carry cooldowns.** Each concern offers two answers (a travelling healer at 30c; extra rations at 8 food; a lantern supper at 20c + 6 food; treasury-funded side jobs at 24c; settling the open cases at 12c; a public hearing at 10c + 4 food…), each paid from the treasury or the stores when taken, each unavailable — with the reason stated — while its cooldown runs, the treasury is short, the stores are short, or (for the cases) no case stands open. When the countdown ends, the town judges the answer **by the concern's own measure** — the same counts the roll-up reports: eased by the threshold, the concern eases and then resolves when the roll-up itself reads sound; not eased, it is recorded plainly as **did not work**, chronicle included, and returns to the book for a different answer if the trouble still stands.
- **Petitions are a response channel.** A concern left in attention for two days draws a petition from the folk most affected — named, in their own words, asking a real sum from the treasury. Granting it is a one-day response: the trouble eases a little and faith in the leaders rises, which is what a granted petition is. Any answer meets the petition; ignoring everything for six days is marked too.
- **A council record scores the player.** Answered within two days +3, answered +2, resolved after an answer +3, an answer that did not work −1, a concern left six days unanswered −2 — with the running tally (answered / resolved / failed / ignored) and the latest entries shown at the head of the Concerns section.
- **Freight-route readiness is concern content** (the second Little Village fold): the roll-up gains a **Roads & trade** entry whenever the town's outward routes are waiting on something — the expedition's own blocker and the order board's waiting notes, each phrased "waiting because…" with its reason, never invented.

### Added — the growth status card

- **One line, under the coach**: growing, **slowed, halted or reversed — and why**. The week's movement is read off the statistics history's own samples (this week against the week before for "slowed"), and the why is the **coach's blocker ranking** — `coachBlocker` is survival-ordered, so its head is the reason — falling back to roofs, food and prosperity when the coach is silent. One truncated line, always the same height, so the map never moves for it either.

### Verified

- Headless, through the real simulation (`tools/explain-check.ts`, new this release; 19 checks, all passing on two seeds): a fabricated deliberation lands on the record framed with default, options and reason; a takeover is accepted, the council raises the player's well over its own house, and the record shows the takeover; a survey stands when the iron runs out, is ordered across the bridge as a takeover of the default, and the order carries its focus; a health concern arises from folk made unwell, draws Yara's petition at 15c, is answered by the healer at a real 30c (treasury 500 → 470), eases on its own measure (3 → 1) when the countdown ends, and resolves when the roll-up clears — the record scoring each step; a second answer, overtaken by deepening trouble mid-countdown, is judged **did not work**; the growth card speaks in a known state; the state survives a save/load round-trip, and a save serialised **without** the new field loads, steps, and starts its record from today.
- Load-identity checks on Albert's real saves with the new code: Slot 1 (day 362, Imperial, 150 folk, 80 buildings, 17 crafts, its five enacted laws, 32 repairs) and Slot 3 (day 89, Stone Age, 157 folk, 38 buildings, all 31 crafts) load **exactly as saved** — neither carries the new state, both gain it lazily, and both compute a standing decision and a growth line from their live state on the spot.
- Save soaks (30 days each, copies only — the saves themselves untouched): Slot 1 grew 150 → 172 folk, repairs 32 → 20, crafts 17 → 25, no game over — its v0.42.1 shape. Slot 3 raced Stone → Future (folk 157 → 197, repairs 4 → 0, forest 4 → 82 trees), the top steps holding it as designed — its age turns now land on the decision record as they happen.
- Typecheck and build clean.

## v0.43.0 — 2026-11-29: The pace lab and the 200+ folk performance pass — the cheap measurement wins

The first release of the adoption lot Albert approved from the Claude village-sim learnings report ("Take the lot, in the suggested order", Nov 29): the two measurement instruments, before anything they will judge. Neither changes the game — the simulation, the renderer, the saves and the server are untouched; what ships is a pace lab in the harness, a performance pass beside it, their results written into the Diagnostics tab, and the full adoption queue recorded in the roadmap. The saved villages are preserved exactly as they were.

### Added — the pace lab (tools/pace-lab.ts)

- **The same world under two models.** The climb harness compared different runs; the lab founds ONE world per seed and plays it twice — under the rules as they ship, and under a candidate expressed as a data patch to the age ladder's tables (never a code fork, so the candidate plays the real simulation under different asks). Every morning's wait is attributed by the game's own capability checklist, and the two trajectories are diffed step by step, with population graphs over time.
- **The founding case, caught.** The first candidate is v0.42.0's top steps reconstructed — the pace miss the lab exists to catch. Across **six fresh seeds** (the qualification discipline adopted from Little Village: a fix that helps on two seeds and hurts on four is what the lab catches, so the lab's own first report is held to six), the verdict is unanimous: the candidate reaches Space faster on all six (by 13–20 days where the base finishes; by 140+ on the two worlds where it doesn't), and on all six the last two steps collapse to one day each — the shape the lab flags automatically as "step collapse". On the historical seeds it reproduces v0.42.0's shipped measurements exactly (44 days on seed 5, 74 on seed 2) while the base reproduces v0.42.1's Run L (87 days) — the instrument is calibrated against history.
- **A process-position sensitivity, found and controlled.** The sim keeps a few module-level timers and scan cursors, so a world's history depends faintly on what ran before it in the same process — seed 5's town took one road as a process's first run and another as its second, which is what hid a stall (below) from every earlier measurement. The game (one village per page) never sees it; the lab runs every compared run in a fresh process as that process's first world, and seed 2's pair proves the control: six steps identical to the morning and the attribution, divergence only where the patch acts.
- **A bimodal last step, exposed and recorded as a watch item.** On four seeds the shipping rules' Future → Space step costs 8–11 days; on seeds 3 and 5 it never completes within the 250-day cap — every morning attributed to the seat, the Launch Pad never standing. A probe replay of seed 5 gives the stall its shape: the town plan carries the pad third in its queue for 110 sampled days, behind a farm and a house that also never become sites (on most sampled days no construction site of any kind is open), while the pad's crew (13–15 seasoned scholars against two needed), the in-age practice and the mastered book all stand ready, and from day 70 the town's iron flow lapses too (0.1–0.4/day against the 4 asked). Reported with its evidence, not fixed: this release measures, and a fix designed from two trajectories is exactly what the lab exists to test first.

### Added — the 200+ folk performance pass (tools/perf-pass.ts, tools/perf-step.ts)

- **A mature town, measured properly.** A real town grown by the climb harness to the Space Age (seed 2, Space on day 87) and settled to 292 folk with 82 buildings standing (serialized state 1,026 KiB). Tick and frame costs are reported as **percentiles, not averages**, at the two slice sizes the game itself uses and at 1× and 32×, with morning ticks (which run the day's reckoning) separated: they cost ~1.5× the ordinary median — the day's work arriving as one lump, the shape the Claude project's staggered day jobs exist to spread.
- **What dominates: one question.** A CPU profile of the stepping alone puts **~85% of self-time in `buildingAt`** — the "what building stands on this tile?" lookup — and ~7% in rebuilding its grid; everything else in the simulation is at or under 1% apiece. The lookup is already O(1), so the cost is call volume, and the pass's idle/blocked metric names the caller: sampled every tick for three days, **34.6% of villager-time is blocked on an errand with no route** (against 6.1% idle) — failing fast (longest single stretch 10 sim-seconds) and failing again (235 of 292 villagers blocked in 3+ separate episodes; 17 buildings stamped unreachable in the last seven days). A search that finds no route is the search that walks the whole grid. The recorded levers for the scaling work, in order: fewer questions (route caching, a per-tick search cap, not re-asking about known-unreachable errands), then the frame policy — at max speed this game sheds frames and keeps its ticks exact, the reverse of a frame budget that drops ticks.
- **The scaling curve, for the decision it feeds.** The same 0.4 s slice on snapshots of the one town on its way up: p50 1.40 ms at 106 folk, 9.05 at 160, 11.22 at 221, ~47–52 at 276–292 — folk ×2.7, tick ×34, because what multiplies is the questions each folk asks of a map that also grew. All-individual simulation is comfortable into the low hundreds and steepens hard toward 300 on this evidence; set beside Little Village's 512 qualified individuals, the plausible crowd-hybrid threshold range runs higher than the 300–400 first suggested. The decision itself is the queue's pause point, after v0.44.0, and stays Albert's.
- **The paired samples the method asked for.** Operating frames (step + draw together) measured against suspended ones (paused: draw only, 3.29 ms at the median, paid about one frame in thirty — pausing is nearly free; the game's cost is the simulation, not the picture), and seasonal samples on the same town (the 0.4 slice's median 43.47 ms in Summer, 36.58 in Winter — the calendar moves the tick ~15%, population moves it by thousands of percent). All figures were measured headlessly on the build machine, a throttled shared sandbox far slower than a player's device; the Diagnostics report carries that caveat wherever a millisecond appears, and claims only the shapes as portable. The pass's two full runs reproduced the tick medians within ~2%.

### Recorded — the adoption queue

- ROADMAP.md's Open issues now carries the full folded queue Albert approved: eleven releases, v0.43.0–v0.53.0 — this measurement release; the explainability pair (v0.44.0); the pause for his scaling decision; the crowd hybrid standalone if approved (v0.45.0); city readability (v0.46.0); maintainability and provability (v0.47.0); player control (v0.48.0); world choice (v0.49.0 — declined Nov 1, approved Nov 29); more techs in two stages (v0.50.0, and the energy ladder standalone at v0.51.0); outposts (v0.52.0) and factions (v0.53.0), each standalone with its own discussion first — with the Little Village learnings folded into v0.44.0–v0.51.0 and the next lot (v0.54.0+, personal-life loops first) recorded after them. The robustness rule stands: large systems each stand alone, nothing large is folded with anything else, every release verified headlessly.

### Verified

- The Diagnostics tab gains both reports — the lab's six-seed step tables and population graphs with verdicts, and the pass's percentile tables, scale curve and profile shares — and the diagnostics export carries both as text.
- No game code changed: `sim.ts`, `render.ts`, the server actions and schema are untouched this release. Both tools and the client typecheck clean.
- The saved villages load exactly as saved (checked against the live slots during the build): Slot 1 — day 359, Imperial, 150 folk, 80 buildings, its five enacted laws and 73-deep repair queue intact; Slot 3 — day 89, Stone, 157 folk, all 31 crafts. Nothing was written to any slot.

## v0.42.1 — 2026-11-28: The top steps take their real time — the pace fix v0.42.0's own evidence called for

The follow-up Albert's pace brief required: v0.42.0's measured runs did not meet it. Seed 5 reached Space in 44 days — faster than the v0.41.0 climb (47 days) it was meant to slow — and the final two steps took one day each in both towns, because everything they asked for (seasoned scholars, the library and school, iron and gems already flowing) had been standing since the steps below: the town arrived to find its capability already complete. This build makes the top steps ask for work that can only be done once the town arrives — in-age seasoning, and a seat the step itself demands — still through the infrastructure, never through a timer or arbitrary pacing, per the standing principle. The saved villages are preserved untouched: same folk, same buildings, same age, same stores, same laws.

### Changed — the top steps ask for the age's own work

- **Specialists at the top steps are seasoned in the age itself.** A second practice ledger (`ageTradeXp`) accrues alongside v0.42.0's trade seasoning on the same work, starts over when a villager changes trades, and resets for the whole town the morning an age turns — the new age's work has not been done yet, by anyone. The Modern → Future and Future → Space steps now require their scholars to hold 450 seconds of it (about ten working days) on top of full seasoning. It is practice, not a clock: a town that keeps its scholars at their benches earns it at the work's own pace, and the council's by-need labour already keeps the bench staffed, so the practice accrues from the age's first morning.
- **The Launch Pad is the Space step's seat, and the Future Age raises it.** The pad's age gate moved from the Space Age to the Future Age (7), it joins the Future step's seat list staffed by two seasoned scholars, and its materials (30 stone · 24 iron · 4 gems) stand under the same reserve claim as every other seat's. Spaceflight — the pad's gate craft, at 260 the book's dearest — is pursued by the council as the decided craft of a planned building, as gate crafts have been since v0.36.0. The rockets still fly only in the Space Age: the space program's own age gate is untouched, so a pad raised in Future stands crewed and silent until the age turns.
- **The top steps ask the whole book:** crafts mastered 29 for the Future step and all 31 for Space (from 28 and 29) — a spacefaring town has finished its book, Spaceflight included.
- **Saves credit their veterans:** a village saved before in-age practice existed loads with every seasoned villager credited the age's practice in full — the same veteran credit trade seasoning received in v0.42.0 — because a town that has stood in its age for hundreds of days has done that age's work. No standing town's step un-meets on the morning the rule arrives.

### Fixed — the verification village had stopped standing ready

- Re-checking the top steps exposed it: v0.42.0's raised ladder left the verification village's Imperial seed holding 17 crafts against a 21-craft step; the seasoning rule left every seeded bench at zero practice, so no seeded age could advance on the checklist the scenario exists to demonstrate; and the seeding named its specialists before the election, whose labour matching shuffled them back into the general pool. The seeding now gives the Imperial town its step's full 21 crafts, names its bench after the election, credits that bench as seasoned and practised in the age it stands in, sizes the scholar bench to the Space step's eight, and stands the Future seed with its Launch Pad already raised. All four advance-ready seeds (Imperial through Future) read ready on the game's own checklist again, verified headlessly.

### Measured — the road to Space on the corrected top steps

- The same harness, the same two seeds, the same 600 days (tools/age-climb.ts). **Both towns reach the Space Age, healthy, and both are slower than v0.41.0.** Seed 2 climbed in **87 days** (Bronze 25, Iron 41, Classical 46, Imperial 48, Industrial 62, Modern 72, Future 79, Space 87) at 289 folk, growing at every step — against 47 days under v0.41.0 and 74 under v0.42.0. Seed 5 took **92 days** (Bronze 24, Iron 34, Classical 44, Imperial 55, Industrial 60, Modern 72, Future 82, Space 92) at 220 folk — the town v0.41.0 never got to Space at all (Future day 73, then 528 days held), and v0.42.0 rushed in 44. Seed 5 was re-run alone after the combined run and produced byte-identical output.
- The top steps, per-step: Modern → Future **7 and 10 days**, every attributed day in both towns the scholars' in-age practice; Future → Space **8 and 10 days** — in seed 2, six days of in-age practice and two of the pad; in seed 5, ten days of the pad alone (Spaceflight pursued as the plan's decided craft, the materials held against the claim, the pad raised and crewed). In the sim's clock (a day is 90 s at 1×, ~2.8 s at 32×), 87–92 days is about **two and a quarter hours at 1× — a long session — and a few minutes of fast-forward at max speed**, inside a shortish session of actually playing: the pace Albert set, now met on both towns' evidence.
- The Diagnostics road-to-Space section is rewritten from these runs (Runs L and M, the new ladder table first); the v0.42.0 runs are kept there as the before picture, with their one-day top steps named as what this build answers.

### Verified

- Headless, through the real simulation: the two 600-day climbs above plus the byte-identical seed-5 re-run; the verification village at every seed age (Imperial, Industrial, Modern and Future all read canAdvance on the checklist; Space has no next step); a stripped-field round-trip — a Future town saved without the new practice field loads with its step still standing, all 21 of its seasoned folk credited and none of its 99 unseasoned folk credited.
- Load-identity checks on Albert's real saves with the new code: Slot 1 (day 359, Imperial, 150 folk, 80 buildings, 16 crafts, its five enacted laws — granary, openroads, commons, fairmeasures, watch) and Slot 3 (day 89, Stone Age, 157 folk, 38 buildings, 31 crafts) load **exactly as saved**; every seasoned villager in them (138 in Slot 1, 129 in Slot 3) is credited the age's practice in full, and Slot 3 still stands ready to advance the moment it loads.
- Save soaks (30 days each, copies only — the saves themselves untouched): Slot 1 drained its repair queue 73 → 19 while growing 150 → 174 folk, crafts climbing 16 → 24, treasury 34c → 367c, no game over; its iron store sat flat again, so its Industrial step still waits ahead of it on the Exchange, the Library and iron genuinely flowing — the standing watch item, unchanged. Slot 3 (the town that banked everything while stuck: all 31 crafts, seats, flows) raced the lower ladder to Modern inside the soak's first ten days — then the new top steps held it as designed: its second decade went to the Modern Age earning the Future step on in-age practice, and it stood in the Future Age at the soak's end (folk 157 → 181, repairs 4 → 0, forest 4 → 50 trees) with the Launch Pad still ahead of it. Under v0.42.0's rules its top steps would have fallen in a day each.
- Typecheck and build clean.

## v0.42.0 — 2026-11-28: The town heals — the repair-and-exhaustion spiral, and a slower, honest climb

Albert's word on both halves ("Alright let's proceed", and on the pace: slower — Space still reachable in a shortish session at max speed and a long session at 1×, the exact target left to judgement). The town-health pass fixes the spiral diagnosed in the v0.41.0 runs — building decay, repair drafting, energy recovery, all designed from the infrastructure per the standing principle, no timers or invented thresholds — and the climb is re-paced through the same infrastructure: capabilities that take their real time to build. The saved villages are preserved untouched: same folk, same buildings, same age, same stores, same laws.

### Fixed — the spiral: decay, drafting, energy

- **The engine was a house nobody could stand beside.** The probes (villager-time sampling, repairer traces, stand-tile inspection of the dying seed-5 town) found it exactly: the worst building in town — a house at 11–12% condition, sealed in by its neighbours with not one open tile beside it — was picked by the repair draft for every builder and every handy adult, ignoring who was already claimed. The work itself found no tile to stand on and freed the repairer the same step, so the town's whole handy workforce looped assign→idle forever on a house that could never be mended: one repair completed in ten days, total building condition fell 462 points, and production stopped while 25 miners, 35 farmers and 26 scholars stood on the roster. A sealed building is now mended from **scaffolding reach** — the nearest open ground within reach of its walls — and only a building no one can reach even that way is struck from the queue. The draft itself is **claim-aware** (a building already claimed is not re-drafted) and **store-aware** (a repair the stores cannot pay for does not draft anyone), and only a true **ruin** drafts every handy adult; a merely worn building is the builders' work.
- **Energy is spent by effort.** Talking, playing, celebrating and walking to an errand drained at the full work rate, so a social town ran exhausted: 93 of 183 folk under a quarter energy in the sampled town, chat alone taking 30% of all villager-time, builders spending 83% of theirs chasing conversation. Light tasks now drain at a light rate and idling at less; work drains as before. A villager whose energy runs out **breaks off the errand and goes home to rest**, whatever had them — the pinned-at-empty states end there — and a chat partner who keeps drifting is given up on after a long moment instead of being trailed across the map (the chase never tripped the old long-path let-go, because the partner moved in short hops).
- **Lived-in homes are looked after.** A house or tenement with a resident decays at a little over half the rate of an empty one — the people in it patch their own roof. Empty homes rot at the full rate, so a shrinking town's abandoned quarter still falls; a lived-in street no longer drafts the whole town to hold it up.
- **Construction takes the time the building is worth.** Progress scales with a building's materials and footprint: a house still rises in a morning, a town hall takes a crew the better part of a day, the Launch Pad is a project. (Before this, every building rose at the same rate, which is part of why seats could stand the same morning they were staked.)
- **Farmers farm first.** A farmer with field work does it before pitching into the general construction call — in the measured towns a third of farm time was going to building sites while fields stood unplanted and the larder hit zero. Construction takes farmers only when the fields give them nothing.

### Fixed — what this build's own rehearsals exposed

- **The council starved its seats a second way, and its supply lines with them.** In one rehearsal timeline the seed-5 town quarried its valley down to a single surface rock and stood at the Classical step with stone flowing at a tenth of the ask — and no mine, kiln or recycling yard, because the town plan pushed its supply lines behind every amenity and then cut the plan at six entries: the buildings that would have saved it were seventh in line, forever. The plan now carries its **lifelines ahead of its comforts** (mining camp, mine, kiln, recycling yard, smithy) and holds **eight entries**; and the council meeting **serves a raisable seat before routine business** — a permanently urgent routine head (houses, while a town grows) otherwise re-wins every meeting the day its last site completes. Emergencies keep their own order and still outrank the seat: a starving town plants, a roofless town houses.
- **The watch could never season.** When the seasoning rule below was first rehearsed, a guard's patrol — the goto errand — was not counted as practice, so a guard who only ever patrolled could never become a seasoned guard, and the Classical step walled on it. Patrol is the guard's work, and it counts. (The same rehearsal caught the practice ledger's cap sitting below the seasoning threshold itself, so nobody could season by working at all; the cap now sits at twice the threshold.)

### Changed — specialists are seasoned, and the climb takes its real time

- **A title is not a capability.** A step's specialists, and the keepers a seat's staffing asks for, must now be adults who have **practised their current trade** — about twenty working days at the work (900 sim-seconds in the trade, tracked per villager; changing trades starts the practice over). This governs the checklist and seat staffing alike (Library, School, Granary, Guildhall, Barracks, Exchange). Villages saved before seasoning **credit their veterans on load** — a long-served adult, or one with real craft or skill behind them, starts seasoned in the trade they hold — so no standing town's step un-meets on the morning the rule arrives: measured on Albert's saves, 138 of 139 adults in Slot 1 and all 129 in Slot 3 came up seasoned.
- **The ladder's asks rose where a working town clears them without noticing, and nowhere else:** crafts mastered 3 / 7 / 12 / 17 / 21 / 25 / 28 / 29 up the ladder; wood flowing 3 a day, food 6; stone 3.5 a day at the Classical step; iron 2.5–4 a day on the upper steps; gems a quarter a day for Future; four seasoned farmers for Iron, four seasoned guards for Imperial, three seasoned traders for Industrial, six seasoned miners and prospectors for Modern, six seasoned scholars for Future, eight for Space; and the **School joins the seats** the step into Modern asks for (Exchange, Library, School). Every ask remains reachable by trade or by time alone on the poorest terrain — slower there, never walled.
- **The pace, in the sim's own clock:** a game day is 90 sim-seconds — 90 seconds of real time at 1×, about 2.8 seconds at the 32× top of the speed slider. The measured climbs below (44 and 74 days) are therefore roughly **one to one-and-three-quarter hours at 1× — a long session — and a few minutes of fast-forward at max speed, inside a shortish session** of actually playing. Nothing in any step waits on a clock; the days are research being done, trades being practised, seats being built and materials held against the claim.

### Measured — the road to Space on the town-health rules

- The same harness, the same two seeds, the same 600 days (tools/age-climb.ts). **Both towns reach the Space Age, healthy and growing.** Seed 5 — the town that under v0.41.0 reached Future by day 73 and then shrank 183 → 53 across 528 days in the spiral — climbed the whole ladder in **44 days** (Bronze 23, Iron 27, Classical 30, Imperial 33, Industrial 35, Modern 41, Future 42, Space 44) and stood at 265 folk, its production never stopping and its repair queue in single figures. Seed 2 took **74 days** (Bronze 24, Iron 40, Classical 45, Imperial 47, Industrial 61, Modern 71, Future 72, Space 74) at 222 folk, growing at every step — deliberately slower than its 47-day v0.41.0 boom, because its specialists must now be seasoned and its seats must actually stand for the step that asks for them. Per-step days: Stone→Bronze 23–24, Bronze→Iron 4–16, Iron→Classical 3–5, Classical→Imperial 2–3, Imperial→Industrial 2–14, Industrial→Modern 6–10, Modern→Future 1, Future→Space 1 — the ladder's days now sit at the bottom and the middle, where a town is made; the top steps turn in a day in a booming town because the capability honestly stands there first.
- The Diagnostics road-to-Space section is rewritten from these runs (Runs J and K); the v0.41.0 runs are kept there as the before picture.

### Verified

- Headless, through the real simulation: the two 600-day climbs above; the probe series that found the spiral's engine (state samples, a ten-day villager-time window, repairer-step classification, a tick-by-tick repairer trace, stand-tile inspection, and live checklist reads) — before the fix, one repair completed in ten days and condition fell 462 points; after it, the same towns produce, mend and climb.
- Load-identity checks on Albert's real saves with the new code: Slot 1 and Slot 3 load with day, age, folk, buildings, stores, crafts (same sets) and laws **exactly as saved** — Slot 1 keeps its five enacted laws (granary, openroads, commons, fairmeasures, watch) — and Slot 3 stood **ready to advance the moment it loaded**, every check met.
- Save soaks (30 days each, copies only — the saves themselves untouched): Slot 1 (day 359, Imperial, 150 folk) **drained its repair queue 73 → 13** while growing to 174 folk, crafts climbing 16 → 25, its forest regrowing from zero standing trees, no game over; its iron store sat flat across the soak, so its Industrial step still waits ahead of it on the Exchange, the Library and iron genuinely flowing — the town is healthy, the step is still to earn, and the report says so. Slot 3 (day 89, Stone Age, 157 folk — the town that could never advance) climbed **Stone → Imperial in 30 days**, repairs 4 → 0, folk 157 → 200, forest 4 → 80 trees.
- Typecheck and build clean.

## v0.41.0 — 2026-11-28: Ages are earned, not bought — the capability rebuild

Albert's approved rebuild of the age system (approved Nov 26, dispatched Nov 28 after the usage reset): the v0.37.0 Age Study — a goods-and-coin price paid out of the stores and the treasury, then pursued as scholar momentum — is gone entirely. No age step has a stored-food price, a goods price, or a coin price any more, and food never prices an age. The saved villages are preserved untouched: same folk, same buildings, same age, same stores.

### Changed — how an age turns
- **An age turns when three live conditions hold at once, and nothing is paid and nothing banked:**
  - **Knowledge** — the step's crafts are mastered, exactly as now (2 crafts for Bronze, rising to 27 for Space). Still the one cumulative measure: knowledge is never unlearned.
  - **Capabilities** — the age's signature buildings (its seat, as before: Library for Bronze, Granary + Library for Iron, and so on) must stand **and be staffed** by the folk whose work they are (a scholar at the Library, a farmer at the Granary, two guards at the Barracks, a trader at the Exchange); the age's **key material must be flowing** — produced or traded in at a real average daily rate over the last fortnight, measured on the town's own flow ledger (wood for Bronze, food for Iron, iron for Classical, Industrial, Modern and Space, stone for Imperial, gems for Future); and **enough specialists must be doing the age's work** (scholars for Bronze and the top steps, farmers for Iron, miners & prospectors for Classical and Modern, guards for Imperial, traders for Industrial).
  - **Connections** — where the age historically arrived through trade (Bronze, Classical, Industrial), an **active trade link** must stand: a neighbour traded with within the last 45 days, or a league partner.
- **The cost of an age is building the capability** through normal construction and normal work. A town on unlucky terrain imports its key material by caravan and gets there slower — a flow can be traded in as well as mined, so no terrain walls a step. Every condition is judged on the town as it stands today: a capability let slip (a seat ruined, its keeper gone, the flow dried up) closes the moment again until it is rebuilt.
- The Ages panel now shows the checklist grouped as Knowledge / Capabilities / Connections; the age button reads "Enter the X Age"; the step is a single deliberate act (the player's, or the council's under auto-advance, the morning the capability stands together). Research momentum is no longer diverted into a study — all of it flows to the town's ordinary pursuit again.
- **The council works toward the capability the way it works toward everything else:** by-need labour now staffs a standing seat's keepers and fields the next step's specialists, just as the town plan already raises the seat buildings themselves.
- **Retired with the prices:** the council's tax lever that saved coin toward a study (v0.40.0) — there is nothing to save toward. The trader reserve floor keeps only its remaining honest claim: the building materials of the next age's seat buildings not yet standing, so traders don't sell the timber and stone the seat will be framed from. Repairs and restyle queues respect the same floor, as before.
- **Saves:** a village saved with an Age Study commissioned under the old model loads with the study dissolved — not completed, not refunded; the price it paid stays spent, as history — and a line in the village log says so. Age, folk, buildings, stores, laws, path and crafts are all exactly as saved.

### Fixed — what the measurement exposed underneath
- **Miners dig what the town is short of.** The first capability runs stalled at the seats — not on any new condition, but on stone: the day iron was discovered, every miner switched to the iron veins forever, and stone production fell to exactly zero in a grown town while its council waited on 12 stone for the Exchange (measured: 200+ days at the Imperial step with every other condition green). The labour system already staffed miners *by* stone need; now the miners' own targeting follows the same reckoning — while stone stands below its working line (the shortage-taught line, or the reserve floor's claim for the next age's unbuilt seats), the face a miner works is rock; a town with stone in hand sends them to the veins, as before.
- **The council's routine building honours the seat claim.** The reserve floor bound traders and automated queues, but not the council itself: a measured town sat at the Imperial step for hundreds of days with its Exchange first in the plan, because every council meeting found the wood or the stone a house or a field had just taken — the seat's three costs never stood together. A routine council build now leaves the unbuilt seats' building costs untouched (once their crafts are learned and the plan carries them); the seat itself, and emergencies — a starving town plants, a roofless town houses — keep their own order.
- **The jewel box has a floor.** The same runs showed the other half of the seat problem: a town that had struck 19 gems in its hills held none the morning after it turned Iron — with every common good standing at its trader floor, the traders' sale cascade liquidated the entire gem stock in a day (gems carried a floor of zero), and the Exchange two ages later waited hundreds of days for two more. Gems are a building material (Exchange, Temple, Monument, Launch Pad), not export stock: their standing trader floor is now 4, and a gem-rich town still sells every gem above it.
- **Every inflow is booked in the flow ledger.** A flow condition is only honest if the ledger sees the flow: gem strikes in gold-bearing veins and rock, mine-shaft gems, and the goods caravans land (Stoneford stone, Willowmere food, Highmere iron, Solenne gems) all landed directly in storage, invisible to the ledger the flow is measured on. They are booked at their chokepoints now, as "produced" — caravan goods under "Neighbour trade", like diplomatic trade already was — which also shrinks the Diagnostics ledger's "Other / unattributed" line.

### Measured — the road to Space on the capability model
- The same headless harness, the same two seeds, the same 600 days as the v0.40.0 "before" picture (tools/age-climb.ts, its day-attribution now judged by the capability checklist: research / seat / staff / flow / specialists / trade / mixed). **The Space Age is reached: seed 2's town climbed the whole ladder in 47 days** — Bronze 18, Iron 34, Classical 35, Imperial 37, Industrial 43, Modern 44, Future 46, Space 47, at 311 folk — and no step in either run waited on a stock or a price, because none exist: every attributed day was the first step's research, a seat rising, or a flow. **Seed 5's town made its fastest climb ever** — Future by day 73 (under the old prices it reached Modern by day 92 and never left it) — and then held at the last step for 528 days on the iron flow alone: its production had stopped entirely (last iron day 69; 25 miners on the roster, 154 veins in its hills, its people absorbed by repairing houses at 11% condition with half the town under a quarter energy), and it shrank 183 → 53 folk. That repair-and-exhaustion spiral predates this rebuild — the v0.40.0 runs shrank the same way while waiting on prices — and with the prices gone it stands exposed as its own disease: it is the next measured problem, a town-health pass, not an age change. Per-step days for the new ladder: Stone→Bronze 16–17, Bronze→Iron 16–26, Iron→Classical 1–5, Classical→Imperial 2–10, Imperial→Industrial 5–6, Industrial→Modern 1, Modern→Future 2–9, Future→Space 1 in the town that arrived healthy.
- The Diagnostics road-to-Space section is rewritten from these runs; the v0.40.0 runs are kept there as the before picture.

### Verified
- Headless, through the real simulation: the two 600-day climbs above; the verification scenario re-seeded for the capability model (its disposable towns stand with seats staffed, materials flowing and the trade road open, and the advance trigger turns each seeded age — Imperial through Future — on the checklist alone); a legacy-save check (a world saved with a study in progress loads with the study dissolved, the village otherwise byte-for-byte itself, and re-saving does not resurrect it).
- Save soaks of Albert's own villages on the new rules (30 days each, copies only — the saves themselves untouched): Slot 1 (day 359, Imperial, 150 folk) grew to 171 folk, its repair queue drained 73 → 20, its crafts climbed 16 → 24, no game over. Slot 2 (day 317, Industrial, 64 folk) carried a live Age Study from the old model: it loaded with the study dissolved and stepped on cleanly — all 31 crafts mastered, repairs 36 → 7, iron flowing again by the end.
- Typecheck and build clean.

## v0.40.0 — 2026-11-26: The town that froze at its own door — the measured run, the forest, the guide, and the growth stall

Albert's queue, merged into one release as he approved: the measured re-run to Space; the wood wall he hit on a brand-new save ("There is never enough wood") and his general resource brief — no town hard-blocked by its terrain, no resource yo-yoing between overgrowth and zero, every resource treated the same way, difficulty may slow a town but never dead-end it; the First Days guide ("5 of the 7 are practically done instantly while the other 2 take like over 100 days"); the phone bounce from the coach's "town is watching" line; and the growth stall ("Growth seems to slow down permanently after the boom cycle is finished. We want the town to grow to a nice number like a city would."). Raids are untouched, as he said he doesn't notice them. The saved villages are preserved untouched.

### Measured — the re-run
- Two fresh towns (seeds 2 and 5) were run headlessly for 600 days each on the repaired rules, through the same harness as v0.39.0, and the Diagnostics road-to-Space section is rewritten from the runs: a council town reached the **Modern Age by day 92** and another **Imperial by day 59** — under v0.39.0's rules no town passed Iron in 600 days. Per-step days are now measured for six of the eight steps (Stone→Bronze 15–18 days, Bronze→Iron 15–21, Iron→Classical 7–27, Classical→Imperial 1–15, Imperial→Industrial 4 in the fed town, Industrial→Modern 19). Research is never the wait; seats are first, then goods, then coin at the top.
- What the runs found, in order of depth: the town froze at its own storage door (below); the council was starved three separate ways (below); farms in a path-cut district burned the town's farmers; and at the top of the ladder the larder and treasury both run at about break-even at city scale, so stock prices — 140 or 200 food held on one morning, 1,100c and 2,200c — are met only in good seasons or not at all, and a waiting town shrinks. Both runs ended that way, at different steps.

### Fixed — the freeze and the council
- **Separation steering can no longer undo a walk.** The gentle push that keeps walkers from stacking could shove a villager back by more than the last tile of their walk, every tick, at a one-tile doorway. At the storage hut's stand tile the whole town jammed: a measured town of 192 ended with 139 villagers frozen in a pile two tiles short of the door, energy gone, loads never landed, ripe fields unharvested. A villager who arrives this step is not pushed at all now, and any other push is capped at half the distance actually walked. The seed that froze at 192 folk now grows past 360, moving and healthy.
- **The morning repair round queues everything worn below 55%**, worst first — the five-a-morning intake cap is gone. The cap was exactly the kind of arbitrary pacing Albert's principle retires: it kept a dozen failing buildings permanently "unqueued", which fired the council's upkeep branch at nearly every meeting and starved the town plan. Hands, not intake, are the real limit.
- **The council's upkeep branch speaks only when the repair system has stalled entirely** — a failing building and an empty queue. While the queue is full and crews are out, the meeting belongs to the plan.
- **An open building site outranks the repair queue for builders** (a ruin still pulls a builder first). In a mature town the queue never empties, so sites stood at 0% for days and the plan froze behind them; the morning round likewise no longer re-drafts the construction crew while a site stands open.
- **The plan walk rotates:** while a site of a kind stands open, that need is being served and the meeting serves the next entry — a permanently urgent head entry (the farm, while the larder was thin) re-won every meeting in the old rule, and a barracks queued third waited 530 days in one measurement. In a food emergency, a farm placement stakes a second field in the same meeting.
- **The plan counts mouths against fields:** farms queue while the fields' yield (~3.5 food/day each) falls under the town's ration with a quarter to spare — not by the crop state at one moment (a farm reads unplanted the morning after harvest, and all winter) or by farmer count alone.
- **Unreachable work stops eating the town:** the path watchdog stamps a building it cannot reach; farm picks leave a stamped field alone for a week (a regrown forest had cut 17 of 33 farms off in one measured town, and farmer after farmer walked to them while 2 fields stayed planted); a hauler who cannot reach the storage hut sets the load down instead of looping haul–blocked–haul forever, which had trapped 27 of 31 farmers in one town.
- **Houses already rising count toward the housing cap** in the plan, so a town at its cap stops re-queueing the same house at every meeting; the council may keep **two foundations open at once** instead of serialising the whole plan behind one slow build.
- A site no builder can stand beside is **struck after five days without progress** — timbers refunded, reason logged and chronicled — and a repair no one can path to is struck from the queue for a week instead of drawing the town to it daily. Albert's new save had two house sites wedged at 0% forever, which froze its whole plan: no farm was ever built, and the town sat in the Stone Age at food 0–5.

### Fixed — resources: the forest, and every resource the same way
- **A felled tree leaves a living stump** that usually sprouts a sapling (coppice regrowth; less on Harsh, more on Gentle) — the forest's footprint survives its own harvest instead of being erased tree by tree.
- **The forest spreads from its own edge** while it is thin (under ~340 trees), and **wind-borne seed** reaches even a valley cut to zero trees — Albert's main save sat at 0 trees and 0 saplings, a state edge-spread alone could never restart. Wind seeding is deliberately the slowest route back, but it never closes, on any terrain or hardship setting: a town can always get there eventually, as Albert's brief requires.
- **Resource nodes no longer bar a building plot:** the ground is cleared for the work — trees felled for timber, saplings and boulders grubbed out — so a recovered forest cannot rewild the town's own farmland ring out from under its plan (it had: the council named farm after farm with no legal plot for any).
- **Labour scales with the town it feeds:** farmers at about one per ten folk (a farmer feeds roughly twelve; the old hamlet-sized caps planned a permanent deficit at city size), lumberjacks and miners about one per fourteen, scholars up to twelve. A by-ability town sliding toward famine drafts its best field hands before the larder empties, as the by-need doctrine already did.
- **Clay joins the traders' export list** (a measured town sat on 806 clay while its treasury starved at a tenth of the next age's price), **shortage thresholds are claim-aware** (crews no longer stand down at two dozen stone while a 70- or 110-stone study waits), **repairs respect the same claim floor** as traders and restyle queues (ruins exempt), and a council saving for a study may **raise the tax rate a little at a time** until the price is in hand, then let it settle back — the tax rate is the leaders' own lever, and nothing in the sim ever adjusted it before.
- Farm work is **claimed like gathering nodes**: farmers no longer converge on the first ripe or empty field while the rest stand idle (Albert's new save had 11 harvesters on one farm and 2 of 21 fields planted).

### Fixed — growth after the boom
- The stall was the same chain seen from the player's side: housing was the cap, and wood and food income stayed hamlet-sized while the bills grew to city size, so growth stopped at the first boom's roofline. With labour scaled, the forest renewing, houses counted while they rise, shelter placed ahead of repairs when the town is at its cap (but never ahead of food in a famine), and two foundations open at once, growth is limited by the town's real capacity to feed and house people — the measured towns now reach 240–360 folk and hold there instead of stalling at hamlet size.

### Changed — the First Days guide
- Rebuilt as eight steps in the order a new town actually lives them, each teaching one system, every tick something the town actually did: Found the village · Raise a house · Fill the larder (25 food in store) · Dig a well · Master a first craft · Open a market · Grow to ten folk · Meet a neighbour (a caravan arrives, or a neighbour trade or gift). The old guide's five instant ticks are gone, and so are its two hundred-day stalls — "read a biography" ticked at day 3 whether anyone read anything, and the well-and-market step waited on buildings a young town raises late; the new steps sit on the road every town walks.

### Fixed — the phone bounce
- The coach's self-correction note ("this one the town is watching") now lives in a reserved-height slot that is always rendered while the coach shows, so the note appearing and disappearing no longer resizes the coach block or shifts the map below it on the phone.

### Added
- A save-soak tool (tools/save-soak.ts): runs a real saved village forward headlessly and logs its age, population, stores, trees and repair queue every ten days — the save-side companion to the fresh-town climb harness.

### Verified
- Headless, through the real simulation: the two 600-day climbs above; soak runs of Albert's own saves. His new save (day 63, Stone Age, 157 folk, food 0–5, 3 trees) on the repaired rules reached Bronze by about day 73 of soak, grew to 206 folk, and watched its forest recover from 3 trees to a full wood; one soak trajectory of the same save reached Imperial. His main save (day 359, Imperial, 150 folk, 0 trees, 73 repairs queued) stabilised: population held instead of collapsing, the repair queue drained from 73 to the teens as unreachable repairs were struck, crafts climbed past what its next step needs, and its forest regrew from zero — its Industrial step still wants the player's hand on labour and stone, which the report says plainly. Solo and crowd movement tests isolated the door jam: a lone hauler always landed her load; in the crowd she never moved until the push was capped.
- Typecheck and build clean.

### Known limit — stated plainly
- **The Space Age was still not reached.** No council-run town commissioned the Future step inside 600 days; the top two steps' days remain unmeasured, and this release does not invent them. What changed is where the wall stands: it is no longer the council, the forest, or the town's own feet — it is that the Industrial and Future steps price an age partly in stored food, and a city-scale town's larder runs at break-even. The approved capability rebuild — an age earned by demonstrated capability and flowing materials, food never pricing an age — is the designed answer and is the next build in the queue.

## v0.39.0 — 2026-11-26: The road to Space, measured — and three traps that blocked it

Albert: "Can you check if this system for ages makes it possible to reach the final age and how long it would usually take? Would my save be able to do it? We want it to be possible and something that most people would be able to achieve." Five seeded fresh towns were run headlessly through the real simulation, with a re-runnable harness, and the findings are now shown in the app. The saved villages are preserved untouched.

### Added
- The road to the Space Age, measured not guessed: Diagnostics gains a "The road to the Space Age — measured, not guessed" section (and the diagnostics export carries it) — the ladder table with per-step measured days where a town actually reached the step, and honest "—" where none did, plus what blocked each town.
- A re-runnable climb harness (tools/age-climb.ts): seeded fresh towns, per-morning blocker attribution through the game's own age-progress checklist, step sizes at the game's own fast-forward cap.

### Fixed
- Traders no longer sell the town out of its next age. Traders sold goods down to a small working floor below every age price — wood to ~10–14 against a 40-wood first step, gems singly against 5–10-gem steps — so a town could research everything and still never afford to commission. Trader reserves now cover the next Age Study's full claim; measured towns bank thousands of wood and iron and keep their gems. The reserve rule applies to the player's own towns too.
- The post-age restyle and upgrade queues no longer spend the stockpile daily — they now respect the same claim floor, so the town stops eating the savings it needs for the next study.
- Seat buildings no longer wait on circumstance: the next age's seats now join the town plan as decided undertakings. Before, the barracks waited for bandit pressure to reach 35+, so a peaceful town could sit ready in every other way and never raise its seat.
- A soak-fidelity bug: walkers lost the tail of any step ending on a waypoint, which made coarse headless runs starve towns unfairly. Fixed.

### Verified
- Headless, through the real simulation: five seeded runs (seeds 1–5) at the game's fast-forward step sizes, with A/B step-size checks showing coarse steps starved towns before the movement fix and towns thriving after it. Research is never the wait — every town mastered all 31 crafts by about day 50. Post-fix, one town banked 2,043 wood, 1,745 iron and 19 gems by day 150. Typecheck clean.
- One error caught and reverted during the build: the Classical step's seat was briefly changed on a misread of the seat table, then restored byte-for-byte — seats were already the current age's signature building in every step.

### Known limit — stated plainly
- The full measured run to Space was NOT completed: no council-run town passed the Iron Age in these runs, so every upper-ladder day in the report is "—" and no honest measured time exists for the upper ladder yet. The council's one-building-per-meeting cadence is named as the deepest remaining constraint. The re-run — longer, with these fixes in place — is dispatched as the next build.

## v0.38.0 — 2026-11-26: Cleaner, more futuristic

Albert: "See if you can streamline the UI so it looks cleaner and more futuristic in the graphical sense. Like cleaner fonts and layout. Less business more elegance. Easier colours on the eyes. That kind of thing." A look-and-feel pass only — no controls, values or behaviour changed. The saved village is preserved untouched.

### Changed
- Type: the pixel typeface is gone from the interface. All UI text now sets in Outfit, a clean geometric sans (self-hosted, like the old font), headings set in Fraunces, a soft warm serif, and the map's own labels use the same sans.
- Palette: calmer and easier on the eyes — deep pine-slate surrounds, porcelain panels instead of cream parchment, and a muted deep-teal accent replacing the rust red, in both light and dark modes.
- Chrome: every heavy double-weight border became a single hairline, corners softened (radius 10→14px), panels and HUD chips float on soft layered shadows, buttons ease their colour changes, and the map frame's brown border is now a slim deep-pine edge.

### Verified
- Audit verdict: pass, no fix-before-attesting items, no console errors, no broken assets. The audit read the desktop and mobile captures: Outfit sentence-case text throughout the HUD, resource cells, speed/tools rows and panels; Fraunces on the "Build" panel heading; hairline borders and porcelain surfaces on the deep-pine background; teal accent on the active speed button, coach action and panel tab. The content critique independently confirmed the before/after difference and that no content or control changed.
- Two pre-existing behaviours remain, noted by the audit: the day/age and speed HUD strips scroll sideways by design at phone width (unchanged from before this edit), and resource labels truncate ("Fo…", "Scr…") in the compact phone grid, also pre-existing. Dark mode was reworked through the same token pairs as the verified light mode but could not be screenshot-verified — the probe session cannot emulate prefers-color-scheme.

## v0.37.0 — 2026-11-25: Ages come from research, paid for in goods and coin

Albert, after the diagnosis of his Slot 2 town jumping Imperial → Industrial in two or three days on peaks banked when it was fifty folk: "ages should come primarily from research... Of course other resources and money it should cost as well. Just model it as like age of empires or rise of nations does. Not completely but a similar model that is optimized for this sim specifically." Built exactly that way — the old peak-marks gate is gone, and an age is now something the town earns and pays for, not a threshold it trips over. The saved villages are preserved untouched: existing saves load unchanged, Slot 2 stays Industrial (no demotion), and a commissioned study survives a save round-trip.

### Changed
- An age now comes primarily from research. A step's crafts must be mastered first; then the town deliberately commissions the next age's Age Study, paying a real price out of the live stores and treasury — Imperial → Industrial costs 140 food · 110 stone · 50 iron · 450c — with the age's signature buildings standing as its seat (the Exchange and the Library for that step). The price is drawn from what the town holds now, so a town that has fallen on hard times cannot buy the next age until it rebuilds: the economy limits it, not a timer.
- The study itself is research. Once commissioned, all of the town's research momentum flows into it, pursued through the normal research system — it completes faster with more scholars and more library and school capacity — and only when the study completes does the age turn, with the existing ceremony and the upgrade and restyle queues that follow an age. A second commission while one stands is refused, and the town stays in its age until the study is done.
- The high-water peaks gate nothing any more. Pop, buildings, trades, treasury and wisdom are still remembered as the town's best-ever numbers — for the chronicle and the game-over reckoning — but they no longer decide an advance. A town of 18 folk with empty stores can no longer read as a 55-folk town because it once was one.
- Everything that pointed at the old gate now points at the study: the Ages panel (which shows the study's progress and what it still needs), the top-bar age button, the ready notice, auto-advance (now auto-commission), the coach's hint, the self-correction levers, the deliberation briefing, the road-to-Space-Age readout, and the verification village.

### Verified
- Headless, against the sim itself, 27 checks, all passing: a fresh town cannot commission — crafts, seat and price all unmet — and a refused commission names the gaps; a prepared town commissions, the exact price leaves the live stores, the study is recorded, the town stays in its age until the study completes, and a second commission is refused; stepping the real simulation, the age turned after about six days purely through research momentum routed into the study; a town with maximal historical peaks but empty stores cannot commission — the Slot 2 defect that started this work is closed; the verification village commissions and completes the Industrial step, and the Space seed correctly has no next step.
- Save round-trips: a pre-rebuild save loads with the study defaulting to nothing in progress; a study in progress survives serialize and deserialize at the right progress; an Industrial town reloads still Industrial with the Modern study as its next step.
- One honest caveat: the Ages panel's new study-progress state was not exercised by hand in the rendered UI beyond the audit's own capture — it renders from the same HUD fields the headless checks exercised, so the numbers are the sim's own, but the panel itself awaits Albert's eyes.

## v0.36.1 — 2026-11-25: The fallback is the fallback — no book-order tier

The repair v0.36.0's own headless verification called for before that release could be called done. As first built, `nextResearchPursuit` kept the book's own order as a tier of its own, ahead of the cheapest-pick fallback: when a needed or decided craft could not be worked, the council tried the next page of the book before it ever reached the fallback — and the next page can name a craft that is dear, or one the town's philosophy steers away from. So the fallback Albert specified ("if unavailable due to resources they can pick the next cheapest one unless it doesn't align with their philosophy") was not the rule the town actually lived by. The saved villages are preserved untouched — no state changes; every morning simply reckons the pick by the corrected order.

### Fixed
- The book-order tier is gone from the council's pick. The order is now exactly: NEED first (a needed institution's gate craft), then what the town has DECIDED (the town plan's next gate craft), and — only when one of those cannot be worked because its bench materials are not in store — the fallback: the next cheapest craft the town can actually work that its philosophy does not oppose. Book order survives only where it belongs, as the tie-break inside the cheapest pick.
- The fallback's reason line names the craft that is waiting ("Pottery & Brick waits on materials the stores do not hold, so the thinkers take the next cheapest craft they can actually work") instead of the old generic line; when nothing is waiting — no need pressing, the plan asking for nothing new — it says so plainly. If every craft left is itself waiting on materials, the line says that too, and the thinkers keep at the chosen craft as best they can.

### Verified
- Headless, against the sim itself, 8 scenario checks on the pick itself: with Natural Philosophy (110) the book's next page and Firebreaks (55) the cheapest workable craft, the pick is Firebreaks; under Pragmatism (which opposes scholarly crafts) the book's next page and the cheaper Aqueducts are both skipped for aligned Deep Mining; with a kiln in the town plan and no clay in store, the decided Pottery is passed over for Aqueducts (70) — not the book's Natural Philosophy — and the reason names Pottery as the craft waiting; a genuine need still outranks price (three unwell folk, no hospital: Herbalism is pursued ahead of far cheaper Stone Tools); when every remaining craft is philosophy-opposed the town still thinks, taking the cheapest of them; a fully mastered book yields no pursuit; a fresh town's standing pick is unchanged.
- A fresh town stepped live through 12 days: a pursuit stands every morning and five crafts are mastered in the stretch, the early picks visibly need-driven (Writing, then Herbalism & Care as the town grows into its school and hospital needs). Stepped on to Day 60, the same town (185 folk) masters all 31 crafts with no stall and no idle scholars — the corrected order never leaves the town without a workable pursuit while one exists.

## v0.36.0 — 2026-11-25: The council picks what the town needs and decided first

Albert: "It seems more realistic to pick the crafts that are needed/decided first, but if unavailable due to resources they can pick the next cheapest one unless for some reason it doesn't align with their philosophy or something." Built exactly as he framed it: v0.34.0's cheapest-first rule is demoted from the council's standing decision to its fallback. The saved villages are preserved untouched — no state changes; every morning simply reckons the pick by the new order.

### Changed
- The council's pick order is now: NEED first (a needed institution's gate craft — the triage is unchanged), then what the town has DECIDED — the gate craft of the next building in its own town plan, and behind that the book's own order, the next unmastered craft in the sequence the town set itself to learn (the council's standing way before cheapest-first). Cheapest-first no longer decides anything on its own.
- A needed or decided craft the stores cannot feed is passed over, not pursued at a crawl: some crafts need materials on the scholars' bench (Masonry wants 4 stone in store, Smelting 3 iron, Photonics 2 gems…), and until the stores hold them that pursuit cannot finish. The fallback then takes the next cheapest craft the town can actually work — skipping any craft that runs against the town's steering philosophy (a craft of the path its philosophy opposes, the same opposition that already makes such crafts dearer and slower). Philosophy is a leaning, not a ban: if everything left is opposed or unfed, the town still thinks — the fallback relaxes rather than leaving scholars idle.
- Nothing is forgotten: the pick is reckoned afresh every morning, so a passed-over craft returns to the front of the queue the moment its materials are in store. The council's decision line, the self-correction lever and the coach's crafts hint now say which road a pick came by — needed, decided, the book's order, or the fallback and why ("the town's chosen craft waits on materials the stores do not hold…").
- Prices, the momentum bank, knowledge loss and the pace ledger are untouched: this release changes only the ORDER crafts are taken up, not what they cost or how fast the town learns. A pursuit the player or a deliberation has set still stands until it completes — the new order governs the council's own choosing, and the player and the deliberations can still overrule it at any time.

### Verified
- Headless, against the sim itself, 22 checks: the resource test reads the bench inputs themselves (Masonry blocked at 0 stone, workable at 4; a craft with no bench input is never blocked); the philosophy test reads the steering philosophy's opposed path (under Free Inquiry, martial Stone Tools is opposed, scholarly Writing is not, a pathless craft never is; the Balanced Way opposes nothing).
- End to end through real mornings: with Engineering, Boatbuilding and Deep Mining unmastered, the scholars take Engineering — the book's next — not cheapest Deep Mining; with a smithy in the town plan and iron in store, they take Smelting ahead of both; with Smelting's iron gone they fall back, and the morning the iron is back Smelting returns to the front; with Masonry (the book's next) unfed they take Deep Mining, and Masonry returns when the stone does.
- Need still outranks decision: a town grown to 10 folk with three of them unwell pursues Herbalism & Care ahead of the planned smithy — and with no herbs in store, the decided Smelting takes over instead of a crawling pursuit. A fresh town still always has a pursuit, and a save round-trip steps cleanly.

## v0.35.1 — 2026-11-25: The game-over trigger, made honest

The fix dispatched after v0.35.0's own headless verification caught the defect: the game-over screen could fire with folk still alive (an elder-town test declared at pop 5). Tracing it found the trigger itself was sound on paper — pop 0, confirmed the next morning — but three faults underneath it broke that promise in practice. The saved villages are preserved untouched; this release changes only how mornings are processed and when the verdict may be declared.

### Fixed
- The fast-forward dropped mornings. When one simulation step spanned two or more days (a headless soak, a suspended tab, any coarse fast-forward), the day-catch-up loop bounded itself by the very day counter it was advancing, so it processed only the FIRST missed morning and silently skipped the rest — their suppers, aging, old-age deaths, and the game-over watch's set and reset alike. A 30-day jump left 85-year-old elders exactly 85 forever (a town that could never die); other strides compressed the empty-day grace the trigger promises. Every missed morning is now processed in order. (In the app itself steps are sliced to 0.4 s, so this never bit ordinary play — it bit every coarse-grained test, including the ones that "verified" v0.35.0, which is how the defect shipped behind a green checklist.)
- A fallen village could gain a soul on the step that closed it. The morning that declared game over returned into the same step's tick suite, whose arrival logic could walk a traveller into the just-fallen village — living folk frozen inside a declared-dead town, which is the pop-5 sighting the elder-town test reported. A step whose mornings declare the fall now ends there; nothing else in it touches the world.
- The confirming morning must be the NEXT morning. Declaration required only that a day had passed since the empty morning that set the watch (`>= 1`), so a stale watch — set, then separated from its confirmation by skipped mornings or a carried-over save — could close a village on a grace day that was never actually lived. The watch now re-arms instead: declaration happens only on the morning immediately after a full, simulated empty day.
- The clock stops at the fall. A catch-up jump that crossed the declaration morning kept processing the jump's remaining mornings; now it stops on the morning of the fall, so the verdict's day and the frozen world's day are the same day.
- The verdict no longer blames a passing storm. Elder towns that simply aged away were being declared dead of "Illness", "Drought" or "Blizzard" whenever any disaster had occurred within a fortnight, though no one was lost to it. A disaster now begins the end only when folk were actually lost to its aftermath (a departure or a non-old-age death on or after the day it struck); otherwise the village is honestly said to have aged away.

### Verified
- Headless, against the sim itself, three runs of the full suite: a 12-day jump now ages the town at its year passing (40 → 41) instead of skipping it; elder towns stepped at 1, 5 and 30 days per step all declare at exactly pop 0, read cause "Old age" at realistic step sizes, freeze with the world clock on the verdict's day, and keep their record through a save round-trip; a hand-set stale watch re-arms and declares only on the following morning; the plain two-morning path still declares on the second morning; a living, fed village stepped 300 times at mixed sizes is never declared.
- Against Albert's own saves (sandbox copies): Slot 2 (Day 203, 50 folk, Classical) runs 30 days clean in both day-steps and app-style 0.4 s slices — no false game over either way (its food still walks the same pre-existing knife edge the v0.35.0 notes describe); Slot 1 (Day 359, 150 folk, Imperial) runs 15 days clean, no false game over.

## v0.35.0 — 2026-11-25: The end of the village, and stone you can find

Albert: "There should be ways to keep going but at this rate it will be forever to win the game. And the game over screen also needs to be implemented in case the village dies. It should give a reason why and explain it, with relevant info and stats. You should be able to view the end state at that point. And we want some resource robustness that feels somewhat realistic still. But it can't be too easy depending on difficulty slider/setting." And, from the Slot 2 diagnosis that preceded it: 50 folk at Day 203, stone the choke point — no quarry building exists to find (stone is quarried from standing rock; the Mining Camp and Mine Shaft only speed nearby digging, and both cost stone), miner staffing capped at 1–2 for a town of any size, and the recovery routes (rock respawn, council salvage, the stone-free Recycling Yard, stone trade) nowhere surfaced. Plus his news note: at high speed the village log is a waterfall — daily highlights instead, and a cleanup of the text overload toward how a game looks and feels. The saved villages are preserved untouched: every new state arrives by lazy default, and a dead village's save is never deleted — its verdict record rides inside it.

### Added
- The game-over screen. When the last folk are gone, the town is given one full day — a traveller can still wander in, and if one does the watch resets — and only an empty town at two consecutive mornings is declared fallen. The verdict screen names the cause and explains it from the town's own books: the departure record (who walked away, and why), the Diagnostics shortage autopsies (what stopped being produced, and when — the food autopsy is quoted in the verdict), the disaster log, and the arithmetic of births against deaths. Causes read as they happened: hunger (with the autopsy), the exodus, a disaster that began the end, or a village that simply aged away. The final record stands beside it: days stood, peak folk and the day of it, age reached, buildings standing, crafts mastered, trades made, the treasury's best day, births · deaths · departures, and the last folk to go by name.
- View the end state: stepping past the verdict leaves the village frozen exactly as it fell — the map pans and reads, no day passes — behind a slim banner carrying the verdict, the save slots, and founding anew. Founding from there is a deliberate two-tap; the dead village stays in its slot until the player replaces it, and other slots are untouched.
- Daily highlights. The sim now keeps a digest as the log is written: each day's significant lines only (an age turning, a store hitting zero, a disaster, a raid, an election, a birth, a death, a lesson, a salvage), capped at six a day with the most significant kept. The Town panel's news leads with the last seven days of highlights; the full log is one tap away, untruncated. The news reads the same at 1× and at 32×.
- Stone, findable. The Land & Craft panel gains a Stone & quarries block: there is no quarry building — stone is quarried from standing rock, and the block says where the nearest outcrop stands (tiles and compass direction from the plaza) with a "Show me" button that centres the map on it; how many miners are digging; which camps and shafts stand (with jump-to buttons); and the ways back at zero, in the order the town should try them — quarry the rock, the council's scrap salvage (with the live scrap count against its threshold), the stone-free Recycling Yard, and stone trade with Stoneford and Highmere. Below it, a building roster grouped by kind with counts — tap any kind to jump the map to one of them and open its card.
- The road to the Space Age. The Ages panel now shows the whole climb at a glance: an overall percentage and the final age's marks against the town's best-ever numbers (folk 120, buildings 50, crafts 27, trades 500, treasury 2,500, wisdom 100) — ground once gained is never lost, and now the player can see how much of the road is behind them.

### Changed
- Miners scale with the town. Labour assignment now fields about one miner per sixteen folk (at least one, at most six) whenever stone is short or a building priced in stone is rising — a 50-folk town fields three, not one — and keeps a single hand at the face while a camp or shaft stands in comfortable times. Gentle terms add a hand while stone is short; Harsh terms hold one back.
- Robustness follows the hardship the village was founded under. The council's emergency salvage melts 16 scrap → 6 stone on Gentle, 24 → 4 on Normal (unchanged), 32 → 3 on Harsh; the hills shed fresh outcrops more readily on Gentle and more grudgingly on Harsh. Help exists on every setting; it is not the same help.
- The coach's stone hint names the nearest outcrop (distance and direction) and the recovery path in order, with the live salvage count — the same list the Land & Craft panel carries in full.
- Verbosity trim on the worst offenders: the Land & Craft balance paragraph, the Beyond panel's intro and the Design section's valley paragraph are cut to their substance — numbers and labels first, the essays shortened.

### Verified
- Headless, against the sim itself: a starved, emptied town is declared fallen the morning after a full empty day with cause "Hunger", its verdict quoting the food autopsy; a town of elders with no roofs for newcomers falls with cause "Old age" and its last names recorded; once fallen, time and day do not advance under further stepping (the frozen end state), and the record survives a save round-trip unchanged. A living village is never declared. The digest captured a stone shortage's autopsy and lesson lines, newest day first, never more than six lines a day. Labour: 48 folk with stone at zero field exactly 3 miners; stone comfortable with no camp standing fields none. Salvage terms order Gentle kinder than Normal kinder than Harsh. The stone situation on a fresh world finds its outcrops and names the nearest ("8 tiles west of the plaza").
- Against Albert's own Slot 2 save (Day 203, 50 folk, Classical, survival mode): it loads and runs 30 days clean — no false game over, the digest accumulates its 21 days of highlights, and in one run the stone pile recovered 0 → 8 with miners digging. One honest caveat the runs exposed: this save's food economy sits on a knife edge (10 food for 50 folk at Day 203; the pile hit zero on Day 205), and in some runs hungry folk walk away in numbers before the farms recover. A control run with labour frozen exactly as the save holds it showed the same cascade, so the edge is the save's own, not this build's — and in a traced run under this build's labour assignment the town steadied at 42 folk with food back to 18–30 and departures stopped. The deep balance pass already queued is where that edge belongs.

## v0.34.0 — Research, rebalanced for steady progress

Albert: "rebalance research, but we don't need to arbitrarily speed up crafts. We want the ages to progress and a fairly slow rate so that it takes a while to get to space age. Like similar to the current rate. But we want to see more consistent progress because crafts are hit and miss right now. Should they even count towards research of an age? … I'm leaning toward yes." Crafts still count toward the ages — that was kept. What changed is why progress was hit-and-miss, found by reading his own Slot 2 town (Day 120, Classical, 57 folk): its momentum sat pinned at exactly 78 — the most its shelves could hold with one scholar and no library or school — while the council's chosen pursuit, Natural Philosophy, cost 187. The pursuit could *never* complete; every further point evaporated, and a knowledge-loss event the day before had taken half the bank. The saved villages are preserved untouched; existing towns simply find their pursuits completable again.

### Changed
- The shelves stretch to fit the pursuit in hand: the momentum bank is now at least the current pursuit's full price, so a craft the town has taken up can always be finished. The old hard cap (30 + capacity × 12) sat below most mid-book prices and silently voided all progress past it.
- The price rise caps at double: each mastered craft still raises the next one's price by 7%, but the rise stops at +100%. Uncapped, the 28th craft cost nearly triple while a town's daily learning grows only with its scholars — the last ages stalled on arithmetic, not slowness. Early and middle book prices are unchanged.
- Knowledge loss is a setback, not a wipe: a mishap (fire, mice, a leaking roof) now costs a tenth of the banked momentum, never more than 8 — a day or so of thinking. It was half the bank on a dice roll, the largest single source of "hit and miss".
- The council takes the craft nearest the town's grasp: after institution triage (unchanged — a needed Hospital/School/Temple gate craft still jumps the queue), the council and the self-correction lever now pick the cheapest unmastered craft by its real price instead of strict book order, so completions land in a steadier rhythm instead of pooling behind one dear pursuit. The player and the deliberations can still overrule the pick at any time.
- A pursuit never waits on the council's agenda: if no pursuit stands at morning, the scholars take up the council's standing pick. In busy towns the council's meeting could go weeks without falling through to research (measured: fifteen straight days in a fresh town), and all that thinking evaporated. The self-correction lever's wording follows the same rule.
- Scholars scale with the town, and can always think: the labour market now keeps roughly one scholar per fifteen folk (at least one in any real town, at most four) instead of a single scholar only once a library stands — Slot 2 had one scholar among 57 folk. And a scholar in a town with no library or town hall yet now studies by the storage shelves instead of picking berries: a young town's learning no longer waits for a library to exist.
- The pace is visible: the town now reckons its lived learning rate every morning (net momentum per day over the last week, completions counted at full price). The Town and Realm research sections quote it — "learning at about X a day; this craft lands in about N days" — and the Ages panel says the same under the crafts mark while it is the unmet one. No more guessing whether research is moving.

### Fixed
- The First Days guide no longer asks a young town to "Raise an institution" — Hospital, School and Temple are mid-book research gates, which is why the list sat at 5/7 on day 112. The step is now "Master three crafts", whose hint names the institutions as what crafts unlock.

### Verified
- Against Albert's own Slot 2 save, run headlessly for a fortnight of game days: bank cap reads 187 (the pursuit's price) instead of 78; scholars staff 1 → 3; Natural Philosophy completes on day ~2, and the town masters 10 crafts in 14 days as the backlog the wall had been burning finally lands — then settles onto the dear end of the book, where the remaining crafts cost ~170–520 each and the other age marks (folk, buildings, trades, treasury, wisdom) remain the long road to the Space Age. The pace ledger reads a lived ~50–134/day for that town. On a fresh town, the morning pursuit guarantee cut zero-progress days from 29 of 40 to 6 (the pre-scholar first days and the days after the book was finished).

## v0.33.0 — 2026-11-25: The town reads its own hints

Albert: "perhaps the game itself should read the hints/tips and figure out what to do based on that lol. And yes the self correction sounds good but we need to be careful to not instantly do everything the hints say, only once in a while if something is persistent or constant or stalled maybe. Otherwise we risk going into an action loop." Built exactly to that guardrail: the town now watches the coach's "Next step" hint itself, but acting is rare, gated, and written down. The saved village is preserved untouched — the new state arrives by migration with the habit on, watching nothing, never yet acted.

### Added
- Self-correction: each morning the town reads the coach's current blocker and keeps a watch on it — which blocker, since when, and whether its own measure (days of food, the stone or timber pile, spare roofs, crafts mastered) is improving. The town may act only when all of these hold: the same blocker has stood at least 4 days; its measure has not meaningfully improved in that spell (a recovering town is left alone, however bad it still is); at least 6 days have passed since the town last acted on its own; and the player has not dismissed that very hint recently — a dismissal is a decision, and the town does not override it inside the same window the coach itself stays silent. Acting restarts the watch, so the same blocker must persist a whole fresh spell before any further step: one action at a time, no loops, no thrash.
- The steps the town can take are only ones it can honestly take: the work order the coach itself names (posted through the same duplicate-refusing order board); a research pursuit, chosen the council's way (a needed institution's gate craft first, then the book's order), when the scholars stand idle — including when idle scholars are why an age stalls on crafts; the town plan's next affordable building when an age stalls on buildings standing; and, reading the order board's own notes, gathering whatever a standing build order has been waiting on for a full spell. Blockers with no honest lever (folk, trades, treasury, wisdom) are watched, never forced.
- Every self-correction is written down four ways: the village log, the chronicle ("The town corrects itself"), the "why did this happen?" notes, and the diagnostics event stream — and kept in a ledger the Town panel shows under Village settings: what the town is watching now and for how long, and the last actions it took, with the day, the stalled problem, the step, and the outcome. While the coach's hint is the very one under watch, a line under the hint says so.
- A Village settings toggle — "Self-correction — the town reads its own hints" — switches the habit off; the watch keeps its diary either way, but the town will not act.
- Verified headlessly against the guardrails themselves: a food shortage held at zero is acted on only after the 4-day persistence spell (exactly one forage order, never stacked, chronicle written); a shortage that is recovering is never acted on; a dismissed hint is not overridden inside its silence window; with the toggle off the watch still tracks but nothing is ever posted.

### Fixed
- Removed a dead save-slot copy mutation left in the client (the slots screen copies through the save path); it was failing the client's typecheck.

## v0.32.6 — 2026-11-25: The stuck wagon

Albert: "There is a wagon titled Shorefield or something stuck to the right of the town center. What's up with that?" Diagnosis (checked against the code): a real trade caravan (Stoneford or Thornfield — both come in from the east; there is no Shorefield), and its unstick watchdog measured only lack of *movement*: a cart frozen solid freed itself in ~20 s, but one creeping or jittering against buildings — sliding along a wall, oscillating in a pocket — moved a little every frame, reset the watchdog forever, and never got closer to the market. Raiders already had a progress watchdog for exactly this failure; caravans never got one. Its trade was never lost (it settles only on arrival), but the wagon held one of the two road slots indefinitely. The saved village is preserved untouched.

### Fixed
- Caravans now carry the raiders' progress watchdog: the best distance yet achieved to the current leg's end is the yardstick. ~6 s without closing, the cached route is thrown away and the cart re-routes fresh; another ~6 s and the leg is skipped — the crew leads the carts around by hand, with a line in the village log saying so. The old movement watchdog still stands for carts frozen solid. Both travel directions (arriving and leaving) share one travel step now, so the two watchdogs guard every leg.
- Verified headlessly against the failure signature itself: a cart pinned to a jitter pattern (moving every frame, never progressing) is re-routed at ~6 s and freed at ~12 s; a frozen cart is freed too; an unobstructed cart still arrives and trades as before.

### Added
- Tap a caravan cart on the map to inspect it: its card names the neighbour, the cargo, where it is bound, which leg of the road it is on, and where it stands — and if it is held up, the card says so plainly, with how long it has made no progress and what the watchdogs will do about it. The selected cart is outlined on the map like a selected building.
- "Lead the carts around by hand": the manual form of the watchdog's recovery, on the caravan's card (that cart) and in the Town panel's economy section (every travelling cart) — frees a balked wagon on the spot and answers in words with what it did.
- The verification panel's caravan readout now also shows the leg, the no-progress clock and the escalation count, so a held cart can be watched being freed.

## v0.32.5 — 2026-11-25: Buttons answer back

Albert: "The chop wood and quarry stone buttons give no feedback so I don't know if they work. Perhaps other buttons are as such also." Diagnosis (checked against the code): the buttons worked — they post real standing work orders — but the only trace was a line in the village log, which nobody watches while tapping; the order itself was visible only in the Realm panel's board, and the stores don't move until the next morning's assignment. Worse, nothing stopped repeat taps from stacking duplicate identical orders (only the six-order board cap bounded them), so several taps could silently fill the board with copies of the same order — or fail silently once the board was full. The saved village is preserved untouched.

### Fixed
- One shared answer line for taps whose effect isn't otherwise visible where they happen: posting a work order now answers on the spot — posted, already on the board (with that order's live status), board full, or impossible and why — in the Build panel, the Realm panel, and under the coach's own button, with a soft chime on success. The line clears itself after a few seconds.
- Duplicates are refused in the sim itself, not just discouraged in the UI: `addWorkOrder` matches an incoming order against the standing board (gather orders by good, build orders by building, the rest by kind) and returns the standing order as the answer instead of posting a second copy the town would work twice. A full board is now a spoken refusal that says how to make room, not a silent no-op.
- Every work-order button shows its own state: while its order stands on the board the button reads "· on board ✓" (pressed), in the Build panel's gather row and the Realm panel alike. The coach's action button does the same — when the order it names is already posted it reads "On the board ✓" and disables, instead of inviting a tap that could only stack a duplicate.
- The Build panel shows each live gather order's state where the order is posted — label, QUEUED/ACTIVE, progress, and the town's own note ("3 villagers sent out this morning; 2 mornings of gathering to go") — instead of that state living only in the Realm panel.

### Changed
- The same answer line now covers the other silent taps found in the same pass: picking a research pursuit in the Town panel (including tapping the pursuit already in force, and switching — the note says the banked momentum now feeds the new pursuit), choosing a steering philosophy in the Realm panel, launching an expedition (the tap that commits 20c and 8 food now says so, or says why the ship is held), and the Land & Craft orders — Order repairs, Lay a smart road, Lay planned streets, Pave the plaza, Retrofit oldest — each reporting what it actually did (tiles laid, buildings queued, stone spent) or why it could do nothing.

## v0.32.4 — 2026-11-24: Repairs fixed

Albert: "Yes, fix the repairs." Diagnosis (checked against the code, correcting an earlier claim): wood was never the blocker — repair work never checked the stores at all, raising condition regardless and deducting a token 1 wood at completion only if stock happened to exist, so a repair at Wood 0 finished for free while the building card quoted a higher bill. The real starvation was assignment: a builder only picked up repairs when nothing at all was being built, the repair queue was only filled by explicit player orders, and the morning queue pass would drag any villager off any task. In a constantly-building town, damaged and ruined buildings simply waited forever. The saved village is preserved untouched.

### Fixed
- Repairs are self-maintaining now: every morning, after the day's decay, ruined buildings and the worst damage (below 55% condition, up to five new entries a morning, worst first) join the repair queue on their own — no order needed. The morning round says what it added in the village log.
- Builders interleave repairs with construction instead of treating them as a quiet-day fallback: a builder who comes free takes the queue's head before raising anything new when it is a ruin or badly damaged, or while fewer than half the builders are on repairs; the queue also outranks a new build site in a builder's own job choice. The morning queue pass no longer drags farmers and haulers off their work — it takes builders not currently raising a building, then idle hands — except that a ruin pulls one builder off a build site, because a ruined building does nothing for anyone until it is mended.
- The repair bill is honest and real: the cost is reckoned from the damage as it stood when the round of work began — the same figure the building card quotes — and is actually drawn from the stores when the work finishes (recorded in the resource flows, and named in the completion log line). If the stores cannot cover it, the work stops a whisker short of done (98.9%), the building stays on the queue, the pause is logged once a day, and the repair resumes the moment the stores recover. A repair is never finished for free again.
- A repairer whose building was finished by someone else now notices and moves on instead of hammering a sound building forever.

### Changed
- The queue count is visible: the top bar shows "Repairs N" (with the worst building named in its accessible label) whenever the queue is non-empty, the Defense panel heading counts the waiting buildings, and the Land & Craft upkeep note reports the queue and links the thought to the Defense panel.
- The building card's repair button drops the word "about": the quoted figure is the real bill, drawn at completion. When the stores are short it says so plainly — "the work will wait for materials" — with a short note explaining the wait instead of letting the repair silently complete free. The Defense panel's empty-queue copy now describes the morning round instead of implying the player must add every building by hand.
- "Order repairs" (Land & Craft) now also puts the buildings it sends hands to onto the repair queue, so the count and the Defense list reflect work the player ordered.
- An about line now sits at the bottom of the panel column: the release version in the semver scheme (v0.32.4 for this release — a patch bump, as a fix), © 2026 Zaat, and a link to the GitHub repo (github.com/Zaat/village-builder). Small and out of the way of the map and HUD; the version is a named constant in the client, bumped as releases ship.

## v0.32.3 — 2026-11-24: Hangout spots

Albert, on villagers standing at the centre: "Shouldn't they have a more realistic 'hang out' spot? Or even just chill at home?" The saved village is preserved untouched.

### Changed
- The square is a place villagers visit, not live at: the lingerer cap drops from a sixth of the town to a tenth (25 → 15 places at 150 folk), and every square visit starts a personal 50–95-second cooldown, so nobody can re-roll the square the moment they leave.
- Free time spills to real hangouts: the spot list grows from well/park/fountain/tavern to also cover the market stalls, the bakery, the library and temple steps, and the dock, with longer stays.
- Staying home is a first-class daytime choice ("Chilling at home", "Pottering at home", 10–22-second stays, weighted toward homebodies and elders) instead of the fallback that never won.

### Added
- A "Where the town is right now" section at the top of the Town panel: the square's crowd against its places, how many folk are at home, and the busiest other spots at a glance. The Diagnostics census and its export count the at-home folk too.
- Festivals still fill the square by design.

Verified live in the audit probe against a copy of the real save (Day 331–340, 150 folk): before sustained running, 61 villagers were "Lingering at the square" against the new cap of 15 (crowd inherited from the old rules); after ~8 sim days at 32× speed, lingering fell to 16 — at the cap — while the square's remaining crowd was 71 "Playing & celebrating" (Summer festival season; by design). The Town-panel section rendered live numbers; the census printed the new at-home line ("1 is at home right now — Petra 741"). No console errors. Advisory: the two HUD strips scroll sideways at phone width (pre-existing; Albert explicitly chose horizontal scrolling for those strips).

## v0.32.2 — 2026-11-24: Election button fixed

Albert: "Not sure hold an election now button works, nothing seems to happen when I press it." Diagnosis on his actual save (a democracy — Clover, term 28): the election DID run, but its only trace was one line in a 6-slot decisions list and a 40-entry village log that churns with the day's work spam, so the result scrolled away almost immediately; there was no result line, no chime and no chronicle entry, and when the same mayor was re-elected the only visible changes were the term number and the next-election date. A second, latent bug: under a monarchy the button still ran a full election, which would ballot a new mayor over the crowned ruler and reset the crown's no-elections horizon (day + 3650) to day + 12. The saved village is preserved untouched.

### Fixed
- A held election now announces itself: a result line appears under the button naming the winner, the term, the council and the next election day — and it says "re-elected" when the incumbent is returned, or who they succeeded when the office changes hands. A chime sounds, and the election is written to the chronicle as well as the village log, so it stays in the town's remembered history instead of scrolling away.
- `holdElection` returns its outcome to the caller and refuses to run under a crown; the daily tick already skipped elections under a monarchy, and now the button honours the same rule instead of silently breaking it.

### Changed
- Under a monarchy the Government section no longer shows a dead election button or a meaningless "next election day": it explains in plain words that the ruler rules for life, that the succession decides what comes next, and that elections return by setting the crown aside in the Realm panel.

## v0.32.1 — 2026-11-24: Resources at a glance

Albert: "It kind of sucks not being able to see the resources at a glance." Confirmed on a phone: the header strip was about 1,200px wide in a ~374px viewport, so Wood, Stone, Food and Coins scrolled off after "Folk 26/…" and the other five stores hid behind the "All stores" expander. The saved village is preserved untouched.

### Changed
- The header's first strip now carries only the day/season/weather, folk and the age button. Below it sits a dedicated resources bar: all eight stores — wood, stone, food, iron, clay, herbs, gems, scrap — plus the treasury coins, always visible with no sideways scrolling and no expander. On a phone it is a compact 5-over-4 grid of small cells; on wider screens a single row of nine. The "All stores" toggle is gone.
- Shortages read instantly: wood or stone at zero and food under two days of suppers turn their cell red. The food cell also shows how many days of suppers the store holds (the town eats about half a unit per villager a day), and the coins cell names the economy phase (Barter, Coinage…). Every cell keeps a plain-language accessible name, e.g. "Food: 112 — about 1 days of suppers left. Critically low".
- Discovered resources, town phase, mined and recycled totals moved to one slim "Found:" line under the bar that still opens Land & Craft; the full resource story remains in that panel.
- The header now refreshes when any store changes, not just wood/stone/food, so the bar never lags behind the real stores.

## v0.32.0 — 2026-11-24: Save slots & files

Albert, worried his Day-324 Imperial town might be broken and asking how to start a new village, asked to park the current village in a slot "just in case" — and then for the full real-game treatment: multiple slots AND file management. Both shipped. The existing village is preserved untouched: it is still exactly where it always was, now known as slot 1 (verified live: Day 324, 135 folk, Imperial Age).

### Added
- Five save slots on the server (the old single-slot table is migrated in place — its CHECK (id = 1) constraint is gone, its row carried over, and each slot gains a label and a day/population/age summary so the slots screen can describe a village without loading it). New actions: listSlots, copySlot, renameSlot; loadSave / saveVillage / clearSave now take a slot.
- A "Save slots & files" section in the Town panel's Village settings: every slot shows its name, day, population, age and last-saved time. The village on screen lives in the active slot and autosaves there. Per slot: Load (the on-screen village is saved to its own slot first, so switching never loses a town), "Back up current village here" (two-tap confirm before overwriting an occupied slot), "Start a new village here" for empty slots, Export file, Delete (two-tap), and Rename.
- File export/import: export the current village or any slot's village as a .json file; import reads and validates a file first and shows what it holds (day, folk, age) with an explicit confirm before it replaces the active slot's village — a wrong file changes nothing.
- "Start a new village" now replaces only the active slot and says so; the other slots and exported files are untouched, which makes founding fresh safe once a backup exists.

### Changed
- Turning Persistence off no longer deletes the save: it pauses the autosave, and saved slots stay saved (they are deliberate saves now, deleted only from the slots screen).

## v0.31.4 — 2026-11-24: News ticker fix

Albert: "The news is kind of useless as it's cut off. Perhaps we can move to another area or figure out how to clean that up." No sim or save changes.

### Changed
- The old ticker (a single truncated span, full text only in a hover title) is replaced by an expandable news strip: a toggle button reveals the 10 most recent day-stamped events in full with wrapping text, plus a "Full log" button jumping to the Town panel, whose log section is retitled "Village news — the full log".

Verified in code; the exit build/audit confirms compile and rendering.

## v0.31.3 — 2026-11-24: HUD compaction

Albert: "Do we really need 8 lines before the village view? This is on mobile. Some horizontal scrolling is not bad if it can improve this. Perhaps we can compact some things or make the GUI just more streamlined and clean." The saved village is preserved untouched.

### Changed
- The header is now a game-style HUD: two slim single-line strips — day/season/folk, the four stores and the age on the first; pause, the speed slider and presets, Tools on the second — that scroll sideways on a phone instead of wrapping.
- The coach, the new-age notice and the village news are each one line (the coach shows its headline and expands to the full wording on tap); the first-days guide collapsed into a one-line progress strip whose checklist opens on tap.
- The map grew from 68% to 74% of the phone screen height — four slim lines before the map (essentials strip, speed strip, coach line, news ticker), verified in the live audit probe at phone width.

Caveat: the two HUD strips scroll sideways at phone width by design (Albert explicitly allowed it); on the narrowest screens the coach's action button label can ellipsis at its 42vw cap (cosmetic only). Albert's verdict: "It's a little better. Slightly worse layout overall with the scrolling but cleaner."

## v0.31.2 — 2026-11-24: Full-screen button fixed

Albert reported the map's Full screen button did nothing on his phone. Diagnosis: the button called only the standard `requestFullscreen()`, which iPhone Safari doesn't offer for page elements at all, and the failure was swallowed silently; the code never checked for the webkit-prefixed variant, never handled a refused request, and the map frame had no fullscreen sizing — its 68dvh phone height would have kept it part-height even where the call worked. The saved village is preserved untouched.

### Fixed
- The button now tries the standard fullscreen call, then Safari's webkit-prefixed one, and listens for both change events. Where no fullscreen call exists — or the request is refused, as an embedding frame can refuse it — the map frame stretches over the whole screen as a fixed overlay instead, with a short note on the map saying that's what happened; nothing fails silently anymore. Escape or the button again shrinks it back, and the frame's ResizeObserver widens the view to the bigger window in both modes.
- In true fullscreen the frame now fills the screen completely (`:fullscreen` sizing in the stylesheet) instead of keeping its in-page height.

### Changed
- The button is now a small icon-only corner button (⛶ / ✕), the way games do it — no text label taking map space, on phones especially. Its accessible name still says exactly what it does.

## v0.31.1 — 2026-11-24: Villager chat fixed

Albert reported the one-to-one villager chat unusable: he wrote a question, saw no reply, and the selection (and with it the chat) went away. Diagnosis found the conversation lived only inside the selected-villager card — any map tap, Escape, panel switch, or the villager dying or leaving unmounted it — reopening wiped the log, the reply call had no timeout or thinking state and failed silently, the fallback line silently impersonated a real answer, and the villager dossier could exceed the server's 4000-character cap (a long backstory failed every send). The saved village is preserved untouched.

### Fixed
- The chat is now a dock pinned at the top of the panel column, outside the selected-villager card and every panel: map taps, deselection and panel switches can no longer unmount it. Each villager's conversation is kept in the world and saved with the village (bounded: last 24 conversations, 80 lines each), so reopening — or reloading — picks it up where it left off; a reply that lands while you're looking elsewhere is still there.
- A reply now shows a visible "thinking…" state and is bounded by a 45-second timeout. When the villager's fuller voice can't be reached (guest on a shared page, a dropped connection, a timeout), the reason is shown in plain words, the villager still answers from their own state, and that line is labelled as their own words rather than impersonating a model reply. "Try again" re-asks, and the real reply takes the fallback line's place.
- The dossier is trimmed to fit the server's cap: the backstory is shortened to whatever room remains instead of the whole send being rejected.
- A chat closes cleanly when its village does (new village, entering or leaving the Verify scenario).

### Added
- Suggestions villagers raise in chat are captured: the chat action now also returns a short suggestion when the villager voices one, and the town keeps it as a living idea in the Town ideas list (discussable, votable) and as a "Heard in conversation" entry in the Realm concerns roll-up, credited to the villager — so "how are you finding the village, what could be improved" no longer vanishes with the chat.

## v0.31.0 — 2026-11-24: The coach acts, the header fits, recovery proven

Albert's review of v0.30.0 found the coach recommending a 10-wood Recycling Yard while Wood was 0, the header hiding Food 0 / Stone 0 / the Max chip off a scrolling edge, and all 35 Build cards disabled with no clickable way to recover. This release answers all of it. The saved village is preserved untouched.

### Fixed
- The boom-bust famine cycle: road arrivals were gated on a flat "3 food in store" — a handful of units — checked every few seconds, so the moment a starving town scraped together any food at all, newcomers poured in faster than its farms could feed them and the town sawtoothed between feast and collapse. Arrivals (road and seaplane) now require a real surplus: two full days of food in store (two and a half on Survival terms), so growth follows the farms instead of outrunning them.
- The Diagnostics ledger scrolled sideways on phones; on small screens it now renders as stacked day cards (day, stores start → end, net, produced/consumed by source), with the full table kept on wider screens.

### Changed
- The coach is short and acts: one or two lines, blockers ordered by survival (food before stone before timber), and it names the cheapest action the town can actually take right now — with a one-tap button that posts it as a work order (Forage & fish, Quarry stone, Chop wood, Order a Recycling Yard, Order a house). It no longer advises building what the stores cannot pay for.
- The header fits: the day, folk, Wood, Stone, Food, Coins and the age button wrap in full view and never hide off a scrolling edge. Iron, clay, herbs, gems, scrap and discoveries live behind an "All stores" expander; sound, Perf, Diag, Quality, Photo and Keys behind a "Tools" expander. Pause, the speed slider and the 1×/2×/4×/Max chips stay on screen at all times.
- The Silkscreen typeface is self-hosted (OFL, woff2 bundled with the page) instead of loaded from Google Fonts — no third-party request to fail or stall.

### Added
- Build panel recovery row: one-tap gather orders (Chop wood · Forage & fish · Quarry stone) at the top of the Build panel, plus an "Affordable only" filter that hides locked and unaffordable cards, with an honest empty note when nothing can be afforded.
- The Verify scenario can now seed any age from Imperial onward — Industrial, Modern, Future, and a Space Age seed with the Launch Pad standing and Spaceflight mastered — so the later ages (train, cars, seaplanes, rockets) can be exercised without a real town surviving to them. The advance trigger names whichever age is next.

### Verified
- Recovery soak, headless through the real engine on a copy of the actual Day-171 save (19 folk, Wood 0, Stone 0, Food 0, scrap 727): before the arrival fix, the town ballooned 19 → 53 folk on a day's food and collapsed back; after it, the town stabilises, and following the coach's own buttons (forage → quarry → chop) it recovers over 25 days to 33 folk with stone back at 18–22 and food holding around a day and a half — a hard hole climbed out of, not a free pass.

## v0.30.0 — 2026-11-24: Stone soft-lock fix, the coach, photo capture fix

### Fixed
- The stone soft-lock: rock outcrops were finite — a mined-out rock was gone forever — while every way back to stone (Mining Camp, Mine Shaft, Recycling Yard, Kiln) was itself priced in stone, so a long-lived town could strand itself at zero stone with hundreds of scrap it could not use. Three ways back now exist: the Recycling Yard is framed from wood, clay and scrap (no stone) and its sorters turn scrap into stone again; the hills shed fresh rock outcrops on rocky and hill ground over time, and miners quarry those directly; and if stone sits at zero a full day with no Yard standing, the council orders a one-time emergency salvage (24 scrap → 4 stone, once per empty spell, recorded in the chronicle and Diagnostics).
- High-resolution photo capture silently doing nothing on phones: at the wider zooms the fixed 3× offscreen canvas exceeded iOS Safari's canvas limits (~4096px a side / ~16.7M px), the encoder returned a null blob, and the code swallowed it. The capture scale now steps down to fit the device's limits, a refused encode falls back to a data-URL download, the download link is clicked from inside the document, and the photo bar reports success or the reason it failed.

### Added
- The coach: one quiet, dismissible "Next step" line that appears only while the town is stalled — driven by the same live state the Diagnostics ledger watches. It names the single most urgent blocker (no way back to stone, food under a day and a half, out of timber, an age whose nearest unmet mark has stood for ten days, every roof full, no research being pursued) and what to do about it. Dismissing silences that blocker for six days; a different blocker speaks at once. When the town is moving, it says nothing.

## v0.29.0 — 2026-11-24: Map fills the screen + speed slider

### Changed
- The map fills the screen: the old 1152px page cap is gone — the layout is full-width and a full viewport tall on desktop, with the side panel scrolling on its own beside the map instead of pushing it down the page. On mobile the map is 68% of the screen height instead of the old fixed 34:21 letterbox (~226px tall on a phone).
- The view window follows the map frame's shape: rows and columns come from the frame's aspect (measured live), so a tall phone frame shows more rows and a wide desktop frame more valley. Tiles stay the same size; the frame simply shows more of the world.
- Valley zoom now fits the whole valley to the frame exactly, and pinch/wheel zoom can pull back to that same fit — the full 96×64 valley is seeable at once for the first time.
- A "⛶ Full screen" button in the map's corner fills the whole screen with the map (Esc or the button leaves); the view widens to the screen's shape automatically.
- Renderer detail now follows the zoom factor (tile size on screen) instead of the window's column count, so a wide frame at Town zoom keeps its detailed rendering instead of dropping to silhouettes.

### Added
- Speed slider: simulation speed is now a continuous multiplier from ¼× to 32× Max on a logarithmic slider (42 fine detents — small increments at the slow end), with a live readout and the 1× / 2× / 4× presets kept as one-tap chips plus a Max chip. High multipliers step the simulation in slices no larger than the old 4× step, so folk never tunnel through targets; the top of the range runs as fast as the device honestly can.

## v0.28.0 — 2026-11-24: UI overhaul + Space Age

Albert: "Let's overhaul the UI so that it's much cleaner and easier to navigate and read, a lot less clutter. Especially on mobile. Also easier to pinch and zoom and pan and stuff. More intuitive." — and, in the same session: "when will have space age and rockets launching? Cars and trains and planes and everything?" The saved village is preserved untouched.

### Changed
- The 15 panel tabs are grouped five ways — Build, Town, People, World, More — with only the open group's panels beneath, so the navigation reads as five words instead of fifteen.
- The header is two slim sideways-scrolling strips (day/stores/age, then sound/speed/tools); extended resources fold into the first strip. Camera arrows and the keyboard hint step aside on phones.
- The map pans by dragging with any finger and zooms continuously by pinch (the world point under the fingers stays pinned, settling onto the nearest named view on release) and by mouse wheel toward the cursor; a plain tap still selects and orders.

### Added
- The Space Age, past Future: research Spaceflight, raise the Launch Pad, and rockets really launch on a pillar of fire — every third leaves a satellite that feeds the town's research daily.
- Transport from the Industrial Age on: the valley train runs the town's longest road end to end; villagers with a long walk hail motor cars (Automobiles research) that fetch, carry and drop them; seaplanes (Aviation) splash down at the dock bringing settlers and trade.
- A Machines & Space Program section in the Ages panel.

Verified: probe live — grouped nav opens, zoom buttons step Town → Close-up with the readout updating, compact mobile header, Launch Pad card correctly gated "Opens in the Space Age" on the Classical save. Space systems verified headlessly through the real engine (16 checks): launch pad places, 38 rockets launched across the soak with one observed in flight, satellites aloft, train spawned on a 33-tile road and ran its line, 22 car rides completed, seaplane completed 7 flights, no vehicle wedged after a two-day soak. Limits: pinch verified by code path only (the probe cannot synthesize multi-touch); the two header strips are deliberate sideways scrollers (0px page overflow).

## v0.27.0 — 2026-11-08: Spread the gathering out

Centre clustering fix (inspection 2ed61720), plus two panel rough edges Albert flagged in the same pass. The saved village is preserved untouched.

### Changed
- Idle leisure only sends villagers to the plaza when it is paved/dressed; the old unconditional fallback that routed every idle villager to the bare plaza tile is gone — otherwise free time goes home, to a friend's doorstep, the well, or the park.
- Plaza rendezvous spread across the whole plaza rect and along Main Street's frontage instead of the single centre tile, with a cap on concurrent lingerers (a sixth of the town, minimum 5) so overflow spills to the town's other gathering spots — the quieter of two sampled spots wins, so no single well or green becomes the new pile-up.
- A second gathering anchor as the town grows: district hearts past Old Town, plus any well, park, fountain or tavern standing well away from the centre, all act as gathering spots for leisure and for children's play. Plain play spreads the same way; festivals and celebrations still gather at the square, as they should.
- Build panel: unaffordable and locked cards no longer fade the whole card — the building's name and its full cost stay at full contrast, and only the small action line at the card's foot ("Stores short" / "Locked") is greyed.
- Realm panel: the Work orders section now sits at the top of the panel, ahead of Concerns, so the order buttons are in reach without scrolling the panel's inner scroll.

### Added
- A "Why are they here?" census in the Diagnostics view (and in the diagnostics export): everyone within a short walk of the square, bucketed by what they are actually doing there (working, chatting, hauling to storage, lingering at the square, playing & celebrating…), the square's dressing level and lingerer count against its cap, and a "Gathered elsewhere" line counting folk at the other gathering spots.

Verified live in the probe on a copy of the saved village: the census rendered with real buckets and counts; on an ordinary day (Day 68, sandbox copy grown to 109 folk) the square held 11 of its 18 lingerer places with only 27 of 109 folk near the centre, while a festival day still filled the square by design (39 lingerers) — the cap governs everyday leisure, not celebrations. The "Gathered elsewhere" line showed folk at the Hillfoot district heart and the taverns. Build cards confirmed legible against the before-capture (names and costs at full contrast, only the action line muted) and the Work orders section confirmed first in the Realm panel with its buttons on screen. Audit verdict pass: no console errors, no unreachable controls, zero mobile overflow; the saved village carried over untouched (Day 62, Folk 56/104).

## v0.26.0 — 2026-11-08: Interface polish, village square, Harvest Moon warmth, combat rework

Interface polish from the Nov 8 review (inspection e904a191), plus the village square, Harvest Moon vibe, and combat rework sent in while the build ran.

### Fixed
- Tab bar: the 15 panel tabs are now one non-wrapping, sideways-scrolling row with short one-word labels (full names kept as accessible names); the selected tab scrolls itself into view.
- Header: pills compacted with no mid-pill wrapping on phone or desktop.
- Contrast: secondary text on the green background uses new pale-sage tokens, so the "Mined…" line and zoom label read clearly.

### Added
- The centre plaza is now a real village square: warmer paving, a fountain on the paved tile nearest the centre, benches, corner planters with seasonal flowers, lanterns that pool light at dusk, and striped market stalls once a market stands nearby. Villagers drift there to sit, chat (better mood, square gossip), play and celebrate; non-fighters flee to the square during raids.
- Harvest Moon warmth: warmer olive backdrop, stronger golden-hour wash, and the dressed, lived-in square.
- Combat rework: a progress watchdog re-routes a raider that stops closing on the stores and breaks its nerve if it still can't advance; battering checks all eight neighbouring tiles; a surrounded raider fights back with visible slash strikes instead of standing frozen; fleeing raiders that stop progressing slip away cross-country; guards, knights, archers and heroes visibly run to intercept raiders while towers keep firing.

Verified live in the probe: plaza close-up showed the fountain with animated basin, two benches, lantern posts, flower planters, and villagers gathered chatting; later frames showed a crowd playing around the fountain. Two raids were summoned and both fully resolved with no raider left stuck anywhere on the map and no console errors. Audit verdict pass: no console errors, no unreachable controls, zero mobile overflow; the saved village carried over untouched. One plaza bug was found and fixed during verification (the dressing was gated on a cumulative paving counter the finished square never reached; it now counts the plaza tiles actually standing).

Caveats: market stalls are conditional on a market within 10 tiles of the square — this save's market is farther away, so its square dresses to the fountain tier; the stall code is in place for towns whose market sits by the square. The tab strip is a deliberate horizontal scroller (786px of tabs in a 364px panel), not an overflow defect. The Silkscreen webfont fails to load inside the audit sandbox (egress lockdown blocks fonts.googleapis.com) but loads normally for real users, with the monospace fallback rendering fine.

## v0.25.0 — 2026-11-08: Shortages teach

### Added
- When any store hits zero, the shortage autopsy also records a durable lesson in the leaders' standing memory (never rotates out), counts it among their failures with a small wisdom gain, enters it in the town chronicle, and the autopsy gains a "What the town will do differently" line.
- Standing food policy with real teeth: a Granary is raised to the front of the town plan until one stands; farms are queued earlier (~6 days of stores, and in autumn under ~10 days for a stockpile push); the leaders' food trigger acts at ~5 days of stores whatever their wisdom; hands are pulled to farming, fishing and foraging whenever stores fall below ~5 days — checked every morning, not just at elections. Wood and stone shortages teach their own labour lessons the same way.
- Lessons show in the Town panel under "Standing lessons", feed the leaders' foresight text, and are read into every AI deliberation briefing.
- Verified live on a sandbox copy of the saved village: on the Day 59 morning close the town recorded food, stone and gems lessons and the plan queue became farm → granary → market. Caveat: the one-time backfill that teaches from an already-recorded autopsy on load is in the source but was not live-observed (the sandbox copy's ledger was fresh); the user's durable save was untouched by the probe.

## v0.24.0 — 2026-11-08: Village-claudia expansion + diagnostics

Modeled on village-claudia v0.28. All eight directions approved by Albert, Nov 8, 2026. Verified live against the real saved village: the day-58 save loaded and migrated without loss and the sim advanced to day 59 with zero console errors.

### Added
- Living sea + expeditions: tides, fish stocks by water depth, storms and lightning, drifting debris; a ship that sails off-map to discover sites (treasure, ruins, wrecks) and bring back materials and research.
- Real wildlife ecology: wolves, foxes, boar, deer; herds migrate with the seasons; predators can threaten the town.
- Job market with real demand: ~35 trades with demand-driven goods and prices, plus side jobs.
- Research limits + philosophy: scholar capacity, rising costs, missing inputs, knowledge that can be lost; council circles and a chosen philosophy steer the agenda.
- Prosperity-driven people + hardship setting: births, pairing and newcomers follow prosperity; Gentle/Normal/Harsh at creation.
- Concerns panel + talk to villagers: one panel surfacing health, mental health, work and unrest; a "have a chat" button to talk to any villager.
- Regimes + succession: monarchy vs democracy with succession, on top of the elected mayor and council.
- Work orders: "build a granary", "clear a field" — a queue the town executes.
- In-app diagnostics/logs layer (Albert's direction, Nov 8): daily ledger of production, consumption and spoilage by source for each resource; shortage autopsy; event markers on Stats graphs; exportable log. Provided by the app from its loaded live state — never by reading the save file directly.

## v0.23.0 — 2026-11-03: Verification scenario

### Added
- Verify panel: swaps in a disposable Imperial-age test village while the real Day 47 village is held untouched, with triggers for a raid in watchtower range, wall damage in exact 5 HP steps, one-click Industrial advance, a forced caravan blockage with manual release, and a jump to deepest night — each with before/during/after frames and a scenario log line.
- Numeric per-segment wall HP readout in the Defense panel.
- Night wash deliberately NOT deepened (left for a separate decision).

## v0.22.0 — 2026-11-03: Government projects, treasury ledger, scenes

### Added
- Government projects: five treasury-funded works (Grand Canal, Festival Grounds, Trade Expedition, Observatory, Market Hall) with visible construction, uncertain outcomes (triumph/modest/flop, flops can leave ruins), proposed by the council by default with player overrule or direct proposal.
- Treasury ledger in the Town panel, reconciled every morning to the real balance.
- Scenes tab: notable moments staged with catchline, story, dialogue, real emotions, jump-to-scene camera, and procedural mood music.

## v0.21.0 — 2026-11-01: Graphics refinements, keyboard, movement, camps

### Added
- Distinct Industrial/Modern/Future looks; sun-driven shadows, golden-hour wash, dawn mist, rain puddles, seasonal blossom and leaf-fall; living workplaces; readable villagers; styled bridges, reeds, waterfalls; defense effects; photo mode; cinematic camera; High/Med/Low quality presets; clipped "Fountains"/"Tenements" labels fixed.
- Full keyboard controls (pan, zoom, pause, speed, panel jumps, god tools, Find a villager, repair, age advance, shortcut overlay).
- Lumber Camp (from day one) and Mining Camp (gated by Deep Mining research).

### Fixed
- Root cause of stuck villagers/caravans: a route cache emptied by one jammed step was never recomputed; now recomputed with waypoint validation. Chat partners meet at a fixed rendezvous.
- New-village crash from a statistics/defense call loop on empty history.

## v0.20.0 — 2026-11-01: Building selection, defense, new ages

### Added
- Tap any building: kind, district, style, floors, age, founder, hit points and condition, "what damaged it last", shop stock/price/trend, fighting stats, repair action with cost and queue; visible cracks/scorch/ruin overlays.
- Defense direction: Watchtower → Cannon → Gun → Rocket → Tesla → Laser weapon line; towers fire during raids; Defense panel (threat, rating, towers, walls & gates HP, garrison, repair queue, recent attacks); defense in Stats graphs.
- New ages past Imperial: Industrial, Modern, Future, each with its own town-wide mechanic.

## v0.19.0 — 2026-11-01: Bug fixes

### Fixed
- Stuck vehicles: tile detour routing plus a 20–25s watchdog.
- Age-advancement flip-flop: requirements are now latched marks (once met, stays met); crafts never unlearned.
- AI deliberation silently failing in mature towns (briefing over the server limit): limit raised, client trims.

### Added
- Header age button reuses the age control: pulsing "Enter the next age" chip, dismissible "Ready for a new age" popup, Ages-panel Auto-advance switch.
- Craft mastery pacing deliberately NOT changed (Albert: crafts do get mastered, just slowly).

## v0.18.0 — 2026-11-01: Live & God expansions (5 of 7 proposed)

### Added
- Inhabit a villager: walk, work, talk, eat, rest, join festivals; god tools: terraform, place anything, trigger blessings/disasters.
- Visible economy: caravans physically travel roads, shops show real stock at prices moving with supply/demand, daily wages spent back, treasury allocation by percentage shares.
- Deeper social lives: relationship web with per-tie reasons, weddings/funerals/namings as ceremonies, children inherit parents' traits, gossip sheet.
- Culture & belief: festival designer, temple rituals, retold myths, town-hall gallery, traditions that strengthen/evolve.
- Visible conflict: raiders watched approaching, walls they must batter, sieges, tribute, alliances, spies, neighbour towns standing/growing at map edges.

## v0.17.0 — 2026-11-01: City expansion

### Added
- City & Stories panel: emergent city character, districts, amenity pressure scores with reasons, street grades.
- Park, Fountain, Bathhouse, Theatre, Tenement (12 folk on a compact 3×3 lot); placement spreads across the valley once a second district is founded; streets wear dirt → paved → cobbled → tree-lined boulevards; Metropolis phase.
- Mini-stories, one beat/day (egging, toilet-paper retaliation, pranks, kind deeds, romances, rescues), endings decided by laws and tempers; visible marks on houses; jump-to-story camera.

## v0.16.0 — 2026-11-01: Performance fixes

### Changed
- Resource nodes indexed per kind once per tick; water tiles cached; building-by-id lookups via per-tick map; autosave every 20s with signature from meaningful state only; caps on log/chronicle/history; static building shells pre-rendered; far zoom draws silhouettes; Stats panel behind lazy import.
- Known limitation (disclosed): the platform bundler inlines dynamic imports, so shipped JS stays a single ~1.1 MB asset; the lazy split is real in source but the initial download doesn't shrink.

## v0.15.0 — 2026-11-01: Institutions fix, bug sweep

### Changed
- Council research prioritization is now need-aware and realistic: needs scored live from how folk fare (unwell/elders/cold → Hospital; unschooled children → School; thin faith/low spirits → Temple), driving the plan queue with reasons in the decision log.

### Fixed
- All cost labels render from the single COSTS table (Lighthouse 10 wood · 18 stone · 4 iron; Monument 1 gem); House button shows real shelter; disabled buttons name exact shortfalls; Recycling Yard label no longer clipped.

## v0.14.0 — 2026-11-01: Ages, upgrades, graphics expansion

### Added
- On age advance, buildings upgrade to the new age's standard (health +40 per age, 9% slower decay per standard, better hospitals/schools/temples, real attack/defense from barracks/town hall/lighthouse, Classical barracks trains Spear Guard + Archers, only Imperial-standard trains Knights + Royal Guard); upgrades queued one building/day with progress in the Ages panel and a manual "upgrade the oldest now" button.
- Graphics: one-time migration to varied heights/porches/gardens; roofs/shutters/awnings/flags per building from five-shade palettes; villager clothing by role/age/season; deeper night scene; ambient life (flags, pennants, smoke, swallows, grazing deer, pecking hens).

## v0.13.0 — 2026-10-31: Ages, specialization, outside world

### Added
- Ages panel: Stone, Bronze, Iron, Classical, Imperial — each switches on a real system (Bronze: Laws + Granary; Iron: Guilds + bandit pressure; Classical: Warfare + long-distance trade; Imperial: Exchange, trade Leagues, Federation). Advancement earned against a live checklist and taken deliberately.
- Specialization from Bronze: Mercantile / Scholarly / Martial / Pious — path crafts cheaper+faster, opposed path dearer+slower, trade/defense/mood multipliers, commitment deepens daily, switching costs 40c.
- Outside world pushes back daily: all 5 neighbours grow/prosper/climb ages; richest badged Rival; wealth past Iron draws riders; raids scale with wealth.

## v0.12.0 — 2026-10-31: Performance pass

### Changed
- Full state scan once per village; cached tile grid; pathfinding scratch buffers reused; rotating sapling scans; pre-rendered shadow sprite; cached draw order/haze/vignette; single-pass HUD snapshot; History/Stats computed only when open; cached minimap terrain; autosave skips serialization when nothing moved; paused village draws on demand.

## v0.11.0 — 2026-10-31: Graphics overhaul

### Changed
- Layered vector shapes on a supersampled canvas; pixelation removed; district/era palettes; roof types, dormers, chimneys, porches, bays, picket fences; distinct civic forms (bell-tower hall with clock and columns, colonnaded temple, shopfront awnings/signs, tapered lighthouse, circular well); larger civic footprints and 1–3 storeys; four-step zoom (Valley / Town / Street / Close-up).

## v0.10.0 — 2026-10-31: Sound, faces, history, institutions, explainability, beyond

### Added
- Synthesized Web Audio soundscape (wind, birds, rain, crickets, pentatonic festival tune) behind a Sound toggle.
- Individualized SVG portraits in profiles and History; History panel (biographies, "who founded what", family trees, feuds, Remembered section for the dead).
- Institutions: Hospital (Herbalism), School (Writing), Temple (Masonry); research pursuits Medicine, Schooling, Rites & Theology.
- Self-ticking first-days guide and a "Why did this happen?" log in the Town panel.
- Beyond panel: Stoneford, Willowmere, Thornfield; relation meters; gift/trade/invite; caravans follow warmest relations; immigrants with origin stories.

## v0.9.0 — 2026-10-31: Unique characters, smarter villagers

### Added
- 14 one-of-a-kind callings, one holder each: Mayor, Hero, Troublemaker, Pyro, Priest, Doctor, Wanderer, Inventor, Romantic, Artist, Musician, Crafter, Knight, Archer — badge and glyph, own speech lines, work steered by calling, signature moments with real effects.
- Skills (Hands, Field, Mind, Heart) growing with use; labour coordination (claimed nodes count as far); gathering weighs shortages vs walk with fallback; chat partners chosen by friendship and argument quality.

## v0.8.0 — 2026-10-31: Statistics tab

### Added
- Sixth tab "Stats": honest snapshot recorded every morning (population/housing, all 8 resources, avg mood/energy/condition/safety, leader wisdom, treasury + coins, trades, design insight, research momentum, cumulative births/deaths/arrivals), stored with the save, capped at 240 days; range switch Last 30 / Last 90 / All; charts plus "town today" (life-stage pie, by role, buildings by kind, market prices).

## v0.7.0 — 2026-10-31: Resource balance, graphics overhaul, new landscapes, villager list

### Changed
- Resources balanced as flows: daily eating in both modes; food above 3/villager spoils (faster the bigger the pile, halved by kiln pots); farmers/fishers/foragers/boats stand down when stores full; traders sell only surplus above building reserve; gems rarer; stone upkeep on two-storey buildings; saplings mature ~5 days.
- Graphics atmosphere pass: day cycle with dawn/noon/dusk/night lighting and lanterns, rotating lighthouse beam, summer fireflies, per-day weather, cloud shadows, seasonal particles, shoreline foam, swaying canopies, per-house plaster tints and yard props.
- Every new village generates a fresh landscape (hills, lakes, river side/meander placed anew; bridges and founding green guaranteed; iron seeded in new hills).
- Selectable villager chip wall removed per Albert; replaced by a compact search-and-filter "Find a villager" section with real actions (orders, role changes).

## v0.6.0 — 2026-10-31: Balance and resources

### Added
- 8 resources (wood, stone, food + iron, clay, herbs, gems, scrap), each with a job; iron veins in hills, clay pits by marsh, herb patches, scrap piles; gems from deep mining; Recycling Yard turns scrap back into wood/stone/iron/clay; discoveries as villagers work, logged in the chronicle.
- Research-gated buildings: Deep Mining → Mine Shaft; Pottery → Kiln (clay→bricks, slower decay); Smelting → Smithy (iron→tools, 20% faster hand work); Recycling → Recycling Yard; Apothecary Craft → Apothecary (herbs→remedies). New roles Prospector/Herbalist/Recycler; market prices for all 8.

## v0.5.0 — 2026-10-31: Mega-expansion

### Added
- World 96×64 (~80% bigger; second lake, northern lake, deep water, hills, marsh delta, two river bridges); Dock (must touch water) + boats that sail/fish/land catch; Fisher role; Boatbuilding/Navigation research.
- Families (partnerships, children, life stages child/teen/adult/elder, natural deaths); desires, backstories, shifting opinions.
- Seasonal festivals (Bloom Festival, Summer Games with champion + prize, Harvest Feast, Winter Lights); Great Projects (lighthouse, aqueduct, great hall, monument, harbour).
- Crime (theft, vandalism, poaching, disputes; guards investigate, leaders choose resolution); disasters (blizzard, drought, flood, wildfire, illness) with lessons in leaders' memory + Town Chronicle.
- Herbalism/Natural Philosophy research; toggles for Festivals & games, Disasters, Crime & the watch.

## v0.4.0 — 2026-10-31: Advanced architecture, ideas rework

### Added
- Civic Stone era: two-storey houses, dormers, slate/tile roofs, porches, bays, fenced gardens, lanterns; cottage/townhouse/manor variants; Town Hall with bell tower + clock; Bakery; Tavern; civic plaza; Main Street/High Street; Town Master Plan (civic on plaza, shops fronting Main Street, homes in garden blocks, farms on fertile land, streets before buildings).
- Leaders genuinely learn: decisions scored every few days vs food/housing/mood/condition/layout; remembered lessons; wisdom/experience rise; elections weigh track record; predictive behaviour.

### Changed
- Ideas reworked per Albert's critique: no longer a banked resource. Each idea is living (freshness + support), born in chats/work/debates; discuss to refresh, vote to use, save in writing (library/town hall hold more, fades slowly but still fades), or forgotten. Research is a pursuit whose momentum fades if stalled.

## v0.3.0 — 2026-10-31: Governance, economy, AI deliberation

### Added
- Elected mayor + council (elections every 12 days or on demand); Government panel (focus, construction mode, labour by ability/need, market tax — all overridable).
- Building aging and maintenance; architecture eras (Wattle & Timber → Grand Township); learning builders (craft XP, design insight, 8 organic concepts, improving site scoring, autonomous roads/retrofits).
- Money economy (Barter → Market → Coinage → Commerce; treasury, wages, personal coins, taxes, scarcity prices).
- Real AI deliberation: server action runs model inference over live village state; villagers debate in character, develop ideas, decisions applied — on demand via "Convene the village" or ~daily automatically.

## v0.2.0 — 2026-10-31: Township expansion

### Added
- 72×48 scrollable valley (river/bridge, lake, shores, fertile soil, meadows, hills); detailed buildings; Workshop/Market/Well/Library; roles + personalities + social circles; chats/discussions generating research; council decisions; tech tree (Stone Tools → Engineering); seasons (3-day cycles); animals (deer, rabbits, chickens, birds; herders collect eggs); story arcs + random events; Village news banner.

## v0.1.0 — 2026-10-31: First playable village

### Added
- 40×28 map, 4 named settlers, chop/mine/gather/haul/build loop, house/farm/road, takeover orders, pause/1x/2x/4x, cozy default, Survival + Persistence toggles.
