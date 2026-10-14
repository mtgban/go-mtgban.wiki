# Strike Zone promo and Secret Lair shelf moves

_Evidence for [mtgban/go-mtgban#1242](https://github.com/mtgban/go-mtgban/pull/1242), measured in the 2026-10-14 sweep._


Replay of the 41,527-row Strike Zone Magic capture through the production path, origin/master 8a2069de1 against the PR tip. Verdicts: refused 9 -> 6, silent 89 -> 87, landed 41,076 -> 41,081. Gained 5, moved 1, lost 0; every other row is byte-identical.

| Side | Shelf | Card | Finish | Before | After |
|---|---|---|---|---|---|
| retail | Promos: Standard Showdown | Elektra, Daughter of the Hand | nonfoil | refused, aliasing MSH 97 / PSPL 11 | PSPL 11 |
| retail | Promos: Standard Showdown | Elektra, Daughter of the Hand | foil | refused, aliasing MSH 97 / PSPL 11 | PSPL 11 |
| retail | Promos: Standard Showdown | Quicksilver, Brash Blur | nonfoil | refused, aliasing MSH 148 / PPRO 2026-1 | PPRO 2026-1 |
| buylist | Secret Lair | Wrenn and Six | nonfoil | quiet, unknown edition | SLP 15 |
| buylist | Secret Lair | Wrenn and Six | foil | quiet, unknown edition | SLP 15 |
| buylist | Promos: 30th Anniversary Promos | Serra Angel (001) | foil | P30A 1 | P30H 1 |

The Serra Angel move is a named correction. P30H 1 (foil, 2015 frame) retails at $150-200 with Card Kingdom and ABU bids of $62 and $85; P30A 1 (datestamped retro frame) retails near $2 with bids of $0.18. The captured buylist lists exactly two rows on that shelf, (001) and (Retro Frame), both at $100.00. Serra Angel is the only name P30H and P30A share, and the Retro Frame sibling stays on P30H 1.

Wrenn and Six is the only Secret Lair shelf name the SLP rule reaches among 28 SLP-only names; the rule requires exactly one SLP printing and no SLD, SLU, SLX or SLC one.
