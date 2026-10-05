# ABU Games: what the solr walk reads

_Evidence for [mtgban/go-mtgban#1126](https://github.com/mtgban/go-mtgban/pull/1126), measured in the 2026-10-05 sweep._


Measured 2026-10-05 on origin/master and that day's Magic datastore, by
replaying a full capture of ABU's singles catalog (279,048 product groups)
through `preprocess` and `matchCard`, before and after.

## Etched printings

The loop skips a doc whose title says FOIL when the printing it landed on has
no foil finish. An etched printing is `Etched` and not `Foil`, so every
etched product was dropped after matching. `foilOfUnfoiled` now asks `finishNamed`,
which counts both. 1,010 active groups (1,003 titled ETCHED, 7 Secret Lair
etched-only) land that were silent before; no other group changes landing.

## One-off copies

ABU lists a single copy on its own product, titled `ID# <serial>`, and tags
what sets it apart in `magic_features`. A signed, slabbed, altered or miscut
copy was priced as the plain NM printing and sat beside the real price on one
uuid. Both queries in `Load` (the normal walk and the Alpha to The Dark walk,
which does not exclude pictured cards) now exclude `Artist Signed`,
`Artist Signed Case`, `Graded`, `Altered`, `Miscut` and `Printing Error`.
`abuBaseURL` is not what production reads: every call passes an `extra`
query, which selects `abuBaseURLFull`, so the exclusion lives in `Load`.

Census of the capture against a solr pull of every doc with those labels:

- Group counts match solr's own `group.ngroups` for the new queries exactly:
  201,690 to 175,305 (normal) and 77,358 to 62,512 (Alpha to The Dark).
- 60,860 docs in the capture carry a removed label; 41,231 groups vanish
  whole and none is split (no group holds both a removed and a kept doc).
- Active removed listings (retail price and stock): 2,285 across 2,284
  groups: Artist Signed 1,998, Graded 208, Miscut 61, Printing Error 17,
  Artist Signed Case 1. No removed doc carries a buylist offer. All 2,284 are
  `ID#` titled; each is named with its landing before in the PR.
- Retail uuids priced by two products at one grade and seller with different
  prices: 402 before, 14 after. The rest are identical-price copies.

`Error Card` is deliberately not excluded. Its docs are catalog products
(title `English`) that land on real printings and carry the buylist offers
for them - Captain's Claws OGW 162, the Arena 1999 and Urza's Legacy
no-symbol foils, Corpse Knight M20 206 - and one `ID#` Error Card has no
stock. Labels seen in the capture and left in: `Misprint` on its own (216
docs), `Crimped` (193), `Error Card` (55), `Alpha Cut Corners` (20),
`Signed By Richard Garfield` (9), `Playset of 4`. None has stock except the
Error Card catalog products.

## Titles

Three listings misspell a flavor name or splice the finish into it, and
resolve once corrected (SLD 2062, 2062 star, 1451). `Test Animate Dead` is
ABU's test product. The corrections are in `corrections.go`.

## Not changed: TLE nonfoil at the foil-only numbers

16 nonfoil listings at TLE 210-247, all buy-only, are refused as an
unprinted finish. Dropping the `IsAlternative` test in `finishSibling` lands
exactly those 16 and nothing else, on TLE 265-288 - but ABU lists those
numbers itself as `Tutorial Card` products at their own prices (Katara,
Heroic Healer buys at 0.31 there, 0.04 on the nonfoil listing). The change
would price two ABU products onto one uuid, so the refusal stays.
