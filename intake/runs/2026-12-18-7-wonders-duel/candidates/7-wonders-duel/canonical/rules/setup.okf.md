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
    notes: "Official English governing rules; pp. 6–7 provide preparation and Wonders selection."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review used only for reception context."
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

Setup places the board between the players, establishes the Conflict pawn and available tokens, gives each player seven coins, and selects four Wonders per player.

## Source-backed facts

- Claim: The Conflict pawn begins on the board’s neutral middle space, with four Military tokens and five randomly selected Progress tokens placed on the board.
  Source: src-001
  Evidence: Preparation steps 2–4 place the Conflict pawn centrally, the four Military tokens face up, and five Progress tokens face up.
  Confidence: high

- Claim: Each player starts with seven coins.
  Source: src-001
  Evidence: "Each player takes 7 coins from the Bank."
  Confidence: high

- Claim: The Wonders selection gives one player one Wonder, the other two, and then the first player the remaining Wonder before reversing the starting player for the second group.
  Source: src-001
  Evidence: "The first player chooses 1 Wonder" followed by "The second player chooses 2 Wonders" and the remaining Wonder.
  Confidence: high

- Claim: The standard setup gives each player four Wonders for the game.
  Source: src-001
  Evidence: "Once this step is complete, each player will have 4 Wonders for the game."
  Confidence: high

## Open questions

- The first-game fixed Wonder recommendation is recorded in the governing document but is not expanded into a separate variant record here.
