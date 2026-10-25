# Cool Stuff Inc Magic preprocess replay

_Evidence for [mtgban/go-mtgban#1301](https://github.com/mtgban/go-mtgban/pull/1301), measured in the 2026-10-24 sweep._


Production-path replay of the 2026-10-24 Magic capture (datastore dated 2026-10-23), origin/master af1222baf against the PR tip. Every listing was diffed per key; exactly 14 keys moved.

| side | product | before | after |
|---|---|---|---|
| retail | Blood Crypt 287344 (nonfoil, foil) | aliasing refusal | PRNA 245p |
| retail | Godless Shrine 287371 | aliasing refusal | PRNA 248p |
| retail | Hallowed Fountain 287374 | aliasing refusal | PRNA 251p |
| retail | Steam Vents 287400 (nonfoil, foil) | aliasing refusal | PGRN 257p |
| retail | Stomping Ground 287401 | aliasing refusal | PRNA 259p |
| retail | Ilharg 325064 | silent | SLD 318 etched |
| retail | Tokyo Forest 343932 | silent | SLD 50 etched |
| retail | Thoughtseize JP 348684 | silent | SLD 1117jpn etched |
| retail | Jetmir 381652 | silent | SLD 1509 foil |
| buylist | Delighted Halfling 362367 nonfoil | PLTR 402s (foil-only) | LTR 402 nonfoil |
| buylist | Delighted Halfling 362367 foil | silent | LTR 402 foil |
| buylist | 365621 | silent | PLTR 402s |

Counts: retail landed 109685 to 109696, refused 387 to 380, silent 256 to 252. Buylist landed 49094 to 49096, refused 76 to 76, silent 463 to 461.

Each landing is the unique fit in the datastore: SLD 318 is the only etched Ilharg, SLD 1117jpn the only Japanese etched Thoughtseize, SLD 1509 the only foil-only borderless Jetmir, and LTR 402 carries the prerelease promo type beside the stamped foil-only PLTR 402s.
