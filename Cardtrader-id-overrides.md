# Card Trader id overrides and shelf guards

_Evidence for [mtgban/go-mtgban#1128](https://github.com/mtgban/go-mtgban/pull/1128), measured in the 2026-10-05 sweep._


Measured 2026-10-05 by replaying a frozen Card Trader capture of each game
through `processProducts` (id first, then `Match`), per listing, on the
datastores built 2026-10-04.

## tcgIDOverrides

`tcgIDOverrides` supplies a TCGplayer id where Card Trader sends none or sends
one naming a sibling. Each entry was checked against the loaded datastore and
the TCGplayer catalog dump; none moves any listing off a printing the wording
already landed correctly.

| game | blueprints | why the wording cannot do it |
|---|---|---|
| Pokemon | 24 promos | the shelf names no set and the vendor words (`Gamestop Promo`, `Pokemon Center Stamped`, `Blister Exclusives`) are not catalog labels; the Pokemon Day wording lands M21 001 |
| One Piece | 7 | Roger's blank version aliases two promos; `Top 8/16` names no label; `P2` numbers fail `collectorNumberRe`, so the version is dropped |
| Yu-Gi-Oh | 16 | three LDK2 and two SDCR arts alias; four video game promos land another set's print; After Genocide's id names the European print, After the Struggle; six LCKC arts |
| Flesh and Blood | 1 | MST158 aliases `-A` (common) and `-B` (token) |
| Riftbound | 2 | token sheet faces reversed or unnamed |
| Gundam | 4 | the ST11-ST14 release event promos, filed by Card Trader under GD06 |

The Yu-Gi-Oh arts were picked by comparing the Card Trader blueprint image
with the TCGplayer product image. The LCKC ids are the exception: TCGplayer
serves no images for those products yet, so the Version labels are assumed to
follow LC06's. The rows are in
`upstream/cardtrader-missing-tcgplayer-ids-2026-10-05.csv` of the sweep
directory for Card Trader to fix at the source.

## Replay result

Listings, base against tip, every category (Riftbound includes 117 Mech //
Buff token listings). Catalog rows (blueprints with no stock, replayed in a
second pass) are counted apart below and are not listings.

| game | landed before | landed after | change |
|---|---|---|---|
| Pokemon | 1,170,771 | 1,170,864 | +94 gained from ids, 1 lost (below); 1,924 moved by the holo finish (643 first-edition holos unlimited to 1st Edition Holofoil, 1,281 Normal to Holofoil, same card id) |
| One Piece | 425,166 | 425,113 | +25 from ids, 5 moved (Yasopp 4, Benn.Beckman 1, OP09 base to the OP-PR championship rows), 78 label-less base landings now refused |
| Yu-Gi-Oh | 1,189,902 | 1,189,988 | +86, 63 moved to the printing the id names |
| Flesh and Blood | 261,129 | 261,150 | +21 |
| Riftbound | 181,111 | 181,237 | +126 |
| Gundam | 36,233 | 36,252 | +19 |

Nothing was lost beyond the 78 One Piece listings below and one Pokemon
listing on a Japanese shelf (Speed Stadium, which had landed on English
Diamond & Pearl).

Catalog rows, apart from the listings: the Pokemon ids gain 24 and the holo
finish moves 110; the One Piece ids gain 4 and move 3 (Shanks, Yasopp and
Benn.Beckman) and the label guard drops 43 that carry no stock, each landing
on a base card with no promotional printing of its own in the datastore.

## Known limitation: One Piece Vol.4 2026 packs

`opPromoShelves` makes `promoShelfNeedsLabel` refuse a label-less answer on
the Winner Pack, Tournament Pack, Store Tournaments Promos and Championships
Promo shelves. The Vol.4 2026 packs are in neither the datastore nor the
TCGplayer catalog yet, and with no id they used to land on the base card (a
$14 listing on a $0.24 card). They are refused quietly until datastore-gen
carries the rows, after which the wording lands their labels and the guard
stops firing.
