# Manaleak: promo land shelves and emblem titles (2026-11-22)

_Evidence for [mtgban/go-mtgban#1500](https://github.com/mtgban/go-mtgban/pull/1500), measured in the 2026-11-22 sweep._


Replay of the 2026-11-22 Manaleak capture through the scraper's own `match` path, base 512f9d829 against the PR tip, Magic datastore of 2026-11-21. Rows are product ids.

## Retail, 50,525 in-stock rows

| | base | tip |
|---|---|---|
| landed | 50,423 | 50,428 |
| refused ("unknown card name") | 1 | 0 |
| skipped (unsupported) | 67 | 63 |

5 rows gain, 0 are lost, 0 move. Buylist (774 landed, 779 rows forced in stock): 0 differences.

## Gained rows

| product | store title | shelf | base | tip | TCGplayer id |
|---|---|---|---|---|---|
| 26956 | Forest | Promos, EURO 11 | skipped | PELP 11 Forest | 21642 |
| 26962 | Mountain | Promos, EURO 13 | skipped | PELP 13 Mountain | 21648 |
| 26985 | Plains | Promos, APAC 14 | skipped | PALP 14 Plains | 21675 |
| 61855 | Niv-Mizzet, The Firemind - Foil | Promos, CP 2 | skipped | PCMP 2 foil | 38054 |
| 45015 | Emblem - Liliana, The Last Hope | none | refused | EMN Liliana, the Last Hope Emblem #9 | 120445 (the vendor's own) |

## Whole-shelf census of EURO, APAC and CP

The three shelves hold 36 products, 12 each. At the tip all 36 land on PELP, PALP or PCMP at the store's own index, with the listed name. The index is the collector number: every land name follows the sets' own Forest, Island, Mountain, Plains, Swamp order. The store's dearest ones agree with the catalog: EURO 9 Plains is PELP 9 (Lowlands), EURO 7 Island is PELP 7 (Venezia).

Of the 1,890 product pages read for the census, 22 out-of-stock rows gain, the 10 that already landed at base (6 in stock, 4 out of stock) keep their landing, and no other row moves. The six CP rows that already landed (Blood Knight 7, Bramblewood Paragon 11, Electrolyze 1, Groundbreaker 8, Imperious Perfect 9, Rakdos Guildmage 3) are unchanged.

SUS, MBP, ARENA and FNMP stay out of the shelf table: their indexes are the store's own, not collector numbers (Soltari Priest is SUS 23 on the shelf and PSUS 14 in the catalog).

## Emblem titles, every row forced in stock

The capture holds 86 rows whose title contains "Emblem". The respelling ("Emblem - X" to "X Emblem") touches only the 41 titles opening with "Emblem - "; "Emblem Of The Warmind" and "Leering Emblem" are left alone. 9 rows change and none that already landed moves.

| product | title | base | tip |
|---|---|---|---|
| 44428 | Emblem - Dack Fayden | unknown card name | EMA 16 emblem (id 118794) |
| 45015 | Emblem - Liliana, The Last Hope | unknown card name | EMN 9 emblem (id 120445) |
| 45016 | Emblem - Tamiyo, Field Researcher | unknown card name | EMN 10 emblem (id 120446) |
| 102047 | Emblem - Liliana, the Last Hope | unknown card name | unsupported |
| 102051 | Emblem - Wrenn and Six | unknown card name | unsupported |
| 111947 | Emblem - Vraska // Human Double-sided Token (Challenger 2020) | unknown card name | unsupported |
| 118874 | Emblem - Daretti, Scrap Savant | unknown card name | unsupported |
| 118895 | Emblem - Ob Nixilis of the Black Oath | unknown card name | unsupported |
| 118902 | Emblem - Teferi, Temporal Archmage | unknown card name | unsupported |

The six unsupported rows are out of stock and carry a TCGplayer id the datastore does not hold; the matcher answers unsupported for an edition-less emblem name, so this is its own verdict.
