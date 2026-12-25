# Cotangent v2.1 — Complete Game & Technical Guide
**By Thomas Kisiel**

**Cotangent** is a deterministic, perfect-information 2-player strategy game ("medieval billiards crossed with Chess") built as a single, zero-dependency `index.html` file styled after late-90s *RuneScape Classic* / *DeviousMUD*.

### Changelog
* **v2.1:** Removed Classic Mode and unified the game onto a single streamlined ruleset where **Bank-Shot Shatter** and all four selectable 180°-symmetric **Dungeon Arenas** (**The Sanctum**, **The Courtyard**, **The Gauntlet**, and **Rune Forge**) are always active across **2P Local PvP** and **1P vs. Bot**. Rebalanced `BotEngine.evaluate()` reserve Pillar valuation from `56` to `32` (`RESERVE_PILLAR_VAL = 32`) so shattering active enemy Pillars and building central/flank structures both produce positive tempo swings while keeping evaluation strictly zero-sum. Fixed Pie Rule AI horizon bias in `BotEngine.shouldSwapPieRuleAsync()` by searching to Depth 3 (`420ms` budget) and averaging completed Depth 2 and Depth 3 scores `(ds[2] + ds[3]) / 2` to cancel last-move tempo skew. Hardened the Zobrist Transposition Table to exact GHI-safety using an ancestor-propagated `pathHasRepeat` flag and ply/depth guard (`!pathHasRepeat && (ply < 2 || depth < 3)`). Enabled unconditional threefold-repetition tracking on `place` moves inside `BotEngine.evalChild()`. Fixed a CSS cascade override so locked blue Shatter direction buttons (`.rs-btn.btn-blue.is-active`) display the pressed bevel state cleanly. Trimmed dead CSS variables/classes, unused arena metadata, and repetitive modal event bindings.
* **v2.0:** Added Bank-Shot Shatter ("Runic Resonance") with bright blue trajectory previews (`#38b6ff`), pulsing blue fracture target rings, blue `Shatter!` confirmation buttons, and mid-flight shatter sparks/popups. Added four 180°-symmetric selectable Dungeon Arenas including deterministic 4-character seeded Rune Forge maps validated via `hasOpenPaths()`. Added a pre-match **Allow Undo** toggle (`Off (Strict)` default / `On`) backed by full-state immutable snapshots. Removed `AudioFX` and Web Audio code. Upgraded `BotEngine` with lazy Open-Path verification, a 65,536-slot Zobrist Transposition Table, and Grandmaster iterative deepening up to Depth 4/5.
* **v1.8:** Fixed a compounding `requestAnimationFrame` loop leak in `App.frame(t)`; fixed a buzzer-abort bug in `BotEngine.runAlphaBetaAsync()`; added `GameEngine.hasAnyLegalMove(state)` and Stalemate Draw handling (`state.drawReason`); extracted shared `canSlidePillar()` helper.
* **v1.7:** Upgraded the Open Path Rule to the **Mirror-Aware Open Path Rule** (196-state directional BFS in `hasOpenPaths`); added 2-bit per-tile sealed placement cues (padlock and single-angle corner badge); unified the codebase onto a flat `Int8Array(49)` board.
* **v1.6:** Replaced the Back-Rank Limit with the initial Open Path Rule; made the root anti-shuffle penalty monotonic; added dynamic `devicePixelRatio` syncing.
* **v1.5:** Added `ResizeObserver` canvas fitting, compact short-viewport layout, async time-sliced iterative deepening (~14ms slices), full-tree Threefold Repetition tracking, and incremental DOM chronicle appends.
* **v1.4:** Closed the zero-displacement pass-move loophole; made AI search Threefold-Repetition draw-aware; cached Amulet shots per turn.
* **v1.3:** Added **"By Thomas Kisiel"** credit in the header; standardized **Red vs. Blue** naming.
* **v1.2:** Made `BotEngine.evaluate()` strictly zero-sum; added Threefold Repetition Draw detection; clipped shrine flames inside the 7×7 grid; added `prefers-reduced-motion` support.
* **v1.1:** Added blazing retro pixel fire, rising embers, and synced HUD/frame glow to the active player's Shrine.

---

## 1. How to Play & Official Rules

### The Board (7×7 Grid)
Coordinates use classic chess-style notation (`A–G` left-to-right, `7–1` top-to-bottom):
* **Blue Shrine (`D7`, row `0`, col `3`):** Player 2's Shrine. **Red (P1)** wins by shooting the Cursed Amulet here.
* **Red Shrine (`D1`, row `6`, col `3`):** Player 1's Shrine. **Blue (P2)** wins by shooting the Cursed Amulet here.
* **Neutral Monoliths (`D6` and `D2`, plus arena-specific Monoliths):** Impassable stone barriers that block direct shots and shape bank-shot geometry.
* **The Cursed Amulet:** Starts at the exact center (`D4`, row `3`, col `3`).

### Pieces
* Each player has a reserve of **4 Angled Runestone Pillars** in their color (**Red** or **Blue**).
* Each Pillar is carved with one of two diagonal mirror orientations: **Slash (`/`)** or **Backslash (`\`)**.

### Turn Structure
Players alternate turns starting with **Red (Player 1)**. On your turn, your Shrine blazes with runic fire, and you perform **exactly one** action:
1. **Place a Pillar** *(if you have reserve Pillars remaining)*: Carve a `/` or `\` Pillar on any open empty tile (not a Shrine, Monolith, the Amulet's tile, or an orientation that violates the Mirror-Aware Open Path Rule).
2. **Shift an Existing Pillar** *(if you have at least 1 Pillar on the board)*:
   * **Rotate** one of your Pillars in place (`/` ↔ `\`) if doing so preserves open paths, **OR**
   * **Slide** one of your Pillars 1 space orthogonally (`N`, `S`, `E`, `W`) onto an open empty tile while keeping its orientation and preserving open paths.
3. **Strike the Amulet:** Fire the Amulet orthogonally (`N`, `S`, `E`, `W`). A strike must move the Amulet to a different tile or enter a Shrine—you cannot fire directly into an adjacent wall/Monolith or make a zero-movement recoil/loop shot.

### Bank-Shot Shatter & Dungeon Arenas
Every match (both **2P Local PvP** and **1P vs. Bot**) uses the unified Cotangent ruleset featuring **Bank-Shot Shatter** and four selectable 180°-symmetric **Dungeon Arenas**:
* **Bank-Shot Shatter ("Runic Resonance"):** Whenever a valid, non-scoring Strike deflects off **2 or more Pillars** (`hits >= 2`) and the **final Pillar** struck belongs to the opponent, that Pillar shatters and returns to the opponent's reserve. Because removing a Pillar only increases board connectivity, shattering can never violate the Mirror-Aware Open Path Rule.
* **Blue Shatter Preview:** When aiming a Strike that will trigger Bank-Shot Shatter, the directional hint highlights blue, the **trajectory line turns bright blue (`#38b6ff`)**, a pulsing blue fracture ring highlights the exact enemy Pillar that will shatter, and the confirm button displays **Shatter!**.
* **Dungeon Arenas:**
  * **The Sanctum (`sanctum`):** Standard Monoliths at `D6`, `D2`.
  * **The Courtyard (`courtyard`):** `D6`, `D2`, plus mid-board flank Monoliths at `B4`, `F4`.
  * **The Gauntlet (`gauntlet`):** `D6`, `D2`, plus 180°-symmetric diagonal Monoliths at `B5`, `F3`.
  * **Rune Forge (`forge`):** Deterministic 4-character alphanumeric seed (e.g., `K7M2`) that places 1–2 extra 180°-symmetric Monolith pairs while keeping Shrines, direct Shrine gates (`C7`/`E7`/`C1`/`E1`), the Amulet start (`D4`), and all 4 initial Amulet strike lanes open, verified via `hasOpenPaths()`.

### Pre-Match Undo Toggle
In the **Mode** menu, toggle **Allow Undo** to **Off (Strict)** *(default)* or **On** before starting any match:
* **Off (Strict):** Hides the Undo button completely for strict competitive play.
* **On:** Displays the **Undo** button in the top header (and in the Victory/Draw modal). In 2P Local PvP, Undo steps back 1 turn or Pie Rule decision; in 1P vs. Bot, Undo steps back cleanly to the human player's most recent decision point, restoring board state, reserves, repetition counters, and chronicle history.

### The Mirror-Aware Open Path Rule
* You may **never** place, rotate, or slide a Pillar if doing so leaves **no legal billiard path** (traveling freely through empty tiles and deflecting 90° off existing Pillars) between the **Cursed Amulet** and either **Shrine** (`D7` or `D1`).
* **Visual Cues:**
  * Empty tiles where **both** `/` and `\` would seal a path are greyed out with diagonal hatching and a corner padlock icon.
  * Empty tiles where **only one** angle keeps a path open show that legal angle (`/` or `\`) in the top-right corner; tapping the tile disables the sealed angle button in the action bar.
  * Selecting a Pillar disables `Rotate` (`Rotate Sealed`) if flipping would seal a path, and only legal slide destinations glow cyan.

### Deflection Physics, Recoil, Scoring & Draws
* The Amulet slides tile-by-tile until hitting a board edge or Monolith (stopping on the last valid empty tile before the obstacle).
* Entering an angled Pillar deflects the Amulet **90°** (`/` maps `N→E, S→W, E→N, W→S`; `\` maps `N→W, S→E, E→S, W→N`).
* **No Resting on Pillars & No Pass Moves:** The Amulet never rests on a Pillar; deflecting straight into a barrier recoils to the last empty tile passed through. Non-scoring shots that recoil or loop back to the starting tile are illegal.
* **Scoring:** Entering a Shrine ends the match immediately (self-goals are legal and lose immediately; trajectory preview turns red to warn you; winning trajectories turn green).
* **Draws:** Repeating the exact same board state, Amulet position, and active turn 3 times (**Threefold Repetition**) or leaving the active player with zero legal moves (**Stalemate**) ends the match in a Draw.

### The Pie Rule (50/50 Fairness Balance)
After **Turn 1** (Red's opening move), before Blue acts on Turn 2, a bottom **Pie Rule** dock lets Player 2 either **Swap Sides** (inheriting Red's opening) or **Play On** as Blue. In 1P vs. Bot mode, the Bot evaluates Turn 1 across both Depth 2 and Depth 3 horizons to cancel last-move tempo bias before deciding whether to swap.

---

## 2. Single-File Architecture & UI Layout

The entire game lives in a single zero-dependency HTML file (`Cotangent_v2.1___Single-File_HTML_Game.html`) with no external scripts, stylesheets, images, fonts, or audio assets, running identically offline via `file://` or hosted on GitHub Pages.

### Responsive Layout (`100dvh`)
1. **Header Bar (`#header`):** Displays `COTANGENT v2.1`, **By Thomas Kisiel**, active arena/mode tag (`#mode-tag`), glowing active-player HUD with Pillar reserve pips, turn badge, and `Undo` *(when enabled)* / `Mode` / `New` / `?` controls.
2. **Board Stage (`#stage`):** HiDPI `<canvas>` dynamically sized via `ResizeObserver` (`fitCanvasToStage()`), with automatic redraw on zoom/DPI changes and compact short-viewport breakpoints (`@media (max-height: 560px)` and `@media (max-width: 400px)`).
3. **Context-Sensitive Action Bar (`#action-bar`):** Fixed-height tap controls showing placement angles, rotate/slide prompts, or directional strike previews (`Fire!`, `Shatter!`, `WIN!`, `Self-Goal!`).
4. **Parchment RPG Chat Log (`#chat-wrap`):** Incremental `DocumentFragment`-driven match chronicle logging placements, shifts, deflections, shatters, Pie Rule decisions, and end states.

---

## 3. Code Modules & Important Functions

The JavaScript is encapsulated in a strict-mode IIFE with six modular components sharing a single flat `Int8Array(49)` board representation:

### 1. `CONSTANTS`, Arenas & Pure Helpers
* Defines grid dimensions (`SIZE = 7`, `CELLS = 49`, `STATES = 196`), cell encodings (`0–7`), direction vectors, deflection lookup tables, and `CONSTANTS.ARENAS` (`sanctum`, `courtyard`, `gauntlet`, `forge`).
* **`hasOpenPaths(board, ar, ac)`**: Zero-allocation 196-state directional BFS using reusable `Uint8Array(196)` buffers to enforce the Mirror-Aware Open Path Rule.
* **`canSlidePillar(board, ar, ac, fromIdx, toIdx)`**: Shared make/unmake slide legality check used by both `GameEngine` and `BotEngine`.
* **`positionKey(board, ar, ac, turn)` & `cloneCounts(posCounts)`**: Fast Threefold Repetition key builder (total Pillars per player is always 4, so board state uniquely encodes reserve counts even after shatters).
* **`normalizeSeed(raw)`, `randomSeed()`, `FORGE_PAIR_POOL`, & `getArenaMonoliths(arenaId, seedStr)`**: FNV-1a + Mulberry32 deterministic PRNG generating validated 180°-symmetric Rune Forge layouts.

### 2. `PhysicsEngine`
* **`trace(board, ar, ac, dirIdx, shooter, path, bounces)`**: Unified deterministic raycaster using a timestamped `Uint32Array(196)` map for O(1) cycle detection. Tracks `hits`, `lastBounceIdx`, `lastBounceOwner`, and `lastBouncePathIdx`, computing `sim.shatterIdx` whenever `!scored && hits >= 2 && lastBounceOwner !== shooter`.
* **`fastSimulate(board, ar, ac, dirIdx, shooter)`**: Zero-allocation wrapper used by legality checks and `BotEngine`.
* **`simulateShot(state, dirIdx)`**: Full-path recording wrapper returning `path`, `landedPos`, `scoredBy`, `hitCount`, `bounces`, `shatterIdx`, and `shatterPathIdx` for UI previews and move application.

### 3. `GameEngine`
* **`createInitialState(config)`**: Initializes the `Int8Array(49)` board, selected `arena`, `arenaSeed`, `allowUndo`, arena Monoliths, reserves, repetition map, and `snapshots`.
* **`captureSnapshot(state)`, `restoreSnapshot(state, snap)`, `canUndo(state)`, & `undo(state)`**: Full immutable snapshot engine supporting strict undo-off mode, single-step PvP undo, and human-turn-aligned Bot mode undo.
* **`wouldSealPathOnPlace(...)`, `canRotatePillar(...)`, `getBlockedPlacementMask(...)`, & `getAdjacentMoves(...)`**: Mirror-Aware Open Path enforcement and per-turn tile mask computation.
* **`isLegalMove(state, move)` & `hasAnyLegalMove(state)`**: Enforces all placement, shift, strike, and stalemate rules.
* **`applyMove(state, move)` & `resolvePieRule(state, swap)`**: Captures snapshots (if `allowUndo`), mutates state, executes Bank-Shot Shatter pillar removal and reserve restoration, evaluates Threefold Repetition and Stalemate Draws, triggers Pie Rule after Turn 1, and records flavor text via `formatMoveText()`.

### 4. `BotEngine`
* **Exact GHI-Safe Zobrist Transposition Table:** 65,536-slot typed-array TT (`ttKeyHi`, `ttKeyLo`, `ttVal`, `ttDepth`, `ttFlag`, `ttGen`) keyed by `computeHash(b, ar, ac, side)`. Generation-bumped per search and guarded by `ttAllowed = !pathHasRepeat && (ply < 2 || depth < 3)` plus `nodeHadRep` so branch-specific repetition paths can neither contaminate nor read path-invalidated TT entries.
* **Lazy Open-Path Verification:** Internal search nodes call `generateMoves(..., lazy = true)` without running upfront BFS, sort by tactical priority (prioritizing winning strikes, then shattering strikes, then positional moves), and check `hasOpenPaths()` lazily inside `evalMove()` right before recursion—dramatically reducing BFS overhead while preserving exact legality and stalemate detection (`legalCount === 0`).
* **`evaluate(b, ar, ac, p1Left, p2Left, sideToMove, perspective)`**: Strictly zero-sum heuristic (`evaluate(..., 1) === -evaluate(..., 2)`) scoring immediate Shrine wins/threats, shatter opportunities (`±75` active / `∓25` latent), Amulet reach, Pillar lane control (`18` dead corners, `44` Shrine flanks, `50` central tiles, `80` Amulet-aligned central tiles), and calibrated reserve Pillars (`RESERVE_PILLAR_VAL = 32` pts).
* **`evalChild(...)` & `evalMove(...)`**: In-place make/unmake search handling shatter restoration (`b[sIdx]` and opponent reserve counts) and unconditional threefold-repetition tracking across every move type (`strike`, `place`, `rotate`, `move`).
* **`runAlphaBetaAsync(...)`, `getBestMoveAsync(...)`, & `shouldSwapPieRuleAsync(...)`**: Time-sliced iterative-deepening Alpha-Beta (~14ms slices) with PV ordering and completed-depth score tracking (`depthScores`):
  * **Novice:** Takes 1-move wins, avoids self-goals, mixes random safe moves (40%) with shallow top-50% moves (60%).
  * **Knight:** Depth 2 (`450ms` budget).
  * **Grandmaster:** Iterative deepening up to Depth 4 during placement or Depth 5 once all Pillars are placed (`550ms` budget).
  * **Pie Rule Evaluation:** Runs up to Depth 3 (`420ms` budget) and averages completed Depth 2 and Depth 3 scores `(ds[2] + ds[3]) / 2` to cancel odd/even horizon tempo bias (`<= 20` swap threshold for Knight/Grandmaster; `<= 16` with 45% roll for Novice).

### 5. `Renderer`
* **`syncBackingStore()`, `setRedrawCallback(cb)`, & `fitCanvasToStage()`**: HiDPI canvas scaler synced via `ResizeObserver`.
* **`drawTrajectory(shot, currentTurn, t)`**: Renders green winning lines, red self-goal warnings, yellow standard glides, and **bright blue (`#38b6ff`) shattering trajectories** paired with a pulsing blue fracture highlight and ring around the targeted enemy Pillar.
* **`drawAmuletDirHints(...)`**: Highlights shattering strike arrows in blue when selecting the Amulet.
* **`render(view, t)`**: Zero-allocation frame renderer supporting mid-flight shattered Pillar removal (`anim.shatteredIdx`), blue crystal shatter bursts, floating `"SHATTER!"` popups, sealed-tile cues, and blazing Shrine flames.

### 6. `App` (Controller)
* Manages UI state, cached per-turn shots/masks, modal controls (`2P Local PvP` / `1P vs. Bot`, Bot difficulty/side, Dungeon Arenas with live Rune Forge seed preview/reroll, and `Allow Undo` toggle), `performUndo()`, delta-time animations, `matchGen`-guarded async Bot scheduling, and incremental chat log rendering.

---

## 4. Publishing to GitHub Pages
1. Rename `Cotangent_v2.1___Single-File_HTML_Game.html` to `index.html` and commit it to the root of your GitHub repository's `main` branch.
2. Open **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, choose **`main` / `/ (root)`**, and click **Save**.
3. Your game will be live at `https://<your-username>.github.io/<repo-name>/` within a minute.