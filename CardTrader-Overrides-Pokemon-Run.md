# CardTrader overrides and Pokemon print runs

_Evidence for [mtgban/go-mtgban#1289](https://github.com/mtgban/go-mtgban/pull/1289), measured in the 2026-10-24 sweep._


Per-listing moves from the production-path replay of the frozen CardTrader capture against the 2026-10-23 datastores, master 7644dbf33 versus the PR head. Lost 0, gained 0 listings; nothing else moves in 498,665 One Piece, 216,500 Riftbound and 2,680,899 Pokemon listings.

## One Piece and Riftbound (refused -> landed)

| game | blueprint | listings | card | before | after |
|---|---|---|---|---|---|
| onepiece | 294212 | 1 | DON!! Garp and Luffy, 2nd Anniversary Tournament | refused | don_600706 |
| onepiece | 358981 | 5 | DON!! EB-03 Heroines Special Set | refused | don_710745 |
| riftbound | 400778 | 1 | Xin Zhao, Vigilant (T1S002 Signature Edition Bundle) | refused | t12025-716016_foil |
| riftbound | 400783 | 0 | Xin Zhao, Vigilant (Signed Serialized) | refused (blueprint level) | t12025-716018_foil |

The One Piece refusal count in the CI replay drops from 114 to 108 and Riftbound from 70 to 69.

## Pokemon (wrong print run -> the run the listing names)

| listings | blueprint | flags | card | before | after |
|---|---|---|---|---|---|
| 3 | 129500 | first_edition | Dark Raichu 83/82 | unlimitedholofoil | 1steditionholofoil |
| 1 | 123711 | first_edition | Suicune 14/64 | unlimitedholofoil | 1steditionholofoil |
| 1 | 123763 | first_edition | Shining Magikarp 66/64 | unlimitedholofoil | 1steditionholofoil |
| 1 | 123507 | first_edition | Shining Mewtwo 109/105 | unlimitedholofoil | 1steditionholofoil |
| 1 | 123518 | reverse, not first edition | Magnemite 7/75 | 1steditionholofoil | unlimitedholofoil |
