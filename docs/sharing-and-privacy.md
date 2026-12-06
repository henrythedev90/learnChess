# Sharing and privacy

## Principle

**Open, but in the owner’s hands.** The player who records the game owns it. New games are **private** by default. Sharing is explicit expansion of who can see (and sometimes comment), not a transfer of ownership.

## Visibility levels (schema + brief)

| Level | Intent |
| --- | --- |
| Private | Only owner (default) |
| Selected | Explicit users in `game_shares` |
| Friends | Accepted friends (read policy at query time) |
| Public | Discoverable to anyone in-app (exact discovery UX **not specified**) |

Setup wireframe shows Private as default—aligned.

## Actors and capabilities

### Owner (recorder)

- Creates and owns the game.
- Chooses visibility and selected shares.
- Can grant `can_comment` on selected shares.
- Controls responses to removal/anonymization requests (**workflow details not fully specified**).

### Opponent

- May be a name-only OTB opponent or a linked `opponent_user_id`.
- With an account: can **save a copy** (`source_game_id`) and get puzzles from **their** mistakes on that copy.
- Can **request removal or anonymization** of their identity from the owner’s game.

### Friends / selected people

- View per visibility rules.
- Comment only when allowed (`can_comment` or a future coach permission).

### Human coaches (v1)

- **Not** a separate account type yet.
- Practical path: owner shares with the coach user and enables comments.
- Dedicated **coach account experience** is **later** (student lists, coach-first UX, etc.).

### AI coach

- Not a “share target.”
- System-generated notes for the owner’s review (and possibly for people who can already view the game—**not specified** whether AI notes are visible to sharees).

## Copying games

- Opponent copy creates a new game row owned by the opponent, pointing at the source.
- **Must decide:** deep-copy moves/analysis vs regenerate analysis; puzzles must belong to the copy’s owner.
- Privacy: copying a private game should only happen through an allowed share/opponent path—not via guessing ids.

## Removal and anonymization

- `removal_requests` tracks pending / approved / declined.
- `opponent_anonymized` flag on games.
- **Gaps:** request type (remove vs anonymize), what fields get scrubbed, effect on public listings, effect on already-made copies, and who can approve (owner only?).
- Legal/compliance copy (retention, export, delete account) is **not specified**—needed before a real public launch; less blocking while you are the only user, but design flags now so schema can grow.

## Comments

- Human comments attach to a game ply.
- Moderation (edit/delete by owner, report abuse) is **not specified**.
- AI vs human must be distinguishable in data and UI.

## Wireframe “Shared” tab

- Games list has **All / Shared**.
- **Assumption:** Shared means games others shared with you (inbox), not only games you marked shareable. Confirm when building the list queries.

## What “private” must mean in practice

- Not listed publicly.
- Not readable by id for non-owners without a share grant.
- Server enforces access; client hiding UI is not enough.

## Later: coach accounts

When coach accounts arrive, expect:

- Explicit student↔coach relationship.
- Coach inbox of shared games.
- Permissions distinct from “friend.”
- Avoid baking “friends only” into APIs in a way that cannot express coach links later.
