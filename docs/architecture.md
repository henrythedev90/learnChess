# Architecture

## Goals of this shape

- One codebase for iOS and Android.
- Local durability while recording (club wifi is unreliable).
- One analysis path early (server Stockfish) so grades stay consistent.
- Room to add voice, camera, AI coach, and a later coach-account product without rewriting the game model.

## Proposed stack (from plan deck + brief)

| Layer | Choice | Why |
| --- | --- | --- |
| Mobile | React Native, Expo, TypeScript | Solo-friendly cross-platform |
| Rules | chess.js (or equivalent rules library) | Legal moves, SAN/UCI, FEN without inventing chess logic |
| Local store | SQLite (offline saves) | Survive app kills mid-game; sync later |
| API | Node.js + TypeScript | Same language as client; fits solo maintenance |
| Database | PostgreSQL | Relational fit for users, games, moves, shares |
| Jobs | Redis-backed queue | Analysis and AI coach work are async |
| Engine | Stockfish worker (server) | Grades + accuracy; v1 is **server-only** |
| Vision (later) | Python + OpenCV (+ small on-device model) | Camera is last and high-risk |

**Assumption:** “Redis job queue” means a standard worker pattern (enqueue game analysis → worker runs Stockfish → writes results). Exact queue library is not specified.

## High-level flow

1. **Auth** — User signs up / logs in before any useful app use.
2. **Record** — Client validates moves with the rules library, plays optional sounds, writes plies to SQLite, and syncs the game to the API when online.
3. **Finalize** — Result/termination set; server stores PGN and move rows.
4. **Analyze (async)** — Job runs Stockfish at a chosen depth; writes per-move evals/grades and game accuracy.
5. **AI coach (async, after or with analysis)** — Generates move-linked comments for review. **Assumption:** this runs on the server using engine output + PGN; vendor not chosen.
6. **Review** — Client opens the game oriented to the color the user played; shows grades, accuracy, AI notes; “Train this” leads to puzzles.
7. **Share / friends (later phase)** — Visibility and `game_shares` control who sees what; opponents may copy; humans may comment when allowed.
8. **Voice / camera (last)** — Alternate input modes writing into the **same** game/move model so review and puzzles stay unchanged.

## Client responsibilities

- Login session handling.
- Setup (color, opponent name/friend, input mode, visibility default).
- Manual (and later voice/camera) input UX.
- Local persistence and retry sync.
- Sound toggle and cues.
- Review UI (board from owner color, move list, train/share actions).
- **Not** running Stockfish in v1.

## Server responsibilities

- Auth and user identity.
- Authoritative game/move storage.
- Access control for visibility and shares.
- Stockfish job execution and idempotent result writes.
- AI coach comment generation (v1 product intent).
- Puzzle generation from analyzed games.
- Later: friend graph, removal/anonymization requests, opponent copy (`source_game_id`).

## Sync stance (working assumption)

- **Login required**, but recording should still **cache locally** if the network drops mid-game, then sync when back.
- **Review grades and AI coach notes require network** in v1 (server-only analysis).
- Exact conflict rules (two devices, same account) are **not specified**—flag for a solo-first “one primary device” assumption until proven otherwise.

## Why camera and voice do not change the core

Both are input adapters. Once a ply is confirmed (piece, from/to or SAN/UCI, FEN before/after), storage, analysis, AI coach, puzzles, and sharing all reuse the same pipeline. That is why the build order puts them last.

## What is deliberately out of v1 architecture

- On-device Stockfish.
- Dedicated coach-account product surface (rosters, coach billing, coach onboarding).
- Vision training pipeline and model hosting details.
