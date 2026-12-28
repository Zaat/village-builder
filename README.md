# Village Sim

**A watch-mostly village that grows into a civilization — from Stone Age huts to Space Age rockets.**

Mostly you watch. Your villagers chop, mine, farm, trade, argue, fall in love, and elect leaders who learn from their mistakes. Sometimes you take over: order a granary, settle a feud, fund a canal, or launch a rocket. The town remembers what it learns — and it keeps going whether you're watching or not.

**Play it in your browser:** the public game is the single self-contained file [`index.html`](index.html) at the root of this repo (served by GitHub Pages) — the whole village runs in your browser, your five save slots live in your browser's storage on your device, and a village can be exported to a file and imported back anywhere. No account, no server. (The full game additionally runs live AI deliberation and villager chat; in the public copy the village's own council decides and villagers answer in their own words.)

![The town standing up in 3D — Winter Lights festival in the streets](docs/screenshots/hero-3d-town.jpg)

*Winter, Day 70 — the 3D view at Town zoom: 509 folk, Industrial Age, the town filling the frame under one slim line — day, age, folk, belief — with stores and Next as quiet chips and every control in the thumb bar below, windows lit amber through the short day, packed-snow streets through the drifts. A scripted capture of the synthetic fixture town (v0.88.0), not a staged scene. New players meet the town standing up like this; the flat map is one tap back. Drag and the valley follows your hand — twist two fingers to turn it, double-tap to fly in and back; Settings can invert the drag directions.*

![Festival day in the 3D view — bunting and lanterns over the plaza](docs/screenshots/hero-3d-festival.jpg)

*Festival afternoon, same fixture town: bunting over the plaza, the crowd gathered under it.*

![The whole valley at Valley zoom — floating island, cloud sea, neighbour banners at the rim](docs/screenshots/hero-3d-valley.jpg)

*Valley zoom: the town on its floating island — rock keel, cloud sea, drifting islets, neighbour camps flying their banners at the rim. Pan and turn freely: every edge and corner of the map can be brought to the middle of the frame, rim and waterfalls in shot, however the valley is rotated.*

![Space Age at night — lit windows, sky dome and moon](docs/screenshots/hero-3d-space-night.jpg)

*Space Age, deep night: lit windows haloing, the sky dome and moon over the town that reached orbit. All four are scripted captures of the synthetic fixture towns (v0.88.0 benchmark set), not staged scenes.*

---

## What it is

Village Sim starts with four named settlers in a fresh valley — every new village generates a new landscape — and grows, if you let it, into a town, a city, and eventually a civilization that reaches for orbit. It is cozy by default, in the spirit of Harvest Moon: warm light, festivals, a dressed village square. Underneath the coziness is a real simulation: eight resources that flow and spoil, a money economy that grows from barter to coinage to commerce, leaders who are scored on their decisions and remember their failures, and neighbours who grow, trade, and push back.

**Two ways to look at it.** A brand-new player on a capable device meets the town standing up in the **3D view** (the ☰ menu switches either way, and returning players keep the view they chose); it stands the same town up as a floating island you can orbit — a rock keel under the valley, waterfalls pouring off the rim into a cloud sea, little islets drifting in the distance, lush country hugging the river and dry country away from it, cliff strata on the steep faces, terrain that thins gracefully as you pull back to the whole valley, water that catches the sky, deer bounding and boats trailing wakes, festival bunting over the plaza, rain streaking and snow drifting through the streets, windows glowing at night, street lamps lighting the roads — torches in the Bronze Age, iron posts after, cool-white standards in the modern ages — house yards keeping their woodpiles, rain barrels and washing lines, the library's book cart and reading lamp, the school bell, the guildhall scales by the door, folk swinging their arms as they walk to work, their social circles readable by the coloured bands on their hats, hot feuds drawn as ember threads between the folk they join, neighbour camps at the rim flying banners by how they stand with you — green for friends, gold for league-mates, red for the rival behind its palisade — and a compass that always brings you back to north. The Turn buttons under the map are labelled in plain words, and the first-days guide walks a new player through meeting folk, seeing the town in 3D, saves and neighbours, then finishes properly. Photo mode frames the shot and can hold dawn, noon, dusk or night light for the picture; the town's own ambience — water, crowd, thunder, a temple bell — is synthesized live, no audio files. Same simulation, same saves, same tap-to-look and tap-to-send; the 2D map is always one tap back.

You are not a mayor giving orders all day. You are the town's guardian and occasional god: you can inhabit a villager and live their day, terraform the valley, bless a harvest, or trigger a disaster — but most days the town runs itself, and the fun is watching what it decides to do next. Powers that answer each other in order land as combos — rain then harvest is Providence — and the combo book in the God panel names only the patterns you have actually discovered; the rest wait as riddles. A cast that comes one condition short is felt as a stir: the town almost remembers a pattern, and the Priest frowns at the timing. Rule kindly and the plaza hangs flower garlands; rule by terror and dark banners and watch fires stand there instead. Where wrath killed, a memorial keeps the names, and each year on the day the town gathers at the stone with flowers.

## Screenshots

The town as it stands, and as it was. Every screenshot below is an audit capture of the real, long-running save — no staged scenes.

![The village as it stands — Day 228, Winter, Imperial Age](docs/screenshots/village-now-desktop.jpg)

*Day 228, Winter, Imperial Age — the town climbing out of a resource hole. The "Next step" coach names the cheapest recovery action, and the Build panel opens with one-tap gather orders.*

![The same town on a phone](docs/screenshots/village-now-mobile.jpg)

*The same town on a phone. The header, the ¼×–32× speed slider and the coach all fit on screen; the map is 68% of the screen height.*

![Spring, Day 62 — the valley waking up](docs/screenshots/spring-valley.jpg)

*Spring, Day 62 — the valley waking up. Farms, roads, the market quarter, and a deer that wandered in.*

![Winter, Day 58 — the plaza crowd](docs/screenshots/winter-plaza.jpg)

*Winter, Day 58 — the plaza crowd. Villagers gather at the square to chat, play and celebrate, even in the snow.*

---

## The village lives

**People with minds of their own.** Villagers have roles, personalities, skills that grow with use, backstories, desires, and opinions that shift. They form friendships and feuds, partner up, raise children, grow old, and are remembered after they die. Fourteen one-of-a-kind callings — Mayor, Hero, Troublemaker, Pyro, Priest, Doctor, Wanderer, Inventor, Romantic, Artist, Musician, Crafter, Knight, Archer — each with their own speech, habits, and signature moments.

**A town that socialises.** Festivals are danced and drunk, not just attended: folk dance in rings and with partners, drink at the tavern with a mug in hand, chat in speech bubbles over their heads — and rarely, where a feud and a drink meet, brawl, with bruises and gossip to follow. Walls are reviewed the same way: a line that guards the town stands, freestanding stubs that guard nothing are taken down by folk and their stone stacked back in the stores.

**Ideas are alive, not a currency.** Ideas are born in chats, work, and debates. Discuss one to keep it fresh, vote to use it, save it in writing — or let it fade and be forgotten. Research is a pursuit whose momentum fades if it stalls, and the council pursues it under a chosen philosophy, within the limits of scholar capacity, rising costs, and missing inputs. Knowledge can even be lost.

**Real AI deliberation.** The council genuinely debates: a server action runs model inference over the live village state, and villagers argue in character, develop ideas, and decide what to build and who to spend time with. You can convene the village yourself, or let it deliberate roughly daily on its own.

**Talk to anyone.** Tap a villager and have a chat — ask how they're finding the village and what could be improved. Their suggestions are captured as living ideas for the town to discuss and vote on.

**Government that learns.** An elected mayor and council, enactable laws, a treasury with a ledger reconciled every morning, and government projects — a Grand Canal, Festival Grounds, a Trade Expedition, an Observatory, a Market Hall — funded from the treasury with uncertain outcomes. Triumphs, modest results, flops, and the occasional half-built ruin. Regimes and succession: democracy or a crowned monarchy, with heirs and unrest.

**An economy that grows up.** Eight resources — wood, stone, food, iron, clay, herbs, gems, scrap — each with a job, a price, and a discoverer. Barter gives way to markets, coinage, and commerce; shops stock real goods at prices that move with supply and demand; caravans travel the roads; a job market runs ~36 trades with demand-driven prices. The Recycling Yard turns scrap back into stone, wood, iron, and clay.

**A world that pushes back.** Five neighbouring towns grow, prosper, and climb ages of their own — the richest is badged Rival. Raiders watch the roads and come for the stores; walls must be battered through, towers fire, guards and heroes run to intercept. Disasters — blizzard, drought, flood, wildfire, illness — arrive with the seasons, and the town learns from each one. Beyond the valley: a living sea with tides and fish stocks, storms and lightning, expeditions that sail off-map for treasure, ruins, and wrecks, and wildlife — wolves, foxes, boar, deer, herds that migrate with the seasons.

## Nine ages, Stone to Space

| Age | What changes |
|---|---|
| **Stone** | First huts, chop / mine / gather / haul, the founding green |
| **Bronze** | Written laws, the Granary, specialization paths open (Mercantile, Scholarly, Martial, Pious) |
| **Iron** | Guilds, bandit pressure, the Mining Camp |
| **Classical** | Organized warfare, Barracks and raids, long-distance trade |
| **Imperial** | The Exchange, trade Leagues, Federation |
| **Industrial** | Smokestacks and brick terraces — and the valley train, running the town's longest road |
| **Modern** | Glass fronts, streetlights — and motor cars that fetch villagers on long walks |
| **Future** | Seaplanes splashing down at the dock, and the defense line's final step: lasers |
| **Space** | Spaceflight research, the Launch Pad, rockets that launch on a pillar of fire — every third leaves a satellite that feeds the town's research |

On every age advance, the old quarter upgrades to the new age's standard — genuinely better stats, not just a new look — oldest buildings first, so the town's history stays readable.

**Defense, from watchtower to laser:** Watchtower → Cannon → Gun → Rocket → Tesla → Laser, with walls and gates that carry real hit points, a Defense panel that also reports the town's wall review (useless segments cleared, stone recovered), and a garrison that answers raids.

## Watch, or take over

- **Drag to pan, pinch or wheel to zoom** — Valley, Town, Street, and Close-up views; Valley zoom fits the whole 96×64 valley at once. A fullscreen button fills the screen with the map.
- **Speed is a slider, not a switch** — a continuous ¼× to 32× Max, in fine detents, with 1× / 2× / 4× / Max chips. The top of the range runs as fast as the device honestly can, and the dial names the delivered rate when it falls short. In the full game, an experimental Settings toggle hands 8× and faster in the 3D view to a worker thread, so fast-forward stops competing with the frame; your town, orders and saves stay on the main thread, a brief dip below 8× keeps it engaged while pausing or leaving 3D hands stepping back at once, and any worker stumble simply hands stepping back with the reason named. (The public single file does not carry the worker — fast-forward there stays on the main thread.)
- **Tap anything** — a villager for their story, orders, and a chat; a building for its hit points, condition, what damaged it last, and its history.
- **Keyboard** — arrows/WASD pan (camera-relative in 3D), Q/E rotate the 3D valley (Shift steps 30°; on the flat map they step zooms), PageUp/PageDown tilt, +/− zoom, Space pauses, 1–7 reach the whole speed dial (0 pauses, [ ] step it), Home centres, U undoes, O cycles map overlays, letter keys jump to panels, F finds a villager, arrows nudge an aimed god power or building and Enter confirms it, `?` lists every shortcut.
- **Photo mode** — hide the interface for a clean view, with high-resolution capture that steps down to fit the device instead of failing silently.

## The town explains itself

Village Sim is built to be legible, not just pretty:

- **Diagnostics** — a daily ledger of what every resource produced, consumed, and spoiled, by source; shortage autopsies that record what was producing and what stopped.
- **The coach** — one quiet, dismissible "Next step" line that appears only while the town is stalled, naming the cheapest action it can actually take right now, with a one-tap button to post it as a work order. Food before stone before timber.
- **"Why are they here?"** — a census of everyone near the square, bucketed by what they're actually doing: working, chatting, hauling, playing, lingering.
- **"Why did this happen?"** — a log in the Town panel, and shortage lessons that enter the leaders' standing memory and change what the town does differently next time.
- **Stats** — a graph of the town's life, recorded every morning: population, stores, mood, treasury, trades, research momentum.
- **History** — biographies, family trees, feuds, and a Remembered section for the dead. **Scenes** — notable moments staged with a catchline, dialogue in the participants' voices, and mood music.

And when you want to test the later ages without risking your town, the **Verify panel** swaps in a disposable test village seeded at any age from Imperial to Space — while your real village waits untouched.

---

## The story so far — releases

One build per release, newest first. The saved village is preserved across every release — no build resets it, changes its age, path, enacted laws, or unlocked techs. Full detail: [CHANGELOG.md](CHANGELOG.md). What's next and what's been declined: [ROADMAP.md](ROADMAP.md).

- **v0.32.4 — Nov 24, 2026: Repairs fixed.** Ruined buildings auto-queued each morning; builders interleave repair with construction; the repair bill is real; the queue count is visible; the game shows its version, copyright and GitHub link.
- **v0.32.3 — Nov 24, 2026: Hangout spots.** Lingerer cap cut to a tenth of the town, square visits on a personal cooldown, real hangout spots (market stalls, bakery, library and temple steps, dock), and staying home as a first-class daytime choice.
- **v0.32.2 — Nov 24, 2026: Election button fixed.** A held election now announces its result, with a chime and a chronicle entry; under a monarchy the button is replaced by a plain explanation.
- **v0.32.1 — Nov 24, 2026: Resources at a glance.** A dedicated resources bar with all eight stores plus coins, always visible; shortages read instantly, food shows days of suppers.
- **v0.32.0 — Nov 24, 2026: Save slots & files.** Five server save slots plus file export/import; the Day-324 town preserved as slot 1.
- **v0.31.4 — Nov 24, 2026: News ticker fixed.** The cut-off ticker becomes an expandable strip with the full day-stamped log and a jump to the Town panel's full log.
- **v0.31.3 — Nov 24, 2026: HUD compaction.** Two slim single-line strips instead of eight stacked lines; the map grows to 74% of the phone screen.
- **v0.31.2 — Nov 24, 2026: Full-screen button fixed.** Standard + webkit fullscreen with an overlay fallback; a small icon-only button.
- **v0.31.1 — Nov 24, 2026: Villager chat fixed.** The chat becomes a persistent dock pinned outside the villager card, so map taps and panel switches can't kill it; conversations are saved with the village; replies show a thinking state with a 45-second timeout and honest errors; fallback lines are labelled as the villager's own words; suggestions raised in chat are captured as living ideas.
- **v0.31.0 — Nov 24, 2026: The coach acts.** The coach shortened and survival-ordered, with one-tap work-order buttons; the boom-bust arrival flood fixed (newcomers now need a real two-day food surplus); the header decluttered; Build-panel gather orders and an "Affordable only" filter; the Diagnostics ledger stacked on phones; the Silkscreen font self-hosted; Verify seeds extended through the Space Age.
- **v0.30.0 — Nov 24, 2026: Stone soft-lock fix, the coach, photo capture fix.** Three ways back from zero stone (stone-free Recycling Yard, regrowing rock outcrops, one-time council emergency salvage); the quiet "Next step" coach; high-resolution photo capture fixed for phone canvas limits.
- **v0.29.0 — Nov 24, 2026: Map fills the screen + speed slider.** Full-width, full-height layout; Valley zoom fits the whole valley; fullscreen button; continuous ¼×–32× speed slider.
- **v0.28.0 — Nov 24, 2026: UI overhaul + Space Age.** Grouped five-way navigation, pinch/zoom/pan — and the ages run one further: the Space Age, with rockets, cars, trains, and planes.
- **v0.27.0 — Nov 8, 2026: Spread the gathering out.** Idle leisure only reaches the plaza once it's paved and dressed, under a lingerer cap; second gathering anchors; the "Why are they here?" census; legible Build cards.
- **v0.26.0 — Nov 8, 2026: Interface polish, village square, Harvest Moon warmth, combat rework.** Single-row scrolling tabs, compact header, pale-sage text; a real village square with fountain, benches, lanterns, and planters; raiders that no longer get stuck.
- **v0.25.0 — Nov 8, 2026: Shortages teach.** Shortage autopsies record durable lessons in the leaders' standing memory and drive a standing food policy.
- **v0.24.0 — Nov 8, 2026: Village-claudia expansion + diagnostics.** Living sea and expeditions, wildlife ecology, a 36-trade job market, research limits and philosophy, prosperity-driven people, concerns panel and villager chat, regimes and succession, work orders — plus the in-app diagnostics layer.
- **v0.23.0 — Nov 3, 2026: Verification scenario.** The Verify panel with a disposable Imperial-age test village, raid and wall-damage triggers, one-click Industrial advance.
- **v0.22.0 — Nov 3, 2026: Government projects, treasury ledger, scenes.** Treasury-funded projects with uncertain outcomes; a reconciled ledger; the Scenes view.
- **v0.21.0 — Nov 1, 2026: Graphics refinements, keyboard, movement, camps.** Distinct Industrial/Modern/Future looks, golden-hour light, photo mode, cinematic camera, full keyboard controls, Lumber and Mining Camps, and the root fix for stuck villagers and caravans.
- **v0.20.0 — Nov 1, 2026: Building selection, defense, new ages.** Tap any building for HP, condition, and damage history; Watchtower → Laser defense line; Industrial, Modern, and Future ages.
- **v0.19.0 — Nov 1, 2026: Bug fixes.** Stuck vehicles, the age flip-flop (requirements now latch once met), and the AI deliberation limit.
- **v0.18.0 — Nov 1, 2026: Live & God expansions.** Inhabit a villager, god tools, a visible economy, deeper social lives, culture and belief, visible conflict.
- **v0.17.0 — Nov 1, 2026: City expansion.** Districts, amenities, street grades, Park / Fountain / Bathhouse / Theatre / Tenement, and followable mini-stories.
- **v0.16.0 — Nov 1, 2026: Performance fixes.** Indexed resources, cached water tiles, autosave every 20s on meaningful change only.
- **v0.15.0 — Nov 1, 2026: Institutions fix, bug sweep.** Need-aware council research prioritization; every cost label from the single COSTS table.
- **v0.14.0 — Nov 1, 2026: Ages, upgrades, graphics expansion.** Buildings upgrade to the new age's standard, oldest first; varied heights, roofs, and villager clothing by role, age, and season.
- **v0.13.0 — Oct 31, 2026: Ages, specialization, outside world.** The Ages panel (Stone → Imperial), four specialization paths, and five neighbours that grow and push back.
- **v0.12.0 — Oct 31, 2026: Performance pass.** Cached grids, reused buffers, single-pass HUD, autosave that skips when nothing moved.
- **v0.11.0 — Oct 31, 2026: Graphics overhaul.** Layered vector shapes, no more pixelation, distinct civic forms, 1–3 storeys, four-step zoom.
- **v0.10.0 — Oct 31, 2026: Sound, faces, history, institutions, explainability, beyond.** Synthesized soundscape, SVG portraits, History panel, Hospital / School / Temple, the first-days guide, and neighbours beyond the valley.
- **v0.9.0 — Oct 31, 2026: Unique characters, smarter villagers.** Fourteen one-of-a-kind callings; skills that grow with use; coordinated labour.
- **v0.8.0 — Oct 31, 2026: Statistics tab.** A daily snapshot with charts, capped at 240 days.
- **v0.7.0 — Oct 31, 2026: Resource balance, graphics overhaul, new landscapes, villager list.** Resources as flows with spoilage; atmosphere pass; a fresh landscape for every new village.
- **v0.6.0 — Oct 31, 2026: Balance and resources.** Eight resources, research-gated buildings, discoveries.
- **v0.5.0 — Oct 31, 2026: Mega-expansion.** The 96×64 world, boats and fishing, families, festivals, Great Projects, crime, and disasters.
- **v0.4.0 — Oct 31, 2026: Advanced architecture, ideas rework.** Civic Stone era, Town Hall, Bakery, Tavern; ideas reworked into a living trait instead of a stockpiled resource.
- **v0.3.0 — Oct 31, 2026: Governance, economy, AI deliberation.** Elected mayor and council, building aging, the money economy, and real AI deliberation.
- **v0.2.0 — Oct 31, 2026: Township expansion.** A 72×48 scrollable valley, detailed buildings, roles, personalities, tech tree, seasons, animals.
- **v0.1.0 — Oct 31, 2026: First playable village.** Four settlers, chop / mine / gather / haul, houses, farms, roads, pause and speed controls.

## Right now

The long-running town in the screenshots is on Day 331+, Imperial Age, Scholarly path, about 150 folk — recovered from the resource hole it fell into the honest way (a stone soft-lock and a boom-bust arrival cycle, both since fixed) and growing again, with repairs now self-maintaining (v0.32.4).

## About this repository

This repo is the project's home: the README you're reading, the full [changelog](CHANGELOG.md), the [roadmap](ROADMAP.md), and screenshots under `docs/screenshots/`. The sim itself runs as a hosted full-stack web app (client + server + database), so it doesn't run from GitHub Pages — this is where its history lives.

A note on honesty, because the project keeps it as a rule: screenshots are audit captures of the real save, dated in their captions. The Space Age's rockets, satellites, trains, cars, and seaplanes were verified headlessly through the real engine (a Space-seeded test village flew 10 rockets and left 3 satellites in 6 days) — no rocket-launch screenshot exists yet. Wherever a build's verification was code-only rather than live-observed, the changelog says so.
