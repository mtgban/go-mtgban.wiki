# Card Game Corner: MagicFest, M3C Extras, TRK typo and promo runes

_Evidence for [mtgban/go-mtgban#1491](https://github.com/mtgban/go-mtgban/pull/1491), measured in the 2026-11-22 sweep._


Every Card Game Corner retail listing whose landing changes with this PR. Measured on the 2026-11-22 captures, replayed through preprocess, the game matcher and the foil star twin step, against the Magic datastore of 2026-11-21 and the Riftbound datastore of 2026-11-21. 28 keys change: 0 are lost and 0 are newly refused.

## Magic (24 keys)

| SKU | Finish | Card | Before | After |
|---|---|---|---|---|
| TRK0023 | Foil | The Measure of a Man | refused: unknown card name | TRK 23 foil |
| TRK0023 | Non Foil | The Measure of a Man | refused: unknown card name | TRK 23 nonfoil |
| XM3C0040V2 | Foil | Hourglass of the Lost | M3C 92 nonfoil | M3C 40★ foil |
| XM3C0041V2 | Foil | Localized Destruction | M3C 93 nonfoil | M3C 41★ foil |
| XM3C0042V2 | Foil | Razorfield Ripper | M3C 94 nonfoil | M3C 42★ foil |
| XM3C0045V2 | Foil | Aurora Shifter | M3C 97 nonfoil | M3C 45★ foil |
| XM3C0054V2 | Foil | Aether Refinery | M3C 106 nonfoil | M3C 54★ foil |
| XM3C0055V2 | Foil | Blaster Hulk | M3C 107 nonfoil | M3C 55★ foil |
| XM3C0056V2 | Foil | Filigree Racer | M3C 108 nonfoil | M3C 56★ foil |
| XM3C0058V2 | Foil | Overclocked Electromancer | M3C 110 nonfoil | M3C 58★ foil |
| XM3C0060 | Non Foil | Sawhorn Nemesis | M3C 112 nonfoil | M3C 60 nonfoil |
| XM3C0062 | Foil | Tempt with Mayhem | M3C 114 nonfoil | M3C 62★ foil |
| XM3C0071 | Non Foil | Broodmate Tyrant | M3C 123 nonfoil | M3C 71 nonfoil |
| XM3C0072 | Non Foil | Exterminator Magmarch | M3C 124 nonfoil | M3C 72 nonfoil |
| XM3C0074 | Foil | Infested Thrinax | M3C 126 nonfoil | M3C 74★ foil |
| XM3C0074 | Non Foil | Infested Thrinax | M3C 126 nonfoil | M3C 74 nonfoil |
| XM3C0075V2 | Foil | Sphinx of the Revelation | M3C 127 nonfoil | M3C 75★ foil |
| XM3C0076V2 | Foil | Conversion Apparatus | M3C 128 nonfoil | M3C 76★ foil |
| XM3C0077V2 | Foil | Stone Idol Generator | M3C 129 nonfoil | M3C 77★ foil |
| XM3C0079V2 | Foil | Lazotep Quarry | M3C 131 nonfoil | M3C 79★ foil |
| XM3C0081 | Non Foil | Sunken Palace | M3C 133 nonfoil | M3C 81 nonfoil |
| XM3C0083 | Non Foil | Trenchpost | M3C 135 nonfoil | M3C 83 nonfoil |
| p2024PR02 | Foil | Swords to Plowshares | PF25 12 foil | SLP 20 foil |
| p2024PR02 | Non Foil | Swords to Plowshares | PF25 12 foil | SLP 20 nonfoil |

## Riftbound (4 keys)

| SKU | Finish | Card | Before | After |
|---|---|---|---|---|
| OGNX0089 | Foil | Mind Rune | refused: unknown variant | OGN 89b foil |
| OGNX0126 | Foil | Body Rune | refused: unknown variant | OGN 126b foil |
| SFDXR05b | Foil | Chaos Rune | refused: unknown variant | SFD R5b foil |
| UNLXR02b | Foil | Calm Rune | refused: unknown variant | UNL R2b foil |

## Witnesses

- MagicFest p2024PR02: the listing image is Cardmarket 755366, which is SLP 20's only Cardmarket id in the datastore. The Cardmarket catalog files it as Swords to Plowshares (V.1), number 20, in MagicFest Promos. The listing's own number is 20.
- XM3C: each moved listing's image id has the listed number in the Cardmarket catalog, on Commander: Modern Horizons 3: Extras. TCGplayer sells the same pair, for example 552977 (Extended Art) and 553017 (Extended Art) (Ripple Foil).
- TRK0023: the vendor titles it "The Measure of Man". No card in the datastore has that name, and the image is Cardmarket 919792, The Measure of a Man.
- Riftbound runes: the datastore holds lettered runes only in main sets, not in the promo sets. Cardmarket 891437 and 874111 are R02b and R05b on the Promos shelves.

## Mapping

| store:game | before | after |
|---|---|---|
| cardgamecorner:magic | 78182 / 78234 (99.934%) | 78184 / 78234 (99.936%) |
| cardgamecorner:riftbound | 1300 / 1306 (99.541%) | 1304 / 1306 (99.847%) |
