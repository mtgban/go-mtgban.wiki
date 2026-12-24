# Sweep 2026-12-23: Strike Zone Secret Lair treatments

_Evidence for [mtgban/go-mtgban#1916](https://github.com/mtgban/go-mtgban/pull/1916), measured in the 2026-12-23 sweep._


Strike Zone names some Secret Lair printings by treatment ("Rainbow Foil",
"Sketch Showcase", "Black & White Foil") where the shelf holds more than one
printing of the card. The store's pages were captured once on 2026-12-23 and
replayed through `processRow` on master and on the fix, against the same
Magic datastore.

| | rows | landed | of rows with stock and price |
|---|---|---|---|
| before | 41,081 | 40,647 | 99.241% |
| after | 41,081 | 40,660 | 99.272% |

15 rows change: 13 gained, 2 moved, 0 lost.

## Per-listing moves

| side | listing | notes | price | before | after | kind |
|---|---|---|---|---|---|---|
| buylist | Fleshbag Marauder (Sketch Showcase) | Near Mint Normal English | 1.50 | dropped quietly | SLD 725 nonfoil | gained |
| buylist | Fleshbag Marauder (Sketch Showcase) | Near Mint Foil English | 2.00 | SLD 841 foil | SLD 725 foil | moved |
| buylist | Lava Dart (Rainbow Foil) | Near Mint Foil English | 8.00 | dropped quietly | SLD 2037★ foil | gained |
| buylist | Lava Dart (Raised Foil) | Near Mint Foil English | 11.00 | dropped quietly | SLD 2042 foil | gained |
| buylist | tOrMEnt oF hAiLFiRe | Near Mint Normal English | 40.00 | dropped quietly | SLD 9992 nonfoil | gained |
| buylist | Whispersilk Cloak (Rainbow Foil) | Near Mint Foil English | 15.00 | SLD 7182 foil | SLD 1574★ foil | moved |
| buylist | Winds of Abandon (Black & White Foil) | Near Mint Foil English | 26.00 | dropped quietly | SLD 882 foil | gained |
| buylist | Winds of Abandon (Rainbow Foil) | Near Mint Foil English | 5.00 | dropped quietly | SLD 1817★ foil | gained |
| buylist | Young Wolf (Black & White Foil) | Near Mint Foil English | 1.50 | dropped quietly | SLD 885 foil | gained |
| buylist | Young Wolf (Rainbow Foil) | Near Mint Foil English | 1.00 | dropped quietly | SLD 1820★ foil | gained |
| retail | Huntmaster of the Fells (Sketch Showcase) | Normal | 1.49 | dropped quietly | SLD 700 nonfoil | gained |
| retail | Lava Dart (Rainbow Foil) | Foil | 12.99 | dropped quietly | SLD 2037★ foil | gained |
| retail | Lava Dart (Raised Foil) | Foil | 17.49 | dropped quietly | SLD 2042 foil | gained |
| retail | Ornithopter Blueprint | Foil | 18.49 | dropped quietly | SLD 604 foil | gained |
| retail | tOrMEnt oF hAiLFiRe | Normal | 61.49 | dropped quietly | SLD 9992 nonfoil | gained |

## Evidence per number

Each number is the one on the TCGplayer product (Secret Lair Drop Series)
whose title the store copies, and the datastore printing at that number
carries that product id.

| listing | number | TCGplayer product |
|---|---|---|
| Whispersilk Cloak (Rainbow Foil) | 1574 | 555816 |
| Fleshbag Marauder (Sketch Showcase) | 725 | 517287 (841 is 619717, the retro frame) |
| Huntmaster of the Fells (Sketch Showcase) | 700 | 287855 |
| Lava Dart (Rainbow Foil) | 2037 | 629986 |
| Lava Dart (Raised Foil) | 2042 | 629985 |
| Winds of Abandon (Rainbow Foil) | 1817 | 625042 |
| Winds of Abandon (Black & White Foil) | 882 | 625662 |
| Young Wolf (Rainbow Foil) | 1820 | 625048 |
| Young Wolf (Black & White Foil) | 885 | 625659 |
| tOrMEnt oF hAiLFiRe | 9992 | 549475 (the store lists the other drop as "Torment of Hailfire (2287)") |
| Ornithopter Blueprint | 604 | none: first of the store's four Blueprint items, the other three land on SLD 605 to 607, and the pictures agree |

## Left alone

- Windfall, Cathartic Reunion and Thespian's Stage "(Rainbow Foil)" buylist
  rows ($24, $2, $4) stay dropped: only elimination points at a number.
- Bare Secret Lair names with several printings stay refused.
