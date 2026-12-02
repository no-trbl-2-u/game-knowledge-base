---
okf_version: 0.2
type: scout_report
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
followups:
  - source_id: "src-001"
    url: "https://boardgamegeek.com/boardgame/251661/oathsworn-into-the-deepwood"
    failure: blocked
    fallback: "Used publisher page, review evidence, and BGG-facing statistics mirror."
    retry_needs: manual_review
    notes: "Direct BGG page and XML endpoint were inaccessible during this run; retry BGG files/forums or a publisher rulebook download. Retried 2026-09-04 (librarian): still HTTP 403, and a real headless Chromium session (Playwright) was also held at the Cloudflare 'Performing security verification' interstitial. The block is systemic to boardgamegeek.com from this environment. Retried 2026-12-02 (librarian): the publisher rulebook download lead was followed to resolution (see sources.okf.md src-007) and is no longer a reason to keep this followup open; the one remaining gap is BGG's live rating/rank/weight, which needs an authenticated/interactive BGG session, so retry_needs is downgraded to manual_review."
sources:
  - id: "src-001"
    title: "Oathsworn: Into the Deepwood — BoardGameGeek"
    url: "https://boardgamegeek.com/boardgame/251661/oathsworn-into-the-deepwood"
    kind: bgg_page
    provenance: official
    retrieved_at: "2026-07-15"
    notes: "Discovery and follow-up lead."
  - id: "src-002"
    title: "Oathsworn — Shadowborne Games"
    url: "https://www.shadowborne-games.com/pages/oathsworn"
    kind: publisher_page
    provenance: official
    retrieved_at: "2026-07-15"
    notes: "Official product identity and RPG/campaign fit."
  - id: "src-003"
    title: "Oathsworn: Into the Deepwood — BGG Data"
    url: "https://www.bggdata.co.za/game/251661/oathsworn-into-the-deepwood/"
    kind: other
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Rating 8.8, BGG rank 62, weight 3.7 at retrieval."
  - id: "src-004"
    title: "Oathsworn Review — Meeple Mountain"
    url: "https://www.meeplemountain.com/reviews/oathsworn-into-the-deepwood/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Complexity, scale, and combat testimony."
  - id: "src-005"
    title: "Oathsworn Review — Tabletop Gaming"
    url: "https://www.tabletopgaming.co.uk/reviews/oathsworn-into-the-deepwood-review/"
    kind: review
    provenance: secondary
    retrieved_at: "2026-07-15"
    notes: "Campaign state and combat testimony."
confidence: medium
status: needs_followup
---

## Scout objective

Study one high-scoring RPG / role-playing board game for rules structure, reception, and better-if opportunities.

## Why this game

- Wishlist entry consumed: no — wishlist had no unchecked entries; free choice.
- BGG signal: BGG-facing data mirror reported rating 8.8, BGG rank #62, weight 3.7 at retrieval.
- Mechanics relevance: campaign progression, persistent party development, cooperative tactical combat, differentiated roles, and risk-managed resolution.
- Review/reception signal: reviewers praise scope and the dice/card combat choice while noting initial complexity.

## Focus-fit and exclusion check

- RPG identity evidence: publisher calls it an epic dark-fantasy campaign game; secondary descriptions identify narrative choices, a Free Company, and miniature combat encounters.
- Deckbuilder exclusion: no deck-building, deckbuilder, or deck-construction mechanism was identified in the retrieved BGG-facing metadata or source descriptions. Cards are described as one combat-resolution option, not as a deck-construction core loop.

## Source search path

- BoardGameGeek: page identified; direct retrieval blocked.
- Publisher page: retrieved successfully.
- Official rulebook: not located during this run.
- FAQ/errata: not located.
- Review sources: Meeple Mountain, Tabletop Gaming, Age of Miniatures.
- Forum/community sources: not used.

## Rulebook extraction status

- Official rulebook found: no.
- File inspected: no.
- Page count/version/date if known: unknown.
- Text extraction quality: not applicable; secondary summaries only.

## Documents written

- `games/oathsworn-into-the-deepwood/index.okf.md`
- `games/oathsworn-into-the-deepwood/sources.okf.md`
- `games/oathsworn-into-the-deepwood/rules/overview.okf.md`
- `games/oathsworn-into-the-deepwood/rules/setup.okf.md`
- `games/oathsworn-into-the-deepwood/rules/turn-structure.okf.md`
- `games/oathsworn-into-the-deepwood/rules/actions.okf.md`
- `games/oathsworn-into-the-deepwood/rules/scoring-endgame.okf.md`
- `games/oathsworn-into-the-deepwood/rules/edge-cases-faq.okf.md`
- `games/oathsworn-into-the-deepwood/reception/reviews.okf.md`
- `games/oathsworn-into-the-deepwood/reception/better-if.okf.md`

## Run validation

- `WISHLIST.md` entry checked off: n/a — wishlist empty.
- `node scripts/generate-index.mjs` run after writing docs: pending.
- `node scripts/validate-okf.mjs` exit 0 before push: pending.
- 2026-08-31 (librarian): the two `pending` lines above record the state at scout time only. Oathsworn: Into the Deepwood is promoted canonical corpus; `node scripts/generate-index.mjs` and `node scripts/validate-okf.mjs` both ran green in the 2026-08-31 librarian pass.

## Strongest design lessons

Persistent narrative state gains force when tactical combat and party identity reinforce the same campaign loop. A dual resolution system can let players choose between volatility and control.

## Strongest player complaints

The strongest sourced friction is initial complexity and the scale of the physical/narrative commitment. Setup time and downtime remain unmeasured here.

## This game would be better if...

The campaign introduced its rules and bookkeeping in guided layers, while making the dice-versus-card risk tradeoff explicit at the point of decision.

## Open questions

Recover the official Encounter Rule Book (combat detail; a sibling file to the now-retrieved Story Rule Book on the publisher's Resources page), verify all BGG metadata directly, and replace any remaining secondary rule summaries with page/section citations.

## 2026-12-02 (librarian)

- Resolved the official-rulebook followup: shadowborne-games.com/pages/resources links the official Story Rule Book (Google Drive); downloaded via curl and text-extracted with pypdf (20 pages). Registered as src-007 across `sources.okf.md`, `rules/overview.okf.md`, `rules/setup.okf.md`, and `rules/edge-cases-faq.okf.md`, each gaining high-confidence sourced claims including the Free Company's fixed four-character size, character/story setup steps, Round-of-Combat resolution, and three official in-book FAQ answers.
- The sibling Encounter Rule Book (combat-phase detail) is linked from the same publisher page but not yet retrieved; that is the main remaining gap, not BGG, which only supplies ratings metadata here.
