# Build plan

## Context

- **Team:** 1 hobbyist.
- **Timeline:** soon, not rushed—optimize for learning and solid foundations over launch theater.
- **Platforms:** iOS and Android via Expo.
- **First user:** you.
- **Constraint:** login required to use the app; analysis is server-only Stockfish; AI coach matters in review; camera last.

## Phase map

Dependencies flow downward: do not start a phase until its “depends on” definition of done is met.

### Phase 0 — Skeleton and auth

**Why first:** every game must belong to a user.

- Expo app shell, navigation matching wireframe tabs (Games / Train / Friends / Profile can be stubs).
- Signup/login/session restore.
- API + Postgres users table (auth mechanism chosen by builder; not specified here).
- Empty states for Games list.

**Definition of done**

- Cannot reach recording without a valid session.
- Session survives app restart.
- Logged-in user id available to all later writes.

### Phase 1 — Manual input and Chess.com / Lichess games

**Depends on:** Phase 0.

- Setup screen (color, opponent name, input mode Manual, visibility private).
- Enter-move UX: piece type → legal moves on board → which piece if needed → confirm; castling 0-0 / 0-0-0; undo; orientation by owner color.
- Local SQLite persistence mid-game + sync to server.
- Connect a Chess.com or Lichess account and bring selected games into the same move model (no user-facing PGN import).
- End-game result capture (minimum viable).

**Definition of done**

- You can record a full real OTB game by hand and reopen it after kill/relaunch.
- Illegal moves cannot be confirmed.
- A game from either site appears as an owned game labeled online, and bringing it in twice makes no duplicate.
- Special moves: castling, ep, promotion (with piece chooser) work.

### Phase 2 — Validation polish and sounds

**Depends on:** Phase 1.

- Sound cues: recorded move, illegal attempt, checkmate.
- Global sound on/off persisted per user.
- Harden edge cases from Phase 1 playtesting (ambiguous taps, undo stacks, promotion cancel).

**Definition of done**

- Toggle mutes all three cues.
- You would trust the notator for a serious casual game without data loss.

### Phase 3 — Analysis, grades, review, AI coach notes

**Depends on:** Phase 1–2; server worker infra.

- Enqueue Stockfish job; store evals, grades, accuracies, engine version/depth.
- Review screen from owner color; accuracy; mistake list; grade chips.
- Threshold/accuracy method documented and calibrated (see analysis-and-grading)—not random numbers.
- AI coach comments on notable moves in review (primary coaching experience).
- Analysis status UX (queued / failed / ready).

**Definition of done**

- After a finished game, you get grades + accuracy without running an engine on the phone.
- AI notes appear in review and are labeled as AI.
- Re-running analysis with the same settings is idempotent enough not to duplicate junk.

### Phase 4 — Puzzles, friends, sharing

**Depends on:** Phase 3 (puzzles need grades/eval loss); Phase 0 (friends need users).

- Puzzles from own mistakes; digital solve path; OTB solve mode can be lightweight at first.
- Later enrichment: puzzle selection using Elo, history, accuracy (needs Elo bootstrap—see elo.md).
- Friends request/accept.
- Visibility + selected shares; Share from review; Shared tab meaning implemented.
- Opponent copy; human comments when `can_comment`; removal/anonymization request basics.

**Definition of done**

- From a blunder in review, **Train this** yields a solvable puzzle.
- You can share a game with one other test account and they can view (and comment if allowed).
- Private games stay private under direct API access checks.

### Phase 5 — Voice capture

**Depends on:** Phase 1 model stable; cheap validation in camera-and-voice.md passed.

- Live capture for **both sides’** moves; eyes-free capable; confirm/undo; falls back to manual.
- Same sounds and legality checks.

**Definition of done**

- A short live game can be recorded mostly by voice without looking, with acceptable correction rate for *you*.

### Phase 6 — Camera capture

**Depends on:** Phase 1 model; cheap vision validation passed; expect Python/OpenCV work.

- Angled-board recording path with confirmations on uncertainty.
- Never required for any earlier phase’s success.

**Definition of done**

- At least one real game recorded primarily by camera with manual fixes allowed; castling/ep/promotion not catastrophic.

### Later (explicitly deferred)

- Dedicated **coach account type** experience.
- On-device Stockfish.
- Monetization, public discovery polish, full legal policy suite.

## Cross-phase Elo track

- Add self-reported rating when Profile becomes real (can be a thin Phase 0.5 or with Phase 4).
- Start automatic updates only after Phase 3 settings are stable.
- Do not block Phases 1–2 on Elo.

## Risk order (why this sequence)

Manual proves the data model. Sounds make it usable at the board. Analysis delivers the learning promise. Puzzles/sharing multiply value. Voice/camera only reduce friction of capture—they must not be the first way you learn whether the product helps you improve.
