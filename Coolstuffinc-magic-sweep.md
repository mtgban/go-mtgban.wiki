# Cool Stuff Inc, Magic: the 2026-10-05 sweep

_Evidence for [mtgban/go-mtgban#1130](https://github.com/mtgban/go-mtgban/pull/1130), measured in the 2026-10-05 sweep._


What this sweep's commits changed, measured by replaying the
storefront's capture (retail shelf by shelf, and the buylist feed) through
`preprocess`, `PreprocessBuylist` and `Match` on `origin/master` (4a59b4b42)
and on the branch, against `AllPrintings5` MTGJSON 5.3.0+20261005
(672,136,534 bytes, 2026-10-05 19:29). Mapping is landed over landed,
refused and silent for the keys that are cards; tokens, signed copies,
foreign-language rows and non-cards are out of scope. A key is a product id
and a finish. The capture holds only the listings in stock when it was
taken, so "0 lost" says nothing of a curated row for a product out of stock
then: the Terror of the Peaks promo pack image (386443, POTJ 149p) is one,
and `imgname_test.go` pins it instead.

## Mapping

| side | before | after | keys |
|---|---|---|---|
| retail | 99.223% | 99.722% | 104,467 |
| buylist | 99.840% | 99.971% | 45,507 |
| both | 99.41% | 99.80% | 149,974 |

Per key, against the base replay: retail 531 gained, 218 moved, 0 lost;
buylist 60 gained, 4 moved, 0 lost. Every moved key is named in the commit
that moved it. The retail-versus-buylist disagreement census (the same
product landed on two different set and number pairs by the two feeds)
went from 79 to 27.

## What each commit measured

| commit | gained | moved | lost |
|---|---|---|---|
| lettered basic lands | retail 470 | 3 | 0 |
| The List reprints on PLST | 0 | retail 64 | 0 |
| emblem-worded cards | buylist 20 | 0 | 0 |
| promo shelf wordings | retail 7, buylist 11 | 0 | 0 |
| three typos and a Doric join | buylist 6, retail 2 | 0 | 0 |
| buylist numbers and Code | buylist 15 | buylist 4, retail 1 | 0 |
| image stems keyed by shelf | 0 | retail 10 | 0 |
| name-first image stems | 0 | retail 17 | 0 |
| trailing-name image stems | retail 35 | retail 9 | 0 |
| etched and Japanese on an image | retail 4 | 0 | 0 |
| extended art over a base image | 0 | retail 8 | 0 |
| promo pack note naming a set | retail 3 | 0 | 0 |
| promo pack images off the base set | retail 3 | retail 87 | 0 |
| Deadpool IFIYW | buylist 8, retail 3 | 0 | 0 |
| two-sided Final Fantasy variants | 0 | retail 18 | 0 |
| Miku Swan Song | 0 | retail 1 | 0 |

## Correctness of the basic land ordinal

A lettered basic with no number in its image is read as the letter's
position among the plain collector numbers of one set. That is a guess about
CSI's lettering, so it was checked against evidence the guess does not use.

- Of the 470 gained keys, 40 have a buylist row for the same product, and
  that row names the number by its own Number field. All 40 agree.
- Counted per product id, over every lettered retail product whose image
  does name a number that the set holds, the ordinal agrees with that number
  for 642 of 645 products. The three that do not are Commander 2015 Plains
  C and D (CSI letters them out of order), which land through their image
  before the ordinal is asked, and Portal Mountain C, whose image says 209
  while the matcher's own letter lands 210 before the ordinal is asked
  (unchanged from master, and left alone).
- Amonkhet holds a full-art basic (250 to 254) inside the same run as the
  three regular arts, and CSI sells it as its own unlettered product
  (`ForestFA`, `PlainsFA`). Counted with it, every lettered Amonkhet basic
  lands one art off, with A on the full art. The ordinal therefore leaves
  full-art printings out when the set holds others, and the 22 Amonkhet keys
  land the regular arts (Forest 267 to 269, Plains 255 to 257). Of the sets
  holding both, Amonkhet is the only one with a lettered listing in the
  capture; the unlettered full-art products stay refused.
- Battle Royale is the one shelf where the matcher's own letter table and
  CSI's lettering differ (the table follows another vendor). CSI's buylist
  Number runs in letter order for all 36 of its basics, so there the letter
  decides, and Swamp C and D and Plains C moved onto the buylist's numbers.
- A set holding a star or letter-suffixed sibling (Zendikar, Battle for
  Zendikar and Oath of the Gatewatch 246 and 246a, the star foils of the
  Seventh to Ninth Edition) answers nothing and stays refused.

## Decisions worth knowing

- The List redirect asks The List first and skips the original set from the
  image: the image names the printing The List copied, never The List's own
  row. Two products stay on the original printing because the retail row
  carries no number (Graypelt Refuge, Stasis Snare); their buylist rows
  disagree with each other, so they are left to the wording.
- The extended art rule and the Final Fantasy background note are
  heuristics on CSI wording. Each has a positive and a negative case in
  `imgname_test.go`, and the basic land ordinal has its own in
  `basicland_test.go`. The `Magic 30` Arcane Signet is a promo table row and
  has no test of its own: CSI files only the etched copy (P30M 1F★) under
  that note, while 1F is "Festival - Magic Con" and 1P is "Retro Frame 30th
  Anniversary Promo", and all three land.
- The extended art rule turns the image down only where the set holds an
  extended art printing; Detention Chariot DFT 294 keeps its image because
  the datastore has no extended art copy of it.
- The prerelease shelf keeps only the trailing-name stems with the stamp's
  "s": the bare number there is the intro pack's, so without the guard the
  stamped promos would move onto the intro pack printings.
- The Marvel event Command Tower is placed in `card2promo` rather than by
  number, because the buylist's promo branch rebuilds the variant from the
  notes and drops a corrected number.
- Not done: the Foil-Etched check in `coolstuffinc.go` is case-sensitive
  (`(Foil-Etched)` is not read as etched). That file belongs to the
  non-Magic sweep branch.

## Known residuals

- 241 basic land keys, nearly all the sibling cases above, Duel Deck basics
  whose image stems are a per-deck counter, and the Warhammer 40k and
  Modern Horizons 2 surge and etched basics.
- Ten Universal Promo Pack listing keys whose note names no set (Assassin's
  Trophy, Temple Garden and the other dual lands): the note carries no
  information, so the refusal is correct.
- Four finish checks in `processSearch` that drop a printing whose finishes
  the datastore lists differently (Corpse Knight M20 206, the two SDCC
  God-Eternals, Hew the Entwood LTR 361). They are the store-level foil
  check, outside `preprocess`.
- Mystery Booster Reprints Daxos and Sea Gate Oracle, whose notes name an
  edition that The List holds under two numbers.

## Upstream

A separate CSV report, kept with the sweep's notes and not in this
repository, lists CSI's own data problems that these commits work around: three misspelled names, a
joined flavor name, a misspelled note, four wrong buylist Numbers and one
conflicting edition and number.
