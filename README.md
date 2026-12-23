# BoardBook

A mobile practice tool for **over-the-board (OTB)** chess players. Record real games, review mistakes with engine grades and an AI coach, then train on puzzles built from your own play.

This is **not** a mobile chess game, tournament platform, or clock app. There are no engine opponents, XP, or leaderboards during recording. The goal is simple: make noting OTB moves seamless so you can learn from what you actually played.

## Status

Early planning. Product notes live in [`docs/`](docs/). No application source yet—builders should read those notes before implementing.

## Who it’s for

- First user: the builder (personal club / casual OTB use)
- Platforms: **iOS and Android**
- Accounts: **login required** to use the app; every game belongs to a user

## Core loop

1. **Record** — Capture a physical game (manual entry first; later voice and camera). Online games can come in from Chess.com or Lichess
2. **Review** — Server-side Stockfish grades moves and accuracy; an AI coach comments on the game
3. **Train** — Puzzles from your mistakes (and later from rating, history, and accuracy patterns)

## What “manual entry” means

You are notating a real board, not playing on the phone:

1. Pick the type of piece that moved, from pictures of the ones that can move  
2. See a board highlighting only that type’s legal moves  
3. Tap the square that matches the real move (and say which piece, if two could reach it)  
4. Confirm — undo is always available  

The board stays from your point of view for both players’ moves.

Players choose White or Black at setup. Castling is shown as **0-0** / **0-0-0**. Works even if the wooden board has no coordinates. Grades appear only in review.

## Sharing and privacy (high level)

- The recorder **owns** the game  
- New games are **private** by default  
- Share with opponent, selected people, friends, or publicly  
- Opponents with accounts can save a copy and train on their own mistakes  
- Opponents can request removal or anonymization  
- Human coaches can comment on moves when shared with permission  
- A dedicated **coach account** experience is planned for a later version  

## Suggested tech stack

| Technology | Role | Why it’s here |
| --- | --- | --- |
| **React Native (Expo)** | Mobile app for iOS and Android | One TypeScript codebase for both stores; Expo speeds setup, builds, and device APIs |
| **TypeScript** | Language on client and server | Shared types, fewer runtime surprises for a solo maintainer |
| **chess.js** (or equivalent) | Chess rules on the client | Legal moves, FEN/SAN/UCI, castling/en passant/promotion without inventing chess logic |
| **SQLite** | Local offline storage on the phone | Survive app kills and flaky club wifi mid-game; sync to the server when online |
| **Node.js + TypeScript** | Backend API | Same language as the app; straightforward CRUD, auth, and job triggers |
| **PostgreSQL** | Primary database | Relational fit for users, games, moves, shares, puzzles, and ratings history |
| **Redis + job queue** | Background work | Analysis and AI coach generation are async; don’t block the API on Stockfish |
| **Chess.com and Lichess APIs** | Online game history | Brings in games without asking users for PGN files |
| **Stockfish (server worker)** | Move grades and accuracy | Consistent engine settings for every user; v1 is **server-only** (no on-device engine yet) |
| **AI coach (LLM, TBD)** | Review comments and teaching notes | Explains mistakes in plain language after engine analysis; vendor not chosen yet |
| **Python + OpenCV** *(later)* | Board vision for camera mode | Detect positions/moves from angled phone views; intentionally last because it’s the riskiest capture path |

### Intentionally deferred

- On-device Stockfish  
- Full camera pipeline in the first releases  
- Dedicated coach-account product surface  

## Suggested build order

1. Auth + app shell  
2. Manual input and Chess.com / Lichess connection  
3. Sounds and move-validation polish  
4. Server analysis, review UI, AI coach notes  
5. Puzzles, friends, and sharing  
6. Voice (live, both sides, eyes-free capable)  
7. Camera last  

Details, definitions of done, and open questions: see [`docs/build-plan.md`](docs/build-plan.md) and [`docs/open-questions.md`](docs/open-questions.md).

## Documentation

| Doc | Contents |
| --- | --- |
| [`docs/overview.md`](docs/overview.md) | Product summary and locked decisions |
| [`docs/architecture.md`](docs/architecture.md) | System shape and responsibilities |
| [`docs/data-model.md`](docs/data-model.md) | Schema walkthrough, gaps, risks |
| [`docs/input-flow.md`](docs/input-flow.md) | Manual entry and special moves |
| [`docs/analysis-and-grading.md`](docs/analysis-and-grading.md) | Engine review and how to set grade thresholds |
| [`docs/sharing-and-privacy.md`](docs/sharing-and-privacy.md) | Ownership, visibility, comments |
| [`docs/camera-and-voice.md`](docs/camera-and-voice.md) | Late capture modes and validation plans |
| [`docs/elo.md`](docs/elo.md) | Rating options and recommendation |
| [`docs/build-plan.md`](docs/build-plan.md) | Phases and definition of done |
| [`docs/open-questions.md`](docs/open-questions.md) | Ranked decisions still open |

## Priority labels in the docs

In `docs/open-questions.md`, **P0 / P1 / P2…** means priority level:

- **P0** — Highest urgency; blocks the next thing you should build  
- **P1** — Blocks analysis / AI coach quality  
- **P2+** — Important later; don’t stall manual recording on them  

## License

Not specified yet.
