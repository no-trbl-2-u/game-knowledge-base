---
okf_version: 0.2
type: sources
game:
  title: "A Feast for Odin"
  slug: "a-feast-for-odin"
  bgg_id: 177736
  publisher: "Feuerland Spiele"
  year: 2016
  weight: null
  edition: "English retail base game; second-edition rules PDF retrieved from Feuerland Spiele"
scope: "base game"
mechanics: [dice-rolling, end-game-bonuses, grid-coverage, income, resource-management, tile-placement, variable-setup, worker-placement]
sources:
  - id: "src-001"
    title: "A Feast for Odin English second-edition rulebook"
    url: "https://www.feuerland-spiele.de/fileadmin/game/Ein_Fest_fuer_Odin/ODIN_EN_rules_2nd_Web.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Official English governing rules; exact static receipt is in evidence.json."
  - id: "src-002"
    title: "Ave Uwe: A Feast for Odin Game Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/a-feast-for-odin/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Independent reception review, published 2016-11-24."
  - id: "src-003"
    title: "A Feast for Odin official hero image"
    url: "https://www.feuerland-spiele.de/fileadmin/game/Die_Daenen/Odin_Daenen_HS.jpg"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Official product asset; reduced derivative retained in the private visual packet."
  - id: "src-004"
    title: "A Feast for Odin official title artwork"
    url: "https://www.feuerland-spiele.de/fileadmin/user_upload/EN_ODIN_title1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Official title asset; reduced derivative retained in the private visual packet."
  - id: "src-005"
    title: "A Feast for Odin four-player setup image — Meeple Mountain"
    url: "https://www.meeplemountain.com/wp-content/uploads/2017/05/4-player-setup-1.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Independent review image; reduced derivative retained in the private visual packet."
  - id: "src-006"
    title: "A Feast for Odin Wikipedia wikitext identity record"
    url: "https://en.wikipedia.org/w/api.php?action=parse&page=A_Feast_for_Odin&prop=wikitext&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Identity receipt for designer, year, publisher, and BGG-linked identity."
  - id: "src-007"
    title: "A Feast for Odin Wikipedia plain-text extract"
    url: "https://en.wikipedia.org/w/api.php?action=query&titles=A_Feast_for_Odin&prop=extracts&explaintext=1&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Identity and high-level mechanics receipt."
confidence: high
status: verified
---

## Summary

The packet uses one official governing rulebook, one independent written review, two official visual assets, one independent setup photograph, and two identity receipts. The rulebook is the authority for rules claims; Meeple Mountain is used for reception and review observations, not as a substitute for the rules.

## Source-backed facts

- Claim: The official rules receipt is a static English PDF captured from the Feuerland Spiele domain.
  Source: src-001
  Evidence: The receipt records HTTP 200, application/pdf, 17,912,561 bytes, and an exact SHA-256.
  Confidence: high

- Claim: Meeple Mountain is a separate organizational domain from the official rules source and supplies independent reception evidence.
  Source: src-002
  Evidence: The review is hosted at meeplemountain.com and reports both positive design observations and friction around onboarding, pacing, direct interaction, table space, and cards.
  Confidence: high

- Claim: Visual references are reduced derivatives rather than retained source-resolution assets.
  Source: src-003, src-004, src-005
  Evidence: Each source receipt records a retrieved image asset, while the packet retains only reduced WebP derivatives and a contact sheet.
  Confidence: high

## Open questions

- No BGG rating or complexity value is asserted; the game index therefore uses `weight: null`.
- Dynamic HTML transport metadata may change on replay; the cited review identity and excerpts are the load-bearing evidence.
