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

1. **Pick the piece type** — Picture buttons for king, queen, rook, bishop, knight, and pawn, in the color of the side to move. Offer only types with at least one legal move.
2. **See the board** — Highlight only the legal destinations for that type. Keep every piece visible so the user can match the real position.
3. **Tap the real move** — If only one piece of that type can reach the square, the move is known. If two or more can, ask which one moved by highlighting them.
4. **Confirm** — Move is logged, optional sound plays, turn passes.
5. **Back and Undo** — Back returns to the piece choice before confirming. Undo removes the last confirmed ply.

**Why:** choosing from at most six pictures is quicker than hunting for a piece on a small board, especially for the opponent’s pieces at the far side.

**Point of view:** the board stays as the user sees the real one from their seat and never flips between turns.

**Piece images:** the Cburnett set on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Chess_klt45.svg) is offered under several licenses, including BSD. Using it under BSD means including its copyright and license notice in the app credits. Check each file’s license page before shipping.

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
- User picks Pawn, taps the ep capture square, confirms.
- Rules library must expose ep targets so the UI does not special-case beyond capture styling.
- **Assumption:** no separate “en passant” button—destination tap is enough.

### Promotion

- When a pawn reaches the last rank, user must choose the promotion piece before confirm finalizes.
- **Not specified in wireframes:** UI for queen/rook/bishop/knight. Builders need a chooser; defaulting silently to queen is risky for OTB accuracy.
- Sound plays only after the full promotion ply is confirmed.

### Ambiguous pieces

- Because the user picks a type, not a specific piece, two knights, rooks, or pawns may reach the same square.
- Then ask which one moved, and have the user tap that piece on the board before Confirm.
- Voice and camera will need the same “which one?” step.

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

## Games from Chess.com and Lichess

Replaces PGN file import: casual players rarely record moves, so they have no file to import.

- User connects an account and picks which games to bring in. Both services supply PGN behind the scenes; the user never handles it.
- **Chess.com:** its [public data API](https://www.chess.com/announcements/view/published-data-api) reads games by username with no sign-in, so it does **not** prove the account belongs to the user. The app must state it is not affiliated with Chess.com.
- **Lichess:** supports [sign-in authorization](https://lichess.org/api), which does prove ownership.
- Store the source site and its game id to prevent duplicates. Use `input_mode: import`.
- **Assumption:** standard chess only; skip variants.
- **Decided:** online games feed review and puzzles, are labeled as online, and do not count toward the OTB rating.
- These are online games. They do not replace recording over-the-board play.

## Later modes write the same ply shape

| Mode | How a ply gets confirmed |
| --- | --- |
| Manual | Piece type → square (which piece, if needed) → Confirm |
| Voice | Heard move → (optional confirm) → same ply record |
| Camera | Detected move → (optional confirm) → same ply record |

Voice/camera details live in `camera-and-voice.md`. Manual remains the recovery path when those fail.
