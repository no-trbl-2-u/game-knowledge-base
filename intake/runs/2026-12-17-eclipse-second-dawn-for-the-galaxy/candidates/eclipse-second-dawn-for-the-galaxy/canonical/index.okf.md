---
okf_version: 0.2
type: game_index
game:
  title: "Eclipse: Second Dawn for the Galaxy"
  slug: "eclipse-second-dawn-for-the-galaxy"
  bgg_id: 246900
  publisher: "Lautapelit.fi"
  year: 2020
  weight: null
  edition: "English retail edition; 2020 Second Dawn for the Galaxy base game"
scope: "base game"
mechanics: [action-selection, area-movement, dice-rolling, engine-building, modular-board, resource-management, tech-trees-tech-tracks, variable-player-powers, variable-setup]
sources:
  - id: "src-001"
    title: "Eclipse: Second Dawn for the Galaxy English rulebook"
    url: "https://cdn.1j1ju.com/medias/bb/af/07-eclipse-second-dawn-for-the-galaxy-rulebook.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-17"
    notes: "Static 32-page English governing rules receipt; exact bytes and SHA-256 are preserved in evidence.json."
  - id: "src-002"
    title: "Eclipse: Second Dawn for the Galaxy Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/eclipse-second-dawn-for-the-galaxy-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-17"
    notes: "Independent reception review outside the publisher domain; dynamic HTML receipt records observed transport metadata."
  - id: "src-003"
    title: "Eclipse: Second Dawn for the Galaxy review header image — Meeple Mountain"
    url: "https://www.meeplemountain.com/wp-content/uploads/2023/05/eclipse-second-dawn-galaxy-review-header.jpg"
    kind: image
    provenance: secondary
    retrieved_at: "2026-12-17"
    notes: "Source image for a reduced WebP editorial reference."
confidence: high
status: verified
---

## Summary

Eclipse: Second Dawn for the Galaxy is a 2020 English retail 4X strategy game supporting play for up to six players. Players expand across a modular galaxy, research technologies, build and upgrade fleets, manage an action economy, and resolve battles with dice. This packet is limited to the base game and does not claim an exhaustive component, technology, faction, or rating denominator.

## Source-backed facts

- Claim: The rulebook identifies an eight-round game in which the player with the most victory points wins.
  Source: src-001
  Evidence: "After eight Rounds the game ends,and victory is awardedto the player with the most Victory Points (VP)."
  Confidence: high

- Claim: The independent review describes a six-player-capable civilization game with distinct civilizations and a default Terran option.
  Source: src-002
  Evidence: "Up to six players take control of one of seven different civilizations."
  Confidence: medium

- Claim: The rules and review support a mechanism profile built around modular board exploration, action selection, resource management, variable powers, research tracks, and dice combat.
  Source: src-001, src-002
  Evidence: "Each turn, you take one of six actions or pass"; the rulebook's component and action sections cover sectors, influence, research, upgrade, build, move, and combat.
  Confidence: high

## Open questions

- BGG complexity weight and rating were not used because a stable BGG rating receipt was not retrieved; `game.weight` remains null.
- The packet does not claim a complete count of sectors, technologies, cards, components, or factions beyond the bounded rulebook observations.
