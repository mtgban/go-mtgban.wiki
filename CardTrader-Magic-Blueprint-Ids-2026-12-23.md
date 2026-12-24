# CardTrader Magic blueprint ids, 2026-12-23

_Evidence for [mtgban/go-mtgban#1905](https://github.com/mtgban/go-mtgban/pull/1905), measured in the 2026-12-23 sweep._


Replay of CardTrader expansions 2100, 2517 and 4926 (85,883 listings) through the scraper, before and after the change, on the same capture and datastore. Landed listings: 85,059 on both sides.

## Listings moved

| blueprint | card | listings | before | after |
|---|---|---|---|---|
| 255877 | Crystalline Crawler | 76 | PLST CM2-183 | PLST C16-54 |
| 255893 | Forgotten Ancient | 6 | PLST NCC-291 | PLST SCG-120 |
| 421263 | Molten Duplication | 1 | SLC 54 | SLC 85 |
| 421264 | Fierce Guardianship | 3 | SLC 55 | SLC 86 |
| 421265 | Unbreakable Formation | 2 | SLC 56 | SLC 87 |
| 421266 | Timber Protector | 2 | SLC 57 | SLC 88 |
| 421267 | Biorhythm | 3 | SLC 58 | SLC 89 |
| 421268 | Tainted Pact | 3 | SLC 59 | SLC 90 |
| 421270 | Vigor | 2 | SLC 61 | SLC 92 |
| 421271 | Mjölnir, Storm Hammer | 2 | SLC 62 | SLC 93 |
| 421272 | Doctor Strange, Master of Magic | 2 | SLC 63 | SLC 94 |
| 421273 | Champion's Helm | 1 | SLC 64 | SLC 95 |
| 421274 | Force of Virtue | 3 | SLC 65 | SLC 96 |
| 421276 | Fighter Class | 3 | SLC 67 | SLC 98 |
| 421277 | Court of Bounty | 2 | SLC 68 | SLC 99 |
| 421279 | Unholy Heat | 2 | SLC 70 | SLC 101 |
| 421280 | Villainous Wrath | 2 | SLC 71 | SLC 102 |
| 421281 | Damning Verdict | 1 | SLC 72 | SLC 103 |
| 421282 | Primal Might | 3 | SLC 73 | SLC 104 |
| 421283 | Damn | 3 | SLC 74 | SLC 105 |
| 421284 | Genesis Wave | 5 | SLC 75 | SLC 106 |
| 421285 | Fiery Confluence | 2 | SLC 76 | SLC 107 |
| 421286 | Rogue's Gloves | 2 | SLC 77 | SLC 108 |
| 421287 | Beta Ray Bill | 1 | SLC 78 | SLC 109 |
| 421288 | Snuff Out | 2 | SLC 79 | SLC 110 |
| 421289 | Titanic Ultimatum | 4 | SLC 80 | SLC 111 |
| 421290 | Opposition Agent | 3 | SLC 81 | SLC 112 |
| 421291 | Collective Effort | 2 | SLC 82 | SLC 113 |
| 421292 | Lightning Bolt | 3 | SLC 83 | SLC 114 |

Blueprints 421269 and 421275 had no listing rows of their own and move from SLC 60 to 91 and SLC 66 to 97 in a one-listing-per-blueprint pass. Blueprints 226839 and 226901 logged `unknown edition` before and are skipped quietly after.

## Report for CardTrader

Blueprints whose ids or number do not match the card. The last two, Giant Growth, need no code change.

| blueprint | name | expansion | number sent | scryfall id sent | scryfall id expected | expected printing | problem |
|---|---|---|---|---|---|---|---|
| 255877 | Crystalline Crawler | The List | 183 | 949b2310-7f38-4e5d-841f-b4d79e6200a6 | b75924d1-f543-4ac5-91f9-2d5c3ffd3706 | PLST C16-54 | scryfall_id and collector_number are the CM2-183 List reprint; the blueprint image shows C16 054/351, as do tcg_player_id and card_market_ids |
| 255893 | Forgotten Ancient | The List | 291 | 43a6da93-2dd3-44fe-93b1-e4e557812f81 | 4c3d9535-3058-4283-b294-685f10ae4eec | PLST SCG-120 | scryfall_id and collector_number are the NCC-291 List reprint, sold by blueprint 313760; the blueprint image shows the SCG 120/143 card, as do tcg_player_id and card_market_ids |
| 421263 | Molten Duplication | Secret Lair Countdown Kit: Marvel's History of Heroes | 054s | 6f67598f-1a3c-4f24-8a37-2a437247e7af | 86b0bfca-8bd7-42b5-a84e-6772b710edd5 | SLC 85 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421264 | Fierce Guardianship | Secret Lair Countdown Kit: Marvel's History of Heroes | 055s | 686ef3ed-9056-4d54-985c-56bc6d1a3232 | d63be98e-02d5-4cab-908a-3b83a382f01c | SLC 86 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421265 | Unbreakable Formation | Secret Lair Countdown Kit: Marvel's History of Heroes | 056s | 46986f2d-f9dd-4109-a48b-2c3ce418afca | 05668b67-440b-4c17-be04-44738e64078d | SLC 87 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421266 | Timber Protector | Secret Lair Countdown Kit: Marvel's History of Heroes | 057s | fa791e67-05ff-4d54-b1e5-72edc6531e3b | 7b5ea3fa-4160-4a13-9d2d-f8038b20bfa8 | SLC 88 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421267 | Biorhythm | Secret Lair Countdown Kit: Marvel's History of Heroes | 058s | f29d10ee-4d7c-450f-90f2-4ff1f28271f8 | 4e69e320-8ed7-4395-90c3-3fbf01938d2c | SLC 89 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421268 | Tainted Pact | Secret Lair Countdown Kit: Marvel's History of Heroes | 059s | b9f1a168-cd43-418c-bf49-ab1c252927d7 | 4e0e47c3-2759-47ba-96c1-1b2cafc10a23 | SLC 90 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421269 | With Great Power . . . | Secret Lair Countdown Kit: Marvel's History of Heroes | 060s | b35cd8f6-de1e-46a9-8909-54ad28e71305 | 7aeb7663-98d9-44d0-8dd0-71d4fe5ef7ed | SLC 91 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421270 | Vigor | Secret Lair Countdown Kit: Marvel's History of Heroes | 061s | 5d1994a0-9323-4108-addf-9ad8aaa80ca6 | f9f97f24-0cce-4392-aad6-791c026c2235 | SLC 92 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421271 | Mjölnir, Storm Hammer | Secret Lair Countdown Kit: Marvel's History of Heroes | 062s | 315b5a40-5566-4b08-8f2b-1e171aeb4b2d | 3833aed9-50dc-4bc0-b18a-f4563f4dd8f9 | SLC 93 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421272 | Doctor Strange, Master of Magic | Secret Lair Countdown Kit: Marvel's History of Heroes | 063s | dce65d5f-6fd4-469f-97fd-636be341d793 | 5c661711-6136-49aa-b14b-225407681e5d | SLC 94 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421273 | Champion's Helm | Secret Lair Countdown Kit: Marvel's History of Heroes | 064s | 284f705e-01a3-4fc0-a7c0-7f13d8b3f98a | 0b0a1005-0ba0-4903-b9a8-e9d7e4aa830a | SLC 95 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421274 | Force of Virtue | Secret Lair Countdown Kit: Marvel's History of Heroes | 065s | 7d0f4947-847e-4816-a2ab-3d337b9f7ae8 | 226f049b-fd6c-4ed8-9802-e3ea6c0733e4 | SLC 96 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421275 | Heroic Intervention | Secret Lair Countdown Kit: Marvel's History of Heroes | 066s | 9ae40924-d2cc-4be1-b130-8bb6f4a39d65 | b0c1cbdb-c488-4ea6-993e-8a04912b7ccb | SLC 97 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421276 | Fighter Class | Secret Lair Countdown Kit: Marvel's History of Heroes | 067s | d617fd56-b594-4baf-a4c2-318724044a52 | 0302a2d9-fa2a-4061-bea0-9fcde9ec9941 | SLC 98 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421277 | Court of Bounty | Secret Lair Countdown Kit: Marvel's History of Heroes | 068s | 39835a90-ab3a-458a-ad59-e7cd61e893fe | f12b8cce-6072-4364-b82c-312477201611 | SLC 99 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421278 | Devastation | Secret Lair Countdown Kit: Marvel's History of Heroes | 100 | 7befa177-b610-4711-9219-5c8c53b98012 | ec05a9cc-515e-4e1c-b8e9-4ea6478556dc | SLC 100 | scryfall_id is the plain printing; number is given as 100, right |
| 421279 | Unholy Heat | Secret Lair Countdown Kit: Marvel's History of Heroes | 070s | 111be579-a9a8-41ed-a558-ffb87ad64b15 | 3f2edd41-2347-42cf-b5c7-ae16e142cae6 | SLC 101 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421280 | Villainous Wrath | Secret Lair Countdown Kit: Marvel's History of Heroes | 071s | 2a70155f-332e-49cc-808a-686785815c1d | 2e84c655-b7fb-4479-b0db-29d5deff1b36 | SLC 102 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421281 | Damning Verdict | Secret Lair Countdown Kit: Marvel's History of Heroes | 072s | 3f8284fa-c436-41b8-8598-4ebd3b6363d1 | 261feeba-8524-4a94-ab15-126af92e20ac | SLC 103 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421282 | Primal Might | Secret Lair Countdown Kit: Marvel's History of Heroes | 073s | 39625009-60e0-4605-8cef-9d06378e9c91 | b7859c7e-55ad-4532-9727-e9418013b224 | SLC 104 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421283 | Damn | Secret Lair Countdown Kit: Marvel's History of Heroes | 074s | f6eed11d-5f22-45dd-a966-f61813dcc40e | 0bce5e87-1d40-44a0-b585-dc526afc3ead | SLC 105 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421284 | Genesis Wave | Secret Lair Countdown Kit: Marvel's History of Heroes | 075s | bc9db0b1-de3b-4a99-b989-19acbc025018 | 38cba952-f2f9-4aae-833d-8e5b27d0ddf4 | SLC 106 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421285 | Fiery Confluence | Secret Lair Countdown Kit: Marvel's History of Heroes | 076s | a7c9f8b3-9596-46a8-b636-a47312eb9503 | 3ac5f70a-ec44-4ebc-8931-73b2d1e0c1a9 | SLC 107 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421286 | Rogue's Gloves | Secret Lair Countdown Kit: Marvel's History of Heroes | 077s | abf821ab-0c58-4706-81d4-3afd576af149 | 9e09a78c-a213-48bb-ad64-1ae578859ea0 | SLC 108 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421287 | Beta Ray Bill | Secret Lair Countdown Kit: Marvel's History of Heroes | 078s | 23a18d46-82d9-42b6-a057-6c1c7d2641a3 | 11ac1717-b3c3-4ff6-84a8-9961d128e7f9 | SLC 109 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421288 | Snuff Out | Secret Lair Countdown Kit: Marvel's History of Heroes | 079s | c2074fd8-a351-4af0-b8b3-0c31898d9fa0 | f5fb897e-e297-4691-afd6-ff94fe1562ac | SLC 110 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421289 | Titanic Ultimatum | Secret Lair Countdown Kit: Marvel's History of Heroes | 080s | d3c8b53d-3a0f-4d94-8a27-8bc99626e403 | cdcb6165-55a3-45a6-887c-49a42277cf60 | SLC 111 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421290 | Opposition Agent | Secret Lair Countdown Kit: Marvel's History of Heroes | 081s | e8960592-350c-4a4e-b897-5fcc4508b5a9 | 90d01cb1-ddcd-4778-9bc4-fe941f33cebb | SLC 112 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421291 | Collective Effort | Secret Lair Countdown Kit: Marvel's History of Heroes | 082s | 1cf94ce8-d945-4566-88b4-77af36dd9f67 | 124c1b71-6489-4611-a2f5-31c0edd8639d | SLC 113 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 421292 | Lightning Bolt | Secret Lair Countdown Kit: Marvel's History of Heroes | 083s | bba5ea18-4e58-42a8-b613-2178706476a6 | 35187d28-3d8c-4120-8421-f5b1cb7c76b5 | SLC 114 | scryfall_id is the plain printing of the same card; tcg_player_id and card_market_ids name the expected printing |
| 10844 | Giant Growth | Duel Decks Anthology: Garruk vs. Liliana | 014 | 9832bb9d-8323-4fb3-83e1-f2c2273660f3 | 9832bb9d-8323-4fb3-83e1-f2c2273660f3 | EVG 21 | filed under the wrong half: all three ids and the image (EVG 021/062) are the Elves vs. Goblins card |
| 10899 | Giant Growth | Duel Decks Anthology: Elves vs. Goblins | 021 | 4761badf-58f9-415d-a2b1-d1b428399384 | 4761badf-58f9-415d-a2b1-d1b428399384 | GVL 14 | filed under the wrong half: all three ids and the image (GVL 014/063) are the Garruk vs. Liliana card |
