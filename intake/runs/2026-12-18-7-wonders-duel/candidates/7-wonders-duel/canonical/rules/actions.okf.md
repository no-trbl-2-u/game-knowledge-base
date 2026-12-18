---
okf_version: 0.2
type: rule_category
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
    notes: "Official English governing rules; pp. 8–12 provide construction, military, and science actions."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review used for reception context and not rules authority."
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

Card choice is the central action. The selected card can become a Building, become coins through discard, or be used face down to construct a Wonder. Buildings develop production, commerce, science, military, culture, or guild scoring.

## Source-backed facts

- Claim: A Building can be free, cost coins, cost resources, or offer a free construction condition through a prior linked Building.
  Source: src-001
  Evidence: The rules describe free construction, resource costs, coin costs, mixed costs, and white chain symbols that permit free construction.
  Confidence: high

- Claim: Resources remain available for the entire game and are not spent during construction unless an exception says otherwise.
  Source: src-001
  Evidence: "resources aren’t spent during construction" and a city’s production is normally never reduced.
  Confidence: high

- Claim: Missing resources can be purchased from the bank, with a price based on the opponent’s brown and grey production.
  Source: src-001
  Evidence: "COST = 2 + number of symbols of the same resources produced by the ... opposing city."
  Confidence: high

- Claim: Discarding a card yields two coins plus one coin for each yellow card in the player’s city.
  Source: src-001
  Evidence: "You discard the card and take 2 coins + 1 coin per yellow card in your city from the bank."
  Confidence: high

- Claim: A player may use an accessible card to construct a Wonder by paying the Wonder’s cost and placing the Age card face down under it.
  Source: src-001
  Evidence: The Wonder procedure says to pay the Wonder cost and place the Age card face down partially covered by the Wonder.
  Confidence: high

- Claim: Only seven Wonders may be built during a game; the unbuilt eighth Wonder is returned to the box when the seventh is built.
  Source: src-001
  Evidence: "Only 7 Wonders may be built over the course of the game" and the last unbuilt Wonder is returned to the box.
  Confidence: high

## Open questions

- The packet does not enumerate every card’s cost or chain link; those details remain in the official rulebook and card faces.
