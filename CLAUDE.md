# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Loopcraft renders a real Hi-C contact map as walkable voxel terrain. Both compass axes are
the same chromosome, terrain height and colour are O/E contact enrichment, and called
chromatin loops become beacons that lead into a mini-game arena built from that loop's own
numbers. See `README.md` for the player-facing description and the science caveats, and
`HANDOFF.md` for the development log — the chronology, every bug with the measurement that
found it, the full constant reference, and what is still open.

**Everything is in `index.html`** — markup, CSS and one `<script type="module">`, just
under 4,000 lines total. That is deliberate, not technical debt: see the constraint below.

## There is no toolchain

This machine has **no working node and no python**. There is no build, no bundler, no test
runner, no linter, and no package.json. Do not add one, and do not propose commands that
need them.

- **Run it:** open `index.html` in a browser. That is the whole workflow.
- **Dependencies** are ES-module imports from CDNs (`three@0.160.0` from unpkg,
  `hic-straw@2.1.4` from jsdelivr). `https` imports resolve fine from a `file://` page;
  *relative* module imports do not, which is part of why this stays one file.
- `git` is on PATH. **`gh` is not** — it lives at `C:\Program Files\GitHub CLI\gh.exe`.
- Published at https://whyonathan-code.github.io/loopcraft/ from `main` at repo root.
  Pushing to `main` rebuilds Pages; no workflow file is involved.

## How to verify a change

There are no tests to run. Verification means **driving the live page and reading state
back out of `window.HiCGame`**, which exists for exactly this purpose.

Because browser tool calls time out around 30 s and a world build takes seconds, use the
detached pattern: kick off an async IIFE that stashes results on a global, then poll it in
a later call.

```js
window.__t = {done:false, o:{}};
(async () => {
  const wait = ms => new Promise(r=>setTimeout(r,ms));
  try {
    for (let k=0;k<40;k++){ if (window.HiCGame && document.querySelectorAll('.world-card').length) break; await wait(500); }
    document.querySelector('.world-card .test').click();          // Testing mode
    for (let k=0;k<70;k++){ if (document.getElementById('loader').style.display==='none') break; await wait(700); }
    await wait(1500);
    window.__t.o.loops = window.HiCGame.loops.length;
  } catch(e){ window.__t.err = String(e); }
  window.__t.done = true;
})(); 'started'
```

`HiCGame` exposes `matrix, loops, world, arena, realm, mobs, groundItems, inventory,
player, balance, worlds` plus `swing, drinkPotion, enterArena, leaveArena, openChest,
setLoopState, setLook, teleportToLoop, refreshHUD, saveActiveWorld, useDemo,
registerMiniGame`.

`HiCGame.useDemo()` (or `?demo=1`) loads a synthetic genome with **planted loops**, the
only dataset with ground truth — use it to score the loop caller after touching analysis.

### Traps that have wasted real time here

- **`requestAnimationFrame` pauses** when the browser pane is not compositing. The frame
  loop stops, so HUD text, minimap, loop proximity and mob AI never update. Call
  `HiCGame.refreshHUD()` to force one pass.
- **Death freezes the simulation** (`running = false`). If a test walks the player into
  mobs, everything after that point reads stale. Keep the tester alive:
  `p.hp = 20; p.dead = false; p.invuln = 99;` each iteration.
- **Assigning `Player.yaw` does nothing lasting** — see the invariants below. Use
  `HiCGame.setLook(yaw, pitch)`.
- **The first click is consumed** acquiring pointer lock, so a synthetic `mousedown` will
  not swing or drink.
- **The preview pane can serve a stale snapshot**, occasionally one edit behind. If a
  change seems absent, force a reload and confirm a symbol you just added exists before
  concluding anything.

### Static checks that catch what runtime cannot

Line-range surgery on a 3,900-line file has silently deleted a `const` before
(`Mobs is not defined`, which broke item spawning and save restore). After any bulk edit:

```bash
# element IDs the JS reaches for vs IDs the HTML defines — must be empty
grep -oE "\\\$\('[A-Za-z0-9_-]+'\)" index.html | grep -oE "'[A-Za-z0-9_-]+'" | tr -d "'" | sort -u > /tmp/ref
grep -oE 'id="[A-Za-z0-9_-]+"' index.html | sed 's/id="//; s/"//' | sort -u > /tmp/def
comm -23 /tmp/ref /tmp/def

# brace/paren balance inside the module
awk '/<script type="module">/{f=1;next} /<\/script>/{f=0} f' index.html > /tmp/mod.js
echo $(( $(tr -cd '{' < /tmp/mod.js | wc -c) - $(tr -cd '}' < /tmp/mod.js | wc -c) ))
```

Also diff top-level declarations before/after a bulk edit to catch collateral deletions.

## Architecture

The module is divided by numbered banner comments (`grep -n "^   [0-9]" index.html`).
Numbering is historical, not sequential — `4c` precedes `4b`.

**Data → analysis → terrain** is the spine:

1. **Data (§2).** `resolveSource` mirrors hicstat: ENCODE accessions go through a Supabase
   edge-function proxy (ENCODE's WAF blocks browser cross-origin requests) to reach a
   public S3 URL; absolute paths rewrite to `s.3dg.io`. `loadRegion` pulls one square
   region via `hic-straw` byte-range reads into a dense symmetric `Float32Array`. Files
   are never downloaded whole — the default map is ~69 GB.
2. **Analysis (§3).** `HiCMatrix` computes `expectedByDistance` (mean per genomic
   separation), then `oe = obs / expected[|i-j|]`, an insulation profile for TAD
   boundaries, and `callLoops` — a simplified HiCCUPS keeping the four local backgrounds
   (donut, lower-left, horizontal, vertical) with fixed ratio cutoffs instead of
   Poisson/FDR. `assessDepth` gates all of it.
3. **Terrain (§4).** Bin values become a **per-block** heightmap by bilinear
   interpolation, because one flat quad per bin puts every height change in a single edge
   and makes the map unwalkable. Meshed per 64-block chunk into indexed geometry with face
   shading **baked into vertex colours** and an unlit `MeshBasicMaterial`, so on-screen
   colour is exactly what the palette assigned to the data.

**Two realms.** `World` (overworld) and `Arena` (loop mini-game) each expose `bh`, `blocks`
and `scene`. `Active` points at whichever is live, and `groundTop`/`insideWorld` read
`Active`, so physics is realm-agnostic. `Realm.current` is `'overworld' | 'arena'`. The
camera is re-parented on switch because the weapon viewmodel is a child of the camera.

**Two coordinate systems.** *Bins* index the matrix; *blocks* are world units.
`BIN_SCALE` blocks per bin. Convert with `binAt(worldCoord)` and `binCentreBlock(bin)`.
Mixing these up is the most common bug in this file.

**Saves (§11).** `localStorage` under `loopcraft.worlds.v1`. A record stores only the
source string, region and progress — the map is rebuilt from the file on load, so saves
stay ~500 bytes each and never go stale. Loops are keyed by **genomic coordinates**, not
bin indices, so progress survives a change to the caller or the bin grid.

**Mini-games (§6).** `HiCGame.registerMiniGame(id, def)` plus a `hicgame:loopenter` event.
The arena registers through that slot rather than being special-cased, so the hand-off
path is the real one.

## Invariants that are easy to break

- **Quad winding.** Top faces must be counter-clockwise seen from above, or their normals
  point down, front-face culling removes them, and you see through the ground. This
  shipped broken once.
- **`PLAYER_R` (0.34) must exceed `camera.near` (0.1).** A zero-radius player can press
  its eye against a wall face, which the near plane then clips — the other cause of
  seeing inside terrain.
- **Loot ordering is asserted at boot.** `poolFloor(LOOP_POOL)` must beat
  `poolCeiling(OVERWORLD_POOL)`. DPS is damage × speed, so this is not eyeballable: a fast
  Uncommon Golden Sword (15.3) beats a slow Uncommon Iron (13.9).
- **`Player.yaw`/`pitch` are eased toward `lookYaw`/`lookPitch`.** Direct assignment is
  overwritten within a frame. Use `setLook()`.
- **Arena step relaxation order.** `relaxArenaSteps` raises the lower block of any
  too-tall pair until nothing exceeds one block. It runs on the causeway first, then again
  with the anchor spires masked; the spires stamp with `taper = 0` because a faded rim on a
  26-block tower leaves 2-block steps around its base. Cells at `ARENA_BASE` are skipped so
  the drop off the causeway stays a cliff.
- **The depth gate is a feature.** If loop lists come back empty, check
  `matrix.quality` before touching thresholds — a QC-depth map at 0.27 contacts/pixel will
  produce confident nonsense, and an earlier version invented 17–21 TAD boundaries from one.
- **Height is gamma-curved, colour is linear.** `HEIGHT_GAMMA` presses O/E ≈ 1 into low
  plains so loops can tower. A consequence: the diagonal sits at O/E ≈ 1 *by construction*
  (`expected[0]` is the diagonal's own mean), so it is flat by arithmetic, not by bug.

## Tuning

| what | where |
|---|---|
| world size, block scale | `WORLD_BINS` 192, `BIN_SCALE` 4 → 768 blocks |
| relief | `MAXH` 34, `HEIGHT_GAMMA` 2.4 |
| movement feel | `SPEED_WALK` 4.3, `SPEED_SPRINT` 5.9, `STEP_UP` 0.6, `JUMP` 8.6 |
| mouse feel | `LOOK_SENS`, `LOOK_SMOOTH` 32, `MAX_LOOK_DELTA` 140 |
| loop calling | `callLoops` opts: `minEnr` 2.0, `minOE` 2.0, `minRaw` 25 |
| depth gate | `MIN_BAND_MEAN` 3, `MIN_BAND_FILL` 0.5 |
| arena | `ARENA_S` 224, `ARENA_TOP` 34, `CHEST_STEP` 1, `RJ` 84 |
| difficulty & rewards | `ARENA_PATHS` — `ghosts`, `hpMul`, `rewards` |
| ghost behaviour | `MOB_NOTICE` 14, `MOB_FORGET` 24, `MOB_MAX_DROP` 1.1 |

## Note on the public endpoints

`HIC_PROXY` (Supabase) and `VOLTRON_HOST` (`s.3dg.io`) are hardcoded and now in a public
repo. Both were already public in hicstat's own JavaScript, so this is not a new exposure,
but the proxy accepts an arbitrary `?url=` and the file host serves `/mnt/...` with
`Access-Control-Allow-Origin: *`. Worth keeping in mind before widening either.
