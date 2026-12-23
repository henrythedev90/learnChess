# Prompt for the product designer

Copy everything below the line and send it.

---

You are the product designer for BoardBook, a new mobile app (iOS and Android) that helps over-the-board (OTB) chess players improve. There is no existing design: layout, navigation, visual style, and interaction patterns are yours to propose.

## The product

Players record the games they play on a physical board, review their mistakes with engine grades and an AI coach, and train on puzzles made from those mistakes.

It is a practice tool, not a chess game or a tournament tool. It has no computer opponent, engine suggestions during recording, clocks, XP, or leaderboards.

**Core loop:** Record, Review, Train.

**First user:** a hobbyist playing club and casual games. Friends and human coaches come later.

**Context:** players record while a real game is in progress, and study afterward. Internet access may be poor.

## Product requirements

These are decided. How they look and feel is up to you.

- Users must be logged in to use the app.
- The user chooses whether they played White or Black, and reviews the game from that side.
- Manual recording must not feel like a mobile game. It follows the steps in "Recording a move" below.
- Users can connect their Chess.com or Lichess account to bring in games played there. They never upload or paste PGN files.
- Games brought in from those sites are labeled "online". They can be reviewed and trained on, but do not count toward the over-the-board rating.
- Piece pictures must be licensed for use in the app. The Cburnett set on Wikimedia Commons is one option. Do not copy Chess.com's piece art, sounds, grade icons, or screens.
- Castling is shown as 0-0 and 0-0-0.
- Recording must work for people whose physical board has no coordinates.
- Move grades appear only in review, never during recording.
- Sounds play for a recorded move, an illegal move, and checkmate, and can be turned off.
- The person who records a game owns it. New games are private.
- AI and human comments must be distinguishable.

## Recording a move

This is the most important experience in the app. It happens at the board, during a real game, for both players' moves.

1. **Choose the piece.** The user is shown pictures of the piece types that can legally move right now (from king, queen, rook, bishop, knight, pawn), in the color of the player whose turn it is.
2. **See the board.** A chessboard appears with all pieces in place, highlighting only the legal moves for the chosen type.
3. **Choose the square** that matches the real move. If two pieces of that type can reach it, the user says which one moved.
4. **Confirm.** The move is saved and the turn passes to the other player.

At any point before confirming, the user can go back and choose a different piece. Undo removes the last confirmed move.

- The board always shows the user's own view from their seat. It never flips for the opponent's turn, so the screen matches what they see on the real board.
- Castling (0-0, 0-0-0), promotion, and en passant need to fit into these steps.
- Design for few taps, one hand, and quick glances. Cover check, checkmate, an illegal tap, and resuming mid-move.

## Pages and experiences needed

This lists what users must be able to do, not how to arrange it. Split or combine pages as you see fit. Items marked (suggested) are optional.

### Account and onboarding

1. Opening the app, including returning while already logged in
2. Introduction to the product (suggested)
3. Create account: username, display name, email, and a way to sign in
4. Verify email (suggested)
5. Log in
6. Recover access to an account
7. Give a starting chess rating, or say you don't know (suggested; the rating method is not decided)
8. Learn how to record a move (suggested)

The sign-in method is not decided. Recommend one.

### Games

9. Find past games, including games others have shared with you
10. Manage a game: resume, review, change who can see it, export, delete

### Recording

11. Start a new game: color, opponent (a typed name or a friend), recording method, and who can see it
12. Record both players' moves (see "Recording a move")
13. Choose a promotion piece: queen, rook, bishop, or knight
14. Look back at earlier moves during a game (suggested)
15. Pause, leave, resume, or discard a game
16. End a game: result and how it ended
17. Know whether the game is saved and ready for review
18. Connect or disconnect a Chess.com or Lichess account, choose which online games to bring in, and handle an unknown username, no games, a failed connection, and games already brought in. Online games must be easy to tell apart from over-the-board games.

### Review

19. Review a game: accuracy, grade for each move, the better move, and AI coach comments
20. Read and add comments on a specific move

Grades range from blunder to brilliant: blunder, mistake, inaccuracy, book, good, best, great, brilliant. Analysis takes time and needs a connection.

### Training

21. Find puzzles made from your own mistakes, and see your progress
22. Solve a puzzle on screen
23. Solve a puzzle on a physical board, including setting up the position

### Sharing and friends

24. Share a game with the opponent, selected people, friends, or publicly, and control who can comment
25. Find, add, accept, remove, and block friends
26. View another user's profile (suggested)
27. View a game someone shared; an opponent can save a copy and get puzzles from their own mistakes
28. An opponent asks to be removed from a game or made anonymous
29. The owner responds to that request (the exact rules are not decided)
30. Report content or a user (suggested)

A human coach is, for now, someone the owner shares a game with and allows to comment. Coach accounts come later and are out of scope.

### Profile and settings

31. View your profile, including your rating and history
32. Edit your profile
33. Change preferences, including sounds and default visibility
34. Manage your account: email, sign-in details, log out
35. Delete your account (required by both app stores)
36. Privacy, help, and terms (suggested)
37. Notifications (suggested)

### Later releases

38. Record by voice during a live game, usable with or without looking at the phone, with both players' moves spoken. Include what happens when the app mishears, the move is ambiguous, or the move is illegal.
39. Record by camera, with the phone viewing the board at an angle and no selfie stick needed. Include setup, uncertainty, a blocked view, and correction.

Voice and camera ship last. If either fails, the user can continue by hand.

## Also cover

For every page, consider loading, empty, error, offline, and permission-denied states, plus confirmation before anything destructive. Design for accessibility.

## Key journeys

1. Sign up and record a first game.
2. Record a game, review it, and train on a mistake.
3. Leave mid-game and resume.
4. Connect an online account, bring in a game, and review it.
5. Share with a coach, who comments.
6. An opponent saves a copy, then asks to be made anonymous.
7. Edit a profile and delete an account.

## Delivery

Order: accounts, games, and recording first; then review; then training and sharing; then voice and camera.

Deliver a sitemap, user flows, low-fidelity and high-fidelity screens, a clickable prototype of journeys 1 and 2, and a component library.

Before you start, list your questions and assumptions. Where something is not decided, propose an option and explain why.
