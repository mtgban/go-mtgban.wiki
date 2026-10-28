# Cool Stuff Inc Yu-Gi-Oh: nine products named by id

_Evidence for [mtgban/go-mtgban#1323](https://github.com/mtgban/go-mtgban/pull/1323), measured in the 2026-10-28 sweep._


Replay of the saved Cool Stuff Inc Yu-Gi-Oh feed through the production path (`processSearch` and `parseBL`), on origin/master 66779a0a5 against the 2026-10-27 Yu-Gi-Oh datastore, before and after the nine `yugiohPIDs` rows.

Retail: 35106 listings, 35076 -> 35077 landed, 24 -> 23 refused, 6 silent, ids 35066 -> 35075, 0 add errors. Buylist unchanged: 10166 landed, 23 refused, 7 silent. Exactly nine keys differ and none is lost.

| CSI product | Card | Before | After |
|---|---|---|---|
| 264847 | Duza the Meteor Cubic Vessel | refused (aliasing) | MVP1-ENSE1 |
| 264848 | Krystal Dragon | MVP1-ENSV2 | MVP1-ENSE2 |
| 264849 | Dark Magician | MVP1-EN054 | MVP1-ENSE3 |
| 292910 | Dark Magician | MVP1-EN054 | MVP1-ENSV3 |
| 292913 | Slifer the Sky Dragon | MVP1-EN057 | MVP1-ENSV6 |
| 207123 | Bujintei Susanowo | CT11-EN002 | MP14-EN100 |
| 334728 | Polymerization | SGX1-ENC12 | SGX1-ENA12 |
| 334730 | Reinforcement of the Army | SGX1-ENB11 | SGX1-ENA14 |
| 282814 | White Elephant's Gift | SS03-ENB24 | SS03-ENA22 |

In the baseline each of the eight mislanded listings shared an id with the sibling CSI product that is genuinely that printing (230361 EN054, 292909 ENSV2, 230364 EN057, 207314 CT11-EN002, 334775 ENC12, 334753 ENB11, 282844 ENB24). After the change each of the nine target ids carries exactly one product id.
