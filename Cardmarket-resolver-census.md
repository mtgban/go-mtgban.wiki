# Resolver fixes from the 2026-10-05 census

_Evidence for [mtgban/go-mtgban#1127](https://github.com/mtgban/go-mtgban/pull/1127), measured in the 2026-10-05 sweep._


Measured with `census.sh <game> master` and `census.sh <game> branch` on the
same inputs (the datastores and Cardmarket downloads fetched 2026-10-05), then
`grade.py <game> --diff master branch`. Master is 4a59b4b42. The walks cover
the Index path; Market resolves through the same `resolveProduct`.

## Gundam (1,967 products)

63 products change. Landed 1,960 to 1,960 (908748 gained, 908683 lost);
errors 7 to 5; printings priced by more than one product 59 to 0.

| change | products | why |
|---|---|---|
| common nonfoil to C+ holofoil | 55 (ST11-ST14 "V.2 - Common +") | the V.N step kept Cardmarket's rarity tail, and the matcher keeps the longest rarity it reads, so "Common" beat "C+" |
| Beta Char's Zaku II swapped | 905979, 905980 | CardTrader's blueprints 341288 and 341289 list each other's Cardmarket id; the live MKM low was EUR 1,689 on a $5 card |
| promo shelf to the promo set | 913375, 908685 | shelf named no set, so the matcher reached the main-set row another product prices |
| landed to refused | 908683 | a Special Tournament Char's Zaku II with no row of ours; it would take 908748's row once the shelf is pinned |
| landed to landed | 914392 | Unnumbered Promos GD02-029 V.2 Common: the matcher aliased the two Common promo rows, and master had landed it on the main-set row 906687 prices. CardTrader's release event blueprint links 908668 (V.1); the participation pack blueprint links no Cardmarket product, so V.2 takes that row by elimination, labelled by id |
| error to landed | 908748 | Number says GD01-026, the name says ST03-006; the name is right on all five products where they disagree |
| error to skipped | 908636 | a Cardmarket duplicate of the Haman Karn tournament promo carrying GD02-092, Shagia Frost's code |

Without the bridge, agreement with the bridged answer rises from 1,215 to
1,587 of the 1,869 bridged products, and no product that agreed before stops
agreeing.

## Pokemon (74,620 products)

146 products change. Landed 27,268 to 27,407; twins 1,160 to 1,020; printings
priced by more than one product 261 to 259.

- 141 twin to landed: products Cardmarket rates "Promo" on a set's own shelf
  (prerelease, league, cosmos, staff, build-a-bear and similar). Each landed
  on the plain printing a sibling product holds, and refused as a twin; the
  stamped row of the same name, number and set total existed all along.
- 864380 Lunatone (landed on Latios), 883858 Gardevoir ex and 883865 Scream
  Tail (each on the other's row) now land on their own rows. 864381, the
  Lunatone beside 864380 with the same name and number, becomes its twin and
  the Lunatone row takes 864380's price (trend 0.12 against 0.27).
- 651753 Metal Energy no longer prices the HGSS basic that 279094 prices; its
  shelf names no set of ours, so it is foreign.

The rule fires only on a shelf whose set publishes a base set size. Without
that guard, nine Trick or Trade products (a shelf of reprints numbered after
other sets) went to cosmos rows of another print in a walk without the
bridge. The guard costs two EX Unseen Forces products (35 Bayleef, 27 Ho-Oh),
whose set the datastore publishes no size for. A stamped row that another
product's bridge link already prices is refused: three Twilight Masquerade
cosmos products would otherwise share a row with their Trick or Trade 2024
twins.

Of 197 bridged products the rule changes in a walk without the bridge, 195
land where CardTrader's link does. The other two, 882202 Gabite Lv.32 and
743889 Ancient Booster Energy Capsule, name a sibling stamped row where
CardTrader names an unstamped promo one; the bridge answers first, so
neither moves.

## Yu-Gi-Oh (69,876 products)

51 products change, none that landed before. 31 refused and 6 twinned
products land, 14 refused products skip, and 3 stay refused.

- Landed (37): Token Promos 1, 3 and 4 name a token by its art ("Grinder
  Token", "Judge Token") where the datastore names the card ("Token: Grinder
  Golem", "Official Judge Token: TKN4-EN015"), so their number names the
  print: TKN1-EN002..004, TKN3-EN001..009, TKN4-EN001..007 and the Judge
  tokens TKN4-EN015..036. The nine Legendary Duelists "X Art Token" products
  read as the datastore's "Art Token: X". Every landing is a row whose number
  the product carries.
- Skipped (14): Duelist Name Card, Duelist ID Card, three Field Center Cards,
  QSCR Dummy, OTS Token, UDS Judge Token (651685, no number; its numbered twin
  287685 lands), four UDE Tokens and the two 2025 World Championship Tokens.
  None has a row of any name or number in the datastore.
- Still logged (3): the Mecha Phantom Beast Tokens of OTS Tournament Pack 9
  (367405, 367777, 367778). OP09-EN026 has three rows, one per token, and
  nothing orders Cardmarket's three versions against them.

A name beginning "Token" (Token Thanksgiving, Token Collector) is a card and
is not matched by any of this.

## Lorcana (3,422 products)

804164 "Vaiana" is Moana's European title for DLPC 26. datastore-gen folds it
into Moana on purpose, so renamed it lands on that row and is skipped as
owned by 801862. One "unknown card name" line goes away; no price moves.

## Not done

- 905979 and 905980's links, and the three Pokemon blueprints, are reported
  to CardTrader with the sweep's upstream reports, outside this repository.
- The other eight Lorcana promos Cardmarket sells have no datastore row.
- `Tallgeese Ⅲ` (914346) is a Normalize question, not touched here.
