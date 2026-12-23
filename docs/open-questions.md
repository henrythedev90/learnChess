# Open questions

Ranked by how much each **blocks progress** on the next build phases. Higher = resolve sooner.

## P0 — Blocks Phase 0 / 1 soon

1. **Auth provider and session model**  
   Login is required day one, but the draft schema has no auth. Email magic link, password, Apple/Google, or Expo Auth—pick one for a solo app.  
   *Blocks:* any real client work beyond static wireframe shells.

2. **Promotion UI**  
   Decided that promotion must be chosen; wireframes do not show the chooser.  
   *Blocks:* finishing a complete manual game with pawn promotions.

3. **How a game ends in the UI**  
   Result enum exists; screens do not show resign/draw/mate confirmation.  
   *Blocks:* clean handoff into analysis.

4. **Castling storage vs display (`0-0` vs `O-O`)**  
   Wireframe zeros vs PGN letter O.  
   *Blocks:* messy import/export bugs if deferred too long (small decision, high annoyance).

**Also Phase 1: online games**  
Which games to bring in (all, recent, or hand-picked; which speeds), and whether an unverified Chess.com username is acceptable. Check both services’ terms before a public release, especially before sharing their games.  
*Blocks:* finishing the account connection.

## P1 — Blocks Phase 3 (analysis / AI coach) quality

5. **Grade threshold reference and accuracy formula**  
   Method is documented; concrete table not chosen.  
   *Blocks:* trustworthy review; anything that uses mistake severity for puzzles/Elo.

6. **AI coach vendor, cost ceiling, and comment frequency**  
   Product wants AI notes in review; model/hosting not chosen. How many comments per game? Only mistakes?  
   *Blocks:* Phase 3 “AI coach done” and schema for AI vs human comments.

7. **Analysis job failure UX and re-run policy**  
   *Blocks:* relying on review as the daily driver.

8. **Partial games** — analyze unfinished (`*`) games or require a result first?  
   *Blocks:* edge-case review after abandoned recordings.

## P2 — Blocks Phase 4 (puzzles / sharing) or personalization

9. **Elo bootstrap details**  
   Hybrid recommended; still need onboarding copy and whether rating is visible on Profile.  
   *Blocks:* puzzle difficulty from Elo; not required for first mistake-puzzles.

10. **Puzzle generation beyond “this blunder ply”**  
    You want puzzles from Elo, history, and accuracy patterns—algorithm undefined.  
    *Blocks:* richer Train tab; not the first “Train this” button.

11. **Meaning of Games → Shared tab**  
    Inbox of games shared with you vs filter of your outbound shares?  
    *Blocks:* correct list queries.

12. **Opponent copy semantics**  
    Deep-copy moves/analysis or regenerate?  
    *Blocks:* opponent puzzles from copies.

13. **Removal vs anonymization field scrub rules**  
    *Blocks:* shipping those requests safely; less urgent while you are the only user.

14. **Are AI coach notes visible to people you share with?**  
    *Blocks:* share UX copy and privacy expectations.

## P3 — Blocks voice / camera phases only

15. **Speech engine** — on-device vs cloud; language; chess-phrase grammar.  
16. **Eyes-free confirmation grammar** — sound-only accept vs explicit “confirm.”  
17. **Camera pipeline host** — phone-only vs server frames; privacy of board images.  
18. **Minimum hardware story** — table angle only vs recommending a cheap mount after validation.

## P4 — Explicitly later / non-blocking now

19. **Coach account type** — roles, invites, student roster (deferred by decision).  
20. **On-device Stockfish** — deferred; server-only for v1.  
21. **Public discovery** — feed, search, SEO-like browsing of public games.  
22. **Monetization and ToS/privacy policy text.**  
23. **Multi-device sync conflicts** for one account.  
24. **Opening book source** for `book` grades.  
25. **Time control** handling beyond a free-text field (clocks out of product scope, but headers still appear in PGN).

## Already decided (do not re-open without cause)

- Must be logged in to use the app.
- Server-only Stockfish in v1.
- First user is you; optimize for personal OTB practice.
- AI coach primary in review; human comments via shares; coach accounts later.
- Voice: live, both sides, eyes-free capable; still built after core learning loop.
- Camera last.
- Chess.com / Lichess connection replaces PGN file import.
- Manual UX: piece type → legal moves on board → confirm; board never flips; undo; 0-0 / 0-0-0; no grades during entry.

## Suggested next decision session (short)

Resolve **P0 auth**, **promotion UI**, and **game-end UI** before writing application code. Park Elo and coach-account details until after the first analyzed games feel useful.
