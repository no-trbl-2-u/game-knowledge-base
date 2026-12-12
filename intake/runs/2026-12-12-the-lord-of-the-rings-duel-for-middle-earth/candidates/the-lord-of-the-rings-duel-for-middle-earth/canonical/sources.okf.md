---
okf_version: 0.2
type: sources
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
    notes: "Official identity, description, and rules-download inventory; dynamic HTML receipt is in evidence.json."
  - id: "src-002"
    title: "Repos Production English rulebook"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/rules/7dume-en01-rules-1725540544zdnes.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Static PDF; 5,607,460 bytes and SHA-256 4c0e32ba164b92754db2c62e91ac300d995fe2ccb878ad97e13959eae90c39c3."
  - id: "src-003"
    title: "The Lord of the Rings: Duel for Middle Earth Review — Board Game Quest, Tony Mastrangeli"
    url: "https://www.boardgamequest.com/the-lord-of-the-rings-duel-for-middle-earth-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-12"
    notes: "Independent review dated 15 October 2024; dynamic HTML receipt is in evidence.json."
  - id: "src-004"
    title: "Repos Production official box asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-box-left-com-1720766648ANnXb-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Source-resolution PNG; reduced WebP derivative is retained under visuals/references."
  - id: "src-005"
    title: "Repos Production official component spread asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-content-com-1725538987pm0hK.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Source-resolution PNG; reduced WebP derivative is retained under visuals/references."
  - id: "src-006"
    title: "Repos Production official Middle-earth board asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-map-1727945322WDf6Y.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Source-resolution PNG; reduced WebP derivative is retained under visuals/references."
  - id: "src-007"
    title: "Repos Production official alliance-token asset"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-LOTR/7dume-3d-matos-races-1727945327aF7cN.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-12"
    notes: "Source-resolution PNG; reduced WebP derivative is retained under visuals/references."
confidence: high
status: verified
---

## Source register

The packet uses the Repos Production page and its linked English PDF for identity and governing rules, Board Game Quest for independent reception, and four official product assets for the private analytical visual packet. The static PDF and image source bytes have exact SHA-256 receipts in `evidence.json`; dynamic HTML receipts preserve final URL, identity, cited excerpt, and observed transport metadata.

## Retrieval notes

- Claim: The source set spans two distinct non-BGG organizational domains: Repos Production/Asmodee infrastructure and Board Game Quest.
  Source: src-001, src-002, src-003
  Evidence: The official page and PDF use `rprod.com` / `asmodee.net`; the independent review uses `boardgamequest.com`.
  Confidence: high

- Claim: The official page's wrapper may change without changing the cited product identity or rules-download links.
  Source: src-001
  Evidence: The receipt records the final URL, HTTP 200 response, cited page sentence, and the Downloads > Rules locator rather than treating wrapper bytes as permanent semantics.
  Confidence: medium
