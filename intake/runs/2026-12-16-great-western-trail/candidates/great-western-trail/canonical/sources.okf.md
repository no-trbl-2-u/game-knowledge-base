---
okf_version: 0.2
type: sources
game:
  title: "Great Western Trail"
  slug: "great-western-trail"
  bgg_id: 193738
  publisher: "eggertspiele / Pegasus Spiele"
  year: 2016
  weight: null
  edition: "English first edition"
scope: "base game"
mechanics: [deck-building, engine-building, hand-management, pick-up-and-deliver, resource-management, variable-setup]
sources:
  - id: "src-001"
    title: "Great Western Trail English rulebook — eggertspiele / Pegasus Spiele"
    url: "https://cdn.1j1ju.com/medias/10/1c/e0-great-western-trail-rulebook.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-16"
    notes: "Static PDF receipt; exact bytes and SHA-256 are preserved in evidence.json."
  - id: "src-002"
    title: "Great Western Trail Review — Board Game Quest"
    url: "https://www.boardgamequest.com/great-western-trail-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-16"
    notes: "Independent reception and gameplay review; exact dynamic HTML receipt is preserved in evidence.json."
  - id: "src-003"
    title: "Great Western Trail review header image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2016/12/Great-Western-Trail-Header.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-16"
    notes: "Visual receipt; reduced WebP derivative is declared in the visual packet."
  - id: "src-004"
    title: "Great Western Trail components image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2016/12/Great-Western-Trail-5.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-16"
    notes: "Visual receipt; reduced WebP derivative is declared in the visual packet."
  - id: "src-005"
    title: "Great Western Trail player-board image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2016/12/Great-Western-Trail-4.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-16"
    notes: "Visual receipt; reduced WebP derivative is declared in the visual packet."
  - id: "src-006"
    title: "Great Western Trail train image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2016/12/Great-Western-Trail-2.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-16"
    notes: "Visual receipt; reduced WebP derivative is declared in the visual packet."
confidence: high
status: verified
---

## Summary

The packet uses one static English first-edition governing rulebook and one independent review. No second-edition rules or rating claim is mixed into this source register.

## Source-backed facts

- Claim: The official rules receipt is a static PDF retrieved successfully at the recorded URL, with exact byte length and SHA-256 preserved for audit.
  Source: src-001
  Evidence: `evidence.json` records HTTP 200, `application/pdf`, 5,876,729 bytes, and SHA-256 `cac8a877656f5d8fe56016ab13c4ab71a74baf0b4b19644502d00d8dd8a1d512`.
  Confidence: high

- Claim: The independent reception receipt is a Board Game Quest review outside the official rules domain.
  Source: src-002
  Evidence: The receipt records the final URL `https://www.boardgamequest.com/great-western-trail-review/`, HTTP 200, and a dated review locator.
  Confidence: high
