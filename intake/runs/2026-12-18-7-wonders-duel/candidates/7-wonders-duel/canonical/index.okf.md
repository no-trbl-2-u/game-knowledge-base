---
okf_version: 0.2
type: game_index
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
    notes: "Static official rules receipt; exact byte length and SHA-256 are preserved in evidence.json."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review outside the publisher domain; dynamic HTML receipt records observed transport metadata."
  - id: "src-003"
    title: "7 Wonders Duel official box render"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/57du-3dmockup-1597826159KUURt-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Source asset for a reduced WebP editorial reference."
  - id: "src-004"
    title: "7 Wonders Duel official military card image"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/cards/en/7du-en-card-10-1597826569XwGw1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Source asset for a reduced WebP editorial reference."
  - id: "src-005"
    title: "7 Wonders: Duel Age I layout image — Board Game Quest"
    url: "https://www.boardgamequest.com/wp-content/uploads/2017/01/7-Wonders-Duel-Age-1.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Review image showing the Age I card-layout structure; reduced WebP derivative retained."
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
confidence: high
status: verified
---

## Summary

7 Wonders Duel is a two-player civilization game played through three Ages. Players take accessible cards from a changing structure and use them to build a city, gain coins, construct Wonders, develop science, or push the military track. The base game has immediate military and scientific victory routes plus a civilian victory scored after Age III.

## Source-backed facts

- Claim: The English rules describe three Ages, card-driven city development, and three victory routes.
  Source: src-001
  Evidence: "A game plays out over 3 Ages" and "there are 3 ways to claim victory: military supremacy, scientific supremacy, and civilian victory."
  Confidence: high

- Claim: The independent review identifies the game as a two-player card-drafting and set-collection game with an approximately thirty-minute play time.
  Source: src-002
  Evidence: "7 Wonders: Duel is a card drafting and set collection game for 2 players that takes about 30 minutes to play."
  Confidence: high

- Claim: The game’s principal decision surface combines card access, resource development, city tableau growth, and military or scientific races.
  Source: src-001, src-002
  Evidence: "On your turn, you must choose an accessible card"; the review describes specialization, counterplay, and the military and science instant-win conditions.
  Confidence: medium

## Open questions

- BGG complexity weight and rating were not used because a stable rating receipt was not retrieved; `game.weight` remains null.
- The packet covers the base game only and does not claim expansion rules, exhaustive strategy, or a complete component count beyond the bounded English rulebook inventory.
