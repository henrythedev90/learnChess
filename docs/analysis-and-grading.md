# Analysis and grading

## Purpose

Post-game review turns a recorded game into learning material: per-move grades, accuracy, AI coach notes, and puzzle seeds. Grades must **not** appear during live entry.

## Where analysis runs (decided)

- **v1: server-only Stockfish** via a background worker.
- Client uploads / syncs the finished game, shows an analyzing state, then loads grades and accuracy.
- On-device engine is out of scope for v1 (see architecture notes).

## Pipeline (behavioral)

1. Game reaches a reviewable state (result set or user taps review).
2. Server enqueues analysis with a pinned **engine version** and **depth** (stored on `game_analysis`).
3. Worker walks each ply: eval before, eval after, best move, classification → write move fields + side accuracies.
4. **AI coach** job (same phase intent): uses engine output + game context to attach comments on notable moments during review.
5. Client review opens from the **owner’s color**, shows accuracy, mistake count, graded move list, AI notes, then **Train this** / **Share**.

**Assumption:** AI coach runs after engine metrics exist so notes can cite blunders/best moves. Exact prompting and model vendor are **not specified**.

## Grade labels (schema)

The draft enum is: brilliant, great, best, good, book, inaccuracy, mistake, blunder.

Wireframes show at least Great and Blunder. Full use of every label is a product choice; the enum is already richer than the sketch.

## How to set thresholds (do not invent cutoffs here)

Do **not** hard-code centipawn cutoffs in these notes. Builders should **derive** them with a deliberate method:

### Recommended method

1. **Pick a reference behavior to approximate** — e.g. published descriptions of Chess.com or Lichess classifications, or a simple internal rubric. Say which reference you are approximating.
2. **Define the unit** — win-probability change vs raw centipawns; if using Stockfish centipawns, state whether you convert through a win% curve.
3. **Freeze analysis settings** — same engine version, depth, and whether eval is always from White’s perspective (schema draft says White’s view).
4. **Calibrate on a corpus** — your own OTB PGNs plus a few master and beginner games; tally how often each grade appears. If everything is “blunder” or everything is “good,” thresholds are wrong for your audience.
5. **Document a table in a living config** — grade → rule (e.g. “best if played move equals engine best,” “book if in opening book,” “blunder if win% drop ≥ X”). Keep the table outside app UI copy so you can revise without redesigning screens.
6. **Re-run policy** — if thresholds or depth change, decide whether old games keep historical grades or get re-analyzed (affects Elo-from-accuracy later).

### Special cases to decide explicitly

- **Book:** needs an opening book source; otherwise leave unused.
- **Brilliant / great:** usually need tactical justification (only move, sacrifice that holds eval, etc.), not only “positive swing.”
- **Best vs good:** equality to engine best move vs near-best within a tolerance.
- **Mate scores:** map mate-in-N to a large win% so late tactics are not mislabeled as mild inaccuracies.

## Accuracy score

- Schema stores `white_accuracy` and `black_accuracy`.
- Wireframe shows a single **Accuracy** for the owner’s game list/review—**assumption:** list/review display the owner’s side accuracy.
- Formula is **not specified**. Common approaches weight how close each move stays to best win%; pick one reference and document it next to the grade table.
- Cap/display as 0–100 for humans even if storage allows wider numerics.

## Review UX expectations (from wireframes)

- Header: opponent + result.
- Board can highlight a problem move (e.g. blunder square).
- Summary: accuracy + mistake count.
- Move list with grade chips.
- Primary CTA: **Train this**; secondary: **Share**.
- **AI coach notes** should appear in this flow (product decision); wireframes do not draw the notes panel yet—builders need a place for them (inline under moves is a natural fit).

## Human coach notes vs AI

- **AI:** primary, automatic after analysis (v1 intent).
- **Human:** via share + `can_comment` (and later coach accounts).
- Store so UI can label sources; do not pretend AI comments are human.

## Failure modes to design for

- Analysis queued / running / failed (schema lacks status today—see data-model).
- Partial games (`result = *`) — allow analyze-anyway or require result? **Not specified.**
- Re-analysis after undo/edit—prefer immutable finished games for v1 if possible.
