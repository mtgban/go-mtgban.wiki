# Game Nerdz preprocess rows (2026-10-24)

_Evidence for [mtgban/go-mtgban#1304](https://github.com/mtgban/go-mtgban/pull/1304), measured in the 2026-10-24 sweep._


Per-listing diff of the September Game Nerdz catalog (140,564 listings, retail then buylist as bantool runs it), origin/master af1222baf against the PR tip. Exactly 7 listings change, all refused to landed; none lost or moved.

| side | vendor listing | before | after |
|---|---|---|---|
| retail | Rhys the Redeemed (PCTB-045), From Cute to Brute | aliasing detected | PLST SHM-237 nonfoil |
| buylist | Rhys the Redeemed (PCTB-045), From Cute to Brute | aliasing detected | PLST SHM-237 nonfoil |
| buylist | Great Furnace (PHED-066), Heads I Win, Tails You Lose Foil | aliasing detected | PLST MRD-282 foil |
| buylist | Knowledge Pool (FMB1-103), Mystery Booster Retail Edition Foils | unknown variant | PLST MBS-111 foil |
| buylist | Orb of Dragonkind (WPN-001) | unknown variant | PLG21 J1 foil |
| buylist | Orb of Dragonkind (WPN-002) | unknown variant | PLG21 J2 foil |
| buylist | Orb of Dragonkind (WPN-003) | unknown variant | PLG21 J3 foil |
| buylist (pokemon) | Clefairy - 381/SM-P (Dream League), SM Promos Holofoil | unknown card name | SMP 381 dreamleague holofoil |

Unchanged on the deck shelves (byte-identical): Beast Whisperer PCTB-025 (PLST GRN-123), Embercleave PHED-021 (PLST ELD-120), Fiery Gambit PHED-022 foil retail and buylist (PLST MRD-90 foil).

Why the deck shelves needed the deck list: the List prints Rhys and Great Furnace twice, so a name-only lookup aliases. The SLD deck names the exact printing.

Corpus check: a 35,199-row Pokemon corpus replay diffs empty.
