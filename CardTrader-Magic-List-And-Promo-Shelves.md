# CardTrader Magic: The List and promo shelves

_Evidence for [mtgban/go-mtgban#1352](https://github.com/mtgban/go-mtgban/pull/1352), measured in the 2026-11-01 sweep._


Census of every CardTrader Magic blueprint (102219, each finish) through the scraper's own resolution, on origin/master 9fcde9b56 against the branch, with the same expansion cache on both sides. 313 blueprint verdicts change, all from refused, silent-preprocess or unsupported to landed; no landed blueprint moves.

| Shelf | Blueprints | Before | After |
|---|---|---|---|
| The List - Mystery Booster Commander Edition | 175 | refused 175 | PLST 175 |
| Secret Lair Commander Deck: Odds and Ends | 69 | silent-preprocess 69 | PLST 69 |
| Innistrad: Crimson Vow Promos | 48 | silent-preprocess 47, unsupported 1 | PVOW 48 |
| Zendikar Rising Promos | 14 | silent-preprocess 14 | PZNR 14 |
| March of the Machine Promos | 7 | silent-preprocess 7 | PMOM 7 |

## Examples

| Blueprint | Shelf | Number | Before | After |
|---|---|---|---|---|
| Afterlife Insurance | The List - Mystery Booster Commander Edition | 023 | refused | PLST CLU-23 Afterlife Insurance |
| Agate Instigator | The List - Mystery Booster Commander Edition | 021 | refused | PLST BLC-21 Agate Instigator |
| Akroma, Vision of Ixidor | The List - Mystery Booster Commander Edition | 002 | refused | PLST CMR-2 Akroma, Vision of Ixidor |
| Akroma's Will | The List - Mystery Booster Commander Edition | 003 | refused | PLST CMR-3 Akroma's Will |
| Approach of the Second Sun | Secret Lair Commander Deck: Odds and Ends | 001 | silent-preprocess | PLST Q06-1 Approach of the Second Sun |
| Marvo, Deep Operative | Secret Lair Commander Deck: Odds and Ends | 007 | silent-preprocess | PLST MKC-7 Marvo, Deep Operative |
| Claim Jumper | Secret Lair Commander Deck: Odds and Ends | 008 | silent-preprocess | PLST OTJ-8 Claim Jumper |
| Leadership Vacuum | Secret Lair Commander Deck: Odds and Ends | 009 | silent-preprocess | PLST C19-9 Leadership Vacuum |
| Olivia's Attendants | Innistrad: Crimson Vow Promos | 172 | silent-preprocess | PVOW 172s Olivia's Attendants |
| Ill-Tempered Loner // Howlpack Avenger | Innistrad: Crimson Vow Promos | 162 | silent-preprocess | PVOW 162s Ill-Tempered Loner // Howlpack Avenger |
| Jacob Hauken, Inspector // Hauken's Insight | Innistrad: Crimson Vow Promos | 065 | silent-preprocess | PVOW 65s Jacob Hauken, Inspector // Hauken's Insight |
| Kaya, Geist Hunter | Innistrad: Crimson Vow Promos | 240 | silent-preprocess | PVOW 240s Kaya, Geist Hunter |
| Emeria's Call // Emeria, Shattered Skyclave | Zendikar Rising Promos | 012 | silent-preprocess | PZNR 12s Emeria's Call // Emeria, Shattered Skyclave |
| Shatterskull Smashing // Shatterskull, the Hammer Pass | Zendikar Rising Promos | 161 | silent-preprocess | PZNR 161s Shatterskull Smashing // Shatterskull, the Hammer Pass |
| Agadeem's Awakening // Agadeem, the Undercrypt | Zendikar Rising Promos | 090 | silent-preprocess | PZNR 90s Agadeem's Awakening // Agadeem, the Undercrypt |
| Valakut Awakening // Valakut Stoneforge | Zendikar Rising Promos | 174 | silent-preprocess | PZNR 174s Valakut Awakening // Valakut Stoneforge |
| Elesh Norn // The Argent Etchings | March of the Machine Promos | 012 | silent-preprocess | PMOM 12s Elesh Norn // The Argent Etchings |
| Invasion of Shandalar // Leyline Surge | March of the Machine Promos | 193 | silent-preprocess | PMOM 193s Invasion of Shandalar // Leyline Surge |
| Polukranos Reborn // Polukranos, Engine of Ruin | March of the Machine Promos | 200 | silent-preprocess | PMOM 200s Polukranos Reborn // Polukranos, Engine of Ruin |
| Vorinclex // The Grand Evolution | March of the Machine Promos | 213 | silent-preprocess | PMOM 213s Vorinclex // The Grand Evolution |

## Production-path replay

Replaying the cached CardTrader listings: 15559 common keys, 93 silent or refused become landed (all English), 0 lost, 0 moved.

## Residue and upstream

- Evolving Wilds 415484 is CardTrader's own 329-for-328 typo and has no List printing, so it stays refused.
- Wrong vendor ids on Fatespinner, Shared Fate and Aeon Engine resolve nowhere; the PLST name and number row is used instead.
- Upstream CSVs for CardTrader's blueprint errors and the PLST TCGplayer ids missing in MTGJSON were written to the sweep's upstream directory (cardtrader-magic-blueprint-errors.csv, mtgjson-plst-missing-tcgplayer-ids.csv).
