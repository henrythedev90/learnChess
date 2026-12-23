# Camera and voice

Both features are **late** in the build order because they are high-variance. Manual entry and online games must already produce the same game model before these adapters ship.

## Voice (product intent — decided)

- Used **during live games**, not only as post-game dictation.
- Must work **with or without looking at the phone** (eyes-free capable).
- **Both sides’ moves** are spoken (user narrates opponent moves too).
- Manual entry remains the fallback when recognition is wrong.
- Still scheduled **after** puzzles/sharing in the deck order; this note locks behavior, not sequence changes.

### Riskiest assumptions (voice)

1. A player can speak clear move text at a club without annoying others or getting recognition destroyed by noise.
2. Eyes-free confirmation is possible without slowing the real game (beep + undo may be enough; full verbal confirm might be too slow).
3. Ambiguous speech (“knight to F3” vs “to E5”) can be resolved against the legal-move set often enough to trust.
4. Users will actually narrate **opponent** moves consistently under time pressure.
5. On-device vs cloud speech APIs: privacy, offline club rooms, and latency are unresolved.

### Cheap validation plan (voice) — before building the full feature

1. **Paper pilot:** next 3–5 OTB games, whisper or quietly say every move for both sides into the phone voice-memo app; note failure rate and social awkwardness.
2. **Legal-move constrained mock:** offline prototype that only accepts speech hypotheses that match legal SAN/UCI for the current position (no full app). Measure: % plies correct without looking.
3. **Eyes-free drill:** run the mock in a pocket/on a table face-down with only sounds; if undo/correct rate explodes, rethink UX before Expo wiring.
4. **Go/no-go:** if narration of opponent moves drops under real play, keep voice as “own moves + manual for opponent” or delay voice.

## Camera (product intent — brief)

- Phone views the board; **angled views supported** so a selfie stick is not required.
- Detects moves to the same confirmed-ply pipeline.
- Planned stack later: Python, OpenCV, small on-device model; server vs on-device split for vision is **not decided**.

### Riskiest assumptions (camera)

1. Stable framing from a table-edge / bag / cheap tripod angle is good enough without overhead mounts.
2. Lighting at clubs and homes is sufficient for piece classification.
3. Hands, clocks, and score sheets occluding the board can be tolerated or recovered.
4. Move detection latency stays faster than casual OTB move pace.
5. Users will pause enough for confirmations when the model is unsure.
6. Different sets (Staunton variants, non-standard boards) still work without per-user training.
7. Battery and thermal limits on phones during a long game are acceptable.

### Cheap validation plan (camera) — before OpenCV investment

1. **Static photo test:** photograph 20 positions from a realistic angled phone placement (not overhead). Manually check whether a human can always see every square; if humans can’t, computer vision won’t either.
2. **Before/after pair test:** shoot frame pairs for 30 real moves (including captures, castling, ep if possible). Measure how obvious the changed squares are.
3. **One-weekend detector spike:** outside the main app, try a minimal board-corner + empty/occupied difference experiment on those pairs. Success metric: reliable “from/to square” candidates on quiet positions—not full piece IDs yet.
4. **Castling / ep / promotion stress set:** deliberately collect those rare moves; they break naive “two squares changed” logic.
5. **Go/no-go:** if angled table shots fail basic occupancy differencing, require a mount story or keep camera parked.

## Shared product rule

No input mode may bypass **legality**. Voice and camera propose; rules engine validates; user can undo. Sounds for recorded / illegal / mate still apply once a ply is accepted or rejected.

## Dependency on earlier phases

Voice and camera should not invent a second game format. If SQLite sync, move rows, and review already work from manual and online games, these features are “only” capture UX + confidence/confirm design.
