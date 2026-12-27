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
