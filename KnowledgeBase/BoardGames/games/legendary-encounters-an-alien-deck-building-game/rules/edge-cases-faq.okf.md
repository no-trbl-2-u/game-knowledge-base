---
okf_version: 0.2
type: rule_category
game:
  title: "Legendary Encounters: An Alien Deck Building Game"
  slug: "legendary-encounters-an-alien-deck-building-game"
  bgg_id: 146652
  publisher: "Upper Deck Entertainment"
  year: 2014
  weight: 2.71
  edition: "base game"
scope: "base game"
mechanics: [cooperative-game, deck-bag-and-pool-building, deck-building, hand-management, open-drafting, solo-solitaire-game, variable-player-powers]
sources:
  - id: "src-003"
    title: "Life of Uz — Board-Gaming Review: Legendary Encounters An Alien Deckbuilding Game"
    url: "http://lifeofuz.blogspot.com/2016/05/board-gaming-review-legendary.html"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-09"
    notes: "Review notes on timing and difficulty friction."
  - id: "src-004"
    title: "The Esoteric Order of Gamers — Legendary Encounters: An ALIEN Deck Building Game v1"
    url: "https://www.orderofgamers.com/legendary-encounters-alien-v1"
    kind: other
    provenance: secondary
    retrieved_at: "2026-07-09"
    notes: "Rules summary page; search snippet included an FAQ-style note on final enemies."
  - id: "src-006"
    title: "RulesPal — Legendary Encounters: An Alien Deck Building Game rulebook"
    url: "https://rulespal.com/legendary-encounters-an-alien-deck-building-game/rulebook"
    kind: other
    provenance: secondary
    retrieved_at: "2026-12-02"
    notes: "Full base-game rulebook transcription, retrieved in the 2026-12-02 librarian pass; resolves most of this doc's open questions but surfaces a contradiction with src-004 on final-enemy reshuffle handling (see below)."
confidence: medium
status: needs_followup
---

## Summary

A full rulebook transcription (src-006) is now available and resolves objective-completion/hive-card timing and the Facehugger/Chestburster rule, but it surfaces a direct contradiction with an earlier low-confidence community FAQ snippet on final-enemy reshuffle handling, so this doc stays `needs_followup` pending resolution of that conflict rather than a clean upgrade to `verified`.

## Source-backed facts

- Claim: A review flags timing between completing objectives and hive spawning as a possible issue.
  Source: src-003
  Evidence: "Timing between completing objectives and the hive deck spawning can be an issue".
  Confidence: medium
- Claim: A rules-summary search snippet gives an edge case where a final enemy reshuffled into the hive after being killed need not be killed again.
  Source: src-004
  Evidence: "Final enemy comes back: If a final enemy somehow gets reshuffled into the hive deck once you have killed it, you do not need to kill it again".
  Confidence: low
- Claim: A completed Objective goes to the bottom of the three Objective cards, and at the start of each turn a new Hive card is added to the Complex face down without looking at it first.
  Source: src-006
  Evidence: "Whenever an Objective is completed, immediately put it on the bottom of the three Objective cards"; "At the beginning of your turn, without looking at it put the top card of the Hive face down" into the Complex.
  Confidence: high
- Claim: Drawing a Chestburster from a Facehugger kills the player outright, with no save or mitigation step stated.
  Source: src-006
  Evidence: "The moment you draw the Chestburster, it claws its way out of your chest and you die horribly."
  Confidence: high
- Claim (CONTRADICTION FLAG — unresolved): the full rulebook transcription states no special rule for a Final Enemy that returns to the Hive deck; killed enemies simply go to the Dead Enemies space and are reshuffled into a new Hive deck only if the Hive runs out, which is a different mechanism than the src-004 "you do not need to kill it again" claim and does not confirm or deny it.
  Source: src-006
  Evidence: "Killed enemies go to the Dead Enemies space"; if the Hive deck runs out, "take all of the cards in the Dead Enemies space, shuffle them together and make a new Hive deck."
  Confidence: medium

## Rules / Mechanics

- Objective completion and Hive-card timing are now resolved: completed objectives cycle to the bottom of the stack; new Hive cards arrive at the start of each turn, unseen.
- Facehugger/Chestburster resolution is a hard player-elimination event per the transcription, with no stated exception.
- Final-enemy reshuffle handling remains an open contradiction between a low-confidence community FAQ snippet (src-004) and the base rulebook transcription's silence on the specific case (src-006); do not treat either as settled.

## Open questions

- Resolve the final-enemy reshuffle contradiction between src-004 and src-006 — ideally against an official FAQ, which remains unretrieved from BGG/Upper Deck.
- Is there an official FAQ PDF still available from BGG or Upper Deck?
