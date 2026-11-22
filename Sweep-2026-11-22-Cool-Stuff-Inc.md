# Cool Stuff Inc: Riftbound rune promos and Villainous Wrath (2026-11-22)

_Evidence for [mtgban/go-mtgban#1494](https://github.com/mtgban/go-mtgban/pull/1494), measured in the 2026-11-22 sweep._


Replayed through the production `buylistResolvers` and `retailResolvers`, base
512f9d829 against the PR tip, on the 2026-11-21 Riftbound and Magic datastores.
Retail is behind CSI's search reCAPTCHA since 2026-11-19, so today's captures
are buylist only; the 2026-11-12 retail and buylist captures were replayed
against today's datastore for the three products absent from today's feed.

## Totals

| Capture | Keys | Landed | Refused |
|---|---|---|---|
| Riftbound buylist, 2026-11-22 | 451 | 436 -> 444 | 10 -> 2 (both tokens) |
| Magic buylist, 2026-11-22 | 40,914 | 40,392 -> 40,393 | 4 -> 3 (token, emblem, TRK Burst Lightning) |
| Riftbound buylist, 2026-11-12 | 398 | 388 -> 396 | 2 tokens left |
| Riftbound retail, 2026-11-12 | 1,877 | 1,864 -> 1,868 | 9 tokens left |

No key moved from one landing to another and none was lost.

## Gained products

One row per product, with the key it was first measured on. The 2026-11-12
captures also gain the other feed's key for several of these products, which is
why their totals rise by more rows than are listed for them here.

| CSI key | Feed | Landing | Printing |
|---|---|---|---|
| 446983\|0 | buylist | unl-697499 | Fury Rune, Unleashed R01c |
| 446987\|0 | buylist | unl-697497 | Calm Rune, Unleashed R02c |
| 446992\|0 | buylist | unl-697496 | Mind Rune, Unleashed R03c |
| 446999\|0 | buylist (11-12) | unl-697495 | Body Rune, Unleashed R04c |
| 447002\|0 | buylist | unl-697493 | Chaos Rune, Unleashed R05c |
| 446996\|0 | buylist | unl-697492 | Order Rune, Unleashed R06c |
| 429023\|true | retail (11-12) | ogn-662902_foil | Calm Rune (B), Origins 042b |
| 429018\|1 | buylist | ogn-662899_foil | Mind Rune (B), Origins 089b |
| 429019\|true | retail (11-12) | ogn-662903_foil | Body Rune (B), Origins 126b |
| 429020\|1 | buylist | ogn-662904_foil | Chaos Rune (B), Origins 166b |
| 429021\|1 | buylist | ogn-662901_foil | Order Rune (B), Origins 214b |
| 452889\|1 | Magic buylist | aaf3e100-6b14-5c8a-a32d-8963efe2cd8e_f | Villainous Wrath, SLC 71 foil |

Each TCGplayer id was checked in the Riftbound TCGplayer catalog: the
Unleashed runes are the only R0Nc products in any group and carry Normal-only
SKUs, matching CSI's nonfoil rows; the Origins b-runes carry Foil-only SKUs and
CSI's foil rows name the same number. Fury Rune 007b (429022) already lands by
its note and has no row.
