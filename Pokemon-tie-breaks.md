# Pokemon placement and finish tie-breaks (PR #1203)

_Evidence for [mtgban/go-mtgban#1203](https://github.com/mtgban/go-mtgban/pull/1203), measured in the 2026-10-09 sweep._


Replay of production resolvers, master 2e2fc2027 vs branch 9d3cb6cd8.

| store:game | listing | master | branch |
|---|---|---|---|
| coolstuffinc:pokemon | 427860 Toxtricity (retail, buylist) | aliasing | MEP 017 prerelease 663193 |
| coolstuffinc:pokemon | 162670 Tropical Tidal Wave | aliasing | PR-1423 027 -> 90050 |
| coolstuffinc:pokemon | 162679 Tropical Tidal Wave | aliasing | PR-1423 036 -> 90051 |
| coolstuffinc:pokemon | 447240 Blaziken (Holo) | RS 3 | BST 3 holo 125113 |
| coolstuffinc:pokemon | 447242 Gardevoir (Holo) | RS 7 | BST 7 holo 125139 |
| cardtrader:pokemon | Pikachu SM86 sequin, blueprint 126854 | aliasing | sm86_161464 |
| gamenerdz:pokemon | Tropical Tidal Wave HGSS18 holofoil (4MqbsGjjSw) | aliasing | participation holofoil 90052 |
| tcgplayer catalog names | Blaziken (Holo) 125113, Gardevoir (Holo) 125139, Professor Sycamore 107a/122 (Holofoil) 133813 | aliasing | exact product id |

Unchanged: TCGplayer index+market (86,926 rows), Cardmarket census (74,694 products). Lost or moved wrongly: 0.

Blueprint-only probe (no production listing): CardTrader Torchic 270804 "Non-Holo" -> nonfoil Target Promo copy 017_153317.
