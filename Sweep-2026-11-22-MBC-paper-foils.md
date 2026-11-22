# MBC paper foils filed as Arena: per-listing replay

_Evidence for [mtgban/go-mtgban#1503](https://github.com/mtgban/go-mtgban/pull/1503), measured in the 2026-11-22 sweep._


Base 512f9d829 against the branch. Both used the same Magic datastore (allprintings5.json, 2026-11-21 10:28, 687,449,467 bytes). Each store was replayed through its production path.

## Which printings

| Number | Card | uuid prefix |
|---|---|---|
| MBC 62 | Case of the Lost Witness | a0f5cc4f |
| MBC 64 | Oracle of the Alpha | cc8334f8 |
| MBC 66 | Perforator Crocodile | ac53b181 |

Upstream files all three as `isOnlineOnly` with availability `[arena]` and no finishes. Their MBC neighbours 61, 63, 65 and 67-70 are paper foils.

## What moved, by store

| store:game | rows | changed | listings |
|---|---|---|---|
| cardkingdom:magic | 154,942 | 3 | 334421 (unknown card name), 334425 (unknown variant), 334429 (unknown card name) -> MBC 62/64/66 foil |
| starcitygames:magic | 156,601 | 3 | SGL-MTG-MBC-062/064/066-ENF refused -> MBC 62/64/66 foil |
| hareruya:magic | 127,006 | 3 | buylist 196380/196382/196384 refused -> MBC 62/64/66 foil |
| cardtrader:magic | 701,052 blueprint rows | 6 | blueprints 404480/404482/404484 now resolve; the foil listings on 404482 and 404484 land (one each) |
| vegassingles:magic | 29,693 | 3 | 709764/709766/709776 foil refused -> MBC 62/64/66 foil |
| tcgplayer:magic coverage | 173,133 | 3 | 709764/709766/709776 unowned -> landed |
| cardmarket:magic catalog walk | 118,188 | 3 | 917919/917922/917924 error -> landed by id (`by_name` false) |
| abugames:magic | 250,700 | 0 | |
| strikezone:magic | 41,164 | 0 | |

Nothing was lost or moved to a different printing. MB2 259 Oracle of the Alpha foil (TCGplayer 562492, CardTrader 297144) still lands on MB2.

A whole-backend fingerprint covering every set, number, name, uuid and finish differs from master only by these three cards. The Magic golden corpus is byte-identical.

## Upstream

We sent a three-row CSV asking Scryfall to file these cards as paper (digital false, games paper, finishes foil). Once MTGJSON picks that up, the `paperFoilsFiledOnline` row does nothing and can be removed.
