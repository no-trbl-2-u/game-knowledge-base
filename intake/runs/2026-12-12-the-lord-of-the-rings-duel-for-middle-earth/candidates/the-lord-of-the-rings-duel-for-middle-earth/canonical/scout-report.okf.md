---
okf_version: 0.2
type: scout_report
game:
  title: "The Lord of the Rings: Duel for Middle-earth"
  slug: "the-lord-of-the-rings-duel-for-middle-earth"
  bgg_id: 421006
  publisher: "Repos Production"
  year: 2024
  weight: null
  edition: "English first edition, 2024"
scope: "base game"
mechanics: [action-selection, area-majority-influence, card-play-conflict-resolution, income, point-to-point-movement, race, resource-management, set-collection, tableau-building]
sources:
  - id: "src-001"
    title: "The Lord of the Rings: Duel for Middle-earth — Repos Production game page"
    url: "https://www.rprod.com/en/games/duel-for-middle-earth"
    kind: publisher_page
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Identity and official download inventory."
  - id: "src-002"
    title: "Repos Production English rulebook"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/rules/7dume-en01-rules-1725540544zdnes.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Governing rules receipt."
  - id: "src-003"
    title: "The Lord of the Rings: Duel for Middle Earth Review — Board Game Quest, Tony Mastrangeli"
    url: "https://www.boardgamequest.com/the-lord-of-the-rings-duel-for-middle-earth-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-12"
    notes: "Independent reception receipt."
  - id: "src-004"
    title: "Repos Production official box asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-box-left-com-1720766648ANnXb-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Visual receipt."
  - id: "src-005"
    title: "Repos Production official component spread asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-content-com-1725538987pm0hK.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Visual receipt."
  - id: "src-006"
    title: "Repos Production official Middle-earth board asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-map-1727945322WDf6Y.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Visual receipt."
  - id: "src-007"
    title: "Repos Production official alliance-token asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-matos-races-1727945327aF7cN.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Visual receipt."
confidence: high
status: verified
---

## Summary

The wishlist-first scout selected this released physical tabletop game after skipping the standing Quarriors exclusion and deduplicating the earlier Dune: Imperium — Uprising, Star Wars: Rebellion, Gloomhaven: Jaws of the Lion, Gaia Project, Twilight Struggle, and Castles of Burgundy work already represented by canonical records, intake runs, branches, or PRs. The packet is staged at the `ready_for_audit` boundary; it is not approved, promoted, or canonical.

## Source-backed facts

- Claim: The candidate has a retrievable official game page, a complete English governing rulebook, and an independent review outside the publisher domain.
  Source: src-001, src-002, src-003
  Evidence: The page returned HTTP 200 and links the Rules downloads; the English PDF returned HTTP 200 with an exact static receipt; Board Game Quest returned HTTP 200 with an independently authored review.
  Confidence: high

- Claim: The evidence ledger records one bounded governing document and forty source-backed factual entries without manufacturing a component, card, rating, or complexity denominator.
  Source: src-001, src-002, src-003
  Evidence: The manifest records rules 1/1 and factual `known_total: null`; the canonical files publish only claims tied to the registered receipts.
  Confidence: high

## Retrieval path

1. Inspected live open PRs and found none; the closed PR #98 REVISE was ignored under the current-head and open-PR rules.
2. Read the unchecked wishlist top-down. Quarriors remained excluded. Dune, Star Wars, Gloomhaven: Jaws of the Lion, and Gaia were already canonical or staged; Twilight Struggle and Castles of Burgundy were already represented by intake/branch history. This candidate was the first unchecked physical entry without a matching canonical, intake, branch, or PR record.
3. Retrieved the official Repos Production page, its linked English PDF, one independent Board Game Quest review, and four official visual assets.
4. Extracted the static rules PDF with `pdftotext`; retained short excerpts with page/section locators. Static PDF and image receipts preserve exact observed bytes and SHA-256. Dynamic HTML receipts preserve final URL, source identity, cited excerpt, and transport metadata.
5. Rendered four reduced WebP derivatives and a contact sheet. Visual inspection found four distinct, nonblank panels: box identity, component spread, Middle-earth board, and alliance tokens.

## Coverage ledger

The rules ledger contains the one retrieved official core rulebook: recorded 1, known_total 1, percent 100. The factual ledger contains 40 explicitly source-backed entries; its denominator is unknown, so percent is null. No count is inferred for cards, components, ratings, or complexity.

## Strongest rules lesson

The rulebook makes three races compete in the same small space: the Quest track, the six-Race support set, and the seven-region map. A player can win immediately by completing any one of them, so taking a card is also a decision about which clock to accelerate or obstruct.

## Strongest reception signal

Board Game Quest praises the way the Ring hunt and Middle-earth area control replace abstractions from 7 Wonders: Duel, while warning that the game is more confrontational and that the two sides differ little beyond army color. This is one reviewer's testimony, not a population-wide verdict.

## Top better-if opportunities

1. balance-faction-asymmetry — preserve the distinct goals without leaving the sides feeling interchangeable.
2. onboarding — teach the three victory clocks and card-color functions before the tactical exceptions.
3. strategic-depth — surface how Fortress placement, Race symbols, and Ring movement compete for the same turns.
4. accessibility — retain the rules' colorblind symbols and make the map's conflict state equally legible.

## Open questions

- BGG rating and complexity weight are not claimed because no rating receipt was retrieved in this run.
- The packet excludes the Allies expansion, the Grond and Shire goodies, and any later printing differences.
- The single independent review is favorable but cannot establish broad player reception or a measured balance result.
