# Card Game Corner: refused listings placed by image, SKU and number

_Evidence for [mtgban/go-mtgban#1362](https://github.com/mtgban/go-mtgban/pull/1362), measured in the 2026-11-01 sweep._


Per-listing replay of the Card Game Corner capture through the production path (`preprocess` then `b.Match`, finish set as in `games.go`), on origin/master 9fcde9b56 against the 2026-10-31 datastores, compared with the PR branch. Keys are the store's `sku|finish|print|lang` listing keys.

## Totals

| store:game | landed before | landed after | refused before | refused after | gained | lost | moved |
|---|---|---|---|---|---|---|---|
| cardgamecorner:pokemon (with CardTrader bridge) | 7456 rows | 7469 rows | 18 | 5 | 13 rows / 12 keys | 0 | 0 |
| cardgamecorner:pokemon (no bridge) | 7456 | 7456 | 18 | 18 | 0 | 0 | 0 |
| cardgamecorner:onepiece (with bridge) | 3540 | 3542 | 50 | 48 | 2 | 0 | 0 |
| cardgamecorner:yugioh | 13686 | 13694 | 57 | 50 | 8 rows / 7 keys | 0 | 0 |

## Pokemon: gained landings

| listing key | store wording | landed |
|---|---|---|
| AR0AR9 | Arceus Lv.100 (Metal) | Arceus, AR 9, holofoil |
| CELBS58V1 | Pikachu (Celebrations metal) | Pikachu, MCAP 058, holofoil, metalcard |
| EM0058 | Numel (Stampede) | Numel, EM 58, nonfoil |
| NP0002 | Groudon ex (NP 2) Nintendo Magazine | Groudon ex, PR-1423 002, nintendopowermagazine |
| SV10257 | Lightning Energy | Basic Lightning Energy, SVI 257, holofoil |
| SV10258 | Fighting Energy | Basic Fighting Energy, SVI 258, holofoil |
| SVP0017 | Lucario ex | Lucario ex, SVP 017 |
| SVP0018 | Cyclizar ex | Cyclizar ex, SVP 018 |
| SWSH0144 | Greninja | Greninja Star, SWSD SWSH144 |
| SWSH0167V2 | Professor Burnet | Professor Burnet, SWSD SWSH167, nonfoil |
| SWSH40154 | Leon | Leon, SWSH04 154 (not 195) |
| SWSH40201 | Hero's Medal | Hero's Medal, SWSH04 201 |

## One Piece: gained landings

| listing key | store wording | landed |
|---|---|---|
| OP060057 | But I Will Never Doubt a Woman's Tears!!!! | OP06-057 nonfoil |
| ST01012V3 | Monkey.D.Luffy (ST01-001) (V.3) (OP05) | OP05 ST01-012 foil alternateart |

The DON!! listings stay refused.

## Yu-Gi-Oh: gained landings

The store's number field names another card in all four rows marked *; the SKU digits name the listed card.

| listing key | store wording | landed |
|---|---|---|
| DB10153* | Black Skull Dragon | DB1-EN153 B. Skull Dragon |
| DB20128* | Winged Minion | DB2-EN128 |
| RA02V3007* (EN, US) | Chaos Hunter (V.3 - Secret Rare) | RA02-EN007 1st Edition |
| RA03V6004* | Deep Sea Diva (V.6 - Collectors Rare) | RA03-EN004 1st Edition |
| Y-MF01-001 | Elemental Hero Thunder Giant | MF01-EN001 Limited |
| Y-MF02-004 | Water Dragon | MF02-EN004 Limited |

## Residue

- Ancient Mew (SKU 011, printing number 1) stays refused by the number guard.
- Hop's Snorlax (Stamped) has no usable image, BRSC00004 and VSTAR Marker find no card.
- Yu-Gi-Oh listings whose SKU is also wrong (Graff, Double Dude, Thunder-Pegasus) stay refused.
- The stamped Numel lands on the plain EM 58 printing.
