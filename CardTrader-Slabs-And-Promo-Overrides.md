# CardTrader promo overrides and graded-slab wording: per-listing moves

_Evidence for [mtgban/go-mtgban#1672](https://github.com/mtgban/go-mtgban/pull/1672), measured in the 2026-12-06 sweep._


CardTrader replay through processProducts at base bf52fb2d2 against the branch tip, measured with the 2026-12-06 datastores and the same-day capture.

## Blueprint overrides

| Blueprint | Product | Listings gained |
| --- | --- | --- |
| 413233 | One Piece op13-002 (TCGplayer 722597, foil) | 6 |
| 414813 | One Piece op14-033 (TCGplayer 722594, foil) | 2 |
| 413234 | One Piece (TCGplayer 722598) | 0, no listing in the capture, image-verified |
| 406631 | Riftbound opp (TCGplayer 723239, foil) | 9 |

One Piece: 504,580 English listings, 8 gained, 0 lost, 0 moved. Riftbound: 238,531 listings, 9 gained, 0 lost, 0 moved. All four blueprints send tcg_player_id 0.

## Graded slab wording

Of 10,850 graded listings, 100 have an empty description (pokemon 66, magic 17, onepiece 7, yugioh 7, riftbound 2, fleshandblood 1). Each stops logging `unsupported slab "Graded"` and publishes the same slab as before (Label "Graded", NM).

SGC: 5 listings go from unread to read (SGC 9, 9, 8.5, 9, 9.5) plus one One Piece title ("SGC 10 -"). None of the 9,796 already-read slabs moves.

## Slab log lines

488 to 389 overall: magic 199 to 167, onepiece 77 to 43, pokemon 163 to 141, yugioh 21 to 13, riftbound 8 to 6, fleshandblood 4 to 3.

## Upstream

Blueprint ids sent with tcg_player_id 0 are listed in the CardTrader CSV shared with the vendor.
