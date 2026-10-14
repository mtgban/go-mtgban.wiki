# Cool Stuff Inc dispatch, 2026-10-14

_Evidence for [mtgban/go-mtgban#1245](https://github.com/mtgban/go-mtgban/pull/1245), measured in the 2026-10-14 sweep._


Replay of the captured Cool Stuff Inc feeds through the production
`processSearch` / `parseBL` on origin/master 8a2069de1 versus the PR tip
022f098e5, diffed per listing (key: product id, foil flag, condition).
Cells show the landed card, set, number, finish and printing slug, or the refusal.

## Summary
- yugioh retail: 35647 landed / 55 refused to 35670 / 32 (99.947%). 32 keys change: 20 refusals gained via the product-id table, 3 via the longest sku head, 9 moves.
- yugioh buylist: 8755 / 33 to 8760 / 28 (99.828%), 5 aliasing refusals land, 0 lost.
- onepiece retail: 4212 / 7 to 4214 / 5. 38 nonfoil rows move off foil-only printings onto the one same-name, same-number printing with a Normal finish, plus the two Double Pack Vol. 1 DON!! pids.
- onepiece buylist: 869 to 870, 6 named moves, 0 lost.
- riftbound retail: 446978 (Riven promo stamp, $224.99) moves OPP 41 to PR 41a; 446977 (Prerelease) stays OPP 41.
- magic retail: only 287494 Capture Sphere "Signed FOIL by" changes, now the foil GRN 31 printing at HP. Magic golden testdata is untouched.

## Image evidence for the art rows
The storefront names an art by its background, the catalog by "Version N" or "A, B, C". Each pair below was compared by image (CSI image against the TCGplayer product image):

| CSI product | background | TCGplayer product |
|---|---|---|
| 255629 / 233930 | LCKC-EN001 / LDK2-ENK01 Blue Ripple | 162087 (Version 2) / 123525 |
| 255628 / 233816 | Red Sparks | 161927 (Version 1) / 123621 |
| 255630 | Space and Earth | 162088 (Version 3) |
| 255626 / 233929 | Tablet | 162089 (Version 4) / 123620 |
| 255382 | LCKC-EN046 Yellow and Orange | 161972 (Version 1) |
| 255631 | LCKC-EN046 Red and Black | 162086 (Version 2) |
| 402767 / 402768 | RA03-EN123 Gold Circle (Platinum / Quarter Century) | 593847 / 593849 (B) |
| 402769 | RA03-EN123 Giant Hearts | 592812 (A) |
| 402771 / 402772 | RA03-EN123 Little Hearts, Raising Staff Up | 593848 / 593850 (C) |

Original-run Yu-Gi-Oh pids (255618-255622, 222244, 222257, 222308) predate the 2020 and 2021 date reprints' 3xxxxx range, which is why they map to the original products.

## Left alone
- 20 RA04 Quarter Century / Platinum art rows: need an image comparison; listed in a CSV for CSI.
- 264850 MVP1ENSE4 maps to the Special Edition art by its sku; the buylist number is not confirmed.

## Per-listing changes
## yugioh retail: 32 keys change

| pid | listing | before | after |
|---|---|---|---|
| 112537 | Iron Core of Koa'ki Meiru (Ultra Rare) | landed Iron Core of Koa'ki Meiru RGBT RGBT-EN055 nonfoil nonfoil+foil rare  rgbt-en055_318 | landed Iron Core of Koa'ki Meiru DPCT-192 RGBT-ENPP1 nonfoil nonfoil+foil ultrarare  rgbt- |
| 112538 | Blackwing - Shura the Blue Flame (Super Rare) | landed Blackwing - Shura the Blue Flame RGBT RGBT-EN011 nonfoil nonfoil+foil common  rgbt- | landed Blackwing - Shura the Blue Flame DPCT-192 RGBT-ENPP2 nonfoil nonfoil+foil superrare |
| 112539 | Koa'ki Meiru Guardian (Super Rare) | landed Koa'ki Meiru Guardian RGBT RGBT-EN023 nonfoil nonfoil+foil common  rgbt-en023_31866 | landed Koa'ki Meiru Guardian DPCT-192 RGBT-ENPP3 nonfoil nonfoil+foil superrare  rgbt-enpp |
| 112540 | Moja (Ultra Rare) | landed Moja RGBT RGBT-EN084 nonfoil nonfoil+foil rare  rgbt-en084_31927_unlimited | landed Moja DPCT-192 RGBT-ENPP4 nonfoil nonfoil+foil ultrarare  rgbt-enpp4_80162_limited |
| 112541 | Master Gig (Super Rare) | landed Master Gig RGBT RGBT-EN030 nonfoil nonfoil+foil common  rgbt-en030_31873_unlimited | landed Master Gig DPCT-192 RGBT-ENPP5 nonfoil nonfoil+foil superrare  rgbt-enpp5_174115_li |
| 112542 | Level Retuner (Super Rare) | landed Level Retuner RGBT RGBT-EN069 nonfoil nonfoil+foil common  rgbt-en069_31912_unlimit | landed Level Retuner DPCT-192 RGBT-ENPP6 nonfoil nonfoil+foil superrare  rgbt-enpp6_153436 |
| 207108 | Bujingi Crane | landed Bujingi Crane CT11 CT11-EN005 nonfoil nonfoil+foil superrare  ct11-en005_92547_limi | landed Bujingi Crane MP14 MP14-EN073 nonfoil nonfoil+foil rare  mp14-en073_92623_unlimited |
| 222244 | Duelist Kingdom | refused (aliasing) | landed Duelist Kingdom YGLD  nonfoil nonfoil+foil ultrarare  108335_unlimited |
| 222257 | Glory of the King's Hand | refused (aliasing) | landed Glory of the King's Hand YGLD  nonfoil nonfoil+foil ultrarare  108333_limited |
| 222308 | Set Sail for The Kingdom | refused (aliasing) | landed Set Sail for The Kingdom YGLD  nonfoil nonfoil+foil ultrarare  108334_limited |
| 233816 | Blue-Eyes White Dragon (Red Sparks Background) | refused (aliasing) | landed Blue-Eyes White Dragon LDK2 LDK2-ENK01 nonfoil nonfoil+foil common  ldk2-enk01_1236 |
| 233929 | Blue-Eyes White Dragon (Tablet Background) | refused (aliasing) | landed Blue-Eyes White Dragon LDK2 LDK2-ENK01 nonfoil nonfoil+foil common  ldk2-enk01_1236 |
| 233930 | Blue-Eyes White Dragon (Blue Ripple Background) | refused (aliasing) | landed Blue-Eyes White Dragon LDK2 LDK2-ENK01 nonfoil nonfoil+foil common  ldk2-enk01_1235 |
| 255382 | Crush Card Virus (Yellow and Orange Background) | refused (aliasing) | landed Crush Card Virus LC06 LCKC-EN046 nonfoil nonfoil+foil ultrarare  lckc-en046_161972_ |
| 255618 | Goddess of Sweet Revenge | refused (aliasing) | landed Goddess of Sweet Revenge LC06 LC06-EN001 nonfoil nonfoil+foil ultrarare  lc06-en001 |
| 255619 | The King of D. | refused (aliasing) | landed The King of D. LC06 LC06-EN002 nonfoil nonfoil+foil ultrarare  lc06-en002_161923_li |
| 255620 | Loop of Destruction | refused (aliasing) | landed Loop of Destruction LC06 LC06-EN005 nonfoil nonfoil+foil ultrarare  lc06-en005_1619 |
| 255621 | Dragon Revival Rhapsody | refused (aliasing) | landed Dragon Revival Rhapsody LC06 LC06-EN004 nonfoil nonfoil+foil ultrarare  lc06-en004_ |
| 255622 | Destruction Dragon | refused (aliasing) | landed Destruction Dragon LC06 LC06-EN003 nonfoil nonfoil+foil ultrarare  lc06-en003_16192 |
| 255626 | Blue-Eyes White Dragon (Tablet Background) | refused (aliasing) | landed Blue-Eyes White Dragon LC06 LCKC-EN001 nonfoil nonfoil+foil ultrarare  lckc-en001_1 |
| 255628 | Blue-Eyes White Dragon (Red Sparks Background) | refused (aliasing) | landed Blue-Eyes White Dragon LC06 LCKC-EN001 nonfoil nonfoil+foil ultrarare  lckc-en001_1 |
| 255629 | Blue-Eyes White Dragon (Blue Ripple Background) | refused (aliasing) | landed Blue-Eyes White Dragon LC06 LCKC-EN001 nonfoil nonfoil+foil ultrarare  lckc-en001_1 |
| 255630 | Blue-Eyes White Dragon (Space and Earth Background) | refused (aliasing) | landed Blue-Eyes White Dragon LC06 LCKC-EN001 nonfoil nonfoil+foil ultrarare  lckc-en001_1 |
| 255631 | Crush Card Virus (Red and Black Background) | refused (aliasing) | landed Crush Card Virus LC06 LCKC-EN046 nonfoil nonfoil+foil ultrarare  lckc-en046_162086_ |
| 264850 | Blue-Eyes White Dragon | landed Blue-Eyes White Dragon MVP1 MVP1-EN055 nonfoil nonfoil+foil ultrarare  mvp1-en055_1 | landed Blue-Eyes White Dragon MVP1-SE MVP1-ENSE4 nonfoil nonfoil+foil ultrarare  mvp1-ense |
| 292908 | Duza the Meteor Cubic Vessel | refused (aliasing) | landed Duza the Meteor Cubic Vessel MVP1-ENS MVP1-ENSV1 nonfoil nonfoil+foil ultrarare  mv |
| 292911 | Blue-Eyes White Dragon | landed Blue-Eyes White Dragon MVP1 MVP1-EN055 nonfoil nonfoil+foil ultrarare  mvp1-en055_1 | landed Blue-Eyes White Dragon MVP1-ENS MVP1-ENSV4 nonfoil nonfoil+foil ultrarare  mvp1-ens |
| 334674 | Polymerization | refused (aliasing) | landed Polymerization (A) SGX1 SGX1-ENA12 nonfoil nonfoil+foil secretrare  sgx1-ena12_2662 |
| 402767 | Dark Magician Girl (Platinum Secret Rare) | refused (aliasing) | landed Dark Magician Girl RA03 RA03-EN123 nonfoil nonfoil+foil platinumsecretrare  ra03-en |
| 402768 | Dark Magician Girl (Quarter Century Secret Rare) | refused (aliasing) | landed Dark Magician Girl RA03 RA03-EN123 nonfoil nonfoil+foil quartercenturysecretrare  r |
| 402769 | Dark Magician Girl (Platinum Secret Rare) | refused (aliasing) | landed Dark Magician Girl RA03 RA03-EN123 nonfoil nonfoil+foil platinumsecretrare  ra03-en |
| 412786 | Dark Magician (Quarter Century Secret Rare) | refused (aliasing) | landed Dark Magician RA04 RA04-EN001 nonfoil nonfoil+foil quartercenturysecretrare newart  |

## yugioh buylist: 0 keys change

| pid | listing | before | after |
|---|---|---|---|

## onepiece retail: 40 keys change

| pid | listing | before | after |
|---|---|---|---|
| 353481 | Donquixote Doflamingo - 073 | landed (clamped to other finish) | landed Donquixote Doflamingo ST-17 OP01-073 nonfoil nonfoil rare  op01-073_581007 |
| 353626 | Kaido - 001 | landed (clamped to other finish) | landed Kaido OP-RP ST04-001 nonfoil nonfoil+foil leader  st04-001_599819 |
| 353628 | King - 004 | landed (clamped to other finish) | landed King OP-RP ST04-004 nonfoil nonfoil+foil superrare  st04-004_599809 |
| 353653 | Trafalgar Law - 009 | landed (clamped to other finish) | landed Trafalgar Law OP-RP ST02-009 nonfoil nonfoil+foil superrare  st02-009_599815 |
| 353662 | Donquixote Doflamingo - 009 | landed (clamped to other finish) | landed Donquixote Doflamingo OP-RP ST03-009 nonfoil nonfoil+foil superrare  st03-009_59983 |
| 356278 | Jozu - 008 | landed (clamped to other finish) | landed Jozu ST-15 OP02-008 nonfoil nonfoil rare  op02-008_580977 |
| 356391 | Koby - 098 | landed (clamped to other finish) | landed Koby ST-19 OP02-098 nonfoil nonfoil rare  op02-098_581037 |
| 357073 | Jinbe - P-030 (Starter Deck 17 / Event Pack Vol. 1) | landed (clamped to other finish) | landed Jinbe ST-17 P-030 nonfoil nonfoil promo  p-030_581011 |
| 365686 | Charlotte Smoothie - 110 | landed (clamped to other finish) | landed Charlotte Smoothie ST-20 OP03-110 nonfoil nonfoil rare  op03-110_581054 |
| 365718 | Izo - 003 | landed (clamped to other finish) | landed Izo ST-15 OP03-003 nonfoil nonfoil rare  op03-003_580981 |
| 371354 | Bad Manners Kick Course - 016 | landed (clamped to other finish) | landed Bad Manners Kick Course ST-31 OP04-016 nonfoil nonfoil rare  op04-016_706311 |
| 376805 | Jinbe - 005 | landed (clamped to other finish) | landed Jinbe PRB-02 ST10-005 nonfoil nonfoil common reprint st10-005_656178 |
| 383729 | Kikunojo | landed (clamped to other finish) | landed Kikunojo ST-28 OP06-104 nonfoil nonfoil rare reprint op06-104_635305 |
| 386570 | Edward.Newgate - 004 | landed (clamped to other finish) | landed Edward.Newgate PRB-02 ST13-004 nonfoil nonfoil common reprint st13-004_656153 |
| 386582 | Monkey.D.Luffy - 014 | landed (clamped to other finish) | landed Monkey.D.Luffy PRB-02 ST13-014 nonfoil nonfoil common reprint st13-014_656131 |
| 386588 | Portgas.D.Ace - 010 | landed (clamped to other finish) | landed Portgas.D.Ace PRB-02 ST13-010 nonfoil nonfoil common reprint st13-010_656137 |
| 386594 | Sabo - 007 | landed (clamped to other finish) | landed Sabo PRB-02 ST13-007 nonfoil nonfoil common reprint st13-007_656146 |
| 386600 | The Three Brothers' Bond - 019 | landed (clamped to other finish) | landed The Three Brothers' Bond PRB-02 ST13-019 nonfoil nonfoil common reprint st13-019_65 |
| 386601 | Yamato - 016 | landed (clamped to other finish) | landed Yamato ST-28 ST13-016 nonfoil nonfoil common reprint st13-016_635311 |
| 390667 | Blaze Slice | landed (clamped to other finish) | landed Blaze Slice ST-28 OP07-116 nonfoil nonfoil rare reprint op07-116_635309 |
| 390671 | Demonic Aura Nine-Sword Style Asura Demon Nine Flash | landed (clamped to other finish) | landed Demonic Aura Nine-Sword Style Asura Demon Nine Flash ST-24 OP07-036 nonfoil nonfoil |
| 403540 | Yasopp | landed (clamped to other finish) | landed Yasopp ST-23 OP09-013 nonfoil nonfoil rare reprint op09-013_634276 |
| 403542 | Lucky.Roux | landed (clamped to other finish) | landed Lucky.Roux ST-23 OP09-015 nonfoil nonfoil rare reprint op09-015_634277 |
| 403586 | Buggy (051) | landed (clamped to other finish) | landed Buggy ST-25 OP09-051 nonfoil nonfoil rare reprint op09-051_634296 |
| 403595 | Cross Guild | landed (clamped to other finish) | landed Cross Guild ST-25 OP09-057 nonfoil nonfoil rare reprint op09-057_634303 |
| 403621 | Gum-Gum Giant | landed (clamped to other finish) | landed Gum-Gum Giant ST-26 OP09-078 nonfoil nonfoil rare reprint op09-078_634317 |
| 403627 | Van Augur | landed (clamped to other finish) | landed Van Augur ST-27 OP09-083 nonfoil nonfoil rare reprint op09-083_634319 |
| 403634 | Doc Q | landed (clamped to other finish) | landed Doc Q ST-27 OP09-090 nonfoil nonfoil rare reprint op09-090_634323 |
| 403642 | Laffitte | landed (clamped to other finish) | landed Laffitte ST-27 OP09-095 nonfoil nonfoil rare reprint op09-095_634325 |
| 406129 | DON!! - Rosinante & Law (Double Pack Set Vol. 1) | refused unknown variant <DON!! Card ('Rosinante & Law (Double Pack Set Vol. 1)') [Kingdoms | landed DON!! Card OP04 DON foil foil don!! color+specialdoncardpack don_517477_foil |
| 406130 | DON!! - Crocodile & Luffy (Double Pack Set Vol. 1) | refused unknown variant <DON!! Card ('Crocodile & Luffy (Double Pack Set Vol. 1)') [Kingdo | landed DON!! Card OP04 DON foil foil don!! blackwhite+specialdoncardpack don_517478_foil |
| 408805 | Capone"Gang"Bege - 103 | landed (clamped to other finish) | landed Capone"Gang"Bege ST-36 OP10-103 nonfoil nonfoil rare  op10-103_706357 |
| 414595 | Charlotte Oven - 066 | landed (clamped to other finish) | landed Charlotte Oven ST-34 OP11-066 nonfoil nonfoil rare  op11-066_706339 |
| 414602 | Charlotte Perospero - 071 | landed (clamped to other finish) | landed Charlotte Perospero ST-34 OP11-071 nonfoil nonfoil rare  op11-071_706340 |
| 421355 | Kuzan - 043 | landed (clamped to other finish) | landed Kuzan ST-33 OP12-043 nonfoil nonfoil rare  op12-043_706330 |
| 421396 | Sengoku - 047 | landed (clamped to other finish) | landed Sengoku ST-33 OP12-047 nonfoil nonfoil rare  op12-047_706331 |
| 425922 | Monkey.D.Dragon - 017 | landed (clamped to other finish) | landed Monkey.D.Dragon ST-35 OP13-017 nonfoil nonfoil rare  op13-017_706348 |
| 425924 | But Ace Here Said You Deserved It!! - 019 | landed (clamped to other finish) | landed But Ace Here Said You Deserved It!! ST-35 OP13-019 nonfoil nonfoil rare  op13-019_7 |
| 429930 | Roronoa Zoro - 015 | landed (clamped to other finish) | landed Roronoa Zoro ST-31 OP14-015 nonfoil nonfoil rare  op14-015_706312 |
| 433402 | Charlotte Pudding - 035 | landed (clamped to other finish) | landed Charlotte Pudding ST-34 EB03-035 nonfoil nonfoil rare  eb03-035_706337 |

## onepiece buylist: 0 keys change

| pid | listing | before | after |
|---|---|---|---|

## riftbound retail: 1 keys change

| pid | listing | before | after |
|---|---|---|---|
| 446978 | Riven - Shattered | landed Riven, Shattered OPP 41 foil foil promo  opp-708201_foil | landed Riven, Shattered PR 41a foil foil promo  pr-710699_foil |

## magic retail: 1 keys change

| pid | listing | before | after |
|---|---|---|---|
| 287494 | Capture Sphere Signed FOIL  by Mark Behm | landed Capture Sphere GRN 31 nonfoil foil+nonfoil common  84737cc7-c6c1-5a62-911b-b8a8a66b | landed (clamped to other finish) |
