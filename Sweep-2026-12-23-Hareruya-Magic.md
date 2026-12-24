# Sweep 2026-12-23 Hareruya Magic

_Evidence for [mtgban/go-mtgban#1914](https://github.com/mtgban/go-mtgban/pull/1914), measured in the 2026-12-23 sweep._


One capture of the store's feed (124,542 rows) replayed through the scraper's production path, on master 332398477 and on the branch, against the same AllPrintings (689,493,096 bytes).

## Tallies

| side | | before | after |
|---|---|---|---|
| retail | cards landed | 94,230 | 94,233 |
| retail | cards dropped silently | 3 | 0 |
| retail | skipped | 54 | 54 |
| buylist | cards landed | 25,411 | 25,411 |
| buylist | dropped silently (correct guards) | 2 | 2 |
| buylist | skipped | 51 | 51 |

## Per-listing diff

Four rows change and no other.

| side | store id | title | before | after | TCGplayer |
|---|---|---|---|---|---|
| retail | 120528 | `(UST-147)《Everythingamajig》(1.1.7)[The List]` | aliasing ULST 55 / 56, dropped | ULST 56 foil | 287549 |
| retail | 120511 | `(UST-113)《Ineffable Blessing》(silver-bordered)[The List]` | aliasing ULST 37 / 38, dropped | ULST 37 foil | 287563 |
| retail | 120510 | `(UST-113)《Ineffable Blessing》(Flavorful or Bland)[The List]` | aliasing ULST 37 / 38, dropped | ULST 38 foil | 287562 |
| buylist | 75935 | `(185)《Nightpack Ambusher》(Convention)[M20-P]` | M20 185 foil | PM20 185 foil, convention | 195018 |

The 50 ULST rows that already landed are unchanged.

## How each landing was checked

- Scryfall: ULST 56 is the Everythingamajig with Scry 2 and costs 1, 1 and 7; ULST 37 is the silver-bordered Ineffable Blessing; ULST 38 is Flavorful or Bland.
- The store's pictures for the four List printings were read. Its picture 0037 shows Flavorful or Bland (ULST 38), 0038 the silver-bordered version (ULST 37), 0055 the Scry 2 version (ULST 56) and 0056 the other. The store numbers each pair in its own order, so the picture number is not the List number for these cards; it agrees only for cards with a single List printing.
- Only Everythingamajig and Ineffable Blessing have two ULST printings, and of the List retail rows only these three carry a group past the card name.
- TCGplayer 195018 is "Nightpack Ambusher (2019 Convention Exclusive)", which is PM20 185 with promo type convention. The un-numbered Death Baron `[M19-P]` and Deeproot Champion `[XLN-P]` buylist rows already landed on their convention printings and do not move.

## Not measured

The "Damage" grade sits in the lazily loaded stock labels, which the capture does not hold. The CI run of 2026-12-23 logged one `unsupported Damage condition` line; the mapping to PO is covered by the condition table test.
