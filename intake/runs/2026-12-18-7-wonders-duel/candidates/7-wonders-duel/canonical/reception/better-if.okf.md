---
okf_version: 0.2
type: better_if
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
better_if_labels: [component-clarity, strategic-depth, player-interaction, expansion-bloat]
sources:
  - id: "src-001"
    title: "7 Wonders Duel English rulebook"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/downloads/games/7wonders-duel/en/7du-rules-us-15990558193s5I6.pdf"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Rules authority for the mechanics discussed."
  - id: "src-002"
    title: "7 Wonders: Duel Review — Board Game Quest"
    url: "https://www.boardgamequest.com/7-wonders-duel-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-12-18"
    notes: "Independent written reception source for the opportunities below."
  - id: "src-003"
    title: "7 Wonders Duel official box render"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/57du-3dmockup-1597826159KUURt-large.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Visual identity source; reduced derivative retained."
  - id: "src-004"
    title: "7 Wonders Duel official military card image"
    url: "https://cdn.svc.asmodee.net/production-rprod/storage/games/7-wonders-duel/cards/en/7du-en-card-10-1597826569XwGw1.png"
    kind: image
    provenance: official
    retrieved_at: "2026-12-18"
    notes: "Card visual source; reduced derivative retained."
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
    notes: "Independent review visual source; reduced derivative retained."
confidence: medium
status: verified
---

## Summary

The opportunities below are bounded design observations, not mechanics verdicts. They preserve what one independent reviewer reported and distinguish it from the rules facts that create the pressure points.

## Better-if opportunities

- Claim: Component clarity and durability could improve the experience because the review reports warped small cards and a curved military track.
  Source: src-002
  Evidence: "The mini sized building cards are not very good quality" and the military track is also reported to warp.
  Confidence: medium

- Claim: Strategic-depth presentation could improve by making forced reveal states easier to parse or by giving players a clearer recovery line.
  Source: src-001, src-002
  Evidence: The rules make accessibility depend on partially covered cards, while the review says a player can feel "backed into a corner" by the resulting reveal sequence.
  Confidence: low

- Claim: Player-interaction tuning is a live opportunity because the same staggered layout that creates tension can also force the opponent into a narrow choice.
  Source: src-002
  Evidence: The review calls the alternating information enjoyable but says the revelation can lead to a negative experience when it forces a selection.
  Confidence: medium

- Claim: Freshness and expansion-bloat pressure should be watched separately: the reviewer reports limited variety in the base card display and suggests additional cards could alleviate staleness.
  Source: src-002
  Evidence: "There’s little variety in the cards available" and "An expansion with more cards could alleviate this."
  Confidence: medium

## Open questions

- These opportunities come from one review and are not validated as universal player complaints.
- Any future redesign should preserve the bounded two-player scope and the three-way victory pressure documented by the rules rather than treating this file as an implementation specification.
