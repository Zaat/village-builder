# Worker-thread sim — prototype and decision (v0.78.0, issue #55)

The question: 32× delivers about 27 of nominal 32 sim-seconds per
real second on a 719-folk town on the build machine, and slice /
frame-budget tweaks were measured out in v0.77. The remaining
lever is stepping the simulation off the main thread. The
read-only render frame (v0.67) already gives a worker a way to
feed the 3D view. This release built the prototype and measured
it; it does not ship behind a toggle. This note is the record.

## The prototype

`tools/sim-worker-prototype.ts` is a real worker thread stepping
the real sim: it adopts a town from its packed save, fast-forwards
in the shipped 0.8 slices, posts a render frame per slice (typed
arrays transferred, plain objects cloned), and hands the town back
as a serialized snapshot on request. `tools/v078-measure.ts` runs
it against the same 719-folk town as the v0.75–v0.77 measurements.

It found the boundary's one sharp edge immediately: extraction
reuses module-level buffers, so transferring a frame's
ArrayBuffers detaches the arrays the next extraction refills —
the prototype crashed on its second frame. `detachRenderFrame`
(v0.78.0) is the seam that fixes it: a copy whose arrays the
caller owns outright, safe to transfer or keep, while the shipped
renderer keeps the zero-allocation shared frame.

## Measured (build machine, 719 folk; medians)

| Cost | Measured |
|---|---|
| `structuredClone(world)` | ~24 ms |
| `serializeWorld` (1.77 MB packed save) | ~17 ms |
| `deserializeWorld` | ~10 ms |
| `extractRenderFrame` | ~2–4 ms |
| `structuredClone(frame)` | ~1 ms |
| Frame typed arrays | ~98 KB, transferable zero-copy |
| Frame buildings / nodes | 104 / 482 plain objects, cloned per post |
| Main thread, 32 sim-s step+extract | ~1.3 s wall (~24 sim-s/s owning the frame) |
| Worker, 32 sim-s, frame per slice | ~1.65 s wall on this shared-core VM |
| Worker, 32 sim-s, summary only | ~1.46 s wall |
| sim.ts minified alone | ~777 KB |

The worker's wall time on the build VM (1.5 shared CPUs) is not
the phone number — a worker's gift is frame headroom, not raw
rate, and on a multi-core phone the stepping would not contend
with the draw. The boundary costs are the durable part: frames
are cheap, worlds are not.

## Why it does not ship yet

1. **The shell does not speak to the town through one door.**
   The shell holds 172 live-world references and imports ~320 sim
   names; only 5 order kinds travel the command boundary
   (`SimCommand`). A worker-owned town would need every other
   order — build, god cast, terraform, inhabit, laws,
   deliberation, undo, slot load — as a protocol message with
   mirror reconciliation, or those orders are lost on the next
   sync-back. That is a command-bus refactor of the whole shell.
   Doing it halfway puts the preserved save at risk, which this
   project never trades.
2. **The mirror tax.** Cloning the world back costs ~24 ms and a
   serialize round trip ~27 ms at 719 folk, so panels, HUD and
   the 2D renderer (which reads the world, not the frame) would
   read a stale mirror between syncs, or pay a frame-breaking
   clone to stay current.
3. **The public single file.** A worker sim rides inside the
   3.5 MB static copy as a Blob string: roughly +777 KB before
   protocol code, and blob workers are exactly what embedded
   webviews refuse — the fallback would silently be the main
   thread on some devices anyway.

## What would change the answer

- The shell's orders travelling one command bus (valuable on its
  own: undo, replay, and testing all get easier). Then the worker
  is a transport change, not a rewrite, and the prototype above
  is its starting point.
- A device showing step dominating the frame at play speeds
  (1–2×), not only at fast-forward. The Perf readout names step
  vs draw; that evidence would justify the refactor on its own.

Until then: the shipped loop keeps the frame, the dial names the
delivered rate honestly, and the frame boundary stays ready.

## Update — v0.79.0: the bus exists

The first condition above is met. Every shell order now travels
one command bus as plain data `{ kind, args, epoch }` — 112 order
kinds beside the five control commands, args as ids and values
(never villager/building objects), validated against the town's
epoch, answered with the handler's own return. The shell imports
no mutator and writes nothing into the world by hand; measured
overhead is ~1µs per order and ~60–90 bytes on the wire
(`tools/v079-measure.ts`). Reads, the tick, and lifecycle
(found/load/undo) stay off the bus by design.

What remains is exactly items 2 and 3: the mirror tax and the
duplicated-sim bundle. The worker is now a transport change, not
a rewrite — shipped when a device shows step dominating at play
speeds, or when the mirror question gets a measured answer worth
its complexity.

## Update — v0.80.0: shipped behind a toggle, in the narrow shape

The ship attempt ran against a stated decision rule
(`tools/v080-measure.ts`): orders lose nothing, saves fixed-point
byte-stable, mirror spike bounded and rare, bundle opt-in-only,
worker death falls back to the intact mirror. All five held, so
worker fast-forward shipped — deliberately narrower than "the
worker owns the town":

- **Toggle off by default** (Settings, device-local). Even on, it
  engages only at 8× and faster in the 3D view. Play speeds stay
  on the main thread (v0.69.0 measured them fine there) and the
  2D map, which reads the world rather than the frame, stands
  the worker down.
- **The mirror stays authoritative.** Orders apply to it
  synchronously through the v0.79.0 bus and forward FIFO to the
  worker's copy; panels, saves, undo and export read the mirror.
  Snapshots sync the mirror forward every 1s (under 450 folk) or
  2s (450+) and are adopted only at equal epoch and matching
  world identity, so a sync can never rewind an order or land
  over a freshly loaded town. The measured tax: deserialize
  ~6ms at 450 folk, ~8–9ms at 720, once per sync, during
  fast-forward only; serialize is paid by the worker.
- **Drain and fallback.** Slowing down, pausing or switching to
  2D drains: final snapshot adopted, then the main thread steps.
  Lifecycle (slot load, new village, undo, advance-to) stands
  the worker down immediately. Spawn refusal, worker error,
  a refused command (copy drifted), or a drain timeout all
  return stepping to the intact mirror with the reason named
  under the toggle. At worst, unsynced fast-forward replays at
  main-thread pace; no order and no save is ever at risk.
- **Bundle.** The worker source (737KB minified, 252KB gzip) is
  generated at build time from the game's own sim and fetched
  through a server action only on first engage. A lazy client
  import was tried first and measured inlining the whole second
  sim into the page bundle (the SDK build has no splitting) —
  that is why it lives server-side. The public single file
  carries none of it; there the toggle reports the main thread,
  like AI deliberation.
- **Honest rate.** On the shared-core build VM the worker
  delivered 20.3 sim-s/s at 719 folk against ~27 main-thread —
  contention, not a phone number. The worker's gift is the
  frame: stepping stops competing with the draw. The dial names
  the delivered rate on the player's own device either way, and
  widening engagement waits for that evidence.

## Update (v0.81.0): the edges, hardened

The first ship left engage/drain edge cases open; v0.81.0 closes
them without widening engagement (`tools/v081-measure.ts`,
`tools/v081-check.ts`):

- **Hysteresis.** Fast-forward must be wanted for 600ms before a
  worker spawns (a slider sweep through 8× spawns nothing), and
  a dip below 8× is tolerated for 1.5s before draining (the
  worker keeps stepping at the asked speed through the dip).
  Pause, 2D, toggle-off and verification remain hard stops that
  drain at once. Simulated sweep + dip: 2 spawns/2 drains under
  the old rule, 1/1 under hysteresis. Real engage/drain cycles
  on the 450-folk fixture cost ~60–120ms to engage and ~40ms to
  drain on the build VM — exactly the tax a slider nudge should
  not pay.
- **Spawn race.** The source fetch is async; the facts are now
  re-checked after it (still wanted, same town object, bridge
  still off) before anything spawns.
- **Delivered-rate honesty.** Samples reset per engagement and
  the rate counts silence: a stalled worker's dial falls
  (8.0× → 4.0× after 1s of silence, 1.6× after 4s on the
  measured sample stream) instead of repeating its last reply.
  Starting, draining and paused read as not advancing.
- **Fallback evidence.** Failures are named where the player is
  looking, not only under the toggle; a drain timeout says the
  unsynced fast-forward replays; lifetime counters
  (engagements, failures, drains, timeouts) ride the perf
  readout. Two consecutive failures latch the worker off until
  the player cycles the toggle.
- **Idempotence and guards.** Drain is idempotent, attach/start
  refuse to overwrite a live engagement, late/duplicate/
  malformed messages are ignored or counted, orders that cannot
  cross are counted, the worker validates its half of the step
  contract, and hiding the tab drains then saves the adopted
  town rather than the stalest mirror.

What remains is unchanged: real-device evidence — delivered
rate and frame feel with the worker engaged on Albert's phone —
before engagement widens beyond 8×+ in 3D.
