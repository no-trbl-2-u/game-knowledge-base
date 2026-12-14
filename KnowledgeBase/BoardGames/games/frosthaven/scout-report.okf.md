---
okf_version: 0.2
type: scout_report
game:
  title: "Frosthaven"
  slug: "frosthaven"
  bgg_id: 295770
  publisher: "Cephalofair Games"
  year: 2022
  weight: null
  edition: "English base game; current product-page scope"
scope: "base game"
mechanics: [action-selection, campaign-game, cooperative-game, hand-management, point-to-point-movement, resource-management, variable-player-powers, variable-setup]
followups: []
sources:
  - id: "src-001"
    title: "Frosthaven official product page — Cephalofair"
    url: "https://cephalofair.com/products/frosthaven-bundles"
    kind: publisher_page
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Official product and support surface."
  - id: "src-002"
    title: "Frosthaven Rulebook — official product-page linked PDF"
    url: "https://gusandco.net/wp-content/uploads/2023/06/fh-rule-book.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Static governing rules receipt."
  - id: "src-003"
    title: "Frosthaven Errata — Cephalofair"
    url: "https://cephalofair.com/pages/frosthaven"
    kind: errata
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Current publisher errata surface."
  - id: "src-004"
    title: "Frosthaven Review — Board Game Quest"
    url: "https://www.boardgamequest.com/frosthaven-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-14"
    notes: "Independent review receipt."
  - id: "src-005"
    title: "Frosthaven Board Game Review — IGN"
    url: "https://www.ign.com/articles/frosthaven-board-game-review"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-14"
    notes: "Independent review receipt."
  - id: "src-006"
    title: "Frosthaven product box image — Cephalofair"
    url: "https://cephalofair.com/cdn/shop/files/Product-Frosthaven-main-image.jpg?v=1780958335&width=600"
    kind: image
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Visual receipt."
  - id: "src-007"
    title: "Frosthaven play surface image — Cephalofair"
    url: "https://cephalofair.com/cdn/shop/files/Frosthaven_SHP_20482048.jpg?v=1780684969&width=600"
    kind: image
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Visual receipt."
  - id: "src-008"
    title: "Frosthaven component image — Cephalofair"
    url: "https://cephalofair.com/cdn/shop/products/Frosthaven_Creative_Final_3of15.jpg?v=1781023769&width=1080"
    kind: image
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Visual receipt."
  - id: "src-009"
    title: "Frosthaven game-state image — Cephalofair"
    url: "https://cephalofair.com/cdn/shop/products/Frosthaven_Creative_Final_4of15.jpg?v=1780688899&width=1080"
    kind: image
    provenance: official
    retrieved_at: "2026-12-14"
    notes: "Visual receipt."
confidence: high
status: verified
---

## Scout objective

Document the top eligible physical tabletop wishlist candidate after skipping already-covered Dune: Imperium – Uprising, Star Wars: Rebellion, Gloomhaven: Jaws of the Lion, and Gaia Project, skipping branch-held Castles of Burgundy / Through the Ages work, and excluding Quarriors under standing instruction.

## Source-backed facts

- Claim: Frosthaven has an official rules surface outside BGG and a current publisher errata surface.
  Source: src-001, src-002, src-003
  Evidence: The Cephalofair product page links the Rulebook and Errata surfaces; the linked PDF returned HTTP 200 with a static SHA-256 receipt, and the errata page exposed first-printing corrections.
  Confidence: high

- Claim: The packet spans at least two non-BGG organizational domains and includes independent reception.
  Source: src-001, src-002, src-004, src-005
  Evidence: Official material is published by Cephalofair and linked to a Gus & Co PDF host; reception is independently published by Board Game Quest and IGN.
  Confidence: high

- Claim: The packet publishes no exhaustive component or campaign-content denominator.
  Source: src-001, src-004, src-005
  Evidence: The official page gives broad feature counts and reviews discuss campaign scale, but no complete inventory was retrieved; manifest factual `known_total` remains null.
  Confidence: high

## Retrieval notes

The product, errata, review, and visual HTML/image surfaces were retrieved on 2026-12-14. The rulebook PDF and all four source images were checked as static artifacts with exact byte lengths and SHA-256 hashes. Dynamic HTML hashes are retained as observed transport metadata; later audits should verify final URL, publisher identity, cited excerpts, and load-bearing semantics rather than demand wrapper-byte identity.

## Open questions

- Reopen the rulebook, errata, independent reviews, and four visual derivatives during Mennonite audit.
- The current publisher page carries conflicting scenario-count witnesses (\"138-scenario campaign\" in the product description and \"Featuring 139 scenarios\" in the Welcome tab). No edition-specific explanation was retrieved, so the packet intentionally does not resolve the count.
- Confirm the product-printing relationship between the current publisher page, the product-page linked rulebook, and the first-printing errata.
