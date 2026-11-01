# Card Game Corner Magic Promo shelves (go-mtgban#1367)

_Evidence for [mtgban/go-mtgban#1367](https://github.com/mtgban/go-mtgban/pull/1367), measured in the 2026-11-01 sweep._


Replays on the 2026-11-01 datastores, production path, base = origin/master 9fcde9b56. Full diffs: `ci-sweep/2026-11-01/cardgamecorner-magic-promo/base-*.tsv` vs `new-*.tsv`.

| Feed | Landed | Refused |
|---|---|---|
| Retail | 103,103 -> 103,109 | 124 -> 120 |
| Buylist | 5,645 -> 5,648 | 14 -> 11 |

## Retail gains (12 diff lines, nothing lost or moved)
| SKU | Card | Before | After |
|---|---|---|---|
| p2010PR01 (3 conditions, foil) | Lightning Bolt (Version 2) | unknown edition | P10/1 |
| p2023DCI0002 | Snapcaster Mage (V.2) | unknown edition | PR23/2 |
| p2023PP01 nonfoil + foil | Mystical Dispute (V.2) | match:unsupported | PR23/1 |

## Buylist gains (no landed row moves)
| SKU | Card | Before | After |
|---|---|---|---|
| DCI0030 | Living End | aliasing SLP/30 vs SOA/30 | SLP/30 |
| p2024DCI31 | Plains | aliasing DDO/31 vs SLP/31 | SLP/31 |
| DCI0034 | Mountain | aliasing PD2/34 vs SLP/34 | SLP/34 |

## Counterfactual
Retail DCI Promo shelf (resolved by image): all 16 landed SKUs where the SLP guard fires landed on SLP; none of the 7 non-SLP landings (PF25, PW26, PR23, BLB, WMC, PW24, PSPL) would fire it. Thing in the Ice (DCI0003) stays on PR23/3.
