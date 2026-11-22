# Card Trader 2026-11-22: per-listing moves

_Evidence for [mtgban/go-mtgban#1501](https://github.com/mtgban/go-mtgban/pull/1501), measured in the 2026-11-22 sweep._


Replay of the 2026-11-22 Card Trader captures through `processProducts`, base `512f9d829` against the PR tip `6130194d1`, per listing. Every blueprint that changed is below; no other listing moved.

| game | listings | gained | lost | moved |
|---|---|---|---|---|
| Magic | 12,574,396 | 0 | 0 | 226 |
| Riftbound | 219,623 cards | 269 | 0 | 0 |
| One Piece | | 0 | 44 | 21 |
| One Piece (game 4140) | | 0 | 0 | 0 |
| Pokemon | | 1 | 0 | 5 |
| Flesh and Blood | | 0 | 0 | 0 |

## Magic: nonfoil listings of "Non-Foil / Etched Foil" blueprints (100 listings)

Blueprints 176662-176669, 176671, 176672 and 212564 (SLD 286-295, 590): nonfoil listings move from SLD n etched to SLD n nonfoil. Foil listings stay etched. Only one other Magic blueprint names Non-Foil in its version (Kenrith 59894), and it does not move.

## Magic: blueprints carrying a sibling's ids (126 listings)

| blueprint | before | after | listings | twin blueprint selling the old printing |
|---|---|---|---|---|
| 21538 | EVG 31 | DD1 31 | 14 | 10889 |
| 27411 | PTC shh328 | PTC shh347 | 9 | 27457 |
| 27420 | PTC shh334 | PTC shh338 | 9 | 27439 |
| 27444 | PTC bk331a | PTC bk333 | 7 | 27449 |
| 28280 | PTC jt328 | PTC jt348 | 3 | 28321 |
| 28281 | PTC tvdl339 | PTC tvdl347 | 6 | 28294 |
| 28287 | PTC tvdl337 | PTC tvdl343b | 10 | 28298 |
| 28289 | PTC jt337 | PTC jt343a | 4 | 28299 |
| 28339 | PTC jt191 | PTC jt191sb | 14 | 28340 |
| 29562 | PTC jk220 | PTC jk220sb | 9 | 29563 |
| 30511 | PTC ml347a | PTC ml347b | 15 | 30512 |
| 30519 | PTC js339 | PTC js340b | 5 | 30521 |
| 34972 | PTC gb371 | PTC gb370 | 4 | 34970 |
| 157074 | H1R 31 etched | H1R 31 foil | 17 | 157753 |

After the change each of the 14 destination printings has exactly one blueprint on it. Card Trader's three George Baxter Swamps (34968, 34970, 34972) carry TCGplayer ids rotated against the datastore's; only 34972 needed a row.

## Riftbound: rune promos (269 listings gained)

Blueprints 402934-402939 (Vendetta) and 417963, 417965-417969 (Radiance) land on their own R0Nb rows, with no collision. Card listings go from 219,309 landed (99.857%) to 219,578 (99.980%); by key from 2306 of 2328 (99.055%) to 2318 (99.570%).

## One Piece

| blueprint | before | after | listings |
|---|---|---|---|
| 318404 | st01-001_288228_foil | st01-001_599769_foil | 16 |
| 375614 | op13-012_657266_foil | op13-012_710744_foil | 5 |
| 423255 | eb03-006 booster print | refused | 4 |
| 423256 | eb03-025 booster print | refused | 5 |
| 423257 | eb03-042 booster print | refused | 5 |
| 423258 | eb03-048 booster print | refused | 6 |
| 423259 | eb03-052 booster print | refused | 5 |
| 423260 | eb04-027 booster print | refused | 3 |
| 423262 | op12-063 booster print | refused | 5 |
| 423263 | op12-118 booster print | refused | 6 |
| 423264 | op14-111 booster print | refused | 5 |

The nine refused blueprints are the Gift Collection Heroines cards. TCGplayer sells only the sealed set (727129) and the datastore has no singles, so they now refuse silently instead of pricing the booster print.

## Pokemon

| blueprint | before | after | listings |
|---|---|---|---|
| 242586 | refused | 250251 holofoil | 1 gained |
| 365943 | set holo | 151-193_547651 | 4 |
| 118514 | set holo | 025-108_141261 | 1 |

## Cardmarket bridge

The Card Trader bridge was rebuilt at the tip from the same blueprints and the Cardmarket Index walk rerun against master's.

| game | product | before | after |
|---|---|---|---|
| One Piece | 884621 (Premium Bandai Vivi OP13-012 V.1) | refused | op13-012_710744_foil |
| Pokemon | 576912, 576915 | same landing by wording | same landing by id |
| Pokemon | 766960 (Orthworm 151 V.4) | refused as twin | 151-193_547651 |
| Riftbound | | | no change |

## Not changed: CS 26-27 Event Pack / Finalist

Card Trader names 408732-408740 "Event Pack" linking Cardmarket V.1, and 408741-408748 "Event Pack Finalist" linking V.2. Cardmarket's own prices for this series point the other way: every V.1 asks EUR 300 to 37,900 with no trend, every V.2 trends at EUR 10 to 330. The datastore and `onePieceEventLinks` both put V.2 on the plain Event Pack rows. Which card the Finalist blueprints sell cannot be proven without images, so they keep landing through their Cardmarket ids as on master. The full series went to Card Trader and datastore-gen as an upstream CSV.
