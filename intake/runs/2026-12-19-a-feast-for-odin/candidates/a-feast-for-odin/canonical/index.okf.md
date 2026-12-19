---
okf_version: 0.2
type: game_index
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
    notes: "Static official rules receipt; exact byte length and SHA-256 are preserved in evidence.json."
  - id: "src-002"
    title: "Ave Uwe: A Feast for Odin Game Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/a-feast-for-odin/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Independent review outside the publisher domain; dynamic HTML receipt records observed transport metadata."
  - id: "src-003"
    title: "A Feast for Odin official hero image"
    url: "https://www.feuerland-spiele.de/fileadmin/game/Die_Daenen/Odin_Daenen_HS.jpg"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Source asset for a reduced WebP editorial reference."
  - id: "src-004"
    title: "A Feast for Odin official title artwork"
    url: "https://www.feuerland-spiele.de/fileadmin/user_upload/EN_ODIN_title1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-19"
    notes: "Source asset for a reduced WebP editorial reference."
  - id: "src-005"
    title: "A Feast for Odin four-player setup image — Meeple Mountain"
    url: "https://www.meeplemountain.com/wp-content/uploads/2017/05/4-player-setup-1.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Independent review image; reduced WebP derivative retained."
  - id: "src-006"
    title: "A Feast for Odin Wikipedia wikitext identity record"
    url: "https://en.wikipedia.org/w/api.php?action=parse&page=A_Feast_for_Odin&prop=wikitext&format=json"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-19"
    notes: "Identity receipt for the designer, publisher, year, and BGG-linked identity."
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

A Feast for Odin is a 1–4 player Viking-themed worker-placement and tile-placement game. Players use an expanding pool of Vikings on one-time action spaces, acquire goods through production, trade, exploration, raiding, and rolling actions, then arrange goods across home and exploration boards to improve income and final value. The base game runs six or seven rounds and is won by the player whose possessions are worth the most.

## Source-backed facts

- Claim: The packet covers the 2016 English retail base game and identifies Feuerland Spiele as the publisher.
  Source: src-006, src-007
  Evidence: The retrieved identity record lists 2016, Feuerland Spiele, and the game's title; the BGG-linked identity is 177736.
  Confidence: high

- Claim: The game supports 1–4 players and uses worker placement and tile laying.
  Source: src-007
  Evidence: "It can be played by 1 to 4 players" and the extract names "worker placement and tile laying."
  Confidence: high

- Claim: The winner is the player whose possessions have the greatest value at the end of the game.
  Source: src-001
  Evidence: "In the end, the player whose possessions bear the greatest value will be declared the winner."
  Confidence: high

- Claim: The central decision surface combines one-time action placement with spatial arrangement of goods and income management.
  Source: src-001, src-002
  Evidence: The rules state that each action space can only be occupied once per round; the review describes covering negative spaces, increasing the income diagonal, and arranging goods on boards.
  Confidence: high

## Rules / Mechanics

The rules inventory is bounded to one retrieved English governing rulebook. It records the setup, six- or seven-round structure, twelve phases per round, Viking placement, harvest, exploration-board changes, income, breeding, the feast, bonuses, mountain-strip refresh, and final scoring. The game also includes dice-mediated hunting, whaling, raiding, and pillaging actions, plus occupation and weapon cards.

## Open questions

- BGG complexity weight and rating were not used because a stable rating receipt was not retrieved; `game.weight` remains null.
- The packet covers the base game only and does not claim expansion rules, promotional content, an exhaustive component inventory, or a complete occupation-card catalog.
