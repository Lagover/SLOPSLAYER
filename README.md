# SLOPSLAYER
SLOPSLAYER video game.

Extract ZIP, run html.

Or play on https://lagover.itch.io/slopslayer

Coded with the free plan of Claude Sonnet 5.5 and Gemini Hydrogen 4.

---

More details to edit:

# Combat Break-In

A single-file, 3D third-person wave-survival action prototype built around one idea:

> **A weapon is a tool that gets broken in, peaks, and wears out. You can feel that happening, but never count it.**

Every weapon has a hidden, per-weapon damage curve over its life. The player never sees a damage or durability number, only one cue per hit: **tighten** (hit harder than the last hit on that side), **loosen** (softer), or **neutral**. Total damage over a weapon's life stays in the normal range; only *when* the damage arrives changes.

This README is for programmers and LLMs picking up the codebase. For the design rationale see `combat-break-in-design.md` (rules and numbers) and `combat-break-in-state-of-play.md` (what was learned, direction).

---

## TL;DR

| | |
|---|---|
| **Entry point** | `index.html` (about 4,150 lines, all HTML + CSS + JS in one file) |
| **Runtime dependency** | `three.min.js` next to `index.html`, loaded with `<script src="three.min.js">`, exposes global `THREE` (aliased as `TH`) |
| **Build step** | None. Open `index.html` over `file://` or any static server |
| **Language** | Plain browser JavaScript, no modules, no bundler, no framework |
| **State** | Global variables (`P`, `E`, `G`, `S`, `CFG`, `BOT`, ...) |
| **Persistence** | `localStorage` for settings and best score only |
| **Tested with** | Chromium (incl. headless with SwiftShader), three.js r149 build |

---

## Running it

```bash
# 1. put three.min.js next to index.html (not bundled; r149-era build works)
npm install three@0.149.0 && cp node_modules/three/build/three.min.js .

# 2. serve or just open
python3 -m http.server 8000     # then open http://localhost:8000/index.html
```

The title screen runs an attract-mode **bot** that plays the game live behind the menu. Press the start/confirm input to play yourself.

### Controls

Everything is rebindable in the in-game **Keybinds** menu, which is the authoritative source (see `// ===== customizable keyboard/mouse & controller bindings`). The on-screen hint panel shows the basics (WASD move, mouse look, Space jump, left click swing, Shift dash). Other actions are: shove/grab (hold), slide (hold dash), throw, switch weapon (1-5 / scroll / D-pad), drop, swap with a ground weapon, raise difficulty at the totem, pause, and an auto-combat toggle. Controller and touch controls exist as well.

---|---|---|
| Move | WASD | Left stick |
| Aim / camera | Mouse | Right stick |
| Swing (hold = charge) | Left click | RB |
| Shove / grab (hold) | Space-bar-adjacent bind in keybinds menu | LT |
| Dash / slide (hold) | Shift | LB |
| Jump | Space | (see keybinds) |
| Throw weapon | Right click | RT |
| Switch weapon | 1-5 / scroll | D-pad L/R |
| Drop / swap with ground | Q / E | X / B |
| Raise difficulty at totem | F | Y |
| Pause | P | Start |
| Toggle auto-combat | T | n/a |

Touch controls and an auto-combat toggle also exist. Check the in-game Keybinds menu for the authoritative bindings.

---

## The core mechanic (what to preserve when changing things)

Implemented in `newWeapon()` (≈ line 512) and the hit resolution near line 725 (`cue = ... "tight" | "loose" | "neutral"`).

- **Hidden state, per weapon.** Two models behind one idea:
  - *Single curve* (thrust weapons, e.g. spear): a sequence of multipliers that rises to a peak and only falls afterwards.
  - *Lean and shear* (sweeping weapons): a hidden `lean` between two sides; each hit pushes it toward the swung side; the hit multiplier depends on pressure against a hidden sweet spot. Pushing past a hidden limit **shears** the weapon: half the remaining hits are lost and banked into the final blow.
  - Sweepers have **archetypes**: *steady* (sweet spot near centre, alternating sides pays) vs *sculptor* (sweet spot on a side, hammering a side pays).
- **The last point of durability is pinned** to a fixed `2 × base` hit (plus any shear bank). It is not part of any curve.
- **Cue is derived only from hidden state:** `sign(multiplier - lastMultiplierOnThisSide)` with a ±0.01 dead zone. Never from final damage, crits or position bonuses.
- **Crits:** tight weapons crit often and modestly, loose weapons rarely and hugely, same expected value, so crits never leak the curve.
- **Pillar to remember:** feedback reports *direction only*. Do not add any UI, sound or visual that reveals magnitude, position on the curve, or remaining durability.

Weapon types (`TYPES`, ≈ line 503): Stick, Sword, Club, Spear, Axe, Daimon Hammer (special). `RACK_POOL` is `TYPES` without sticks and is used for rack restocks and the title-bot loadout.

---

## Code map (`index.html`)

Approximate line numbers; they drift as the file changes, so grep the markers.

| Region | What lives there | How to find it |
|---|---|---|
| Config | `CFG` (all tuning constants), `CMETA` (slider metadata), `CPREF` (persisted keys) | `grep -n "^const CFG"` |
| Menus | Drill-down menu tree for title / pause / game over | `// ===== menu system` |
| World setup | `genRocks`, flow-field (`flow`, `flowFrom`), `support` / `supportInfo` (ground height queries), `pushT` (tile collision) | `grep -n "^function support"` |
| Weapons | `TYPES`, `POOL`, `RACK_POOL`, `newWeapon` | `grep -n "^function newWeapon"` |
| Run flow | `reset(demo)`, `startWave`, `restock`, `spawnE`, `checkBest`, `finishLog` | `grep -n "^function reset"` |
| Hit resolution | Cue computation, hit-stop, knockback, sparks, crit logic | search `cue="neutral"` |
| Skid moves | Multi-beat weapon choreography triggered by skids | `// ===== Skid-triggered special weapon moves` |
| Aerial moves | Overhead / jump-over attacks | `// ===== Overhead` |
| Mob AI | Mob skids, tactical roles, pattern awareness | `// ===== Mob skids`, `// ===== Mob tactical AI` |
| Movement assist | Pickup magnet + enemy standoff braking | `function moveAssist` |
| Player update | `update(dt)`: movement, dash, slide, carry velocity (`P.lv`), grabs, shove, auto-combat, pickups | `grep -n "^function update"` |
| Rendering | Three.js scene, shaders (volumetric fog, shafts, dither), per-frame mesh sync for `E`, `G`, `Pj` | `// ===== rendering` |
| Level editor | In-game 2D blueprint editor (`drawEd`) | `// ===== 2D Blueprint Level Editor` |
| HUD and input | HUD, keybinds, gamepad polling (`pad()`), touch, tutorial hints | `// ===== HUD, overlay, input` onward |
| Title bot | `BOT`, `botTick`, `botSteer`, `botNav`, `botCam` | `// ===== title-screen attract-mode playerbot` |
| Main loop | `loop(t)` at the bottom of the script | `grep -n "^function loop"` |

### Key globals

| Name | Meaning |
|---|---|
| `P` | The player object (position `x,y`, height `h`, velocity `vx,vy,vz`, carry velocity `lv`, `hp`, `inv[5]`, `sel`, dash/skid/slide state, ...). **Recreated by `reset()`.** |
| `E` | Array of enemies (`x,y,h,r,hp,max,...`) |
| `G` | Ground items: weapons (`g.w`), hearts (`g.heart`), rack weapons (`g.rk`) |
| `Pj` | Projectiles (thrown weapons) |
| `S` | Per-run stats (`kills`, `score`, `pads`, `assistM`, `assistB`, ...) |
| `CFG` | Live tuning constants (slider-bound) |
| `BOT` | Title-screen bot state |
| `st` | Game state: `"title"`, `"play"`, `"dead"` |
| `wave`, `D` | Wave number, difficulty-totem level (0-8) |
| `WW`, `WH` | World width / height (default map 2400 x 1600) |

Coordinate system: gameplay is **2D (x, y)** plus a separate height `h`; the Three.js scene maps this to `(x, h, y)` (see mesh placement like `o.position.set(g.x, base, g.y)`).

---

## Game rules at a glance (current prototype)

- **Levels:** ground, 44, 88 high. A jump rises 54 (clears exactly one level). Ramps and bridges connect levels. Launch pads throw you across the map.
- **Inventory:** 5 slots. Weapons are consumed; nothing makes you permanently stronger.
- **Movement:** walking speed 170; dash (2 charges, recharging), slide, skid, hops (a tight hit gives a small upward impulse; a loose hit pulls you down), carry momentum.
- **Movement assist (new):** while carrying momentum toward a wanted pickup, the carry is bent to hit it and braked on arrival; carry heading into an enemy is braked to end inside weapon reach but outside the enemy's contact range. Scale or disable with `CFG.assist` (0 = off). Bots skip it.
- **Supply:** weapons drop from enemies and restock on racks each wave. Hearts drop occasionally. Passive regen refills HP up to 50%.
- **Enemies:** grunt, runner, brute, scaling with wave and difficulty.
- **Pickup beacon:** a dithered golden light shaft marks weapons you have room for. Brightness scales with how empty your inventory is (blazing with none, a faint wisp with one slot left, off when full) and fades linearly to zero over about 5 seconds of walking distance.
- **Auto-combat:** a policy over the same inputs (not a second simulation). With no weapon held, it triggers a shove instead.

---

## Title-screen bot

`botTick` / `botSteer` / `botNav` / `botCam` drive the player through the *same* input path a human uses (`BOT.f`, `BOT.r`, `BOT.swing`, `BOT.slide`, `BOT.shove` feed `inputDir()` and the held-button checks in `update`).

- Starts every run at **wave 15 with five rack weapons** (`reset(true)`).
- Targets nearest reachable enemy, collects hearts and weapons by priority, performs skid moves and dashes.
- **Safety layer:** dashes are path-checked (`botPathClear`, `botClearAngle`, `botDashGo`) so they do not run into walls or off ledges; pinned detection (`pnT`, `escT`) breaks out when it has barely moved with a mob on top of it; **recover mode** kites away from the pack under ~44 HP until passive regen refills to ~50%.
- Because the bot uses real code paths, it doubles as a **headless test harness** (see below).

---

## Headless testing / simulation

The game can be stepped without rendering by calling the same functions the main loop calls:

```js
reset(true); st = "title"; BOT.on = true;
const dt = 1/60;
for (let i = 0; i < 60*120; i++) {
  if (hitstop > 0) hitstop -= dt;
  else { botTick(dt); botNav(dt); update(dt); botCam(dt); }
  // read P, E, G, S, wave here and record metrics
}
```

Run it with Playwright/Puppeteer (Chromium with `--use-gl=swiftshader --enable-unsafe-swiftshader` if no GPU), then `page.evaluate(...)`. Useful pattern: monkey-patch `dash` / `shove` to record events, and read `S`, `wave`, `P.hp` for metrics (deaths, kills, wall-dashes, time spent pinned).

The run log (`LOG`, `finishLog`, `endLog`) records every weapon's life (hits, raw and effective damage, crits, bonks, shears, repeated vs alternated sides, how it ended). Per-target damage is the figure to use for budget analysis; per-swing ratios are dominated by crowd density.

---

## Conventions and gotchas

- **Line endings are mixed (mostly CRLF).** When scripting edits, match exact strings including `\r\n`, or normalise first. Always syntax-check after editing:
  ```bash
  # extract the big <script> block to chk.js, then:
  node --check chk.js
  ```
- **Storage:** the game uses `localStorage` for settings (`slopCfg`) and best score. If you embed it in a sandbox that blocks storage, wrap those calls in try/catch.
- **Do not leak hidden state.** The pillars forbid UI that shows the curve. Any new feedback must fit the filter in the design doc: (1) no hidden-state reveal beyond direction, (2) expected total damage roughly fixed, (3) changes a decision, (4) readable within a second of swinging.
- **Policies, not second simulations.** Auto-aim, auto-combat, stances and the bot all feed events into the one simulation. Keep it that way.
- **Name clashes are silent.** The script is one global scope; redeclaring a `function` silently overwrites the old one (a `const` clash throws). Grep before naming (an earlier change hit `BEACON_G` / `mkBeaconMat`).
- **Shared GPU resources.** Per-frame object cleanup disposes materials unless they are in `SHARED_M`; add any long-lived shared material there. Geometries are not disposed by that path.
- **Per-object shader uniforms on shared materials:** use `mesh.onBeforeRender` to set them (as the pickup beacon does for its fade), do not clone a material per object.
- **Tuning constants are not validated.** Treat numbers in the design docs and `CFG` as starting points.

---

## Extending

Follow the primitives-first approach from `combat-break-in-state-of-play.md`:

1. Ask whether a new thing is a *property* or a *derived behaviour*, and whether it is *physics* or a *policy over physics*.
2. A property should exist only if some interaction reads it.
3. Every extreme (more mobs, new weapon, new tier) should be a change to a number or distribution, not a new rule.
4. Log what you add; keep the sim headless-capable.

Known open questions: does it cure BotW-style weapon hoarding in a loop with scarce weapons? Do naive players feel the consistency? Flat-curve control (all curves = 1): does the fun vanish? Is there a dominant strategy (alternate vs hammer a side)? Hidden state would have to live server-side in a shipped multiplayer build to resist datamining.

---

## File layout

```
index.html                              the game (everything)
three.min.js                            three.js build (not included; add yourself)
combat-break-in-design.md               rules, numbers, pillars, open questions
combat-break-in-state-of-play.md        history, evidence, primitives plan
README.md                               this file
```
