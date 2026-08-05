# HANDOFF.md — Loopcraft development log

A long-form record of how this project got to where it is, written so a fresh AI session
with no memory of the work can pick it up without re-deriving anything.

**Read order.** `CLAUDE.md` first — it is the short operational contract (no toolchain,
how to verify, invariants). This file is the *why*: the chronology, every bug with the
measurement that found it, the numbers behind each constant, and what is deliberately
unfinished. `README.md` is the player-facing description. If the two disagree with the
code, the code is right and this file is stale; check before trusting a line number.

Written 2026-08-05. Repo <https://github.com/whyonathan-code/loopcraft>, published at
<https://whyonathan-code.github.io/loopcraft/>.

---

## 1. What the project is, and the choices behind it

Loopcraft turns a real Hi-C contact map into first-person walkable voxel terrain, as a
way to teach how the map is read. Both compass axes are the **same chromosome**, so the
diagonal is the genome itself; terrain height and colour are **O/E contact enrichment**;
called chromatin loops become beacons that lead into a mini-game arena built from that
loop's own numbers.

Three decisions shaped everything else, and none should be undone casually:

**It is one file with no build step.** This machine has no working node and no python.
`index.html` holds markup, CSS and one `<script type="module">` — 3,970 lines. Dependencies
are ES-module imports from CDNs (`three@0.160.0`, `hic-straw@2.1.4`). `https` imports
resolve from a `file://` page; *relative* imports do not, which is a second reason the
code cannot be split into modules without adding a server.

**It is a purpose-built explorer, not a fork.** The sibling project
`../minecraft/index.html` is a 5,804-line Minecraft clone with crafting, mobs and
survival. It was read for reference (the sprint mechanics were lifted from it) but not
forked, because survival systems would compete with the learning goal.

**The science layer refuses to lie.** Height shows O/E rather than raw contacts because
raw counts collapse the entire map into one diagonal ridge — pressing `N` to watch that
collapse is the intended lesson, not a debug toggle. A depth gate refuses to call loops or
TADs where the data cannot support them. That gate exists because an earlier version of
this code invented 17–21 TAD boundaries out of a map with 0.27 contacts per pixel.

---

## 2. Section map

The module is divided by numbered banner comments; find them with
`grep -n "^   [0-9]" index.html`. Numbering is historical, not sequential — **`4c`
precedes `4b`**, and `5b`–`5g` were inserted as the game grew. Line numbers below are
from 2026-08-05 and will drift; the grep is authoritative.

| line | section | what lives there |
|---|---|---|
| 594 | `0 · SMALL HELPERS` | `$`, `clamp`, `lerp`, formatting |
| 636 | `1 · COLOUR PALETTES` | inferno / Juicebox / terrain ramps |
| 679 | `2 · DATA LAYER` | `resolveSource`, `loadRegion`, proxy hosts |
| 856 | `3 · ANALYSIS LAYER` | `HiCMatrix`: O/E, insulation, `callLoops`, depth gate |
| 1107 | `4 · WORLD` | heightmap, block field, chunk mesher, beacons |
| 1289 | `4c · ENTITY TEXTURE FOUNDRY` | `CanvasTexture` generators for swords/chests/ghosts |
| 1615 | `4b · GAME MODE` | testing vs explorer |
| 1625 | `5 · PLAYER` | movement, collision, look smoothing |
| 1811 | `5b · ITEMS, RARITY, INVENTORY` | rarity table, sword bases, loot pools |
| 1955 | `5c · WEAPON VIEWMODEL` | held sword, swing animation |
| 2012 | `5d · GROUND ITEMS` | world spawns, pickup, drop |
| 2128 | `5e · MOBS` | ghost model, AI, aggro, fall prevention |
| 2332 | `5f · COMBAT` | swing arc, damage, health bars |
| 2402 | `5g · THE LOOP ASCENT` | the arena realm, paths, chest, reel |
| 2860 | `6 · MINI-GAME EXTENSION POINT` | `HiCGame`, `registerMiniGame`, `loopContext` |
| 2926 | `7 · RENDERER / MAIN LOOP` | frame loop, realm switching |
| 2977 | `8 · HUD` | readout, minimap, markers |
| 3220 | `9 · LOOP OVERLAY / MINI-GAME HANDOFF` | proximity, loop data sheet |
| 3303 | `10 · INPUT` | keys, pointer lock, pause |
| 3516 | `11 · WORLDS` | save records, `localStorage` |
| 3715 | `11b · NEW WORLD FLOW` | add-a-Hi-C form |
| 3930 | `12 · BOOT` | startup, loot-balance assertion |

---

## 3. Chronology — what was asked for, and what shipped

Each numbered item is one user request, in order. This is the fastest way to understand
why a system exists.

**1 · "Make the Hi-C contact map into a 3D world; when the player reaches a loop, put
them in a mini-game."** Two data sources were supplied: a tuna QC map that "doesn't show
loops well" and `ENCFF148QCR` that "does show loops". Shipped: streaming `.hic` reader,
O/E analysis, insulation-based TAD boundaries, simplified HiCCUPS loop caller, voxel
terrain, beacons, and the mini-game registry left deliberately empty.

**2 · "Unplayable — can't walk. Add a transparent layer signalling where loops are. Also
looks buggy and I can see through the blocks. Finish the world before mini-games."** Two
independent bugs behind "see through blocks" (§4.1, §4.8); walkability rebuilt (§4.3); a
loop signal overlay with rings on visible loops and edge arrows for off-screen ones.

**3 · "Bigger map. Loops should look like mountains — lower the walking platform. The
menu is confusing; simplify it, maybe use a link."** World grew 160² → **768 × 768
blocks** (`WORLD_BINS 192 × BIN_SCALE 4`), 23× the area for 2.4× the geometry.
`HEIGHT_GAMMA` added so loops stand 4.4× above the plains. Menu cut from 8 controls to
one button plus two links, with a plain-English region summary instead of coordinate
fields.

**4 · "A 1-page PDF explaining everything so far."** `Loopcraft-summary.pdf`, one A4
page, 829 words, rendered with headless Chrome `--print-to-pdf`.

**5 · "Testing mode with flight, Explorer without. More walkable, no random massive
blocks. Smooth Minecraft-like walking. Then the full mini-game: teleport to a map
representing the loop, spawn where the loop interacts, choose a path, each path a
different enemy count, zombies and skeletons, a small inventory, weaker swords spawning
around the overworld, and a chest at the top giving better swords via a spinning-wheel
case-opening based on luck and rarity with item power/DPS."** The largest single request.
Shipped the two modes, per-block bilinear terrain, the momentum/grip movement model, the
whole arena realm, the inventory, both loot pools and the case-opening reel.

**6 · "Textures on swords, zombies, chests. Still a see-through bug. Only 2 paths, left
or right, one harder. Always a 1-block jump to the chest so Explorer mode can't get
stuck."** Texture foundry (§4c) generating `CanvasTexture`s with `NearestFilter`;
`ARENA_PATHS` cut to two; `CHEST_STEP = 1`.

**7 · "Mobs are falling off the platform. They target from too far. Remove skeletons,
use zombies only. Make zombies more realistic and less blocky."** Fall prevention and
aggro hysteresis (§4.10); skeletons deleted; the mob model rebuilt.

**8 · "Beacon turns green after beating the mini-game (completed, can't replay), red if
lost (still playable). Spawn in the furthest corner from all beacons to force
exploration. Healing potions spawning like the swords. Enemy health bars."** `BEACON_STATE`
with per-loop material sets so one beacon can be repainted; furthest-corner spawn; potions
in the ground-item pool; screen-space health bars projected through
`camera.matrixWorldInverse`.

**9 · "Esc to leave or keep playing. Same running mechanics as the other Minecraft
project. Mouse-look sometimes snaps — fix it, make it smoother. Turn the zombies into
ghosts."** Plus, mid-turn: **"also add the mechanism to drop items."** Pause overlay;
double-tap sprint with the 320 ms window copied from the sibling project; look smoothing
(§4.17); the ghost model; `Q` to drop.

**10 · "Hard mode is the same or easier than easy. Easier should have fewer enemies,
harder more."** Plus, mid-turn: **"also add another chest reward if picking the hard
version."** Difficulty genuinely was inverted (§4.13); `rewards: 2` on the hard path.

**11 · "There's still a 2-block jump to the chest in hard mode — impossible in Explorer
mode. Make it a 1-block jump."** Then a **screenshot**: "This is a two block jump… can be
fixed by adding another 1 block right next to it." That is exactly what
`relaxArenaSteps` does (§4.16).

**12 · "The diagonal enrichment should be more enriched but don't modify it yet, just
tell me why."** Answered, not changed — see §7.1. **Still open.**

**13 · "A quick reminder what O/E stands for."** Observed / expected: contacts seen at a
pair of loci divided by the average across all pairs the same genomic distance apart.
1.0 = exactly typical for that separation.

**14 · "Put the page on GitHub, open a repo, I'm logged in with gh. Also try publishing
on a test site."** Repo created public, Pages enabled from `main` at root, CORS verified
from the live origin.

**15 · `/init`** → `CLAUDE.md`, plus removal of a stale orphaned `11 · LOADER FLOW`
banner.

**16 · "Keep maximum detail in memory and dump it to an md file on GitHub for a brand new
AI session."** → this file.

---

## 4. Every bug, and the measurement that found it

Each of these cost real time. The number in each row is what actually proved the cause —
none of them were diagnosed by looking at the screen.

### 4.1 Seeing through the ground — cause one: quad winding
Top faces were wound clockwise as seen from above, so every normal pointed **down** and
front-face culling removed the entire top surface. Measured face normals across one chunk:
**`up: 0, down: 1024`**. Rewound counter-clockwise in both `buildChunkMesh` and the ridge
builder; re-measured **`up: 1024, down: 0`**. This shipped broken once — it is now an
invariant in `CLAUDE.md`.

### 4.2 Corrupted CSS values
Placeholder hex values I emitted (`#2b3category`, `#2a3category`, `#3a4companies`,
`#75existing`) were invalid. Replaced with real hex. Mentioned only because it explains
odd-looking colour history in the diff.

### 4.3 Could not walk
Raw noisy O/E at full exaggeration is a spike field, not a landscape. Measured over the
walkable grid: **64% of neighbour steps too tall to walk over, 8.3% of positions boxed in
entirely**. Fixed in two stages — first centre-weighted 3×3 smoothing plus lower
exaggeration (→ 1.2% too tall, 0% boxed in), then replaced by per-block bilinear
interpolation of the bin field, giving **88.2% walk-over / 11.7% jump / 0.2% wall / 0%
boxed-in**. The smoothing kernel is `[[1,2,1],[2,4,2],[1,2,1]]`; it was validated by
confirming the loop caller still scored perfectly on synthetic ground truth afterwards,
i.e. noise loses to it but a real loop survives.

**Why bilinear matters and must not be reverted:** one flat quad per bin puts every height
change in a single edge, so a bin boundary becomes a cliff regardless of how smooth the
data is. Interpolating per block spreads each change over `BIN_SCALE` blocks.

### 4.4 Loops did not read as mountains
O/E = 1 is the background, and it mapped to `t = 0.5` — half altitude — leaving nowhere
for loops to rise. Added `HEIGHT_GAMMA = 2.4`, pressing typical values into low plains.
Loops now stand **4.4× above the plains** (median height 31 vs 7).

### 4.5 Mesher took 7 seconds
`quad()` took corner *arrays*, causing **~2.6 million throwaway allocations**. Rewritten to
take 17 bare number parameters: **7 s → 1.7 s**. It is ugly on purpose; do not "clean it
up" back into arrays.

### 4.6 PDF came out 2 pages
Layout tightened until verified 1 page / MediaBox 595×842 pt. (I first reported 3 pages by
counting form-feeds instead of page objects — count page objects.)

### 4.7 Loot balance inverted
The whole point of the summit chest is that it beats anything found lying around. It did
not: **loop-pool floor 13.9 DPS vs overworld ceiling 15.3 DPS**. Cause: DPS is
damage × speed, so a fast Uncommon Golden Sword (5 × 2.1 × 1.45 = 15.3) beats a slow
Uncommon Iron (6 × 1.6 × 1.45 = 13.9). **This is not eyeballable** — which is why
`iron/uncommon` was removed from `LOOP_POOL` (floor now 19.7) and a **boot-time
assertion** was added: `poolFloor(LOOP_POOL)` must exceed `poolCeiling(OVERWORLD_POOL)`,
with the numbers exposed as `HiCGame.balance`. Any change to a base stat or a pool
re-runs that check.

### 4.8 Seeing through the ground — cause two: the near plane
With a zero-radius player, the eye can be pressed flat against a wall face, which
`camera.near` (0.1) then clips. Measured **442 positions with a wall above eye level**.
Fixed with `PLAYER_R = 0.34` and a `groundUnderBody` footprint test taking the max
`groundTop` over four corners at ±`PLAYER_R`; verified a **0.357 gap** between eye and
wall, comfortably beyond the near plane. The camera dip on stepping is also clamped to
0.55. **Invariant: `PLAYER_R` must exceed `camera.near`.**

### 4.9 `flashMob` assumed one material per mesh
The rebuilt ghost head is multi-material, so the damage flash would have thrown. Added
`eachMaterial()` which walks arrays as well as single materials.

### 4.10 Mobs walking off the platform
The movement check only blocked *climbing* (`top - y <= 1.3`); any drop passed, so ghosts
strolled off the causeway and the mini-game emptied itself. Added `MOB_MAX_DROP` and
`MOB_MAX_RISE` (both 1.1), axis-sliding when one axis is blocked, and `MOB_LEASH = 26` so
they do not drift away from where they were posted. Verified **0 of 14 fell over 6 s**.
Aggro got hysteresis at the same time: `MOB_NOTICE = 14`, `MOB_FORGET = 24`. Without the
gap they flicker on and off at the boundary; without the limit the whole arena walks at
you from the far side.

### 4.11 Ghost feet sank into the ground
Hip placed at 0.94 while the leg chain hung 1.062, so feet sat 0.12 below the surface.
Derived `HIP_Y = 1.062`. Superseded when the model became a floating ghost
(`GHOST_FLOAT = 0.95`), but the arithmetic is worth remembering if a walking mob returns.

### 4.12 `const Mobs` deleted by line-range surgery
A bulk edit silently removed `const Mobs = { list: [] };`, producing `Mobs is not
defined`, which broke **item spawning, the world-name label and save restore** — three
symptoms with nothing obviously in common. Recovered, then verified by diffing every
top-level declaration before and after to prove only the intended helpers went. This is
the origin of the static-check block in `CLAUDE.md`; **run it after any bulk edit.**

### 4.13 Difficulty genuinely inverted
Reported as "hard is the same or even easier". It was: Harder had **9 ghosts** vs Easier
**14**. Flipped to **16 at 1.5× HP** vs **6 at 0.8× HP** — effective total HP **480 vs
96**, a 5× spread.

### 4.14 Chest openable from the floor
`nearChest` accepted `|c.y - y| < 5`, so the 1-block jump was never actually required.
Now requires `Player.pos.y >= c.y - 0.25` — you must be standing *on* the plinth.

### 4.15 The chest mesh made the plinth look like a 2-block climb
The body was 1.6 wide × 1.45 tall on a ~5-block plinth, so standing "on" the plinth put
you inside the chest. Shrank the body to one block (0.92 × 0.72 × 0.92 plus a
0.98 × 0.26 × 0.98 lid), widened the plinth to radius 5.5 (32 standing blocks) and offset
the chest 1.4 toward the far edge.

### 4.16 Two-block steps on the causeway (the screenshot bug)
`stampDisc` tapered rims over only 2 blocks, so a path at height 20 fell **20 → 16 → 12**.
Added `relaxArenaSteps(bh, S, maxStep, sheer)`, which raises the **lower** cell of any
too-tall pair until nothing exceeds one block — literally the user's suggestion of adding
another block next to it. Ordering matters and is now an invariant:

1. relax the causeway,
2. stamp the anchor spires with **`taper = 0`** (hard-edged),
3. relax again with the spires masked as `sheer`.

Cells at `ARENA_BASE` are skipped so the drop off the causeway stays a cliff. First
attempt failed (§4.18). Final measurement: **0 offending pairs between 2 and 22 blocks,
62 at 23–28 (the anchor spires only), BFS max rise 1**.

### 4.17 Mouse-look snapping
Two causes: unbounded single-event deltas, and no smoothing. Added
`MAX_LOOK_DELTA = 140` to discard the giant delta a pointer-lock re-acquire emits, and
eased `Player.yaw/pitch` toward `lookYaw/lookPitch` at `LOOK_SMOOTH = 32`. **Side effect
that broke my own test:** assigning `Player.yaw` directly is eased away within a frame, so
a test that faced the wrong way scored 2 kills of 16. `setLook(yaw, pitch)` was added to
`HiCGame` for exactly this. **Never assign `Player.yaw`.**

### 4.18 The anchor skirt could not be relaxed
My first `sheer` mask flagged every cell the anchor stamp touched, including its wide
tapered rim, so 6 two-block steps survived inside the protected region. Fixed by giving
anchors a hard edge (`taper = 0`) so the mask covers only the tower footprint. A faded rim
on a 26-block tower leaves 2-block steps around its base by construction.

### 4.19 Toolchain and shell friction
- PowerShell here-strings break on embedded quotes — a commit message was parsed as
  pathspecs. Use `git commit -F <file>`.
- `gh` is not on PATH; it is at `C:\Program Files\GitHub CLI\gh.exe`.
- git had no identity; `user.name`/`user.email` were set **repo-locally only**.

---

## 5. Measured facts about the data

Do not re-derive these; they took real time and several are counter-intuitive.

| fact | value |
|---|---|
| `ENCFF148QCR` cell line | **HCT116** — *not* GM12878 |
| `ENCFF148QCR` size | 69,272,539,462 bytes (~69 GB); header read in ~2 s |
| `ENCFF148QCR` norms available | VC_SQRT, VC, NONE, RU — **no SCALE/KR** |
| `ENCFF148QCR` depth at 25 kb | ~29 contacts/pixel |
| tuna QC map depth at 25 kb | **0.01 contacts/pixel** |
| tuna QC map depth at 500 kb | **0.27** — median non-empty pixel is a single read |
| default region | chr8:127 Mb, 25 kb bins, 192 bins = 4.8 Mb |
| that region yields | 12 loops / 7 boundaries (19 loops / 15 boundaries over 127–133 Mb) |
| anchor reuse observed | 127.2 and 129.7 Mb — real CTCF anchor reuse, not an artefact |
| diagonal O/E | exactly **1.000 by construction** (`expected[0]` is the diagonal's own mean, 1003.6) |
| distance decay | monotonic, 1003 → 0.78 |
| synthetic ground truth | 9 planted loops, 9 called, 9 recovered, 0 false positives |

The 100× depth gap between the two maps is what made the gate thresholds
(`MIN_BAND_MEAN = 3`, `MIN_BAND_FILL = 0.5`) obvious rather than arbitrary. The user's
instinct that the tuna map "doesn't show loops well" was correct, and it is unusable for
loop calling **at any resolution** — coarsening trades pixels for reads without gaining
enough.

---

## 6. Complete constant reference

Verified against `index.html` on 2026-08-05.

### Data and analysis
```
HIC_PROXY      https://pjrwcsbzsabikiezwter.supabase.co/functions/v1/hic-proxy
VOLTRON_HOST   https://s.3dg.io
MIN_BAND_MEAN  3       contacts per pixel within 20 bins of the diagonal
MIN_BAND_FILL  0.5     fraction of those pixels that are non-empty
callLoops      p=2  w=5  minEnr=2.0  minOE=2.0  minRaw=25  maxLoops=64
SUGGESTED      ENCFF148QCR  chr8  127 Mb  25 kb
```
`resolveSource`: `https` URL → direct; `ENCFF######` → proxy → ENCODE JSON API →
`cloud_metadata` S3 URL; absolute path → `VOLTRON_HOST + path`. The proxy exists because
ENCODE's WAF blocks browser cross-origin requests. `loadRegion` also fetches `NONE`
separately when `norm !== 'NONE'`, because raw counts are needed for `minRaw`.

### Terrain
```
WORLD_BINS     192     × BIN_SCALE = 768 blocks square
BIN_SCALE      4       blocks per matrix bin
MAXH           34      tallest terrain column
HEIGHT_GAMMA   2.4
RIDGE_H        1       TAD boundary ridge: a curb to step over, not a wall
CHUNK_BLOCKS   64      blocks per chunk mesh
SMOOTH_KERNEL  [[1,2,1],[2,4,2],[1,2,1]]
```
`buildHeight`: `h = 2 + round(pow(t, HEIGHT_GAMMA) * (MAXH - 2))`.
`field(i,j)`: `'obs'` → `log10(obs+1)/log10(max+1)`; otherwise
`t = clamp((log2(max(oe, 0.02)) + 3) / 6, 0, 1)`.

### Movement
```
EYE 1.62   STEP_UP 0.6   GRAVITY 30   JUMP 8.6   PLAYER_R 0.34
SPEED_WALK 4.3   SPEED_SPRINT 5.9   SPEED_FLY 22   SPEED_FLY_SPRINT 38
GROUND_GRIP 16   AIR_GRIP 2.2
LOOK_SENS 0.0022   MAX_LOOK_DELTA 140   LOOK_SMOOTH 32
FOV_BASE 74   FOV_SPRINT 81   SPRINT_TAP_MS 320
```
`JUMP 8.6` against `GRAVITY 30` clears exactly one block — the README promises this and
Explorer mode depends on it.

### Items
```
RARITY      common 1.00/w100 · uncommon 1.45/w52 · rare 2.05/w24 · epic 2.90/w9 · legendary 4.20/w3
SWORD_BASES wood 4/1.6 · stone 5/1.6 · iron 6/1.6 · gold 5/2.1 · diamond 7/1.7
            cohesin 9/1.9 · ctcf 12/1.5        (cohesin & ctcf are summit-chest only)
OVERWORLD   wood/c34 stone/c26 stone/u14 iron/c14 iron/u9 gold/u3      → 6.4–15.3 DPS
LOOP        iron/r22 gold/r16 diamond/r16 diamond/e12 cohesin/e8 cohesin/l4 ctcf/l3
                                                                      → 19.7–75.6 DPS
POTION_HEAL 8
```

### Mobs
```
MOB_DEF.ghost   hp 20  speed 2.15  dmg 4  reach 2.1  cool 1.1
MOB_NOTICE 14   MOB_FORGET 24   MOB_MAX_DROP 1.1   MOB_MAX_RISE 1.1   MOB_LEASH 26
GHOST_FLOAT 0.95
```
`ghostMesh()`: open-ended shroud cylinder (0.26, 0.46, 1.0, 14) + hemisphere shoulder cap
+ head sphere (0.245) + a 0.42 face plane at z 0.235 with `renderOrder = 2` + an additive
core + 3 wisps + 2 sleeves.

### Arena
```
ARENA_S 224   ARENA_BASE 3   ARENA_TOP 34   ARENA_JUNCTION_H 6   CHEST_STEP 1   RJ 84
ARENA_PATHS
  left  · Harder · bulge -52 · 16 ghosts · hpMul 1.5 · rewards 2   (480 effective HP)
  right · Easier · bulge  96 ·  6 ghosts · hpMul 0.8 · rewards 1   ( 96 effective HP)
REEL_CARD_W 104   REEL_WIN_INDEX 34   REEL_LEN 42
  4.6 s cubic-bezier, reveal at 4800 ms
```
Build order: paths → junction (15) → summit (17) → plinth (5.5 at `ARENA_TOP + 1`) →
relax → anchors (`taper = 0`, masked sheer) → relax again.

### Saves
```
STORE_KEY  loopcraft.worlds.v1
record     {id,name,source,url,genome,chr,start,binsize,bins,norm,created,lastPlayed,
            won[],lost[],loopsTotal,inv[6],sel,taken[],dropped[],hp,at{x,z}}
loopKey    `${m.posOf(L.i)}-${m.posOf(L.j)}`     genomic coords, NOT bin indices
```
A record stores only the source string, region and progress — the map is rebuilt from the
file on load, so saves stay ~500 bytes and never go stale. Keying loops on genomic
coordinates means progress survives a change to the caller or the bin grid.
`saveActiveWorld()` fires on loop state change, pickup, drink, drop, pause,
`backToLoader` and `beforeunload`.

### Beacon states
```
new  pillar 0x8ff6ff  core 0xffffff  beam 0x5fe3f5   css 95,227,245
won  pillar 0x74f59a  core 0xe8fff0  beam 0x2fd469   css 116,245,154
lost pillar 0xff8f86  core 0xfff0ee  beam 0xe0402c   css 255,143,134
```
Per-loop material sets are stored on `beaconSpots` so `setLoopState` can repaint a single
loop. `won` is terminal — a green loop cannot be replayed; `lost` stays playable.

---

## 7. `window.HiCGame` — the whole public surface

This object exists for testing and for mini-games. It is the only supported way to drive
the game from outside.

**Read-only getters:** `matrix`, `loops`, `player`, `arena`, `realm`, `mobs`,
`groundItems`, `inventory`, `worlds`, `groundTruth` (demo only), `world`, `MiniGames`,
`balance`.

**Actions:** `swing()`, `drinkPotion()`, `enterArena()`, `leaveArena()`, `openChest()`,
`setLoopState()`, `setLook(yaw, pitch)`, `teleportToLoop()`, `refreshHUD()`,
`saveActiveWorld()`, `useDemo()`, `registerMiniGame(id, def)`, `listMiniGames()`,
`rollFromPool()`, `makeSword()`, plus `LOOP_POOL`, `OVERWORLD_POOL`, `RARITY`.

Three of these are load-bearing for testing:

- **`setLook(yaw, pitch)`** — the only way to aim. See §4.17.
- **`refreshHUD()`** — forces one pass of loop proximity, readout, minimap and markers.
  Needed because `requestAnimationFrame` pauses when the pane is not compositing.
- **`useDemo()`** (or `?demo=1`) — the synthetic genome with **planted loops**, the only
  dataset with ground truth. Score the caller against it after touching analysis.

`loopContext(loop)` is what a mini-game receives: both anchors with genomic start/end,
span, `oe`, `raw`, `enrichment`, all four backgrounds, plus `matrix`, `world`, `player`.
The arena registers through `registerMiniGame` and listens for `hicgame:loopenter` rather
than being special-cased, so the hand-off path a new mini-game would use is the one that
is already exercised.

---

## 8. Verification playbook

There is no test runner. Verification means driving the live page and reading state back
out of `HiCGame`, plus static checks on the file.

### The detached-poll pattern
Browser tool calls time out around 30 s and a world build takes seconds, so kick off an
async IIFE that stashes results on a global, then poll it in a later call.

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

### Traps that have each wasted time
- **`requestAnimationFrame` pauses** when the browser pane is not compositing. The frame
  loop stops, so HUD text, minimap, loop proximity and mob AI never update. Call
  `refreshHUD()` to force one pass.
- **Death freezes the simulation** (`running = false`). Everything read after that point
  is stale. Keep a tester alive with `p.hp = 20; p.dead = false; p.invuln = 99;` **each
  iteration**, not once.
- **Assigning `Player.yaw` does nothing lasting.** Use `setLook()`.
- **The first click is consumed** acquiring pointer lock, so a synthetic `mousedown` will
  not swing or drink.
- **The preview pane can serve a stale snapshot**, occasionally one edit behind. Force a
  reload and confirm a symbol you just added exists before concluding anything.
- **Console errors persist across loads** in the pane's buffer. Check timestamps.

### Static checks after any bulk edit
```bash
# element IDs the JS reaches for vs IDs the HTML defines — must be empty
grep -oE "\\\$\('[A-Za-z0-9_-]+'\)" index.html | grep -oE "'[A-Za-z0-9_-]+'" | tr -d "'" | sort -u > /tmp/ref
grep -oE 'id="[A-Za-z0-9_-]+"' index.html | sed 's/id="//; s/"//' | sort -u > /tmp/def
comm -23 /tmp/ref /tmp/def

# brace balance inside the module
awk '/<script type="module">/{f=1;next} /<\/script>/{f=0} f' index.html > /tmp/mod.js
echo $(( $(tr -cd '{' < /tmp/mod.js | wc -c) - $(tr -cd '}' < /tmp/mod.js | wc -c) ))
```
Also diff top-level declarations before and after — that is what would have caught §4.12
immediately.

---

## 9. Open items

### 9.1 Diagonal enrichment — awaiting a decision *(the live one)*
The user observed that the diagonal "should be more enriched" and explicitly said **"don't
modify it yet"**. The explanation: O/E divides each pixel by the mean of its own distance
band, and `expected[0]` *is* the diagonal's own mean (1003.6). So the diagonal's O/E is
exactly 1.000 by arithmetic — the flatness is not a bug, it is what the definition
requires. Near-diagonal bins are similarly flattened because their band means are also
dominated by the very contacts being displayed.

Four options were offered. My recommendation: **blend O/E toward observed for small `d`**,
with the blend width tied to bin size, so the first few bands keep some of their raw
magnitude while distant structure stays distance-normalised. Nothing has been changed.
Any fix must preserve the `N` toggle's lesson, since collapsing to a diagonal ridge is
exactly what pressing `N` is meant to demonstrate.

### 9.2 Loop state is per-region
Loading a different region of the same file rebuilds the loop list. Progress is keyed on
genomic coordinates so it survives a caller change, but there is no cross-region index.
Flagged to the user; not requested.

### 9.3 Saves are not portable
`localStorage` is per-origin, so worlds do not move between the `file://` copy and the
published site. An export/import of the ~500-byte records would be cheap. Mentioned, not
requested.

### 9.4 Nobody has confirmed how it looks
Every verification in this project was programmatic. The one visual confirmation was the
user's screenshot of the causeway step. Geometry, data, physics, loot and menus are
verified by measurement; the *look* is not.

### 9.5 The public endpoints
`HIC_PROXY` (Supabase) and `VOLTRON_HOST` (`s.3dg.io`) are hardcoded and now in a public
repo. Both were already public in hicstat's own JavaScript, so this is not a new exposure
— but the proxy accepts an arbitrary `?url=` and the file host serves `/mnt/...` with
`Access-Control-Allow-Origin: *`. An origin allowlist, a rate limit and a path restriction
are all worth having before widening either.

---

## 10. Things not to undo

Each of these looks like something to clean up, and each is load-bearing.

- **The single file.** No node, no python, no bundler. Relative module imports do not
  resolve from `file://`.
- **`quad()`'s 17 bare number parameters.** Arrays cost 5.3 s of build time (§4.5).
- **Per-block bilinear terrain.** One quad per bin makes bin boundaries into cliffs.
- **`HEIGHT_GAMMA` with linear colour.** Read colour for the number, height for where to
  look. The two are deliberately not the same mapping.
- **The depth gate.** If loop lists come back empty, check `matrix.quality` before
  touching thresholds. A 0.27 contacts/pixel map produces confident nonsense.
- **The loot-balance assertion at boot.** DPS is damage × speed; the ordering is not
  eyeballable (§4.7).
- **The arena relax ordering**, and `taper = 0` on the anchors (§4.16, §4.18).
- **Quad winding**, and **`PLAYER_R` > `camera.near`** — the two separate causes of
  "seeing through blocks" (§4.1, §4.8).
- **`setLook` instead of `Player.yaw`** (§4.17).
- **Mini-games registering through `registerMiniGame`** rather than being special-cased,
  so the extension path stays exercised.

---

## 11. Repo and publishing facts

- Repo: <https://github.com/whyonathan-code/loopcraft> — public, `main`, site served from
  the repository root. Account `whyonathan-code` is on the free plan, so Pages requires a
  public repo.
- Pushing to `main` rebuilds Pages. **There is no workflow file**; Pages was enabled
  through the REST API.
- `git` is on PATH. **`gh` is not** — `C:\Program Files\GitHub CLI\gh.exe`.
- Commit messages: use `git commit -F <file>`; PowerShell here-strings break on embedded
  quotes.
- Tracked files: `index.html`, `README.md`, `CLAUDE.md`, `HANDOFF.md`,
  `Loopcraft-summary.pdf`. `.gitignore` holds `.claude/`.
- Live checks that passed: published page 200 at ~181 KB with the title block present;
  `raw.githubusercontent.com` serving `CLAUDE.md`; CORS to the data hosts working from the
  published origin, so the game loads real `.hic` data from the live site and not only
  from disk.

---

## 12. Suggested first moves in a new session

1. **Open the page and look at it.** §9.4 is the one gap in the record.
2. **Resolve §9.1** — it is the only request the user left explicitly pending.
3. If touching analysis, run `HiCGame.useDemo()` and score the caller against
   `HiCGame.groundTruth` before and after.
4. If touching loot, read `HiCGame.balance` and keep the boot assertion passing.
5. After any bulk edit, run the §8 static checks and diff top-level declarations.
