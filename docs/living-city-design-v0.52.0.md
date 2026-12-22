# Living city — v0.52.0 design

**Status:** design written Dec 7, 2026 (Albert: "Yes, write it up as v0.51.0" — renumbered to v0.52.0 Dec 7 when the static rebuild took v0.51.0). Follows the static rebuild, before the personal-life loops. Not yet dispatched — it ships after v0.51.0 unless Albert reorders it.

## Problem

The town grows outward, never upward or inward. Height caps at four storeys; a low house on precious land just sits there; the layout only ever adds, never reorganises. The result reads as a static village that got bigger, not a city with character — and in the Space Age it doesn't look futuristic either (see the Space Age diagnosis, which may fold its findings in here).

## Foundation already in place (v0.46.0)

- Land-value grid (12×8, refreshed daily) driving density; shells a storey taller on ≥62-value ground, cap four.
- Tenements holding several whole households; morning housing round packs households best-fit.
- Renovations restyle the old quarter gradually (era/remodel dates recorded); the renovation queue works oldest-first.
- District reports (beds, residents, employment, local food, coverage, commute); three overlays (Land / Services / Desire).
- Desire paths paved where feet walk; amenities appear as civilisation advances (approved Nov 1).

## The four mechanisms (one system, driven by the land-value grid)

1. **Vertical growth.** The storey cap rises with age and enabling tech (timber frame → steel → concrete → elevators; Space Age materials later) instead of a flat cap of four. Land value pushes height harder: the most valuable ground gets the tallest buildings, and the cap is a function of value × tech, not a fixed number. New shells on high-value ground build tall from the start.
2. **Redevelopment.** When a plot's value outgrows the building on it, the council queues it for redevelopment: demolish and rebuild taller and denser, rehousing the household (never evicting into nothing — the morning housing round finds the household a home first, or the rebuild keeps them). The player can order redevelopment on any building, and can also protect a building (heritage) from the queue. Adjacent small plots can be assembled into one bigger footprint for a larger building. Redevelopment is driven by value, not timers — no arbitrary pacing.
3. **District character.** Quarters grow distinct identities from their real state: old town (oldest buildings, kept styles), market quarter (shops and foot traffic), riverside (shore amenities), civic centre (services and plaza). Each quarter gets a name, a prevailing style, and a character note in its district report. Amenities are placemaking, not just services: parks, plazas, markets, and promenades raise nearby land value and draw foot traffic (feeding desire paths), so character feeds back into growth — a good park makes its neighbourhood more valuable, which makes it denser, which makes it livelier.
4. **Organic churn.** The town keeps changing without the player ordering it: buildings age and need renovation or redevelopment; uses change (a house on a busy street becomes a shop; a shop in a quiet quarter becomes a house); roads upgrade along their use (dirt → paved → grand avenue where traffic is heaviest); the town centre drifts as land values move. Nothing is static: the map at day 800 should not be the map at day 200 with more of the same.

## Rules

- No arbitrary limits or timers: height, redevelopment, and churn all follow from the town's real state (land value, tech, households, traffic). The standing design principle applies.
- Never a dead end: redevelopment never strands a household; a demolished home's household is rehoused before demolition.
- Heritage: the player (and the council, for the oldest quarter) can protect buildings from redevelopment — character is a choice, not an accident.
- Saves preserved exactly; every new field lazily defaults on load.
- The Space Age diagnosis (queued) feeds this design: if the Launch Pad never sites or the renovation queue is the bottleneck, those fixes ride here or earlier as the diagnosis says.

## Verification before it ships

- Headless checks: a tall town grows taller on valuable ground and not elsewhere; redevelopment rehousing never strands a household; district character derives from real state (not assigned); a long soak shows the centre drifting and uses changing, with no game over.
- Captures: the same quarter at two ages (a low village becoming a dense centre), a redevelopment before/after, a district character view.
- CHANGELOG.md and ROADMAP.md updated for v0.51.0.
