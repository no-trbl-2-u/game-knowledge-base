---
okf_version: 0.2
type: rule_category
game:
  title: "War of the Ring: Second Edition"
  slug: "war-of-the-ring"
  bgg_id: 115746
  publisher: "Ares Games"
  year: 2012
  weight: null
  edition: "English Second Edition, 2012 release"
scope: "base game"
mechanics: [action-selection, area-majority-influence, area-movement, campaign-game, card-play-conflict-resolution, dice-rolling, hand-management, hidden-information, variable-setup]
sources:
  - id: "src-001"
    title: "War of the Ring – Second Edition (English Rulebook) publication metadata — Ares Games on Issuu"
    url: "http://web.archive.org/web/20250725202755/https://issuu.com/aresgames/docs/wotr001-rulebook_en_web"
    kind: other
    provenance: official
    retrieved_at: "2026-12-15"
    notes: "Official Ares Games Srl account; HTML publication metadata only. Rule claims use exact static page-image receipts. Audit 2026-12-15: live issuu.com URL now returns 404 (check-links confirmed); pointed `url` at the 2025-07-25 Wayback capture instead (HTTP 200, 124,290 bytes, SHA-256 07e25c4d0a094f9a77054ffda83efd3f5d258fe486d84d3d6b57170b820f3ac7), same title/publisher metadata."
  - id: "src-014"
    title: "Ares Games official War of the Ring rulebook, Issuu page 38"
    url: "https://image.isu.pub/170411105545-d094bcb1c330429db2745895b8c172a6/jpg/page_38.jpg?width=1600"
    kind: other
    provenance: official
    retrieved_at: "2026-10-18"
    notes: "Static official page image; exact byte receipt in evidence.json; Fellowship-location witness."
  - id: "src-015"
    title: "Ares Games official War of the Ring rulebook, Issuu page 40"
    url: "https://image.isu.pub/170411105545-d094bcb1c330429db2745895b8c172a6/jpg/page_40.jpg?width=1600"
    kind: other
    provenance: official
    retrieved_at: "2026-10-18"
    notes: "Static official page image; exact byte receipt in evidence.json; Hunt-pool witness."
  - id: "src-016"
    title: "Ares Games official War of the Ring rulebook, Issuu page 41"
    url: "https://image.isu.pub/170411105545-d094bcb1c330429db2745895b8c172a6/jpg/page_41.jpg?width=1600"
    kind: other
    provenance: official
    retrieved_at: "2026-10-18"
    notes: "Static official page image; exact byte receipt in evidence.json; Hunt-roll witness."
  - id: "src-017"
    title: "Ares Games official War of the Ring rulebook, Issuu page 43"
    url: "https://image.isu.pub/170411105545-d094bcb1c330429db2745895b8c172a6/jpg/page_43.jpg?width=1600"
    kind: other
    provenance: official
    retrieved_at: "2026-10-18"
    notes: "Static official page image; exact byte receipt in evidence.json; Corruption witness."
  - id: "src-002"
    title: "War of the Ring Board Game Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/war-of-the-ring-2nd-edition/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-10-18"
    notes: "Independent Fellowship and Hunt explanation."
  - id: "src-008"
    title: "War of the Ring (Second Edition) — Fuzzy Llama Reviews"
    url: "https://fuzzyllamareviews.com/2019/09/27/war-of-the-ring-second-edition/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-10-18"
    notes: "Independent complexity and map-legibility discussion."
confidence: high
status: verified
---

## Summary

The Fellowship is represented by a hidden progress track until it is revealed. Moving it increases the risk of a Hunt, while Ring corruption creates a separate loss route. The full exception matrix remains in the official rulebook.

## Source-backed facts

- Claim: The Free Peoples can move the Fellowship without moving its visible figure one space at a time; revelation later resolves the hidden progress.
  Source: src-014, src-002
  Evidence: The official Fellowship page image and Meeple Mountain review describe a hidden Fellowship track that is converted into visible movement when revealed.
  Confidence: high

- Claim: Hunt results can create Fellowship damage or corruption, and corruption is dangerous because it can immediately give the Shadow the Ring victory.
  Source: src-015, src-016, src-017, src-002
  Evidence: The official Hunt and Corruption page images and independent review describe Hunt draws, damage mitigation, and corruption as the Ring-bearers' loss pressure.
  Confidence: high

## Open questions

- Audit all combat, siege, diplomacy, character, and card-specific exceptions directly against the official publication before any canonical promotion.
