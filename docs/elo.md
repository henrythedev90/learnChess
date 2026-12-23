# Elo

## Why the app needs a rating

Puzzles, AI coach tone, and progress over time all need a sense of strength. The brief requires the app to **learn each player’s Elo**; the method is undecided. Slide deck lists the same open question.

**Assumption for early phases:** you can ship manual recording and even first-pass analysis **without** a polished Elo system, but puzzle difficulty and AI coach personalization will stay crude until a rating exists.

## Options

### A. Self-reported starting rating

- User enters an approximate club/online rating at onboarding (Profile).
- **Pros:** instant; zero engineering beyond a field; good enough for your own use.
- **Cons:** ego bias; stale; different pools (USCF vs Chess.com vs FIDE) are not comparable.
- **Fit:** excellent as a **bootstrap** while you are the only user.

### B. Linked online rating

- Connect Chess.com / Lichess (or similar) and import a rating.
- **Pros:** less biased than pure self-report; updates possible.
- **Cons:** OAuth and API work; online blitz ≠ OTB classical; account linkage privacy; more surface area for a solo builder.
- **Fit:** account connection is now in Phase 1 for game history, so its rating is cheap to read as a starting hint. Keep it separate from the OTB estimate.

### C. Placement puzzles

- Short set of puzzles at start to estimate rating.
- **Pros:** classic UX; works without external accounts.
- **Cons:** puzzle rating ≠ OTB game strength; needs a calibrated puzzle bank you do not have on day one; easy to game.
- **Fit:** better after you already generate puzzles from real mistakes.

### D. Estimate from results and accuracy over time

- Update an internal rating from OTB results, opponent strength (when known), and/or accuracy distributions.
- **Pros:** aligns with the app’s purpose (real games); improves with use; supports personalized puzzles from history/accuracy as you requested.
- **Cons:** needs a model (Elo/Glicko-ish), cold start, opponent ratings often missing for casual OTB, accuracy depends on engine settings staying fixed.
- **Fit:** the right **long-term** brain—after you have a few dozen analyzed games.

### E. Hybrid (recommended)

1. **Day one:** self-reported start (a connected online rating can serve as a hint, not gospel).
2. **As games accumulate:** update an internal rating from results + accuracy signals with conservative K-factors / wide uncertainty while sample size is tiny.
3. **Skip placement puzzles** until you have a real puzzle bank from user mistakes; then optional recalibration.
4. Show rating as **estimate with uncertainty** (“about 1400, still learning”) so it does not feel like a fake FIDE badge.

## Tradeoffs summary

| Approach | Speed to ship | OTB truthfulness | Solo-dev cost | Cold start |
| --- | --- | --- | --- | --- |
| Self-report | Fast | Medium | Low | Good |
| Linked online | Medium | Medium (wrong pool) | High | Good |
| Placement puzzles | Medium | Low–medium | Medium–high | Good |
| Results + accuracy | Slow | High | Medium | Poor |
| Hybrid | Fast then improves | High over time | Medium | Good |

## Recommendation

**Hybrid with self-report bootstrap + gradual update from your analyzed OTB games.**  

Why: you are the first user; you already know your approximate strength; the app’s differentiator is OTB truth, not another online rating import. Placement puzzles can wait until Train is real. Linked online ratings are optional seasoning, not the source of truth.

## Data implications

- Store rating **events** (timestamp, value, uncertainty, source: self / link / game / manual adjust), not only one number on `users`.
- Tie game-based updates to finished, analyzed games so accuracy features are stable.
- Do not block Phase 1 recording on Elo engineering—add the self-report field when Profile exists, then the updater when analysis is trustworthy.

## Open product choices (non-blocking for manual entry)

- Display name: “Elo,” “rating,” or “strength estimate.”
- Whether opponents without accounts affect your rating (recommend: weak or no effect until opponent strength is known).
- Whether public profiles show rating (privacy; default hide while audience is just you).
