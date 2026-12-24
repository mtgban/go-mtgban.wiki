# Sweep 2026-12-23: Cardmarket Pokemon and Yu-Gi-Oh

_Evidence for [mtgban/go-mtgban#1910](https://github.com/mtgban/go-mtgban/pull/1910), measured in the 2026-12-23 sweep._


Every Cardmarket product of both games was walked through the Index
scraper's resolver, before (master 332398477) and after the change, on the
2026-12-23 datastores. The rows below are every product whose verdict
changed; no other product moved.

## Totals

| Game | Products | Landed | Twin | Refused | Foreign |
|---|---|---|---|---|---|
| Pokemon | 76,190 | 28,298 to 28,300 | 141 to 139 | 86 to 86 | - |
| Yu-Gi-Oh | 70,273 | 46,896 to 46,900 | 252 to 250 | 30 to 12 | 467 to 483 |

## Pokemon (8 products)

| Cardmarket id | Shelf | Product | Before | After | TCGplayer id | Evidence |
|---|---|---|---|---|---|---|
| 882903 | Mysterious Treasures (Promo) | Gabite Lv.32 48 | 48-123_164205 (Staff prerelease) | 48-124_164204 | 164204 | Cardmarket's picture has no STAFF stamp; 164204 is "Gabite - 48/124 (Prerelease)" |
| 709526 | Rebel Clash (Promo) | Dragapult 91 | 091-192_695474 reverse holo | 091-192_277675 holofoil | 277675 | Picture shows the Rebel Clash stamp; 277675 is "Dragapult - 091/192 [Rebel Clash]" |
| 705108 | Prize Pack Series Two | Flareon V SWSH149 | swsh149_247295 | swsh149_475984 | 475984 | The card's only Prize Pack row |
| 705110 | Prize Pack Series Two | Galarian Rapidash V SWSH111 | swsh111_236054 | swsh111_476015 | 476015 | The card's only Prize Pack row |
| 705123 | Prize Pack Series Two | Jolteon V SWSH151 | swsh151_247297 | swsh151_476009 | 476009 | The card's only Prize Pack row |
| 705138 | Prize Pack Series Two | Vaporeon V SWSH150 | swsh150_247296 | swsh150_475992 | 475992 | The card's only Prize Pack row |
| 819261 | Southeast Asia Promos | Iris's Fighting Spirit JTG 149 | twin, unpriced | 149-159_682462 | 682462 | Picture shows the league stamp; 682462 is the Ultra Ball League copy |
| 833291 | WCD 2023 | Super Rod PAL 188 | twin, unpriced | 149-162_542066 | 542066 | CardTrader's blueprint for the product names Tord Reklev; 542066 is his deck's Super Rod |

The four Prize Pack cards are sold on both the Series One and the Series
Two shelf, and the datastore holds one Prize Pack row each. Series One
(697074, 697102, 697097, 697081) prices the row and the Series Two product
gives way as its twin, without a duplicate or clash line.

## Yu-Gi-Oh: tokens that now land (4 products)

| Cardmarket id | Shelf | Product | After | TCGplayer id | Evidence |
|---|---|---|---|---|---|
| 367405 | OTS Tournament Pack 9 | Mecha Phantom Beast Token (V.1) | op09-en026_181785 | 181785 (Megaraptor) | Same art on both pictures |
| 367777 | OTS Tournament Pack 9 | Mecha Phantom Beast Token (V.2) | op09-en026_181783 | 181783 (Dracossack) | Same art on both pictures |
| 367778 | OTS Tournament Pack 9 | Mecha Phantom Beast Token (V.3) | op09-en026_181784 | 181784 (Harrliard) | Same art on both pictures |
| 851659 | Promos | NEYMAR JR EFC1-TKN | efc1-entkn_656253 | 656253 | Same card on both pictures |

## Yu-Gi-Oh: prints in another language (16 products)

Cardmarket shelves these among English cards. Neither the datastore nor
TCGplayer holds a row for any of them under any name. They were refused
with a log line ("no printing for"), or gave way as a twin, and are now
skipped as foreign.

| Cardmarket id | Shelf | Product | Number | Before | Language | Evidence |
|---|---|---|---|---|---|---|
| 263744 | Duelist of the Roses | Exodia the Forbidden One | S003 | refused | Spanish | Spanish text on the picture |
| 263745 | Duelist of the Roses | Dark Magician | S002 | refused | Spanish | Spanish text on the picture |
| 263746 | Duelist of the Roses | Blue-Eyes White Dragon | S001 | twin | Spanish | Spanish text on the picture |
| 245517 | World Championship 2004 | Exchange | S01 | refused | Spanish | Spanish text on the picture |
| 245518 | World Championship 2004 | Graceful Dice | S02 | refused | Spanish | Spanish text on the picture |
| 245519 | World Championship 2004 | Skull Dice | S03 | refused | Spanish | Third card of the same trio |
| 315081 | Duelist League Series 1 | Blue-Eyes White Dragon | S001 | twin | Spanish | Spanish text on the picture |
| 315082 | Duelist League Series 1 | Dark Magician | S002 | refused | Spanish | Spanish text on the picture |
| 301879 | Yu-Gi-Oh! The Movie Ani-Manga | Theinen the Great Sphinx | 001 | refused | French | Picture reads "Theinen le Grand Sphinx", YMM-FR001 |
| 845896 | World Championship Celebration Promos | Breaker the Magical Warrior | 2025-P01 | refused | French | World Championship 2025 promo, no English row |
| 845897 | World Championship Celebration Promos | Mirror Force | 2025-P02 | refused | French | World Championship 2025 promo, no English row |
| 109367 | Anniversary Pack | Dark Magician Girl | JP006 | refused | Japanese | Japanese text on the picture |
| 259199 | GX Tag Force 3 | White Night Queen | JP01 | refused | Japanese | Japanese text on the picture |
| 813994 | Yu-Gi-Oh! Early Days Collection | Perfectly Ultimate Great Moth | JP001 | refused | Japanese | Japanese text on the picture |
| 813995 | Yu-Gi-Oh! Early Days Collection | Seiyaryu | JP002 | refused | Japanese | Japanese text on the picture |
| 917699 | World Championship Celebration Promos | World Championship 2026 "Dark Magician" & "Dark Magician Girl" Token | 2026-JPTKN | refused | Japanese | Japanese-only token |

## Still refused in Yu-Gi-Oh (12 products)

Each is a printing the datastore does not hold yet; the lines stay in the
log until it does.

| Cardmarket id | Product | Set | Note |
|---|---|---|---|
| 903010 | Mystical Space Typhoon | 26YC | YCS Day 2 prize card 2026-2027, no TCGplayer product, number not published |
| 903011 | Enemy Controller | 26YC | same |
| 903933 | The Black Goat Laughs | 26YC | same |
| 903934 | Ultimate Slayer | 26YC | same |
| 903935 | Branded Fusion | 26YC | same |
| 903936 | Pot of Prosperity | 26YC | same |
| 903937 | Gold Sarcophagus | 26YC | same |
| 903938 | Galaxy-Eyes Photon Dragon (alternate artwork) | 26YC | same |
| 903939 | Stardust Dragon (alternate artwork) | 26YC | same |
| 903940 | Zalen the Shackled Dragon | 26YC | same |
| 904028 | Blue-Eyes Ultimate Dragon | WCJPP | 2026-JPP01, continues a series the datastore carries |
| 904031 | Polymerization | WCJPP | 2026-JPP02, continues a series the datastore carries |

These twelve, with the four Championship Prize Cards 2026 products
(913329, 913330, 913327, 913326, set 26YC), make the 16 rows handed to
datastore-gen.
