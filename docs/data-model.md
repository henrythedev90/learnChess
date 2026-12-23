# Data model

Walkthrough of the v0 PostgreSQL draft (`schema.sql`), plus gaps and risks. No SQL is copied here—builders should keep the draft file alongside these notes.

## Design intent (why this shape)

- **Owner-centric games:** `games.owner_id` is the recorder; ownership is not shared.
- **Moves as first-class rows:** analysis hangs off each ply (`eval_*`, `grade`, `best_move_uci`) instead of only a blob PGN.
- **Async analysis summary:** `game_analysis` stores engine identity, depth, and side accuracies.
- **Privacy by default:** `visibility` defaults to private; `game_shares` handles “selected people.”
- **Opponent copy:** `source_game_id` links a saved copy back to the original.
- **Mistake puzzles:** `puzzles` + `puzzle_attempts` capture digital vs OTB solve modes.

## Entity walkthrough

### Users

- `users`: id, username, display name, email, created time.
- **Why thin:** enough for identity and sharing labels; auth secrets are expected elsewhere (not in this draft).

### Friendships

- One row per request; `pending` / `accepted` / `blocked`.
- Unique pair `(requester, addressee)`; self-friend forbidden.
- **Why:** supports Friends visibility and wireframe Friends tab without a separate “follower” model.

### Games

- Owner, owner color, optional `opponent_user_id`, free-text `opponent_name`, input mode, optional time control, result, termination, PGN, played-at, visibility, source game, anonymized flag.
- **Why both opponent user and name:** OTB opponents often have no account yet (“Name or friend” on Setup).
- **Why `input_mode` on the game:** audit how the game was captured; mixed-mode mid-game is **not specified**.

### Moves

- Per ply: side, SAN, UCI, FEN before/after, optional evals and grade.
- Unique `(game_id, ply)`.
- **Why FEN both sides of the ply:** review, puzzles, and AI notes can jump to a position without replaying from move one every time.

### Game analysis

- One row per game: engine version, depth, white/black accuracy, timestamp.
- **Why separate from games:** analysis may be pending, failed, or re-run with a new engine/depth.

### Game shares

- Selected users + optional `can_comment`.
- **Why:** implements visibility `selected` and human coach/friend comments without granting ownership.

### Move comments

- Author, body, game, ply.
- **Why:** human coach/friend notes on specific moves (deck + brief).

### Removal requests

- Opponent (or other requester) asks for removal/anonymization workflow; status + resolved time.
- **Gap:** draft does not store *which* ask (remove vs anonymize).

### Puzzles and attempts

- Puzzle keyed to user + game + ply; stores mistake UCI, solution line, eval loss.
- Attempts record digital vs OTB mode, solved flag, attempt count, optional time.
- **Why OTB mode:** training at the physical board is a first-class claim, not only phone solving.

## Enums worth remembering

- Move grades: brilliant → blunder including `book`.
- Visibility: private, selected, friends, public.
- Input: camera, voice, manual, import.
- Results include `*` (unfinished / unknown)—good for in-progress recording.

## Gaps (missing for stated product)

| Gap | Why it matters |
| --- | --- |
| Auth tables / external auth ids | Login is required day one; draft has email/username only |
| Linked Chess.com / Lichess accounts | Needs site, username, whether ownership is proven, secure token for Lichess, last sync |
| Source site and external game id on games | Prevents duplicates and labels online games |
| User settings (e.g. sound on/off) | Sound toggle is a feature; nowhere to persist |
| Elo / rating history | Product must learn Elo; no columns or events |
| AI coach comments | `move_comments.author_id` assumes a human user; no system/AI author model |
| Coach–student relationship | Deferred coach account type will need links beyond ad-hoc shares |
| Removal request *type* | Cannot tell remove vs anonymize from schema alone |
| Sync / device / revision fields | Offline SQLite + server needs conflict metadata (not specified) |
| Analysis job state | No queued / running / failed / error message on `game_analysis` |
| Puzzle source variety | Brief wants puzzles from Elo, history, accuracy—not only one mistake ply |
| Soft-delete / tombstones | Anonymization and removal need careful retention rules |
| FK from comments/puzzles to `moves` | Comments use `(game_id, ply)` without a formal composite FK to `moves` |

## Risks

1. **SAN castling spelling** — Wireframes use `0-0` / `0-0-0` (zeros). PGN/chess.js norms often use letter `O`. Decide one storage convention and one display convention early to avoid messy conversions.
2. **Accuracy type** — `numeric(4,1)` allows values like 999.9; app-level bounds (0–100) are not enforced in the draft.
3. **Opponent anonymization** — Boolean on `games` is blunt; unclear what happens to `opponent_name`, shares, public listings, and copied games.
4. **Public index** — Partial index on public visibility helps listing, but public + anonymization + removal need a query policy, not only a flag.
5. **Grade nullability** — Grades null until analysis finishes; UI must handle “analyzing” vs “unanalyzed.”
6. **Eval from White’s view** — Documented in comments; AI coach and puzzle code must not flip signs incorrectly when reviewing as Black.
7. **Copying games** — `source_game_id` alone does not define whether moves/analysis are duplicated or referenced; opponent puzzles need a clear copy policy.
8. **Friends visibility** — Enum value `friends` requires accepted friendship checks at read time; easy to get wrong if only checking `visibility`.
9. **AI coach vs human comments** — Mixing both in one table without a `source` (ai | human) will make moderation and UI filtering painful later.
10. **Login-required + offline record** — Without sync fields, duplicate uploads of the same local game are likely.

## Recommendations for builders (data), not prescriptions

- Add an explicit **comment source** (human vs AI) before shipping AI coach notes.
- Add **analysis status** before relying on the review screen in flaky networks.
- Keep Elo in a **separate rating table** (append-only events), not a single mutable column only.
- Defer coach-account tables until that phase, but avoid hard-coding “only friends can comment” in a way that blocks coach roles later.
- Treat `schema.sql` as a **conversation starter**, not a frozen contract—update it when product decisions above land.

## Wireframe alignment checks

- Games list: opponent label, accuracy, result, visibility — all representable.
- Setup: color, opponent, input, visibility — all representable.
- Review: accuracy + graded moves + share/train — representable; **AI coach notes are not yet modeled cleanly.**
- Train / Friends / Profile tabs — Friends partially modeled; Train/Profile settings largely not.
