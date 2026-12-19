---
okf_version: 0.2
type: scout_report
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
    notes: "Official governing rules receipt."
  - id: "src-002"
    title: "Ave Uwe: A Feast for Odin Game Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/a-feast-for-odin/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Independent review receipt."
  - id: "src-003"
    title: "A Feast for Odin official hero image"
    url: "https://www.feuerland-spiele.de/fileadmin/game/Die_Daenen/Odin_Daenen_HS.jpg"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Reduced visual derivative source."
  - id: "src-004"
    title: "A Feast for Odin official title artwork"
    url: "https://www.feuerland-spiele.de/fileadmin/user_upload/EN_ODIN_title1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Reduced visual derivative source."
  - id: "src-005"
    title: "A Feast for Odin four-player setup image — Meeple Mountain"
    url: "https://www.meeplemountain.com/wp-content/uploads/2017/05/4-player-setup-1.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Reduced visual derivative source."
  - id: "src-006"
    title: "A Feast for Odin Wikipedia wikitext identity record"
    url: "https://en.wikipedia.org/w/api.php?action=parse&page=A_Feast_for_Odin&prop=wikitext&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Identity receipt."
  - id: "src-007"
    title: "A Feast for Odin Wikipedia plain-text extract"
    url: "https://en.wikipedia.org/w/api.php?action=query&titles=A_Feast_for_Odin&prop=extracts&explaintext=1&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Identity and mechanics receipt."
confidence: high
status: verified
---

## Summary

This run selected the first eligible unchecked physical wishlist candidate after excluding Quarriors and skipping candidates already represented by canonical records, prior intake runs, or remote branches. A Feast for Odin has an official English rules receipt, independent reception evidence, and three distinct source-linked visual assets. The packet is bounded to the base game and is ready for independent audit.

## Source-backed facts

- Claim: The candidate is a released physical tabletop game with an English base-game rules scope.
  Source: src-001, src-006, src-007
  Evidence: Feuerland's retrieved English second-edition rulebook is a 24-page static PDF; the identity record describes the 2016 physical game and links it to BGG 177736.
  Confidence: high

- Claim: The packet meets the minimum source-role diversity required for audit: official rules, independent reception, and visual receipts spanning Feuerland Spiele and Meeple Mountain.
  Source: src-001, src-002, src-003, src-004, src-005
  Evidence: evidence.json records HTTP 200 receipts for the official PDF, independent HTML review, two official image assets, and one independent review image.
  Confidence: high

- Claim: Coverage is bounded and additive rather than exhaustive.
  Source: src-001, src-002
  Evidence: The manifest counts one retrieved governing rulebook and leaves the factual denominator null rather than manufacturing component, card, rating, or expansion totals.
  Confidence: high

## Retrieval notes

- The official English rules PDF was retrieved directly from Feuerland Spiele at HTTP 200 with a static SHA-256 receipt. The official homepage itself was used only to locate the publisher-hosted hero and title assets; the direct image URLs were separately retrieved at HTTP 200.
- The independent review was retrieved directly at HTTP 200. Its cited identity, publication date, and excerpts are the semantic evidence; dynamic wrapper bytes may drift on replay.
- BGG was checked for candidate identity but its page and files endpoints returned Cloudflare blocking in this environment. BGG is therefore discovery/identity context only, not an official rules source, and no BGG rating or weight is claimed.

## Open questions

- No BGG rating or complexity value was asserted; `game.weight` remains null.
- No expansion, promotional, or variant rules are included beyond the short-game and solo references present in the base rulebook.
