---
okf_version: 0.2
type: rule_category
game:
  title: "Arkham Horror: The Card Game"
  slug: "arkham-horror-the-card-game"
  bgg_id: 205637
  publisher: "Fantasy Flight Games"
  year: 2016
  weight: null
  edition: "core set / revised product line referenced"
scope: "base game"
mechanics: [action-points, campaign-game, cooperative-game, deck-bag-and-pool-building, deck-building, hand-management, solo-solitaire-game, variable-player-powers]
sources:
  - id: "src-003"
    title: "Arkham Horror: The Card Game — Learn to Play PDF"
    url: "https://images-cdn.fantasyflightgames.com/filer_public/dd/78/dd7818fe-0c9a-4a6c-b685-e32ab55b1702/ahc60_learn_to_play_web.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-07-10"
    notes: "Official Learn to Play PDF."
  - id: "src-004"
    title: "ArkhamDB — Rules"
    url: "https://arkhamdb.com/rules"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-02"
    notes: "Retried in the 2026-12-02 librarian pass per the scout-report's alternate_source followup for the blocked official Rules Reference PDF (src-009): the mirror loaded successfully and supplied quotable chaos-token and phase-order text."
confidence: medium
status: verified
---

## Summary

The edge-case surface is large: timing conflicts, card text interpretation, deckbuilding options, campaign transfer, and FAQ updates are explicitly pushed into the Rules Reference layer rather than the Learn to Play layer.

## Source-backed facts

- Claim: The official Learn to Play defers advanced topics to the Rules Reference.
  Source: src-003
  Evidence: The Rules Reference addresses "more advanced topics such as the interpretation of card text, the resolution of timing conflicts, and a detailed phase sequence."
  Confidence: high
- Claim: ArkhamDB presents its rules page as a Rules Reference replica with FAQ/expansion updates.
  Source: src-004
  Evidence: "This page contains a replica of the Rules Reference" and includes "updates to the Rules Reference" from expansions and official FAQ.
  Confidence: medium
- Claim: ArkhamDB's table of contents exposes many edge-case domains.
  Source: src-004
  Evidence: Table of contents includes "Appendix I: Initiation Sequence," "Appendix II: Timing and Gameplay Phase Sequence," "Deckbuilding Options," and "Campaign Play."
  Confidence: medium
- Claim: A revealed chaos token's numerical modifier applies directly to the tested skill value.
  Source: src-004
  Evidence: "that modifier is applied to the investigator's skill value for this test."
  Confidence: medium
- Claim: Committing cards and computing the modified skill value still happen even when a test is already decided by automatic success or failure.
  Source: src-004
  Evidence: "Cards may still be committed to the test, and the investigator's total modified skill value is still determined."
  Confidence: medium
- Claim: The round's phase order places the Mythos phase before the Investigation phase.
  Source: src-004
  Evidence: Appendix II lists "I. Mythos phase" followed by "II. Investigation phase."
  Confidence: medium

## Rules / Mechanics

- Treat timing and card-text disputes as Rules Reference problems, not Learn to Play problems.
- Because the game is expandable, FAQ drift and expansion rules require periodic audit.

## Open questions

- The official Rules Reference PDF itself remains blocked (HTTP 503 from images-cdn.fantasyflightgames.com as of 2026-12-02); ArkhamDB's mirror is the retrievable substitute. Appendix II's detailed phase-by-phase timing and the full chaos-token procedure (ST.3 and beyond) were not within the excerpted text and remain open for a deeper pass.
