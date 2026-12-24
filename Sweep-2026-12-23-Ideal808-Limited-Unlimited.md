# Ideal808 Limited and Unlimited, 2026-12-23

_Evidence for [mtgban/go-mtgban#1930](https://github.com/mtgban/go-mtgban/pull/1930), measured in the 2026-12-23 sweep._


Ideal808's 2026-12-23 retail and buylist feeds for all eight games, run through
the scraper's own `processRetail` and `processBuylist` on master `332398477` and
on the branch. Yu-Gi-Oh gains 10 listings (retail 21733 -> 21734 ids, buylist
2886 -> 2895 ids, log lines 76 -> 56). Nothing priced on master changes price,
quantity or URL, and no id has two NM buy prices. Seven Magic art cards move from
refused to skipped. The other six games are identical.

## Yu-Gi-Oh: listings that land under the other word

Each product is sold in one printing on TCGplayer and the shop lists it once,
under the word that is not TCGplayer's.

| List | Listing | Number | Shop says | Price | Lands on | TCGplayer id |
|---|---|---|---|---|---|---|
| retail | Windstorm of Etaqua | PCY-001 | Limited | 2.85 | unlimited | 22806 |
| buylist | Pot of Avarice | TBC1-EN003 | Unlimited | 10 | limited | 488164 |
| buylist | Cyber Jar | HL2-EN001 | Limited | 11.2 | unlimited | 25356 |
| buylist | Heavy Storm | HL2-EN004 | Limited | 12 | unlimited | 25359 |
| buylist | Sangan | HL2-EN003 | Limited | 12 | unlimited | 25358 |
| buylist | Greenkappa | HL1-EN002 | Limited | 12 | unlimited | 25384 |
| buylist | Levia-Dragon - Daedalus | HL1-EN004 | Limited | 12 | unlimited | 25386 |
| buylist | Dark Magician | PCY-004 | Limited | 27.75 | unlimited | 22809 |
| buylist | Kuriboh | PCY-005 | Limited | 24.25 | unlimited | 22810 |
| buylist | Thousand Knives | PCY-003 | Limited | 10.25 | unlimited | 22808 |

## Yu-Gi-Oh: second prices that stay refused

The shop prices these products twice in one list, once under each word. The
listing under TCGplayer's word lands as before; the one below stays refused as
"unknown finish", so the printing keeps one price.

| List | Listing | Number | Shop says | Price | Printing already priced | TCGplayer id |
|---|---|---|---|---|---|---|
| buylist | Moray of Greed | TBC1-EN013 | Unlimited | 20 | limited | 488176 |
| buylist | Pot of Greed | TBC1-EN001 | Unlimited | 20 | limited | 488161 |
| buylist | Pot of Greed (Quarter Century Secret Rare) | TBC1-ENS01 | Unlimited | 100 | limited | 488162 |
| buylist | Blue-Eyes Ultimate Dragon | RP01-EN000 | Unlimited | 30 | limited | 78070 |
| buylist | King of the Swamp | HL1-EN006 | Limited | 40 | unlimited | 25388 |
| buylist | Blue-Eyes White Dragon | BPT-009 | Limited | 30 | unlimited | 22802 |
| buylist | Buster Blader | BPT-008 | Limited | 15 | unlimited | 22801 |
| buylist | Dark Magician | BPT-007 | Limited | 16 | unlimited | 22800 |
| buylist | Jinzo | BPT-011 | Limited | 20 | unlimited | 22804 |
| buylist | Blue-Eyes White Dragon (Dark Duel Stories) | DDS-001 | Limited | 2500 | unlimited | 22940 |
| buylist | Dark Magician (Dark Duel Stories) | DDS-002 | Limited | 1200 | unlimited | 22941 |
| buylist | Exodia the Forbidden One (Dark Duel Stories) | DDS-003 | Limited | 200 | unlimited | 22942 |

Another 13 listings say 1st Edition for a product with no 1st Edition printing.
They are not retried and stay refused.

## Magic: art cards on a promo shelf

The buylist files these under "Promo Pack: The Hobbit"; TCGplayer files all seven
under "Art Series: The Hobbit". They logged "unknown card name" and are now
skipped like the Art Series shelves. No other row of the eight games has "Art
Card" in its name outside an Art Series shelf.

| Listing | Number | TCGplayer id |
|---|---|---|
| Galadriel's Dismissal Art Card (Gold-Stamped Signature) | 29 | 709401 |
| Mount Doom Art Card (Gold-Stamped Signature) | 39 | 709649 |
| Mount Gundabad Mobilizes Art Card (Gold-Stamped Signature) | 54 | 709538 |
| Plains (Summer) Art Card (Gold-Stamped Signature) | 45 | 709657 |
| Smaug, the Great Calamity Art Card (Gold-Stamped Signature) | 17 | 709442 |
| Troop of Ponies Art Card (Gold-Stamped Signature) | 1 | 709602 |
| Witch-king of Angmar Art Card (Gold-Stamped) | 31 | 709434 |
