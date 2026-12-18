# Kit & Kick — Data

Version-controlled editorial content for the Kit & Kick football quiz game.

## What belongs here
- Player and club records
- Quiz questions and career paths
- Localised content
- Content schemas and validation examples
- Small, properly licensed image assets (if needed during the initial phase)

## Source of truth
This repository is the editorial source of truth for structured content. If content is later published to Firebase/another backend, use a repeatable import/sync process rather than manually maintaining two independent copies.

## Asset policy
- Prefer relative asset paths or stable asset IDs, never hardcoded raw GitHub URLs in app code.
- Record source, licence, attribution and permission status for every third-party image.
- Do not scrape images from Google, social networks or club/player websites.
- Do not assume player photographs, club crests, league marks or sponsor marks are free to use.
- Keep large binary collections out of Git. Move image delivery to object storage/CDN when volume or traffic justifies it.

## Validation
The JSON examples in this repository document the initial data contract. Automated validation and a publishing pipeline will be added before production content is loaded.


## Player ID starter content

- `players/player-id-starter-20.json` contains 20 well-known current and retired players.
- `players/player-id-clues-starter-20.json` contains five progressive biographical clues for each starter player.
- Player ID uses nationality, birthplace, playing role, playing era and a distinctive record/career fact. Club names, transfers and club-year sequences are deliberately excluded and reserved for Career Path.
- The app generates three distractors, preferring players with the same nationality and then the same playing role.
- Biographical facts are draft content and must be checked against reliable sources before production. No player portraits are required by this mode.


## Player portrait assets and attribution

- Legacy portrait files are retained in `players/pending/` for reference only. They are no longer used by the current Player ID game.
- `players/player-image-credits.json` is the historical source and attribution register for the legacy portrait set.
- The register records the Wikimedia Commons source page, creator information, the file-specific licence where confirmed, and review status.
- Licences differ between files. Do not assume the whole collection is covered by one licence.
- All legacy portraits remain pending, are not used in the app, and are not cleared for production use. Verify missing licence data, attribution, local modifications, and any applicable personality/privacy rights before enabling the questions.


## Club ID starter content

- `clubs/club-id-starter-12.json` contains 12 draft club records for the progressive-clue version of Club ID.
- Clue order: city, founding year, club colours, stadium, nickname.
- The nickname is optional. When it is absent, the game should show four clues and use the four-clue scoring schedule.
- Prototype rules in the dataset: 10 questions per round, four answer options, a 4-second reveal interval and 25 XP per correct answer.
- The starter records include English and Italian values for city and colours. Other UI translations remain managed in `kk-app`.
- Data is marked as draft/partial pending a complete fact-check. Confirm current stadium naming and nickname usage against official club sources before production.


## Stadium ID starter content

- `stadiums/stadium-id-starter-30.json` contains 30 worldwide starter stadium records across England, Spain, Italy, Germany, Brazil and Mexico.
- Each question uses five progressive clues in this order: opening year, capacity, notable event, city and country, home team(s).
- Prototype rules: 10 questions per round, four answer options, 4-second automatic reveal, manual reveal, 200/160/120/80/40 points by clue used, and 25 XP per correct answer.
- Distractor selection is restricted to the same city first, then the same country. Cross-country distractors are not allowed. If three eligible distractors cannot be found, the question must not be served.
- Original illustration paths are planned under `assets/stadiums/illustrations/`; no illustration files are included yet.
- All records are disabled and remain draft. Opening years, capacities, notable events, official stadium names and home-team relationships require primary-source verification before production.
- `schemas/stadium.schema.json` documents the initial dataset contract.


## Wikidata players (generated)

- `generated/wikidata-players/` holds about 13,500 footballers with their club careers, extracted from Wikidata (CC0) by the scripts in `kk-app/tools/wikidata`. See the README in that folder for the format.
- `generated/wikidata-coaches/` holds about 2,200 football managers with their club careers (same format as the players, files `allenatori-base.json` and `allenatori-esperti.json`), from Wikidata (CC0).
- `generated/wikidata-clubs/` holds about 490 football clubs and 450 stadiums of the main European and American leagues (first and second divisions), each with all four quiz clues (clubs: founding year, colours, league, city; stadiums: opening year, capacity, league, city), from Wikidata (CC0). Files `clubs.json` and `stadi.json`.
- The files are generated, not edited by hand, and are downloaded on demand by the app (versioned by `manifest.json`). Credit Wikidata in the app and in the privacy policy.
