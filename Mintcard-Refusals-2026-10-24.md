# Mint Card Magic refusals: finish tiebreak and lumped basics

_Evidence for [mtgban/go-mtgban#1308](https://github.com/mtgban/go-mtgban/pull/1308), measured in the 2026-10-24 sweep._


Replay of the 2026-10-24 Mint pricelist through `processEntry` on the real
Magic datastore (datastore date 2026-10-23), with and without the sku
catalog. Master at af1222baf against the PR tip.

## Totals (with sku catalog)

| | landed | refused | skipped |
|---|---|---|---|
| master | 100019 | 6 | 43410 |
| PR | 100021 | 2 | 43412 |

Remaining refusals: Sign in Blood (2010 Core Set) and Jhoira of the Ghitu
(Duel Decks: Speed vs. Cunning), both edition aliases outside this PR.

## Per-listing diff, with sku catalog

| listing | before | after |
|---|---|---|
| buylist 645267 Lightning Bolt (Magicfest) | aliasing | PF19 1 nonfoil |
| buylist 886874 Counterspell (MagicFest) | aliasing | PF24 1 nonfoil |
| retail 937544 Mountain (TLE) | aliasing | skipped |
| retail 937594 Plains (TLE) | aliasing | skipped |

PF24 1 and PF19 1 are sold foil and nonfoil; PF26 5 and PF25 13 are
foil-only, so a nonfoil listing has exactly one candidate. The two TLE
products are lumps of eight Basic arts (TLE 289-296 and 297-304, all
nonfoil-only) at 0.39 with no number and sku 0, so no single printing can be
named and a skip is the correct refusal.

## Per-listing diff, no sku catalog (wording path only)

The four rows above, plus five that agree with what the sku catalog already
lands the same listings on.

| listing | before | after |
|---|---|---|
| retail 887726 Sol Ring (Foil) | aliasing | FDC 2 foil |
| retail 936714 Ultimate Green Goblin 005 | aliasing | PW25 12 nonfoil |
| retail 936716 Mary Jane Watson 004 | aliasing | PW25 11 nonfoil |
| retail 958317 Farseek (Foil) | aliasing | MSC 815 foil |
| retail 958338 Terramorphic Expanse (Foil) | aliasing | MSC 828 foil |

A Foil Counterspell (MagicFest) stays refused: both candidates are sold foil.
The lumped-basics skip requires the Basic supertype, because numberless
Farseek, Terramorphic Expanse, Sol Ring and Compel Brutality are ambiguous
for real and are settled by the finish tiebreak or the sku catalog instead.
