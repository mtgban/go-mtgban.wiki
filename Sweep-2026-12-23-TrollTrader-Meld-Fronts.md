# Sweep 2026-12-23 TrollTrader Meld Fronts

_Evidence for [mtgban/go-mtgban#1929](https://github.com/mtgban/go-mtgban/pull/1929), measured in the 2026-12-23 sweep._


magic trolltrader, one capture of 96,363 products (95,632 in-stock variant
rows) replayed through `processProduct` on master 332398477 and on the fix,
against the AllPrintings build of 2026-12-23 (689,493,096 bytes).

## Totals

| | landed | refused | distinct refused titles | skipped | foreign |
|---|---|---|---|---|---|
| master | 94,904 | 72 | 63 | 287 | 369 |
| fix | 94,908 | 68 | 60 | 287 | 369 |

Gained 4, lost 0, moved 0.

## Gained

| Product id | Finish | Store title | Refusal on master | Lands on | TCGplayer id |
|---|---|---|---|---|---|
| 16066478670156 | Foil | Midnight Scavengers // Chittering Host (96a) | EMN 96a landed on EMN 96 | EMN 96 foil | 119680 |
| 16066478670156 | Non-Foil | Midnight Scavengers // Chittering Host (96a) | EMN 96a landed on EMN 96 | EMN 96 nonfoil | 119680 |
| 16077054050636 | Foil | Hanweir Garrison // Hanweir, the Writhing Township (157a) | INR 157a landed on INR 157 | INR 157 foil | 609843 |
| 16222569267532 | Foil | The Mightstone and Weakstone // Urza, Planeswalker (238as) - Date Stamped | PBRO 238as landed on PBRO 238s | PBRO 238s foil | 454098 |

No other product of the capture lands on those three printings.

## Why the letter is safe to accept

MTGJSON numbers every meld front bare (EMN 96, INR 157, PBRO 238s) beside a
`b` or `bs` result, and no meld-layout row ends in `a`. The store letters only
these three of its 30 meld-front products.

## Still refused (68 rows)

None is a face letter.

| Shape | Rows | Examples |
|---|---|---|
| Two-sided and plain tokens, emblems, roles: unknown card name | 46 | `Human Soldier // Food` LTR 22-24, `Drone // Lander` EOE 5-6, 40K surge foil pairs, `Emblem - Companion` IKO 13 |
| Token landing in the token set under another number | 8 | `Zombie` MED 2 on TMED G2, `Construct` M3C on TM3C 24, `Golem` J13 1 on J13 9, `Angel` SLD 1340 |
| Token aliasing or unknown variant | 4 | `Walker` SLD 148-152, `Knight` C15, `Beast` DDD |
| Title cut on a name ending in brackets | 3 | `B.O.B. (Bevy of Beebles) (13)`, `"Tinkerer" (Not the Urza's Saga-er one)` foil and non-foil |
| Four-part name | 1 | `Scavenger Regent // Exude Toxin // Scavenger Regent // Exude Toxin` TDM 379 |
| Printing filed elsewhere or not carried | 6 | `Spider-Ham, Peter Porker` PSPM 2b (2), `Akki Coalflinger` PLST EVG-33, `Rafiq of the Many` PLST ALA-250, `Oko, Lorwyn Liege` PECL 61p, `Red Herring` CMB2 62 |

Tokens are out of this sweep's scope.
