---
okf_version: 0.2
type: sources
game:
  title: "7 Wonders Duel"
  slug: "7-wonders-duel"
  bgg_id: 173346
  publisher: "Repos Production"
  year: 2015
  weight: null
  edition: "English retail base game; rules PDF retrieved from Repos Production CDN"
scope: "base game"
mechanics: [card-play-conflict-resolution, drafting, race, resource-management, set-collection, tableau-building, variable-setup]
sources:
  - id: "src-001"
    title: "7 Wonders Duel English rulebook"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/downloads/games/7wonders-duel/en/7du-rules-us-15990558193s5I6.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Official English governing rules; exact static receipt is in evidence.json."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent reception review, published 2017-01-20."
  - id: "src-003"
    title: "7 Wonders Duel official box render"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/57du-3dmockup-1597826159KUURt-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Official product asset; reduced derivative retained in the private visual packet."
  - id: "src-004"
    title: "7 Wonders Duel official military card image"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/cards/en/7du-en-card-10-1597826569XwGw1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Official card asset; reduced derivative retained in the private visual packet."
  - id: "src-006"
    title: "7 Wonders Duel Wikipedia wikitext identity record"
    url: "https://en.wikipedia.org/w/api.php?action=parse&page=7_Wonders_Duel&prop=wikitext&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Identity receipt for BGG ID 173346 via the retrieved Wikipedia wikitext."
  - id: "src-007"
    title: "7 Wonders Duel Wikipedia plain-text extract"
    url: "https://en.wikipedia.org/w/api.php?action=query&titles=7_Wonders_Duel&prop=extracts&explaintext=1&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Identity receipt for the title, publisher, and 2015 publication year."
  - id: "src-005"
    title: "7 Wonders: Duel Age I layout image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2017/01/7-Wonders-Duel-Age-1.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review image; reduced derivative retained in the private visual packet."
confidence: high
status: verified
---

## Summary

The packet uses one official governing rulebook, one independent written review, and three source-linked visual assets. The rulebook is the authority for rules claims; Board Game Quest is used for reception and review observations, not as a substitute for the rules.

## Source-backed facts

- Claim: The official rules receipt is a static English PDF captured from the Repos Production CDN.
  Source: src-001
  Evidence: "Military and scientific victories can happen at any time and end the game immediately." The receipt records HTTP 200 with an exact SHA-256.
  Confidence: high

- Claim: Board Game Quest is a separate organizational domain from the official rules source and supplies independent reception evidence.
  Source: src-002
  Evidence: The review is hosted at boardgamequest.com and reports both positive strategic tension and component and forced-choice criticisms.
  Confidence: high

- Claim: Visual references are reduced derivatives rather than retained source-resolution assets.
  Source: src-003, src-004, src-005
  Evidence: Each source receipt records a retrieved image asset, while the packet retains only reduced WebP derivatives and a contact sheet.
  Confidence: high

## Open questions

- No BGG rating or complexity value is asserted; the game index therefore uses `weight: null`.
- Dynamic HTML transport metadata may change on replay; the cited review identity and excerpts are the load-bearing evidence.
