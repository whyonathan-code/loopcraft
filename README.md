# Loopcraft

A Hi-C contact map you can walk around in.

Both compass axes are the **same chromosome**, terrain height and colour are measured
contact enrichment, the diagonal is the chromosome itself, and called chromatin loops
rise out of the plains as beacons. Walk into one and you descend into it: a landscape
built from that loop's own numbers, with ghosts to fight and a chest at the summit.

It is one `index.html` with no build step. Open it in a browser and it runs.

## Playing it

Pick a world, or add your own Hi-C experiment by link. Each experiment becomes its own
saved world, named after the file it came from.

| | |
|---|---|
| `WASD` | move |
| double-tap `W` | sprint |
| `Space` | jump — clears exactly one block |
| left click | swing the held sword |
| right click | drink a healing potion |
| `Q` | drop the held item |
| `1`–`6` | inventory slot |
| `E` | read the loop you are standing in, or open the summit chest |
| `M` | rise up and look straight down at the contact map |
| `N` | O/E ⇄ observed — watch the structure collapse into a diagonal ridge |
| `P` | cycle colour palette (inferno / Juicebox / terrain) |
| `B` | show TAD boundary lines |
| `G` | smoothing on/off |
| `Esc` | pause |

**Explorer** walks the landscape on foot. **Testing mode** adds flight and loop
teleporting for checking a region quickly.

## What the terrain actually means

A Hi-C experiment counts how often two stretches of DNA are found touching. The result
is a square matrix; here that matrix *is* the ground.

Height and colour show **O/E** — observed contacts divided by the average for that
genomic separation. O/E = 1 is exactly typical. Raw counts collapse the whole map into a
single diagonal ridge, because contact frequency falls off steeply with distance; press
`N` to see that happen, because the comparison is the whole reason O/E exists.

- **Square plateaus** hugging the diagonal are **TADs**.
- **Dark lines** are the insulating boundaries between them.
- **Cyan beacons** are **chromatin loops** — single pixels far hotter than the ring of
  pixels around them. Green once cleared, red if the ghosts drove you out.
- **Black chasms** are bins with no mappable data: repeats, centromeres, assembly gaps.

## Reading real data

`.hic` files are streamed by byte range with [hic-straw](https://github.com/igvteam/hic-straw),
the reader behind Juicebox — the header and only the blocks you actually visit. The
ENCODE map used by default is ~69 GB and opens in about two seconds.

Accepts ENCODE accessions (`ENCFF…`), direct `.hic` URLs, or absolute paths served by a
compatible host.

## Honesty about the science

- Loop calling is a **simplified HiCCUPS**: it keeps the four local backgrounds (donut,
  lower-left, horizontal, vertical) but substitutes fixed ratio cutoffs for the Poisson
  model and FDR control. Thresholds were calibrated against real data to about 3 loops
  per Mb, the density published loop lists reach. It is not a substitute for running
  HiCCUPS.
- A **depth gate** refuses to call loops or TADs where the neighbourhood is too sparse
  for a local background to mean anything, and says so on screen. A QC-depth map with
  0.27 contacts per pixel will produce confident nonsense otherwise — measured, after an
  earlier version of this code invented 17–21 TAD boundaries from one.
- Colour is linear in O/E; **height is deliberately exaggerated** at the top end, or the
  entire map would sit at half altitude with nowhere for loops to rise. Read colour for
  the number, height for where to look.

## Built with

[three.js](https://threejs.org) and [hic-straw](https://github.com/igvteam/hic-straw),
both imported as ES modules from a CDN. No bundler, no dependencies to install, no
server required.
