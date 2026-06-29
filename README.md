# SanDisk Optimus — Tetris (Marketing Prototype)

A quick, high-difficulty Tetris mini-game built as a marketing campaign for the launch of the
**SanDisk Optimus** SSD lineup. The hook ties gameplay to the product: the board fills up fast and
you "run out of space" — then the call-to-action pitches more storage.

> **Status:** barebones, client-facing **prototype**. No image assets — all graphics are plain
> HTML/CSS blocks and system fonts. Everything lives in a single `index.html` (native JS, zero
> dependencies, no build step).

---

## Concept / flow

1. **Intro** — "Need high speed, high capacity storage?" with a floating **tap to begin** prompt.
2. **Countdown** — a 5-second "get ready to game!" countdown.
3. **Interactive tutorial** — the player performs each control once to learn it (see Controls).
4. **Game** — a deliberately short, escalating round (target ≈ 20s; skilled players can last longer).
5. **Game over** — large **GAME OVER**, your survival time, and the CTA:
   *"Need space for more? SanDisk Optimus, available at: [Shop SanDisk Optimus]"* plus **try again**.

---

## How to run

It's a single static file — no server or build required.

- **Easiest:** double-click `index.html` to open it in a browser.
- **Recommended (avoids any file:// quirks), from this folder:**
  ```bash
  python -m http.server 8000
  # then open http://localhost:8000
  ```
- **Mobile testing:** open the served URL on a phone (same network), or use your browser's device
  toolbar (Chrome/Edge DevTools → toggle device toolbar) and set a portrait phone profile.

---

## Controls

### Mobile (shown in the tutorial)
| Gesture | Action |
| --- | --- |
| **Tap** | Rotate the piece |
| **Swipe left / right** | Move the piece (drag to nudge column-by-column) |
| **Hold** (press & hold) | Soft drop — fall faster while held |
| **Swipe down** | Hard drop — drop & lock instantly |
| **Swipe up** | Reserve / hold the current piece |

Swiping **anywhere** on the game screen controls the piece.

### PC / keyboard (works everywhere; not shown in the tutorial)
| Key | Action |
| --- | --- |
| **← / →** | Move |
| **↑** | Rotate |
| **↓** | Step down one row |
| **Space** | Hard drop |
| **Shift** | Reserve / hold |
| **Enter** (game-over screen) | Try again |

---

## Game mechanics

- **Board:** standard 20 rows × 10 columns. Reserve preview (top-left), Next-piece preview
  (top-right), and a 5-slot **penalty meter** along the left edge of the board.
- **Piece randomizer:** 7-bag (every 7 pieces contains each tetromino once) so short rounds feel fair.
- **Grace period (pieces 1–5):** pieces fall at 1 row/second and there is **no penalty**.
- **Difficulty ramp (pieces 6–15):** each new piece makes both the **fall speed** and the
  **penalty fill rate** 10% faster than the previous piece (compounding ×0.9 per piece). After
  piece 15 the pace holds at its fastest.
- **Penalty system:** once the grace period ends, every second you go **without clearing a line**
  adds one gray block to the penalty meter. Clearing any line resets that timer. When the meter
  fills (5 blocks) it **dumps 5 gray garbage rows** onto the bottom of the board — each with a
  single random gap — pushing your stack upward, then the **meter resets and immediately starts
  filling again** (relentless pressure). Filling a row's gap clears it like any other line.
- **Danger warning:** when a block reaches the top 5 rows, the board border **blinks red**.
- **Game over:** when a piece can no longer fit (stacked out, or pushed past the top by garbage).
  Your survival time is shown, then the CTA and a **try again** button (which restarts at the
  countdown).
- **Ghost piece:** a faint outline shows where the current piece will land (aids the fast pace;
  can be disabled — see Customization).

---

## Responsive behavior

- **Portrait (phones):** the game fills the active screen.
- **Landscape / desktop:** the game renders as a centered **9:16** portrait frame, letterboxed
  with black bars.
- Cell size is computed in JS to fit the board + header + penalty strip with no scrolling at any
  size, and recalculated on resize / orientation change. Uses `dvh`/`svh` units and
  `safe-area-inset` padding so iOS Safari's dynamic toolbar and notches don't clip the board.
- Mobile hygiene: pinch-zoom, double-tap-zoom, text selection, pull-to-refresh and scroll-bounce
  are all suppressed so gestures only ever drive the game.

---

## Tech notes

- **Single file:** `index.html` contains the HTML, a `<style>` block, and a `<script>` block.
- **No dependencies, no build, no network calls** (the only external link is the CTA button).
- Architecture inside the script: a small **state machine**
  (`INTRO → COUNTDOWN → TUTORIAL → PLAYING → GAME_OVER`), a single `requestAnimationFrame` game
  loop with time-delta gating for gravity and penalties, a DOM/CSS-grid renderer that only rewrites
  cells whose class changed, and one input layer feeding shared action functions from both touch
  and keyboard.

---

## Customization

All knobs are constants near the top of the `<script>` in `index.html`:

| Constant | Purpose |
| --- | --- |
| `CTA_URL` | Where the "Shop SanDisk Optimus" button links (currently `https://www.sandisk.com`). |
| `BASE_GRAVITY_MS` / `BASE_PENALTY_MS` | Starting fall speed / penalty fill rate (ms). |
| `GRACE_PIECES` | Number of easy starter pieces (no penalty). |
| `RAMP_PIECES` / `RAMP_FACTOR` | Length and steepness of the difficulty ramp. |
| `PENALTY_MAX` | Penalty blocks before a garbage dump (and rows dumped). |
| `SOFT_DROP_INTERVAL_MS` | Soft-drop fall speed. |
| `DANGER_ROWS` | How many top rows remaining triggers the red glow. |
| `SHOW_GHOST` | Toggle the landing-preview ghost piece. |
| `TAP_MAX_MS` / `HOLD_MS` / `SWIPE_MIN_DIST` / `TAP_MOVE_TOL` | Gesture sensitivity. |

The CTA copy, intro text, and colors (SanDisk red `--red`) are easy to edit in the HTML/CSS.

> **Tuning note:** the penalty currently only *resets its timer* on a line clear (it doesn't reduce
> the meter), per the chosen "relentless" design. If playtests feel too harsh, decrementing the
> meter on each clear is a one-line change in `lock()`.

---

## Known limitations / next steps (post-prototype)

- No real art, branding assets, sound, or animations beyond CSS — placeholder visuals only.
- No scoring/leaderboard, analytics, or share mechanics.
- "SanDisk Optimus" product name and the CTA URL are placeholders pending final campaign assets.
- Rotation uses a simple wall-kick list (not full SRS); fine for a fast casual round.
- Difficulty values are first-pass and meant to be tuned against the ~20-second target on real
  devices.
