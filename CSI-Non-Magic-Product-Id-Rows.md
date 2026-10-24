# Cool Stuff Inc: non-Magic printings named by product id

_Evidence for [mtgban/go-mtgban#1285](https://github.com/mtgban/go-mtgban/pull/1285), measured in the 2026-10-24 sweep._


Per-listing moves from replaying the CSI Yu-Gi-Oh, One Piece and Pokemon feeds through the production path (same tape and datastores before and after). Nothing else moved; the add-error files are identical.

## Totals

| Game | Feed | Landed before | Landed after |
|---|---|---|---|
| Yu-Gi-Oh | buylist | 9931 | 9934 |
| Yu-Gi-Oh | retail | 35563 | 35563 |
| One Piece | buylist | 828 | 829 |
| One Piece | retail | 4312 | 4312 |
| Pokemon | buylist | 20747 | 20751 |
| Pokemon | retail | 22892 | 22892 |

## Per-listing moves

| Game | Feed | CSI id | Listing | Before | After |
|---|---|---|---|---|---|
| Yu-Gi-Oh | buylist | 402770 | Dark Magician Girl, Quarter Century Giant Hearts | refused | 592813 |
| Yu-Gi-Oh | buylist | 327178 | Firewall Dragon, Orange Background | refused | 254483 (Red Alternate Art) |
| Yu-Gi-Oh | buylist | 199730 | Nordic Relic Laevateinn (Number "BPW2-EN088 ") | refused | BPW2-EN089 |
| Yu-Gi-Oh | retail | 114599 | Grandmaster of the Six Samurai, Super Rare | 25714 (STON-EN000 Secret Rare) | 26594 (STON-ENSP1) |
| Yu-Gi-Oh | retail | 412920 | Aleister, Facing Forward | RA04-EN278 | 626808 (RA04-EN024) |
| Yu-Gi-Oh | retail | 412921 | Aleister, Facing Forward | RA04-EN278 | 626809 (RA04-EN024) |
| One Piece | buylist | 447221 | Zoro, Haki SP (feed Number EB04-061, note says EB04-007) | refused | 705991 |
| One Piece | buylist | 447143 | Kaido, Baki | 707135 (Alternate Art) | 712091 (Super Alternate Art) |
| One Piece | retail | 421641 | Shanks, PSA Magazine | 596920 | 643883 |
| One Piece | retail | 426348 | Boa Hancock, Alt-Art (Binder Set sibling is 426363) | 648100 | 648101 |
| Pokemon | buylist | 249436 | Psychic Energy, 2017 wave foil | refused | 208684 |
| Pokemon | buylist | 249437 | Water Energy, 2017 wave foil | refused | 662714 |
| Pokemon | buylist | 451093 | Pikachu, Pokemon Day stamped POP | refused | 276377 |
| Pokemon | buylist | 451146 | Pikachu, Pokemon Day stamped POP | refused | 701479 |

## Confidence

- 327178: CSI's "Orange Background" is read as the datastore's Red Alternate Art (254483) rather than the Purple one (254482). CSI describes the original art by its real colours, so the row was kept; the CSI image was not checked. If it disagrees, drop that row.
- 412920 and 412921: rest on CSI's other Facing Forward rarities all landing RA04-EN024 and on the 412921 buylist Number already being EN024.
- 447143: rests on the price fit, a $100 bid against $167-206 market for the Super Alternate Art versus $13 for the Alternate Art.

## Upstream

No datastore or upstream data problem was found. The Laevateinn trailing-space Number and the Zoro EB04-061 Number are CSI's own typos, handled in the scraper.
