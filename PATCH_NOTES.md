# Jokers' Gambit — Patch Notes

## v4.2 — 2026-06-13

### New Rules
- **Score-based threshold win (1.2):** Threshold completion is now checked mid-turn
  from any scoring source (manual play, Golden/Flush auto-scores, streak bonuses).
  At T1/T2 reaching the target completes immediately; at T3 it also requires all 8
  hands marked. Implemented via `checkThresholdWin()` (called after each scoring
  event and once per frame in MAIN).
- **Turn resolution order (1.3):** The attack penalty is now deducted *before* the
  played hand's award is credited. The play handler calls `resolveAttackMsg()`
  (penalty) then `Scoring.apply_award` (award).
- **Attack-match streak (1.1):** Tracked on `S.meta.streak` and shown in the HUD.
  A scored hand matching the current attack increments it (once per turn); a missed
  attack resets it; every 3rd match grants a bonus joker. Extra turns are excluded
  from streak evaluation entirely.

### Joker Fixes & Reworks
- **Steal (2.1):** The two revealed jokers are now always different ids (drawn from
  different pool positions; falls back to 1 if the pool truly has a single unique
  id). The non-kept joker is shown greyed in the active-jokers corner, disabled for
  the threshold, and returns to the pool on threshold advance.
- **Food Joker (2.2):** Now activates on *acquisition* — shown active in the corner,
  draws 3 cards into hand, and raises the card hand cap by +3 (14→17). On *use* the
  +3 cap bonus is removed (cards already in hand stay and don't regenerate).
  `food_passive` applies +3 (not +1).
- **The Architect (2.3):** Playing the building site is now a one-time action — the
  site and the Architect itself are cleared immediately after.
- **Fibonacci (2.4 in v1 / 2.13):** Stores the marked-hand count at acquisition as a
  card badge; on use awards that many jokers (0–8), bypassing the joker hand cap.
- **Four of Clubs (2.5):** The +6/club-or-4 bonus (doubling per threshold) is inert
  until the joker is explicitly used; after use it shows as active in the corner and
  the bonus applies.
- **Galaxy Joker (2.6):** Now also resets the score to 0 (in addition to clearing the
  checklist) and applies ×1.5 for the rest of the threshold.
- **Peacock Joker (2.7):** Extra turns do not increment the turn counter (shows
  "Extra") and do not count toward the every-5-turns tally (extra turns leave
  `GS.turn` unchanged, so the modulo tally skips them).
- **Golden Joker (2.8):** Auto-score is now NORMAL points; a same-turn manual copy of
  the same hand scores DOUBLE (order swapped). The auto-score now counts toward the
  streak and triggers a mid-turn threshold win when applicable (handled even when
  Golden fires on acquisition, via a pending flag processed in `love.update`).
- **The Flush (2.9):** Reworked to instantly score a Flush's award at the current
  threshold on use (doubled if the current attack is also Flush) — no cards needed.
  Counts toward the streak and the threshold-win check; the joker is consumed.
- **Cybernetic (2.10):** Rebuilt. Each of its 3 turns randomly picks 2 *different*
  hand types and assigns Double/Protected/Lose at 40/40/20 (no "Normal"). Conditions
  re-roll every turn via a 3-turn schedule. Double = ×2 award; Protected = auto-block
  if it's the attack target; Lose = the hand loses its T1 base penalty in points when
  played. Colour-coded in the checklist; shown in the corner; does not carry across
  thresholds.

### Bug Fixes
- **Game Over (3.1):** Now triggers when the deck and discard are both empty and the
  hand can't be refilled (checked after a play refill, after discard/draw, and at
  turn start). Does not trigger while the discard pile still has cards.
- **Threshold-transition streak (3.2):** The streak (and any milestone joker) for the
  hand that completes a threshold is resolved before the transition, because the
  attack/streak now resolve before the mid-turn win check.
- **Eye Joker crash (3.3):** `resolve_eye` guards against a nil `pool` (`state.jokers.pool or {}`),
  and the pool is always materialized before the overlay opens.

### Balance Updates
- **T4+ attack probabilities (4.1):** T4 and all higher thresholds now share one
  table: High Card 11, Pair 12, Two Pair 12, Three of a Kind 13, Flush 14,
  Straight 13, Full House 14, Four of a Kind 11 (sums to 100).
- **Rarity draw weights (4.2):** T1–T3 use 29/24/18/13/10/6; T4+ uses the harder
  33/27/20/10/6/4. The weighted draw selects the table by current threshold.

### Tests
- Updated: Cybernetic (schedule/D-P-L), The Flush (instant score), Four of Clubs
  (activate-on-use), Golden (normal-then-double).
- Added: T4+ attack probabilities + sum, T4+ rarity weights, Steal distinct ids,
  Galaxy score reset, and a v4.2 save/load round-trip for the new state
  (`streak`, `fourofclubs_active`, `food_acquired`, `fib_counts`, `steal_disabled`,
  `pool`).

### Notes / Not Headless-Testable
- Peacock turn-loop sequencing (2.7) and the mid-turn win overlay (1.2) live in
  `main.lua`'s update/turn loop, which requires LÖVE and isn't exercised by the
  headless suite — verified by inspection (consistent with existing M4 notes).
- Food's +3 applies to the **card** hand cap (HAND_MAX), per 2.2/v1 §2.9.

## v4.3 — 2026-06-14

### New Rule
- **Active joker effects fully reset on threshold advance.** A new
  `Jokers.reset_active_effects(S)` (jokers.lua) clears the entire timed-effect
  list (`S.active_effects`: anti-shield, purge, cybernetic, galaxy multiplier),
  all `_pending` choice flags (steal/acrobat/eye/angel/purge), and every
  per-threshold flag (architect, peacock + tally, cute, flush, trader,
  fourofclubs, golden double/streak). Called from `advanceThreshold()` after
  `mergePilesIntoDeck()`. This supersedes the old `no_carry` partial clear —
  nothing carries over now (e.g. Purge's previously-carrying immunity is cleared).

### Bug Fixes
- **Steal Joker (2):** (2a) The choice overlay is now fully **modal** — Escape/C
  and all other keys are ignored while `steal_choice_pending`; the player must
  click one of the two offered jokers. (2b) The two options are now drawn with
  **equal probability across all rarities** — candidates come from the full
  drawable registry id set (`Jokers.eligible_steal_ids`, excludes hidden jokers
  and jokers already in hand), not the rarity-weighted pool. Normal joker
  acquisition still uses the weighted pool.
- **Food Joker (3):** (3a) Now shows a "🍔 Food Joker active (cap +3)" indicator
  in the corner alongside Peacock/Galaxy/Anti-Joker. (3b) On use/dismissal it
  permanently adds **3 randomly generated standard cards** to `deck.cards` and
  shuffles the deck (the acquisition +3-cards-to-hand / cap +3 behaviour is
  unchanged).
- **Architect Joker (4):** Building site and active indicator now persist after
  activation and only close on **P**. Playing the site now resolves as the turn's
  action: it scores, can block the matching attack (penalty resolved first per
  the turn order), counts toward the streak, then advances the turn.
- **Fibonacci Joker (5):** Confirmed working — stores the checked-category count
  at acquisition (`fib_counts`, shown as a corner badge), awards that many jokers
  on use (clamped to 8) bypassing the 5-cap. Over-cap jokers don't regenerate
  because `current_hand_cap` stays 5, so normal gains refuse while the hand is
  above 5 (`Jokers.overcap_count` exposes the surplus for UI/saves).
- **Peacock Joker (6):** Extra turns no longer count toward the 5-turn tally and
  the turn number no longer skips. The tally now lives in
  `Jokers.peacock_on_turn(state, isExtra)`, which increments only on real turns
  and grants on every 5th; `GS.turn` still only increments on non-extra turns.
- **Golden Joker (7):** Using Golden now increments the streak, and the follow-up
  double-points hand also increments it (the per-turn streak cap was removed, so
  both steps count).
- **Game Over (8):** Now triggers only when the deck **and** discard are empty
  **and** the hand is empty. Cards in hand remain playable after the deck runs
  out (`Deck.is_game_over(deck, hand_size)`).
- **`resolve_eye` crash (9):** Added nil guards on `state.jokers` and
  `state.jokers.pool`; returns `{ ok=false }` instead of crashing when the pool
  is nil.

### Balance / Data (verified, unchanged)
- T4+ attack probabilities: High Card 11, Pair 12, Two Pair 12, Three of a Kind
  13, Flush 14, Straight 13, Full House 14, Four of a Kind 11 (sum 100).
- Pool rarity weights (T1–T3): Common 29, Uncommon 24, Rare 18, Epic 13,
  Legendary 10, Mythic 6.

### Tests
- Updated the Steal tests for the equal-weight model (no pool consumption); added
  v4.3 tests: #1 threshold reset of active effects, #4 Peacock tally, #5
  resolve_eye nil guard, #6 game-over condition, and #2/5.6 equal-weight Steal
  candidates. Full suite green.

### Notes / Not Headless-Testable
- Steal overlay modality (2a) and the Architect P-play turn advance (4) live in
  `main.lua` input/turn loop; verified by inspection. The underlying logic
  (equal-weight candidates, reset, peacock tally, game-over predicate) is unit
  tested.

## v4.4 — 2026-06-14

### Fibonacci Joker (complete rework to the spec's exact contract)
- **Step A (acquisition):** When Fibonacci enters `S.jokers.hand`, the number of
  `true` entries in `GS.playedHands` is frozen into a single field
  `S.jokers.fibonacci_stored_count` (clamped 0..8). It does not change as more
  hands are played afterward. (Replaces the previous FIFO `fib_counts` list.)
- **Step B (display):** The Fibonacci card shows `fibonacci_stored_count` as a
  top-right badge (`fibBadgeFor` in main.lua).
- **Step C (use):** Pressing J awards exactly `fibonacci_stored_count` jokers via
  `Jokers.gain_from_pool(S, count, rng, _, {allow_overflow=true})`, then clears
  the stored count (the joker is consumed).
- **Step D (cap bypass / overcap):** Fibonacci may push the hand above 5. The
  surplus is tracked in `S.jokers.overcap_count` (kept in sync by
  `Jokers.sync_overcap`, called after every gain and after `Jokers.use`). While
  `overcap_count > 0` (equivalently hand > 5) normal pool gains refuse to land, so
  over-cap jokers don't regenerate; the count falls automatically as the hand
  drops back to ≤ 5, at which point normal gains resume.
- **Step E (save/load):** `fibonacci_stored_count` and `overcap_count` are now
  included in the save snapshot and restored on load.

### Fibonacci Joker — the real root cause (acquisition was bypassed)
- The acquisition side-effects (freezing the count, and Golden auto-firing) only
  ran inside `Jokers.gain_joker`. But jokers also enter the hand via the **debug
  inject menu** (`table.insert` directly) and via **Steal/Angel** — those paths
  bypassed it, so an injected/stolen Fibonacci had **no stored count and awarded
  0** (this is the "nothing changed" symptom when testing via the menu).
- Fix: extracted `Jokers.on_acquire(state, jid, ctx)` (freezes Fibonacci's count,
  fires Golden) and call it from **every** path a joker enters the hand —
  `gain_joker`, the debug inject menu, `resolve_steal`, and `resolve_angel`. The
  badge and on-use award now work regardless of how Fibonacci was obtained.

### Peacock Joker — actual turn-skip fix (previous "fix" was racy)
- The earlier approach scheduled the extra turn inside `nextTurn` (turn START)
  and fired it from `love.update`. That fired the extra **immediately after the
  next real turn was set up**, overwriting/consuming it — so `GS.turn` skipped
  (24 → Extra → 26). This was a genuine bug, not "already correct."
- Fix: the extra turn is now decided at turn **END** in a new `endTurnAdvance()`.
  `Jokers.peacock_should_extra(S)` is called once per real-turn end (never on an
  extra turn); on every 5th real turn it returns true and `endTurnAdvance` calls
  `nextTurn(true)` to **insert** an extra turn (GS.turn frozen). The following
  turn-end always resumes with `nextTurn(false)` (GS.turn += 1). Result:
  Turn 24 → Extra → Turn 25, no skip; extra turns never count toward the tally.
  The `love.update` scheduling block and `peacock_extra_pending` race are gone.

### Tests
- Reworked the Fibonacci acquisition test and the save/load round-trip to use
  `fibonacci_stored_count` / `overcap_count`.
- Added a v4.4 Fibonacci end-to-end test: stored count freezes at acquisition;
  use awards that many past the cap; `overcap_count` tracks the surplus; normal
  gains are blocked while over cap and resume once the hand drops to ≤ 5.
- Rewrote the Peacock tally test for `Jokers.peacock_should_extra` (grants on the
  5th and 10th real turn; never increments without `peacock_active`).
- Made the "turn flow" (one-joker-per-turn) test deterministic (it previously
  depended on which random joker was drawn, an occasional false failure).
