# Input flow

Manual entry is the first input mode and the template every later mode must match: a confirmed legal ply in the game’s move list.

## Setup (before any ply)

From wireframes / decisions:

1. User is **logged in**.
2. Chooses **I’m playing: White or Black** (orients the board for the session).
3. Sets **opponent** as a name and/or friend account when available.
4. Picks **input mode** (Manual first; Voice/Camera later).
5. Visibility defaults to **Private**.
6. Starts recording.

**Assumption:** board orientation follows `owner_color` (Black at the bottom if the user plays Black). Not explicitly stated beyond “open the game from the color the user played” in review—treat setup and review as the same orientation rule unless changed.

## Manual entry loop (decided UX)

1. **Pick the piece** — Only pieces that can move (for the side to move) are highlighted.
2. **See legal squares** — Destinations for that piece; captures marked differently (per slide deck).
3. **Tap the real move** — Match the physical board; this is notation, not “playing against the phone.”
4. **Confirm** — Move is logged, optional sound plays, turn flips.
5. **Undo** — Always available; removes the last confirmed ply (and restores prior side to move).

Helper copy on the wireframe lists destinations in algebraic form (e.g. “Knight: f3, h3, e2”) even though the **physical** board may have no coordinates—the phone may show coordinates; the wooden board need not.

### What manual mode must not do

- No engine suggesting moves during entry.
- No AI opponent.
- No clocks, XP, or leaderboards.
- No move grades until review.

## Special moves

### Castling

- Show dedicated actions **0-0** and **0-0-0** when legally available for the side to move (wireframe).
- Confirm still required (same as normal moves)—**assumption:** castling buttons select the move, Confirm commits; if builders prefer one-tap castling, document the change.
- Store/display convention: UI uses zeros; PGN often uses letter O. Pick a single internal form and map for import/export (**open decision**, see open-questions).

### En passant

- Treated as a normal capture destination on the legal-square set when ep is legal.
- User picks the pawn, taps the ep capture square, confirms.
- Rules library must expose ep targets so the UI does not special-case beyond capture styling.
- **Assumption:** no separate “en passant” button—destination tap is enough.

### Promotion

- When a pawn reaches the last rank, user must choose the promotion piece before confirm finalizes.
- **Not specified in wireframes:** UI for queen/rook/bishop/knight. Builders need a chooser; defaulting silently to queen is risky for OTB accuracy.
- Sound plays only after the full promotion ply is confirmed.

### Ambiguous pieces

- Disambiguation is automatic if the user **selects the piece instance on the board** first (from-square is known), then a destination.
- Legal-square dots are only for the selected piece, so two knights never collide in UX the way SAN ambiguity does.
- If voice/camera later propose SAN only, disambiguation rules become harder—manual’s piece-first model is the reliability baseline.

### Illegal moves

- Cannot confirm a non-legal destination.
- Optional **illegal move** sound when the user tries (toggleable). Exact trigger (tap illegal square vs tap Confirm) is **not specified**—prefer immediate feedback on illegal tap.

### Checkmate / end of game

- Checkmate sound when the confirmed move delivers mate (toggleable).
- How the user sets result (mate, resign, draw, abandon) after the last move is **not fully specified** on wireframes—needs an end-game step before analysis.

## Undo semantics

- Undo last **confirmed** ply only (stack of moves).
- Clears any in-progress selection (selected piece / pending destination).
- If analysis already ran, undo-after-analyze is a later edge case; during live recording analysis should not have run yet (**assumption**).

## Orientation

- Recording and review use the owner’s color at the bottom.
- Works without coordinates on the physical board; phone may still show algebraic helpers.
- **Assumption:** flipping mid-game is not required for v1.

## PGN import

- Alternate `input_mode: import`.
- Must validate legality move-by-move; reject or stop with a clear error on illegal PGN.
- After import, same review/analysis pipeline as recorded games.
- Mapping of PGN headers to opponent name, result, time control should be best-effort; **not fully specified**.

## Later modes write the same ply shape

| Mode | How a ply gets confirmed |
| --- | --- |
| Manual | Piece → square → Confirm |
| Voice | Heard move → (optional confirm) → same ply record |
| Camera | Detected move → (optional confirm) → same ply record |

Voice/camera details live in `camera-and-voice.md`. Manual remains the recovery path when those fail.
