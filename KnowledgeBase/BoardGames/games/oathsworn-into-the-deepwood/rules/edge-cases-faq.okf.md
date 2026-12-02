---
okf_version: 0.2
type: rule_category
game:
  title: "Oathsworn: Into the Deepwood"
  slug: "oathsworn-into-the-deepwood"
  bgg_id: 251661
  publisher: "Shadowborne Games"
  year: 2022
  weight: 3.70
  edition: "base game"
scope: "base game"
mechanics: [campaign-game, cooperative-game, dice-rolling, hand-management, point-to-point-movement, variable-player-powers]
sources:
  - id: "src-001"
    title: "Oathsworn: Into the Deepwood — BoardGameGeek"
    url: "https://boardgamegeek.com/boardgame/251661/oathsworn-into-the-deepwood"
    kind: bgg_page
    provenance: official
    retrieved_at: "2026-07-15"
    notes: "BGG files/forums lead for future rules verification."
  - id: "src-007"
    title: "Oathsworn: Into the Deepwood — Story Rule Book"
    url: "https://drive.google.com/file/d/1eUmHux5TOpkzpGDTyn1epZWFoK2jM-8m/view?usp=sharing"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-02"
    notes: "Official publisher-linked Story Rule Book, retrieved and text-extracted in the 2026-12-02 librarian pass; its in-book FAQ page resolves two of the questions below."
confidence: medium
status: needs_followup
---

## Open questions

The companion Encounter Rule Book (combat detail) remains unretrieved, so exploding-dice limits, card-versus-dice resolution during the Encounter, defeated-character handling, and enemy activation edge cases stay open. The Story Rule Book's in-book FAQ resolved the Might-deck reset and reward-sharing/character-switching questions below.

## Source-backed facts

- Claim: BGG is the identified community repository for the game page and likely file/forum leads.
  Source: src-001
  Evidence: The BGG game page is the corpus discovery and follow-up URL.
  Confidence: medium
- Claim: When a Story effect grants a flat reward amount (e.g., "gain X Iron") without the words "Each" or "All", the whole Free Company shares that single total rather than each character receiving it.
  Source: src-007
  Evidence: "If you are told to gain X Iron, do you share that among the Free Company? ... Yes the X represents the total reward, if you are told 'Each' or 'All' Oathsworn gains X Iron, then each Oathsworn gains that amount."
  Confidence: high
- Claim: Players may switch which character they play mid-campaign via the Quick Leveling System described in the Encounter Rule Book.
  Source: src-007
  Evidence: "Can you switch characters during the campaign? ... Yes, this can be done easily through the Quick Leveling System in the Encounter Rule Book."
  Confidence: medium
- Claim: Might Decks are reset at the end of each Story or Encounter part, when a deck runs out of cards, or when forced by a 0-cooldown card effect.
  Source: src-007
  Evidence: "When do you reset the Might Decks? A. At the end of each Story or Encounter Part, When the cards run out, when the deck is forced to be reset by any 0 cooldown card."
  Confidence: high
- Claim: A Round of Combat during the Story is resolved as a single abstracted exchange: each Oathsworn draws one attack using their Might Track allotment plus up to 10 white cards, and an attack misses if 2 or more blanks are drawn.
  Source: src-007
  Evidence: "Each Oathsworn must draw a single attack against the enemy... the player draws any number of their character's Might Cards as depicted on their Might Track and up to 10 white cards. If 2 or more blanks are drawn, the attack misses."
  Confidence: high
