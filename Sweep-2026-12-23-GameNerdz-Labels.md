# Game Nerdz labels, 2026-12-23

_Evidence for [mtgban/go-mtgban#1922](https://github.com/mtgban/go-mtgban/pull/1922), measured in the 2026-12-23 sweep._


Buylist captures of 2026-12-23 replayed through `resolveProduct`, master
332398477 against the branch. Magic has no capture: its two rows come from
the store's saved records.

## Per-listing changes

| Game | Store id | Listing | Before | After |
|---|---|---|---|---|
| Magic | AORg0uG4uX | Austere Command (PLIST-1015) - The List | aliasing detected | PLST LRW-3, TCGplayer 492617 |
| Magic | u3HcWyD9KE | Swiftfoot Boots (PLIST-271) - The List | aliasing detected | PLST A25-234, TCGplayer 222522 |
| One Piece | bMvCBLVR99 | Roronoa Zoro - (Reprint) OP09-076 (OP09-076) Premium Booster -The Best- Vol. 2 Foil | refused, landed outside its shelf's set | op09-076_656081_foil (PRB02) |
| Pokemon | DahUMHathO | Dragapult - 091/192 [Rebel Clash] 91 - Miscellaneous Cards & Products Holofoil | 091-192_695474_reverseholofoil (Library Exclusive) | 091-192_277675_holofoil |
| Pokemon | ndBQlQ9OGJ | Glaceon ex - 026/131 (Holiday Calendar) 26 - SV Prismatic Evolutions Holofoil | 026-131_610381_holofoil (PRE) | 026-131_650960_holofoil (miscellaneous shelf) |
| Lorcana | TidBCfaGbJ | Agnarr - King of Arendelle (114/204) - Winterspell Cold Foil | 2577, the plain card | skipped |
| Lorcana | B0QxTv4Ad0 | Brutus - Fearsome Crocodile (125/204) - Reign of Jafar Cold Foil | 1789, the plain card | skipped |
| Lorcana | hD3yxEjRHP | Iduna - Alarmed Queen (113/204) - Winterspell Cold Foil | 2576, the plain card | skipped |
| Lorcana | ZkPfZvKaBp | Kanga - Peaceful Gatherer (138/204) - Winterspell Cold Foil | 2601, the plain card | skipped |
| Lorcana | Q45KNhUvkF | Roo - Little Helper (137/204) - Winterspell Cold Foil | 2600, the plain card | skipped |

Totals: 3 gained, 2 moved, 5 landed to silent, nothing lost otherwise, over
5,225 Lorcana, 6,094 One Piece and 35,259 Pokemon products.

## Evidence

- The List: each record carries the TCGplayer id of the printing it now
  lands on, with frame 2003 (Austere Command) and the set watermark
  (Swiftfoot Boots). Each sits beside the store's current product for the
  same printing (X7EnLI33qQ, CVm1oKLBce), so the pair is reported as bought
  at several prices.
- Zoro: the record carries 656081, TCGplayer's "Roronoa Zoro - OP09-076" in
  PRB02. "(Reprint)" is ST-26's 634315.
- Dragapult: the record carries 277675, which TCGplayer names "Dragapult -
  091/192 [Rebel Clash]".
- Glaceon ex: the record carries 650960. All 31 Holiday Calendar products in
  the capture land on the miscellaneous shelf.
- Lorcana: each of the five has the plain product's image, TCGplayer id and
  price (0.25 retail, 0.01 buy), beside a plain product that still lands and
  a "(Foil)" product that lands on the Panorama twin. No price is lost. All
  30 products landing on a Panorama twin are the store's "(Foil)" products,
  as on master.

## Report for the store

| Store id | Field | Now | Should be |
|---|---|---|---|
| AORg0uG4uX | title tag | PLIST-1015 | PLST LRW-3; duplicates X7EnLI33qQ |
| u3HcWyD9KE | title tag | PLIST-271 | PLST A25-234; duplicates CVm1oKLBce |
| TidBCfaGbJ | product | stale Cold Foil variant of regular product 675500 | retire; the foil is YJwXBP8oSv (678862) |
| B0QxTv4Ad0 | product | stale Cold Foil variant of regular product 631431 | retire; the foil is VRSHAlZQeC (633431) |
| hD3yxEjRHP | product | stale Cold Foil variant of regular product 675499 | retire; the foil is SP5qPQtCFL (678861) |
| ZkPfZvKaBp | product | stale Cold Foil variant of regular product 676218 | retire; the foil is a64OHGB8wX (678864) |
| Q45KNhUvkF | product | stale Cold Foil variant of regular product 676217 | retire; the foil is MfKfJCyxN0 (678863) |
| ndBQlQ9OGJ | setName | SV: Prismatic Evolutions | Miscellaneous Cards & Products |
| bMvCBLVR99 | title label | (Reprint) | none |
