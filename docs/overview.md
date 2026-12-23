# Overview

## What this is

**BoardBook** is a mobile **practice tool** for over-the-board (OTB) chess. Players record real games, review mistakes, and train on them. It is **not** a mobile chess game, not a tournament platform, and not a clock or pairing app.

**One-line goal:** make noting OTB moves seamless so players can learn from what they actually played.

## Who it is for (now)

- **First user:** you (solo hobbyist builder).
- **Assumption:** early product choices optimize for personal club/casual OTB use on one primary account, with friends and human coaches arriving later—not for coach schools or public launch polish on day one.
- **Platforms:** iOS and Android (shared React Native / Expo app).

## Core loop

1. **Record** — Capture a physical game (manual first; later voice and camera). Online games come from a connected Chess.com or Lichess account.
2. **Review** — Server-side Stockfish grades moves and accuracy; AI coach comments during review.
3. **Train** — Puzzles from the user’s mistakes (and later from Elo, history, and accuracy patterns).

Wireframes cover four screens: **Games**, **Setup**, **Enter move**, **Review**, plus bottom nav stubs for **Train**, **Friends**, and **Profile**.

## Product principles (decided)

- Users **must be logged in** to use the app; every game is tied to a user.
- At setup, the recorder picks **White or Black**.
- Manual entry must feel like **notating a real board**, not playing a phone game: pick piece type from pictures → see only its legal moves on the board → tap the square that matches the real move → confirm. Undo always available. Castling as **0-0** / **0-0-0**. Works without board coordinates.
- **No** opponent AI, engine moves during entry, clocks, XP, or leaderboards. Grades appear **only in review**.
- New games are **private** by default. The recorder **owns** the game.
- Sound cues (recorded move, illegal move, checkmate) with an on/off toggle.
- **AI coach** is the primary coaching experience in review. Human comments via sharing come next. A dedicated **coach account type** is explicitly **later**.

## Decisions locked in kickoff

| Topic | Decision |
| --- | --- |
| Auth | Login required from day one |
| Analysis | Server-only Stockfish for v1 |
| First user | Builder (you) |
| Voice (when built) | Live during games; eyes-free or looking; both sides’ moves spoken |
| Coach v1 | AI coach in review; humans comment via share permissions |
| Coach later | Distinct coach account experience |

## Suggested build order (from plan deck)

Manual + online account connection → validation + sounds → analysis + review (+ AI coach notes) → puzzles + friends + sharing → voice → camera last (riskiest).

## Sources used for these notes

- Kickoff brief and Q&A answers
- `schema.sql` (v0 draft)
- HTML wireframes + screenshot
- Slide deck: *OTB Chess Practice App Plan* (7 slides)

**Not specified unless labeled elsewhere:** exact auth provider, AI model vendor, grading centipawn cutoffs, Elo formula, legal entity/privacy policy text, monetization.
