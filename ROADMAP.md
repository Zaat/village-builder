# Village Sim — Roadmap

Vision: a watch-mostly village that grows into a civilization. Autonomy and realism that compound — elected leaders who learn, buildings that age, an economy growing toward market commerce, villagers with roles, personalities, social circles and their own ideas — readable and beautiful without clutter, with the saved village preserved across every build.

Reference model for this file: village-claudia's README roadmap (Done so far / Then / cross-cutting) and its `CHANGELOG.md` + `docs/releases/`.

## Current state (2026-11-25)

- Saved town: Day 331+, ~150 folk, Imperial Age. The town climbed out of its resource hole and is growing again — recovery paths shipped in v0.30.0–v0.31.0 and proven by a headless soak on a copy of the save: following the coach's gather orders, 19 folk with empty stores recovered to 33 folk with food, stone and iron back in the stores over 25 days.
- Latest: the town reads its own hints (v0.33.0) — guarded self-correction: the town watches the coach's blocker and acts on it itself only when it has persisted 4+ days unimproved, at least 6 days since its last self-correction, and the player hasn't dismissed that hint; the stuck-wagon fix (v0.32.6) and buttons answer back (v0.32.5) shipped just before it.

## Done (v0.1.0–v0.33.0)

- **Foundation** (v0.1.0–v0.3.0): first playable village; township expansion (scrollable valley, roles, personalities, tech tree, seasons, animals); governance, money economy, and real AI deliberation.
- **Depth** (v0.4.0–v0.6.0): advanced architecture and living ideas; mega-expansion (96×64 world, boats, families, festivals, Great Projects, crime, disasters); balance and resources (8 resources, recycling, discoveries, research-gated buildings).
- **Readability** (v0.7.0–v0.10.0): resource flows and atmosphere graphics; fresh landscape per new village; Statistics tab; unique character callings and smarter villagers; sound, faces, history, institutions, explainability, neighbours beyond the valley.
- **Polish and scale** (v0.11.0–v0.13.0): vector graphics overhaul; performance pass; ages (Stone → Imperial), specialization paths, outside world pushing back.
- **Systems** (v0.14.0–v0.18.0): age upgrades with genuinely better stats; need-aware council research; performance fixes; city expansion (districts, amenities, mini-stories, Metropolis); Live & God (inhabit, god tools, visible economy, social lives, culture, visible conflict).
- **Fixes and combat** (v0.19.0–v0.21.0): stuck-vehicle and age flip-flop fixes; building selection with HP and damage history; defense line Watchtower → Laser; graphics refinements, keyboard controls, movement fix, camps.
- **Government and proof** (v0.22.0–v0.23.0): treasury-funded government projects, treasury ledger, Scenes view; Verify panel with a disposable test village.
- **Civilization expansion** (v0.24.0): living sea + expeditions, wildlife ecology, 36-trade job market, research limits + philosophy, prosperity-driven people + hardship setting, concerns panel + villager chat, regimes + succession, work orders, in-app diagnostics layer.
- **Shortages teach** (v0.25.0): shortage autopsies record durable lessons in leaders' standing memory and drive a standing food policy (Granary first, early farm queue, labour pulled to food below ~5 days of stores); lessons shown in the Town panel and read into AI deliberations.
- **Polish, square & combat** (v0.26.0): single-row scrolling tabs, compact header, pale-sage on-green text; village square with fountain, benches, lanterns; Harvest Moon warmth; combat rework (raider watchdog, 8-tile battering, visible intercepts).
- **Spread the gathering out** (v0.27.0): idle leisure reaches the plaza only once it is paved/dressed and under its lingerer cap; stands spread across the square and Main Street; district hearts, far wells, parks, fountains and taverns act as second gathering anchors for leisure and play; a "Why are they here?" census in Diagnostics; Build cards keep name and cost legible with only the action line greyed; Work orders moved to the top of the Realm panel.
- **UI overhaul + Space Age** (v0.28.0): the 15 panel tabs grouped five ways (Build, Town, People, World, More); pinch/zoom/pan on the map; the Space Age past Future — rockets that launch and leave satellites, the valley train, motor cars, seaplanes.
- **Screen & speed** (v0.29.0): the map fills the screen (full-width full-height layout, 68dvh mobile map, Valley zoom fits the whole valley, fullscreen button); continuous speed slider ¼×–32× with preset chips.
- **Soft-lock, coach & photo** (v0.30.0): stone-free Recycling Yard, rock-outcrop regrowth, one-time council emergency salvage; the quiet "Next step" coach; photo capture fixed for phone canvas limits with visible success/failure.
- **The coach acts** (v0.31.0): coach shortened, survival-ordered, with one-tap work-order buttons; boom-bust arrival flood fixed (settlers require a real two-day food surplus); header decluttered (essentials always visible, "All stores" and "Tools" expanders); Build-panel gather orders + "Affordable only" filter; Diagnostics ledger stacked on phones; Silkscreen self-hosted; Verify seeds extended through the Space Age.
- **Fixes: chat, fullscreen, HUD, news** (v0.31.1–v0.31.4): persistent villager-chat dock with saved threads and suggestion capture; fullscreen with webkit + overlay fallback and an icon-only button; two-strip HUD with the map at 74dvh; expandable news strip with the full day-stamped log.
- **Save slots & files** (v0.32.0): five server save slots (the pre-slots village is slot 1, preserved in place) plus file export/import, with a slots screen in Town → Village settings (load, back up current village, start new in an empty slot, export, delete, rename). Persistence off now pauses autosave instead of deleting the save.
- **Resources, election, hangouts** (v0.32.1–v0.32.3): dedicated resources bar with all eight stores plus coins; election results announced with a chime and chronicle entry (monarchy handled); hangout spots with a one-tenth lingerer cap, visit cooldowns and at-home days.
- **Repairs fixed** (v0.32.4): ruined and badly damaged buildings join the repair queue on their own each morning; builders interleave repairs with construction instead of mending only on quiet days; the repair bill is honestly drawn from the stores when the work finishes; in-game footer with the version, © 2026 Zaat and the repo link.
- **Buttons answer back** (v0.32.5): one shared answer line where the tap happens — work orders (posted / already on the board / board full / impossible and why), the coach's button showing "On the board ✓", live gather-order state in the Build panel, and the same answer for research and philosophy picks, expedition launches and the Land & Craft orders; duplicate orders refused in the sim itself.
- **The stuck wagon** (v0.32.6): caravans carry the raiders' progress watchdog (re-route at ~6 s without closing, leg skipped at ~12 s), tap-to-inspect on a cart, and a manual "lead the carts around" on the caravan's card and in the Town panel.
- **The town reads its own hints** (v0.33.0): guarded self-correction — a daily watch on the coach's blocker (persistence ≥ 4 days, its measure unimproved, ≥ 6-day cooldown, player dismissals respected, acting restarts the watch) with only honest levers (the coach's own work order, a council-style research pursuit, the town plan's next building, gathering what a stalled build order waits on); every action logged, chronicled, explained and kept in a Town-panel ledger, with an off switch in Village settings.
- **Research, rebalanced for steady progress** (v0.34.0): crafts still count toward the ages (Albert's call), but the hit-and-miss is gone — the momentum bank always stretches to fit the pursuit in hand (Slot 2's pursuit cost 187 against a bank capped at 78: it could never complete), the price rise caps at double, knowledge loss costs a tenth of the bank (max 8) instead of half, the council takes the craft nearest the town's grasp after institution triage, a pursuit is guaranteed every morning instead of waiting on the council's agenda, scholars scale ~1 per 15 folk and can study by the storage shelves before a library exists, and the lived learning pace + an ETA are shown in the Town/Realm/Ages panels. First Days guide: "Raise an institution" replaced by "Master three crafts".

Full detail per release: see [CHANGELOG.md](CHANGELOG.md).

## In progress

- **Deep balance pass — the rest of the game** — approved Nov 25: the research half shipped as v0.34.0 (below). Still to look at with the same fairness lens: resources, population and raids — balanced and fairer, not smooth or constant.

## Next (backlog — not yet approved)

- **Night wash**: deepen below the current moonlit-dusk cap. Open since Nov 3 — needs Albert's explicit yes.
- **Performance at 200+ folk**: unmeasured; the city expansion was verified on a fresh town, not a mature dense one over many days.
- **Richer analysis charts**: extend the Stats tab (claudia's roadmap lists richer analysis charts; ours has the six-chart Stats tab).
- **Live verification by Albert**: run the Verify panel himself (especially blockage/release); approve/veto a council government-project proposal; check the ledger sums; judge scene music with sound on.

## Declined (decided — kept here so they aren't re-proposed)

- **Scenarios/goals challenge mode** (Nov 1, 2026) — declined by Albert.
- **Bigger/choosable world** — starting biome choice, larger map (Nov 1, 2026) — declined by Albert.
- **Pixel-art look** — vector direction chosen across the Oct 31–Nov 2 graphics passes; Albert wants buildings less pixelated with real size differences and finer detail.
- **Full deterministic seeded replay** — conflicts with the live AI deliberation Albert asked for; model debates can't replay identically. (Fresh landscape per new village already exists.)

## How this is maintained

- Every build lands in `CHANGELOG.md` under **Unreleased**, then moves to a dated release entry when it ships.
- This roadmap moves items Done → In progress → Next as decisions are made; declined items stay listed with their reason.
- Standing rules: the saved village is never reset by a build; ideas are a living trait, never a stockpiled resource; research stays a pursuit with a manual picker override; restyles stay oldest-first and incremental.
