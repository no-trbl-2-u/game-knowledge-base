---
okf_version: 0.2
type: sources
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
    notes: "Official static English rules receipt."
  - id: "src-002"
    title: "The Castles of Burgundy Review — The Thoughtful Gamer"
    url: "https://thethoughtfulgamer.com/2018/02/19/castles-burgundy-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent reception and design analysis."
  - id: "src-003"
    title: "The Castles of Burgundy Review — Tabletop Gaming"
    url: "https://www.tabletopgaming.co.uk/Reviews/the-castles-of-burgundy-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent review and edition context."
  - id: "src-004"
    title: "The Castles of Burgundy — The Dice Tower"
    url: "https://dicetower.com/board-game/84876"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent game identity and rules synopsis."
  - id: "src-005"
    title: "The Castles of Burgundy review photograph — Tabletop Gaming"
    url: "https://www.tabletopgaming.co.uk/wp-content/uploads/2025/07/FS-COBv2.jpg"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-13"
    notes: "Independent visual receipt associated with the review."
confidence: high
status: verified
---

## Summary

This registry contains one official governing-rules receipt and three independent sources. The official PDF is static and its exact observed bytes are preserved in `evidence.json`; the HTML sources are dynamic receipts bound to final URL, source identity, cited excerpts, and retrieval metadata.

## Source-backed facts

- Claim: The packet has official rules evidence outside BGG and independent reception from three non-BGG domains.
  Source: src-001, src-002, src-003, src-004
  Evidence: The receipt ledger records the Awaken Realms PDF plus The Thoughtful Gamer, Tabletop Gaming, and The Dice Tower pages, all returning HTTP 200.
  Confidence: high

- Claim: The official rulebook receipt is byte-stable for this packet, while the HTML receipts are evidence witnesses rather than promises of permanent wrapper bytes.
  Source: src-001, src-002, src-003, src-004
  Evidence: `evidence.json` records exact PDF length/SHA-256 and final URL, content type, length, retrieval time, and SHA-256 for each dynamic page.
  Confidence: high
