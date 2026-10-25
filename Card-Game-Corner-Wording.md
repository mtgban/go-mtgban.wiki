# Card Game Corner wording, per-listing diff

_Evidence for [mtgban/go-mtgban#1303](https://github.com/mtgban/go-mtgban/pull/1303), measured in the 2026-10-24 sweep._

_Corrected 2026-10-25: #1303 was rebased over #1305, which pinned old Yu-Gi-Oh ENG shelves for US copies only. The resolution pins every copy: Yu-Gi-Oh replay 13,663 landed / 86 refused (13,644 / 106 with the US-only pin), and 13 US Spell Ruler / Magic Ruler copies move from the 25th Anniversary SRL reprint to MRL. Other games are unchanged._


Master vs the PR tip, 2026-10-24 capture, 2026-10-23 datastores, production path (`processEntry`). Rows are listings; counts and every moved listing per game.

## Yu-Gi-Oh, US copies admitted (patched entry filter)

- MOVED: 1
- changed(refused->refused): 3
- changed(refused->skipped): 75
- gained(refused): 543
- nochange: 71026
- same: 13119

Moved:

- LOB0070 Red-Eyes Black Dragon: `Red-Eyes Black Dragon|LOB-EN-23050|LOB-EN070|unlimited||lob-en070_486144_unlimited` -> `Red-Eyes B. Dragon|LOB|LOB-070|unlimited||lob-070_22341_unlimited`

## Yu-Gi-Oh, master entry filter (US copies skipped)

- changed(refused->refused): 3
- changed(refused->skipped): 75
- changed(skipped->skipped): 349
- gained(refused): 194
- nochange: 73530
- same: 10616

## fleshandblood

- changed(refused->refused): 1
- gained(refused): 32
- same: 962

## pokemon

- MOVED: 3
- gained(refused): 62
- nochange: 76361
- same: 7389

Moved:

- CLBS0018 Bill: `Bill|PR-1540|18|nonfoil||18-30_83834` -> `Bill|CL-23323|018|holofoil||018-034_528014_holofoil`
- CLCH0018 Bill: `Bill|PR-1540|18|nonfoil||18-30_83834` -> `Bill|CL-23323|018|holofoil||018-034_527954_holofoil`
- CLVL0018 Bill: `Bill|PR-1540|18|nonfoil||18-30_83834` -> `Bill|CL-23323|018|holofoil||018-034_527907_holofoil`

## lorcana

- gained(refused): 3
- nochange: 1125
- same: 579

## riftbound

- gained(refused): 3
- nochange: 265
- same: 1209

