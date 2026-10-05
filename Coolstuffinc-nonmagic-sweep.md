# Cool Stuff Inc, non-Magic games: the 2026-10-05 sweep

_Evidence for [mtgban/go-mtgban#1125](https://github.com/mtgban/go-mtgban/pull/1125), measured in the 2026-10-05 sweep._


What the `sweep1005-csi-other` commits changed, measured by replaying the
storefront's own capture (a live crawl recorded through a tape transport,
retail shelf by shelf and the buylist feed) through `processSearch` and
`parseBL` on `origin/master` (4a59b4b42) and on the branch, against the
datastores built 2026-10-04. Mapping is landed over landed, refused and
silent for the keys that are cards; tokens, sealed, unreleased and
character-art cards are out of scope.

## Mapping, per side

| game | side | before | after |
|---|---|---|---|
| onepiece | retail | 98.563% | 99.832% |
| onepiece | buylist | 97.981% | 99.737% |
| pokemon | retail | 99.841% | 99.956% |
| pokemon | buylist | 99.563% | 99.781% |
| yugioh | retail | 99.808% | 99.811% |
| yugioh | buylist | 99.497% | 99.719% |
| lorcana | retail | 99.926% | 100% |
| lorcana | buylist | 99.324% | 100% |
| riftbound | retail | 99.750% | 100% |
| riftbound | buylist | 100% | 100% |
| gundam | retail | 99.921% | 100% |
| gundam | buylist | 99.761% | 100% |
| palworld | retail | 100% | 100% |
| palworld | buylist | 86.957% | 100% |

## What moved, by theme

Every listing that changed landing is named in the commit that changed it.
No listing that landed before stopped landing. The moves, as counts of
distinct listings (a listing is a product id and finish):

- **One Piece, product id table** (`onePiecePIDs`): 53 DON!! cards and
  reprinted promos named by their TCGplayer product. The two OP01 and OP02
  "quote" DON!! cards (353757, 357696) are mapped to the Manga printings by
  elimination: those are the only foil DON!! cards the datastore holds for
  the two sets besides the Film Red one. Retail refused 60 to 13, buylist
  23 to 4. A 54th row names the Offline Regional Scratchmen Apoo (386653),
  whose buylist Number says ST03-008 where its own note says ST02-008; one
  more buylist listing lands.
- **One Piece, retail reads what the buylist reads**: Afro Luffy (434524)
  onto the Bandai Card Games Fest 25-26 printing, the Film Red collection
  Uta (379024), 12 ST21 and 5 ST30 Full Art or Textured Foil listings onto
  their Parallel rows.
- **One Piece, Alternate Art on OP01/OP02**: 10 retail and 1 buylist
  listings off the PRB-01 reprint or the manga row onto the Parallel row;
  four of them (353487, 353507, 353518, 353587) used to land two ids at
  once (the parallel and its pre-errata copy, or PRB-01).
- **One Piece, 25th Edition collection**: 7 retail and 1 buylist onto the
  Alternate Art on One Piece Promotion Cards.
- **Pokemon, Energy Foil**: 139 retail and 26 buylist listings from the plain
  card onto the `energysymbolpattern` reverse holo.
- **Pokemon, cosmos holo**: 35 moved and 1 gained retail, 16 moved and 1
  gained buylist, from the base set's nonfoil onto the MCAP cosmos holo at
  the same number.
- **Pokemon, refusals landed**: ME numbers (14), the jumbo shelf (10),
  note-named shelves (23), Vivillon and respellings, Professor, the BW100
  deck exclusive.
- **Yu-Gi-Oh buylist**: set-code spellings (11), image-code retries (4), the
  26LP alternate art (4 buylist, 1 retail).
- **Lorcana** quest prizes (4 retail, 13 buylist), **Riftbound** event
  promos and Worlds Bundle (4 gained, Jinx 428763 moved from OGN 202 to OPP
  202), **Gundam** Paptimus (2) and the Green Dress Cagalli (440407, one
  row, from the $1 rare to the R+), **Palworld** souls (3).

## Left as it is, on purpose

- **One Piece "(Starter Deck)" and PRB-01 era pids**: `Buggy (042) (Starter
  Deck)` and four siblings on OP07 and OP09 land on the set's own card next
  to the plain listing; the Starter Deck reprint rows exist in the
  datastore, but the wording names no deck number. PRB-01 era products
  (pids 400xxx) shelved as "(Alternate Art)" or "(Full Art)" with no PRB01
  word in the name or note land on the base set's alternate art beside the
  Parallel listing. Neither is separable by wording; each is a candidate for
  the product id table once the TCGplayer product is known.
- **One Piece DON!! "(Double Pack Set Vol. 1)"** (406129, 406130): the
  datastore holds Double Pack Set volumes 2 to 12; TCGplayer's own catalog
  has no Volume 1 DON!! either. The storefront sells a product no catalog
  carries.
- **Pokemon Mega Greninja ex MEP081 jumbo** (439236): the datastore holds
  the jumbo under another number only. Sets released in the last weeks
  (30th Celebration, CRI) are still filling in upstream.
- **Notes opening "Can be"** (Victory Cup, Professor Burnet, Mannadium
  Fearless): the vendor says the product is one of several printings, so a
  refusal of one is logged no more. Rows with such a note that do land
  (Cynthia 119/156 "Can be Original or Battle Academy version", the
  Pikachu-numbered SVP Mareep line) are untouched.
- **Yu-Gi-Oh Quarter Century (RA03/RA04) siblings** and the "Version N -"
  notes: a wider matcher question, not a table row.
- **Magic**: the case-insensitive "Foil-etched" check in `processSearch`
  belongs with the image-path fix in `preprocess.go` (carrying etched and
  language into the image-derived card). Alone it would drop the etched
  listings that currently land through the relaxed path, so it stays out of
  this change.

## Reproducing

The harness is a `zz_` test in the package that wraps `csi.client` in a
recording transport (`capture`) and replays it (`replay`), writing one TSV
row per distinct listing; it is not committed. Replay is deterministic
against a capture, so the before and after files diff per listing.
