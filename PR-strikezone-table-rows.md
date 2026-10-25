# strikezone: table rows (magic:strikezone, 2026-10-24)

_Evidence for [mtgban/go-mtgban#1294](https://github.com/mtgban/go-mtgban/pull/1294), measured in the 2026-10-24 sweep._


Production-path replay of the Strike Zone Magic feed, base 7644dbf33 versus the branch tip (ac977ea6b). Datastore: allprintings5.json, Oct 23 17:29:53 2026, 1014521350 bytes. 35,879 deduped keys, 9 moves, all gains, 0 lost, 0 moved.

| Side | Shelf | Listing | Finish | Before | After |
|---|---|---|---|---|---|
| buylist | Reality Fracture | Samut, Hazorer's Champion | Normal | unknown card name | FRA 251 nonfoil |
| buylist | Reality Fracture | Samut, Hazorer's Champion | Foil | unknown card name | FRA 251 foil |
| buylist | Reality Fracture | Samut, Hazorer's Champion (Borderless) | Normal | unknown card name | FRA 311 nonfoil |
| buylist | Reality Fracture | Samut, Hazorer's Champion (Borderless) | Foil | unknown card name | FRA 311 foil |
| buylist | Secret Lair | Assassin s Trophy | Normal | silent finishPrinted drop onto SLD 2891 (foil-only) | SLD 139 nonfoil |
| buylist | Secret Lair Commander: Heads I Win | Ponder | Normal | aliasing PLST C21-125 / DSC-73 | PLST C21-125 |
| buylist | LTR (Tales of Middle-earth) | The One Ring (Borderless) | Normal | aliasing LTR 451 / 748 | LTR 451 |
| retail | LTR (Tales of Middle-earth) | The One Ring (Borderless) | Normal | aliasing LTR 451 / 748 | LTR 451 nonfoil |
| retail | LTR (Tales of Middle-earth) | The One Ring (Borderless) | Foil | aliasing LTR 451 / 748 | LTR 451 foil |

HOC 44 and the Borderless Poster LTR 748 rows are unchanged.

Raw: ci-sweep/2026-10-24/strikezone-table-rows/{before.tsv,after.tsv,diff.py}.
