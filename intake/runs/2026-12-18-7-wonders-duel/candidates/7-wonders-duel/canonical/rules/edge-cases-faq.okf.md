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
    notes: "Official English governing rules; pp. 8–16 provide resource, chain, military, science, and endgame clarifications."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent review used for reception context."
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

The governing rules include several edge conditions that shape the two-player contest: card accessibility changes as cards are removed, military effects fire when the pawn enters zones, science symbols can come from Progress tokens, and the seventh built Wonder closes further Wonder construction.

## Source-backed facts

- Claim: A player must reveal cards that become accessible after the chosen card is played.
  Source: src-001
  Evidence: "After having played your card, you must reveal any cards which may have been hidden and which are now accessible."
  Confidence: high

- Claim: A replay effect at the end of an Age is lost if the structure is already empty.
  Source: src-001
  Evidence: "If a player has a replay effect that would allow them to take another turn at the end of an Age ... the effect is lost."
  Confidence: high

- Claim: Science symbols on Progress tokens count toward the scientific-symbol rules.
  Source: src-001
  Evidence: "the scientific symbols are found on the scientific Buildings (green cards) and on a Progress token."
  Confidence: high

- Claim: A city does not spend its produced resources during construction, so production normally remains available on later turns.
  Source: src-001
  Evidence: "resources aren’t spent during construction" and production is never reduced unless an exception applies.
  Confidence: high

- Claim: Review testimony identifies forced card choices and component warping as practical friction points.
  Source: src-002
  Evidence: The review says players can feel "backed into a corner" and reports that the mini building cards and military track tend to warp.
  Confidence: medium

## Open questions

- Edge cases from expansions, promotional cards, and unofficial variants are outside this base-game packet.
