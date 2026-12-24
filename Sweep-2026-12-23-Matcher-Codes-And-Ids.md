# Sweep 2026-12-23: Magic language code, TCGplayer ids and neon inks, gained and moved listings

_Evidence for [mtgban/go-mtgban#1912](https://github.com/mtgban/go-mtgban/pull/1912), measured in the 2026-12-23 sweep._


Per-listing replays of each store's feed through its scraper, master 332398477 against the pull request tip 41587df45. Every row that changed is listed; nothing was lost. Star City Games (157,106 rows) and Strike Zone (41,081 rows) replay byte-identical.

## Totals

| replay | before | after |
|---|---|---|
| TCGplayer Magic catalog | 162,579 landed, 10,428 unowned, 236 wrong finish | 162,582 landed, 10,426 unowned, 235 wrong finish |
| Mana Pool (one capture, 690,787 rows) | 492,624 landed | 492,645 landed |
| MTG Seattle buylist | 2 products silent | 2 landed |
| 401 Games Magic retail | 101,297 landed, 43 refused | 101,298 landed, 42 refused |
| 401 Games Magic buylist | 111,945 landed, 30 refused | 111,946 landed, 29 refused |
| Card Rush buylist | 23,288 landed, 168 refused | 23,294 landed, 162 refused |

## Klingon language code (Mana Pool)

Mana Pool lists the Klingon printings of Star Trek under the language id TLH. All 21 rows were dropped without a line and now land, each on the foil.

| printing | card | listings |
|---|---|---|
| TRK 436 | Bat'leth | 2 |
| TRK 437 | General Chang, Cold Warrior | 3 |
| TRK 438 | A Good Day to Die | 2 |
| TRK 439 | Storied Veteran | 2 |
| TRK 440 | Vengeance Mission | 1 |
| TRK 441 | Worf, Intelligence Contractor | 3 |
| TRK 442 | The Duras Sisters | 3 |
| TRK 443 | Gowron, Eager for Battle | 1 |
| TRK 444 | L'Rell, Fierce Visionary | 2 |
| TRK 445 | Worf, Honor-Bound Warrior | 2 |

With "Klingon" also added to the names stores read out of a title, 23 landed 401 Games rows (16 retail, 7 buylist) named "Klingon Showcase", the English TRK 426 to 435, turn into language-copy skips. The name is left out for that reason.

## TCGplayer ids

| replay | TCGplayer id | listing | before | after |
|---|---|---|---|---|
| TCGplayer catalog | 738992 Foil | Feldon's Candy Cane (Special Occasion) | no card owns the product | HHO 26 foil |
| TCGplayer catalog | 738994 Foil | Heroes of Bloomburrow (Extended Art) (Special Occasion) | no card owns the product | HHO 26p foil |
| TCGplayer catalog | 126471 Foil | Dawnfeather Eagle (Aether Revolt) | unknown finish | AER 14 foil |
| TCGplayer catalog | 126471 Normal | Dawnfeather Eagle (Aether Revolt) | AER 14† nonfoil | AER 14 nonfoil |
| TCGplayer catalog | 739114 Normal | Dawnfeather Eagle (Reminder Text) | AER 14 nonfoil | AER 14† nonfoil |
| MTG Seattle buylist | 738992 | Feldon's Candy Cane (Foil), $37.04 NM | unknown id | HHO 26 foil |
| MTG Seattle buylist | 738994 | Heroes of Bloomburrow (Extended Art) (Foil), $47.78 NM | unknown id | HHO 26p foil |
| 401 Games retail | 126471 | Dawnfeather Eagle (AER) | AER 14† nonfoil | AER 14 nonfoil |
| 401 Games retail | 126471 | Dawnfeather Eagle (Foil) (AER) | id 126471: unknown finish | AER 14 foil |
| 401 Games buylist | 126471 | Dawnfeather Eagle (Foil) (AER) | id 126471: unknown finish | AER 14 foil |

Evidence for the Dawnfeather Eagle swap: TCGplayer's image for 126471 has flavor text and no reminder text, and 739114 "Dawnfeather Eagle (Reminder Text)" has reminder text and no flavor text. The catalog has Normal and Foil rows for 126471 and only a Normal row for 739114, which fits the nonfoil-only starter deck 14†. Scryfall answers 739114 for both printings.

Evidence for HHO: TCGplayer's images for 738992 and 738994 match Scryfall's HHO 26 and 26p. Scryfall has no TCGplayer id for either, both are foil only, and each is the only product and printing of its name.

### Rows for Scryfall

| name | set | number | scryfall id | TCGplayer id now | should be |
|---|---|---|---|---|---|
| Feldon's Candy Cane | hho | 26 | 9c9285e2-628a-40e6-a765-e1a609a27146 | none | 738992 |
| Heroes of Bloomburrow | hho | 26p | 9538bf7c-f6d9-4fb1-bc52-baac6983ab73 | none | 738994 |
| Dawnfeather Eagle | aer | 14 | f7113ddc-cb3c-46da-a6c7-2567bd0affa9 | 739114 | 126471 |

## Neon inks (Card Rush buylist)

Six bids, 1,760,000 yen in all, refused as "aliasing detected" over every neon printing of the card.

| listing | title | bid (yen) | after |
|---|---|---|---|
| 1354164720 | (ネオンレッドFOIL)魔力の墓所/Mana Crypt | 200,000 | SPG 17e foil (red) |
| 1354164712 | (ネオンパープルFOIL)魔力の墓所/Mana Crypt | 80,000 | SPG 17d foil (purple) |
| 1354164701 | (ネオン3色FOIL)魔力の墓所/Mana Crypt | 700,000 | SPG 17a foil (three-color) |
| 1354164719 | (ネオンレッドFOIL)魂の洞窟/Cavern of Souls | 180,000 | LCI 410e foil (red) |
| 1354164711 | (ネオンパープルFOIL)魂の洞窟/Cavern of Souls | 100,000 | LCI 410d foil (purple) |
| 1354164700 | (ネオン3色FOIL)魂の洞窟/Cavern of Souls | 500,000 | LCI 410a foil (three-color) |

No TCGplayer product name says "Neon Ink Red", "Purple" or "Three-Color", so stores that copy those names are unaffected.
