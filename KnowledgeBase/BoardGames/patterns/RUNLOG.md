# patterns — run log

One line per weekly `/synthesize-patterns` pass, appended by the pass
itself (see `.claude/commands/synthesize-patterns.md` §Procedure 5).
No-ops log too — a missing line means the job never engaged; a "no-op"
line in a week where `games/` changed is a bug.

Format:
`- <YYYY-MM-DD>: <changed-game-slugs or "no game dirs changed">; <N> pattern doc(s) created, <M> updated, <K> wishlist append(s)`

- 2026-07-05: (retroactive note, written 2026-07-09 during harness setup)
  the first scheduled pass ran 18 turns and committed nothing despite
  game-dir changes that week (quacks scout landed 06:07 that morning) —
  likely the unscoped `git log --stat` was drowned by the 1,692-file
  Dawncaster import. The procedure now scopes the log to
  `KnowledgeBase/BoardGames/games` and requires this RUNLOG line every
  pass. No pattern docs exist yet; next pass should treat the whole
  corpus as changed.
- 2026-07-19: whole corpus treated as changed (first real pass — no prior
  pattern docs existed); all 18 games surveyed. 26 pattern doc(s) created
  (17 better-if-label docs covering every label with corpus evidence,
  kingmaking excluded for zero evidence; 9 major-mechanic docs for
  mechanics appearing in 5+ games — hand-management, variable-player-powers,
  cooperative-game, solo-solitaire-game, deck-building, campaign-game,
  dice-rolling, deck-bag-and-pool-building, variable-setup), 0 updated,
  3 wishlist append(s). Ten thinner mechanics (2-3 game occurrences:
  point-to-point-movement, simultaneous-action-selection, action-points,
  multi-use-cards, race, push-your-luck, catch-up-mechanism,
  action-retrieval, grid-movement, modular-board) were deliberately
  deferred rather than forced into wafer-thin docs — revisit once more
  games accumulate mechanic-specific reception evidence. kingdom-death-monster
  and too-many-bones are still needs_followup on their reception docs;
  every pattern doc citing either is status: draft, not verified.
- 2026-12-20: 7-wonders-duel, eclipse-second-dawn-for-the-galaxy,
  great-western-trail, through-the-ages, frosthaven,
  the-lord-of-the-rings-duel-for-middle-earth; 4 pattern doc(s) created
  (card-play-conflict-resolution, race, area-majority-influence,
  engine-building — each thin, 1-2 contributing games), 14 updated
  (component-clarity, strategic-depth, player-interaction, expansion-bloat,
  randomness, balance-faction-asymmetry, setup-teardown, onboarding,
  downtime, campaign-progression, accessibility, dice-rolling,
  variable-setup, campaign-game), 3 wishlist append(s). strategic-depth's
  confidence dropped from medium to low this pass, a weakest-link artifact
  of one new low-confidence 7-wonders-duel citation, not a broad evidence
  downgrade. Note for a future audit/librarian pass: this RUNLOG shows a
  roughly five-month gap between the 2026-07-19 pass and this one with no
  intervening no-op lines, even though the corpus grew well beyond the 18
  games the first pass surveyed — per this file's own rule, a missing line
  means the job never engaged during that window. This pass covered only
  the 8-day window per the standard procedure and did not attempt to
  retroactively synthesize everything added in the gap.
