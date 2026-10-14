# Manaleak imageless rows, 2026-10-14

_Evidence for [mtgban/go-mtgban#1256](https://github.com/mtgban/go-mtgban/pull/1256), measured in the 2026-10-14 sweep._


Replay of the 2026-10-14 Manaleak crawl through the scraper's own `match`, master 8a2069de1 against the branch, counted per listing (the crawl serves 114 listings twice).

## Totals

| side | master | branch |
|---|---|---|
| retail landed | 49,177 | 49,987 |
| retail silent (no id) | 905 | 34 |
| retail skipped | 9 | 70 |
| retail refused | 1 (Emblem) | 1 (same) |
| buylist landed | 771 | 772 |
| buylist silent | 1 | 0 |

0 of the 49,958 base non-silent listings moved or changed verdict. Net gain: 810 retail listings and 1 buylist listing; 61 more are skipped.

## Rows that were silent on master and land now, by the product page's category (top 15)

| category | gained |
|---|---|
| Promos | 237 |
| Starter Commander Decks | 67 |
| Battle for Zendikar | 41 |
| Duels of the Planeswalkers | 31 |
| Deckmasters | 29 |
| Unstable | 29 |
| Throne of Eldraine | 27 |
| The List | 27 |
| Fate Reforged | 23 |
| Strixhaven: Mystical Archives | 18 |
| Ravnica Allegiance | 17 |
| Dragons of Tarkir | 14 |
| Double Masters 2022 | 13 |
| Magic Origins | 13 |
| Khans of Tarkir | 13 |

## Promo shelf rows that were skipped on master and land now (20)

| product | name | category | code | landed |
|---|---|---|---|---|
| 66519 | Ancient Hellkite - Prerelease Promo Foil | Magic 2011 | mtgMLP_11-f | PM11 122★ foil |
| 63251 | Bonescythe Sliver - Promo Foil | Magic 2014 Core Set | mtgMBP_68-f | PDP14 1 foil |
| 27035 | Consume Spirit | Promos | mtgMBP_54 | PIDW 6 nonfoil |
| 66536 | Earwig Squad - Prerelease Promo Foil | Morningtide | mtgMLP_1-f | PMOR 60★ foil |
| 63279 | Frost Titan - Foil | Promos | mtgMBP_34-f | PDP12 1 foil |
| 63283 | Genesis Hydra - Foil | Promos | mtgMBP_142-f | PM15 176★ foil |
| 63287 | Grave Titan - Foil | Promos | mtgMBP_35-f | PDP12 2 foil |
| 63297 | Inferno Titan - Foil | Duels of the Planeswalkers | mtgMBP_36-f | PDP12 3 foil |
| 63307 | Lightning Hounds - Book Promo Foil | Mercadian Masques | mtgMBP_10-f | PMEI 2000-1 foil |
| 63313 | Merfolk Mesmerist - Foil | Promos | mtgMBP_45-f | PURL 4 foil |
| 27094 | Nalathni Dragon | Promos | mtgMBP_3 | PDRC 1 nonfoil |
| 63320 | Ogre Battledriver - Promo Foil | Magic 2014 Core Set | mtgMBP_69-f | PDP14 2 foil |
| 63336 | Sandsteppe Citadel - Foil | Promos | mtgMBP_134-f | CP3 6 foil |
| 27121 | Serra Avatar - Promo | Magic 2013 | mtgMBP_48 | PDP13 2 nonfoil |
| 27129 | Spined Wurm | Promos | mtgMBP_11 | PMEI 2001-1 nonfoil |
| 63346 | Soul Of Ravnica - Promo Foil | Magic 2015 Core Set | mtgMBP_87-f | PDP15 1 foil |
| 63347 | Soul Of Zendikar - Promo Foil | Magic 2015 Core Set | mtgMBP_88-f | PDP15 2 foil |
| 63363 | Warmonger - Foil | Promos | mtgMBP_12-f | PMEI 1999-2 foil |
| 27147 | Windseeker Centaur | Promos | mtgMBP_7 | PHPR 3 nonfoil |
| 63365 | Xathrid Necromancer - Foil | Promos | mtgMBP_91-f | PM14 A12 foil |

## Silent drops left (34), all non-cards

Repack bundles ("20 x Forests", "5 x Red Magic the Gathering Rare Cards", and similar), sealed (a Foundations beginner box, a Play Booster pack, a Challenger Deck) and store event entries (Commander Nights, Modern FNM player entries).

## Skipped on purpose (70 retail listings)

- 37 Jumpstart theme cards (no datastore printing to land on) and other tokens.
- EURO, APAC and ARENA basic lands: the shelf indexes them by the storefront's own number.
- Promos whose finish holds two or more promo printings and nothing in the row tells them apart: Niv-Mizzet CP_2, Siege Rhino, Honored Hierarch, Dromoka, Terastodon, Soltari Priest, Goblin Warchief FNMP_72, Electrolyze, Treasure Hunt, Liliana Vess.
