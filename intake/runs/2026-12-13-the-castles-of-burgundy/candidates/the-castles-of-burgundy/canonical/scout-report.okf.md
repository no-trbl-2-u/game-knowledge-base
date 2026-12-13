---
okf_version: 0.2
type: scout_report
game:
  title: "The Castles of Burgundy"
  slug: "the-castles-of-burgundy"
  bgg_id: 84876
  publisher: "alea / Ravensburger"
  year: 2011
  weight: null
  edition: "Base game rules; English Special Edition rulebook used as the governing rules receipt"
scope: "base game"
mechanics: [action-selection, dice-rolling, income, modular-board, race, resource-management, set-collection, tile-placement, variable-player-powers]
sources:
  - id: "src-001"
    title: "The Castles of Burgundy Special Edition rulebook — Awaken Realms"
    url: "https://awakenrealms.com/images/download/CoB/CoB_Rulebook_285x210mm%20%5B28%20pages%5D.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-13"
    notes: "Governing rules and visual source."
  - id: "src-002"
    title: "The Castles of Burgundy Review — The Thoughtful Gamer"
    url: "https://thethoughtfulgamer.com/2018/02/19/castles-burgundy-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent design analysis."
  - id: "src-003"
    title: "The Castles of Burgundy Review — Tabletop Gaming"
    url: "https://www.tabletopgaming.co.uk/Reviews/the-castles-of-burgundy-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent reception and edition context."
  - id: "src-004"
    title: "The Castles of Burgundy — The Dice Tower"
    url: "https://dicetower.com/board-game/84876"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent identity and rules synopsis."
confidence: high
status: verified
---

## Summary

The wishlist-first scout selected this released physical tabletop game after skipping the standing Quarriors exclusion and deduplicating Dune: Imperium — Uprising, Star Wars: Rebellion, Gloomhaven: Jaws of the Lion, Gaia Project, Twilight Struggle, and The Lord of the Rings: Duel for Middle-earth, all of which already had canonical or intake history. The packet is staged at `ready_for_audit`; it is not approved, promoted, or canonical.

## Source-backed facts

- Claim: The candidate has a retrievable official governing rulebook and independent reception outside the official domain and outside BGG.
  Source: src-001, src-002, src-003, src-004
  Evidence: The PDF receipt returned HTTP 200 with exact static bytes; the three independent HTML receipts returned HTTP 200 from distinct non-BGG domains.
  Confidence: high

- Claim: The packet publishes one bounded governing rules document and 34 explicitly source-backed factual entries without manufacturing a component, tile, rating, or complexity denominator.
  Source: src-001, src-002, src-003, src-004
  Evidence: The manifest records rules 1/1 and factual `known_total: null`; canonical files omit unsupported exhaustive counts and every published fact carries a source triplet.
  Confidence: high

## Retrieval path

1. Inspected live open PRs and found none; the closed PR #98 REVISE was ignored because it is closed and its disposition is not a current open-PR repair authority.
2. Read the unchecked physical-tabletop wishlist top-down. Quarriors remained excluded. Dune, Star Wars, Gloomhaven: Jaws of the Lion, Gaia Project, and Twilight Struggle were already represented by canonical or intake history. The Lord of the Rings: Duel for Middle-earth was also already represented by the latest promoted run. The Castles of Burgundy was the first unchecked physical entry without a matching canonical, intake, branch, or open PR record.
3. Retrieved the official Awaken Realms English rulebook PDF, The Thoughtful Gamer review, Tabletop Gaming review, and The Dice Tower identity/rules synopsis.
4. Captured exact receipts. The PDF and derived visual bytes are static hashes; the HTML receipts preserve final URLs, source identity, excerpts, timestamps, and observed transport metadata.
5. Rendered four reduced WebP page-overview derivatives and a contact sheet from noncontiguous rulebook pages. Foreground visual inspection found four distinct, nonblank panels: cover identity, expansion/component overview, base-game introduction/setup, and phase/round/action structure.

## Coverage ledger

The rules ledger contains the one retrieved official core rules document: recorded 1, known_total 1, percent 100. The factual ledger contains 34 explicitly source-backed entries; its denominator is unknown, so percent is null. No count is inferred for the full tile inventory, ratings, complexity, or reception population.

## Strongest rules lesson

The official rules convert each pair of dice into two actions while allowing workers to shift results and tile effects to create additional actions or resources. The tactical puzzle is therefore not simply rolling well; it is preserving future placement options while exploiting immediate region and tile rewards.

## Strongest reception signal

The Thoughtful Gamer praises the way dice narrow analysis without making outcomes feel arbitrary, while Tabletop Gaming emphasizes the breadth of options in quick turns and notes that setup and phase resets are fiddly. These are independent reviewers' testimonies, not a population-wide verdict.

## Top better-if opportunities

1. randomness — preserve the dice as an option limiter while ensuring workers and tile powers keep poor rolls actionable.
2. strategic-depth — teach the tension between immediate region bonuses, turn order, goods, and long-term tile powers.
3. setup-teardown — reduce the burden of sorting many tile types and resetting the board between five phases.
4. onboarding — present the four action types and tile-color powers in a first-game reference that does not require repeated rulebook lookup.

## Open questions

- BGG rating and complexity weight are not claimed because BGG was used only as a discovery locator in this run.
- The packet excludes expansion-specific content despite the Special Edition rulebook containing it.
- The independent sources are favorable but do not establish a measured balance result or exhaustive reception sample.
