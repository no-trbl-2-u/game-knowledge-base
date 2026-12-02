---
okf_version: 0.2
type: sources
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
    notes: "BGG identity and discovery page."
  - id: "src-002"
    title: "Oathsworn — Shadowborne Games"
    url: "https://www.shadowborne-games.com/pages/oathsworn"
    kind: publisher_page
    provenance: official
    retrieved_at: "2026-07-15"
    notes: "Publisher product page."
  - id: "src-003"
    title: "Oathsworn: Into the Deepwood — BGG Data"
    url: "https://www.bggdata.co.za/game/251661/oathsworn-into-the-deepwood/"
    kind: other
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "BGG-facing rating, rank, weight, and summary mirror."
  - id: "src-004"
    title: "Oathsworn: Into the Deepwood Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/oathsworn-into-the-deepwood/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Review evidence on scale, combat, and complexity."
  - id: "src-005"
    title: "Oathsworn: Into the Deepwood Review — Tabletop Gaming"
    url: "https://www.tabletopgaming.co.uk/reviews/oathsworn-into-the-deepwood-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Review evidence on campaign state and combat-resolution choices."
  - id: "src-006"
    title: "Oathsworn Into the Deepwood Review — Age of Miniatures"
    url: "https://ageofminiatures.com/oathsworn-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Review evidence on party formation and chapter setup."
  - id: "src-007"
    title: "Oathsworn: Into the Deepwood — Story Rule Book"
    url: "https://drive.google.com/file/d/1eUmHux5TOpkzpGDTyn1epZWFoK2jM-8m/view?usp=sharing"
    kind: rulebook_pdf
    provenance: official
    retrieved_at: "2026-12-02"
    notes: "Linked directly from the publisher's Resources page (shadowborne-games.com/pages/resources) under 'Oathsworn, English'. Retrieved in the 2026-12-02 librarian pass as the alternate_source target for the scout-report's blocked-BGG followup; resolves the long-standing official-rulebook gap. 20 pages; downloaded via curl -L from the Google Drive direct-download redirect; 81,909,402 bytes; SHA-256 e111d84e699e19b3d8307d7e11a577a1b820fed61e1edbfdb76db6c18255636d. Covers the Story half of the rules only; the separate Encounter Rule Book (combat detail) is a distinct linked file, not yet retrieved."
confidence: high
status: verified
---

## Source registry

The publisher page and BGG page establish identity and product positioning. BGG Data supplies a retrievable snapshot of the BGG score signal. Reviews are used only for reception and high-level system summaries, not as substitutes for official rules text. The official Story Rule Book (src-007) is now retrieved and used for first-party setup and FAQ claims; the companion Encounter Rule Book remains unretrieved.

## Open questions

The Encounter Rule Book (combat detail, linked alongside src-007 on the same publisher Resources page) has not yet been downloaded and text-extracted; a future pass should do so to resolve the encounter-phase edge cases still open in `rules/edge-cases-faq.okf.md`. Direct BGG statistics remain blocked (see scout-report followups).
