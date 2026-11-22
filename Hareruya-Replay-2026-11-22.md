# Hareruya replay 2026-11-22

_Evidence for [mtgban/go-mtgban#1497](https://github.com/mtgban/go-mtgban/pull/1497), measured in the 2026-11-22 sweep._


Per-listing diff of a production-path replay (`preprocess` then `b.Match`, with the scraper's own quiet clauses) of a 2026-11-22 Hareruya capture, retail and buylist, on the 2026-11-21 Magic datastore. Base 512f9d829 against the branch tip e3dbcd695.

127,006 keys: gained 21, lost 0, moved 0, other refusal changes 0.

| side | listing id | before | lands on |
|---|---|---|---|
| buylist | 116100 | refused | Archfiend of Depravity, PFRF 62 |
| retail | 85765 | silent | Plains, 4EDALT 364 |
| retail | 85766 | silent | Plains, 4EDALT 365 |
| retail | 85767 | silent | Plains, 4EDALT 366 |
| retail | 85684 | silent | Island, 4EDALT 367 |
| retail | 85685 | silent | Island, 4EDALT 368 |
| retail | 85686 | silent | Island, 4EDALT 369 |
| retail | 85825 | silent | Swamp, 4EDALT 370 |
| retail | 85826 | silent | Swamp, 4EDALT 371 |
| retail | 85827 | silent | Swamp, 4EDALT 372 |
| retail | 85737 | silent | Mountain, 4EDALT 373 |
| retail | 85738 | silent | Mountain, 4EDALT 374 |
| retail | 85739 | silent | Mountain, 4EDALT 375 |
| retail | 85642 | silent | Forest, 4EDALT 376 |
| retail | 85643 | silent | Forest, 4EDALT 377 |
| retail | 85644 | silent | Forest, 4EDALT 378 |
| retail | 89164 | silent | Plains, PAL00 8 |
| retail | 30395 | silent | Swamp, PAL99 9 |
| retail | 30644 | skipped | Azorius Guildmage, PDIS 141★ |
| retail | 201380 | silent | Jarad, Golgari Lich Lord, PLST DDJ-45 |
| retail | 153095 | silent | Forest, PSS4 5 |

Card listings: retail 96023/96044 -> 96043/96044, buylist 25541/25542 -> 25542/25542. The one retail card left is Aerial Responder (E01-2), an aliasing on PLST that is a matcher issue.
