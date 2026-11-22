# One Piece set DON!! vs Double Pack DON!! (2026-11-22)

_Evidence for [mtgban/go-mtgban#1505](https://github.com/mtgban/go-mtgban/pull/1505), measured in the 2026-11-22 sweep._


A DON!! listing naming no label used to alias between its set's own DON!! and the set's Double Pack DON!!. The rule sets the Double Pack DON!! aside when no label word is said. Replays at base 512f9d829 and tip on the 2026-11-21 One Piece datastore.

## Per-listing changes

| vendor | key | base | tip |
|---|---|---|---|
| cardgamecorner | OP12-000 "DON!! (OP12)" | aliasing (646574/651174/651175) | 646574_foil, OP12 Alternate Art |
| cardgamecorner | OP16000V2 "Don!! (OP16) (V.2)" | aliasing (698313/698314/698315/698316) | 698314_foil, OP16 Alternate Art Gold |
| cardmarket | 923825 "Don!! (OP18) (V.1)", expansion 6772 | aliasing (735286-735289) | 735288_foil, OP18 Alternate Art |
| cardmarket | 923826 "Don!! (OP18) (V.2)", expansion 6772 | aliasing (735286-735289) | 735289_foil, OP18 Alternate Art Gold |

4 gained, 0 lost, 0 moved. Byte-identical between base and tip: CardTrader (467,474 listings), TCGplayer coverage (7,643 products), Game Nerdz (8,777 rows), CSI buylist (934 keys), Vegas Singles (1,916 rows).

## Why the landings are right

- Card Game Corner copies Cardmarket's product names. Cardmarket's identically named products land by id on the same printings (843042 to 646574, 891009 to 698314). CGC's EUR 2.49 for the OP16 V.2 matches the gold's EUR 2.34 trend.
- OP18: Cardmarket expansion 6772 holds exactly two "Don!! (OP18)" products, 923825 and 923826. The DP13 pack DON!! are separate products, 923828 "Don!! (DP13 - Monkey.D.Luffy)" and 923829 "Don!! (DP13 - Saint Gunko)", in expansion 5244, and CardTrader's blueprints link those pack ids. TCGplayer names 735288 "DON!! Card (Alternate Art)" and 735289 "(Alternate Art) (Gold)". Prices agree: V.1 EUR 0.42 vs USD 0.45, V.2 EUR 4.06 vs USD 6.76.
- V.1 plain and V.2 gold is the order OP15 and OP14-EB04 already land by.

## CardTrader's volume code

CardTrader numbers pack DON!! "DP-nn" from volume 1 to 13. Its two new OP18 blueprints (423249, 423250, 20 listings) are spelled "Don!!", so the scraper's case-sensitive "DON!!" check drops their version text and the wording is only "DP13". Without reading that code as a pack volume, those listings would land on the OP18 set DON!!; with it they stay refused. OP18 released on 2026-11-20, so the scraper spelling is left as a new-set limitation.
