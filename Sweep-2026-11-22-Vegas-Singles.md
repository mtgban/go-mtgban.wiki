# Vegas Singles: Hippolink finishes and Art Series (2026-11-22)

_Evidence for [mtgban/go-mtgban#1495](https://github.com/mtgban/go-mtgban/pull/1495), measured in the 2026-11-22 sweep._


Replay of the 2026-11-22 Hippolink capture through `vs.resolve` and the full `processProduct` path, base 512f9d829 against the PR tip, Magic datastore of 2026-11-21 and the other games' datastores of 2026-11-21. Keys are product|finish|language.

## Magic, 29,693 keys

| | base | tip |
|---|---|---|
| landed | 29,535 | 29,521 |
| refused, wrong finish (one summary line) | 0 | 14 |
| skipped, Art Series | 0 | 150 |
| logged "unknown card name" | 158 | 8 |
| (uuid, grade) pairs at two prices | 9 | 0 |

164 keys move and nothing else.

## Landed to refused: a finish the printing was never sold in

| product | offer | was landing on | Scryfall finishes |
|---|---|---|---|
| 124203 | Yidris, Maelstrom Wielder normal | C16 50 foil | foil |
| 192803 | Slith Firewalker normal | PSUS 10 foil | foil |
| 243730 | Karazikar, the Eye Tyrant normal | AFC 49 foil | foil |
| 259213 | Okaun, Eye of Chaos normal | SLD 380 star (product 455827) | foil |
| 259216 | Zndrsplt, Eye of Wisdom normal | SLD 379 star (product 455826) | foil |
| 287721 | Wild Ogre Bupkis foil | SUNF 40 nonfoil | nonfoil |
| 500148 | Wake the Dragon foil | LTC 154 nonfoil | nonfoil |
| 541384 | Bria, Riptide Rogue normal | BLB 379 foil | foil |
| 563281 | Tenacious Pup normal | MB2 262 foil | foil |
| 633390 | Seven Dwarves normal | SLD 816 foil | foil |
| 662789 | Earthbending Student normal | TLE 249 foil | foil |
| 696240 | Elektra, Daughter of the Hand normal | MSH 395 foil | foil |
| 696583 | Ultron, Artificial Malevolence normal | MSH 401 foil | foil |
| 697293 | War Machine, Avenging Arsenal foil | MSC 63 star surge foil (product 697908) | nonfoil, foil (the foil is the surge foil, TCGplayer product 697908) |

The real finish of each product still lands where Hippolink offers it (124203 foil on C16 50, 259213/259216 foil on SLD 380/379, 455826 on SLD 379 star). 192803, 287721, 500148 and 697293 have no other offer in the capture and go unpriced. Hippolink does not list product 697908.

## Refused to skipped: Art Series

Every product whose `set_name` ends in "Art Series", all refused on base: Avatar 72, AFR 24, STX 12, FIN 12, ZNR 8, KHM 6, EOE 4, CMM 4, CLB 4, BRO 2, TDM 2.

## Still logged

- 709764, 709766, 709776: Mystery Booster Commander foils.
- 511873, 512147: Spirit token products filed on the Secret Lair Drop shelf.
- 477481 Angel PTDMU 2, 477484 Zombie PTDMU 3, 477489 Urzan Automaton PTBRO 2: Southeast Asia tokens with no TCGplayer id on Scryfall; reported upstream as a Scryfall CSV.

## Other games

Pokemon, One Piece, Riftbound and Gundam: 0 keys move; buylists and logs byte-identical.
