---
okf_version: 0.2
type: scout_report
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
    notes: "Official English governing rules receipt."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review receipt."
  - id: "src-003"
    title: "7 Wonders Duel official box render"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/57du-3dmockup-1597826159KUURt-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Reduced visual derivative source."
  - id: "src-004"
    title: "7 Wonders Duel official military card image"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/cards/en/7du-en-card-10-1597826569XwGw1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Reduced visual derivative source."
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
    notes: "Reduced visual derivative source."
confidence: high
status: verified
---

## Summary

This run selected the first eligible unchecked physical wishlist candidate after excluding Quarriors and skipping candidates already represented by canonical records or prior intake branches. 7 Wonders Duel has an official English rulebook receipt, independent review evidence, and three distinct source-linked visual assets. The packet is bounded to the base game and is ready for independent audit.

## Source-backed facts

- Claim: The candidate is a released physical tabletop game with a two-player base-game scope.
  Source: src-001, src-002
  Evidence: The rulebook says it is a game for 2 players, and the review identifies it as a two-player card drafting and set collection game.
  Confidence: high

- Claim: The packet meets the minimum source-role diversity required for audit: official rules, independent reception, and visual receipts spanning Repos Production and Board Game Quest.
  Source: src-001, src-002, src-003, src-004, src-005
  Evidence: evidence.json records HTTP 200 retrieval receipts for the official PDF, independent HTML review, two official images, and one independent review image.
  Confidence: high

- Claim: Coverage is bounded and additive rather than exhaustive.
  Source: src-001, src-002
  Evidence: The manifest counts one retrieved governing rulebook and leaves the factual denominator null rather than manufacturing component, card, rating, or expansion totals.
  Confidence: high

## Retrieval notes

- The official product page was inspected through a text extraction fallback because the direct page returned HTTP 403 to the browser transport; the direct official rulebook PDF and official image assets were separately retrieved at HTTP 200 and are the packet’s load-bearing official receipts.
- The independent review’s direct HTML receipt was retrieved at HTTP 200. Dynamic wrapper bytes may drift; the cited review identity and excerpts are the semantic evidence.

## Open questions

- BGG rating and complexity were not claimed, so no rating receipt is required and `game.weight` remains null.
- No expansion, promotional, or variant rules are included.
