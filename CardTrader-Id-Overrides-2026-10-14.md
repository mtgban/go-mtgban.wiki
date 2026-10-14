# CardTrader id overrides and refusal dedupe 2026-10-14

_Evidence for [mtgban/go-mtgban#1237](https://github.com/mtgban/go-mtgban/pull/1237), measured in the 2026-10-14 sweep._


Per-listing diffs of the CardTrader blueprints replayed through processProducts on master 8a2069de1 against the branch tip, on the 2026-10-14 captures. Only changed keys are listed.

## onepiece: 6 keys change

| blueprint | before | after |
|---|---|---|
| 337316 (foil=false) | landed p-089_658340_foil Tony Tony.Chopper P-089 | landed p-089_646734_foil Tony Tony.Chopper P-089 |
| 337328 (foil=false) | refused  Tony Tony.Chopper P-089P2 | landed p-089_646733_foil Tony Tony.Chopper P-089P2 |
| 337329 (foil=false) | landed eb01-003_658339_foil Kid & Killer EB01-003 | landed eb01-003_646720_foil Kid & Killer EB01-003 |
| 337331 (foil=false) | landed op07-047_658341_foil Trafalgar Law OP07-047 | landed op07-047_646727_foil Trafalgar Law OP07-047 |
| 337334 (foil=false) | landed p-089_658340_foil Tony Tony.Chopper P-089 | landed p-089_646731_foil Tony Tony.Chopper P-089 |
| 337316 (foil=false) | landed p-089_658340_foil Tony Tony.Chopper P-089 | landed p-089_646734_foil Tony Tony.Chopper P-089 |

## pokemon: 3 keys change

| blueprint | before | after |
|---|---|---|
| 296379 (rev=false,1st=false) | refused  Morpeko 121 | landed 121-182_565488 Morpeko 121 |
| 296385 (rev=false,1st=false) | refused  Counter Catcher 160 | landed 160-182_565453 Counter Catcher 160 |
| 296386 (rev=false,1st=false) | refused  Earthen Vessel 163 | landed 163-182_565266 Earthen Vessel 163 |

## gundam: 24 keys change

| blueprint | before | after |
|---|---|---|
| 417438 (-) | silent  Victory Gundam GD04-011 | landed gd04-011_721548_holofoil Victory Gundam GD04-011 |
| 417440 (-) | silent  Destined Battle GD04-107 | landed gd04-107_721549_holofoil Destined Battle GD04-107 |
| 417441 (-) | silent  Murasame GD05-016 | landed gd05-016_721550_holofoil Murasame GD05-016 |
| 417442 (-) | silent  Re-GZ GD05-019 | landed gd05-019_721551_holofoil Re-GZ GD05-019 |
| 417443 (-) | silent  Gundam Maxter GD05-069 | landed gd05-069_721552_holofoil Gundam Maxter GD05-069 |
| 417444 (-) | silent  Quess Paraya GD05-094 | landed gd05-094_721553_holofoil Quess Paraya GD05-094 |
| 417445 (-) | silent  Airframe Seizure GD05-111 | landed gd05-111_721554_holofoil Airframe Seizure GD05-111 |
| 417446 (-) | silent  Bit / Funnel T-029 | landed t-029_721555_holofoil Bit / Funnel T-029 |
| 417447 (-) | silent  Victory Gundam GD04-011 | landed gd04-011_721540_holofoil Victory Gundam GD04-011 |
| 417448 (-) | silent  Destined Battle GD04-107 | landed gd04-107_721541_holofoil Destined Battle GD04-107 |
| 417449 (-) | silent  Murasame GD05-016 | landed gd05-016_721542_holofoil Murasame GD05-016 |
| 417450 (-) | silent  Re-GZ GD05-019 | landed gd05-019_721543_holofoil Re-GZ GD05-019 |
| 417451 (-) | silent  Gundam Maxter GD05-069 | landed gd05-069_721544_holofoil Gundam Maxter GD05-069 |
| 417452 (-) | silent  Quess Paraya GD05-094 | landed gd05-094_721545_holofoil Quess Paraya GD05-094 |
| 417453 (-) | silent  Airframe Seizure GD05-111 | landed gd05-111_721546_holofoil Airframe Seizure GD05-111 |
| 417454 (-) | silent  Bit / Funnel T-029 | landed t-029_721547_holofoil Bit / Funnel T-029 |
| 417438 (-) | silent  Victory Gundam GD04-011 | landed gd04-011_721548_holofoil Victory Gundam GD04-011 |
| 417440 (-) | silent  Destined Battle GD04-107 | landed gd04-107_721549_holofoil Destined Battle GD04-107 |
| 417441 (-) | silent  Murasame GD05-016 | landed gd05-016_721550_holofoil Murasame GD05-016 |
| 417447 (-) | silent  Victory Gundam GD04-011 | landed gd04-011_721540_holofoil Victory Gundam GD04-011 |
| 417449 (-) | silent  Murasame GD05-016 | landed gd05-016_721542_holofoil Murasame GD05-016 |
| 417450 (-) | silent  Re-GZ GD05-019 | landed gd05-019_721543_holofoil Re-GZ GD05-019 |
| 417451 (-) | silent  Gundam Maxter GD05-069 | landed gd05-069_721544_holofoil Gundam Maxter GD05-069 |
| 417452 (-) | silent  Quess Paraya GD05-094 | landed gd05-094_721545_holofoil Quess Paraya GD05-094 |

## magic: 21 keys change

| blueprint | before | after |
|---|---|---|
| listed 155490|false|en bp 155490 | landed PSTX 133p Nicol Bolas, God-Pharaoh | landed PHOU 140p Nicol Bolas, God-Pharaoh |
| listed 155490|true|en bp 155490 | landed PSTX 133p Nicol Bolas, God-Pharaoh | landed PHOU 140p Nicol Bolas, God-Pharaoh |
| listed 331116|false|en bp 331116 | landed ONE 66 Quicksilver Fisher | silent   Quicksilver Fisher |
| listed 331139|false|en bp 331139 | refused   Dawnhart Rejuvenator | silent   Dawnhart Rejuvenator |
| listed 331144|false|en bp 331144 | refused   Island | silent   Island |
| listed 331146|false|en bp 331146 | refused   Swamp | silent   Swamp |
| listed 331149|false|en bp 331149 | refused   Forest | silent   Forest |
| listed 331151|false|en bp 331151 | refused   Plains | silent   Plains |
| listed 331159|false|en bp 331159 | landed LCI 393 Plains | silent   Plains |
| unlisted 331102|false|en bp 331102 | refused   Serra Angel | silent   Serra Angel |
| unlisted 331108|false|en bp 331108 | refused   Plains | silent   Plains |
| unlisted 331122|false|en bp 331122 | landed NEO 100 Inkrise Infiltrator | silent   Inkrise Infiltrator |
| unlisted 331123|false|en bp 331123 | landed ZNR 100 Dreadwurm | silent   Dreadwurm |
| unlisted 331140|false|en bp 331140 | refused   Canopy Baloth | silent   Canopy Baloth |
| unlisted 331154|false|en bp 331154 | refused   Island | silent   Island |
| unlisted 331155|false|en bp 331155 | refused   Swamp | silent   Swamp |
| unlisted 331158|false|en bp 331158 | refused   Forest | silent   Forest |
| unlisted 331161|false|en bp 331161 | landed LCI 395 Island | silent   Island |
| unlisted 331163|false|en bp 331163 | landed LCI 397 Swamp | silent   Swamp |
| unlisted 331165|false|en bp 331165 | landed LCI 399 Mountain | silent   Mountain |
| unlisted 331168|false|en bp 331168 | landed LCI 402 Forest | silent   Forest |

## Refusal dedupe

processProducts logs a blueprint's refusal once, not once per listing: the refusal comes from the blueprint's own wording, so every listing of it says the same. The replay calls processProducts one listing at a time, so it cannot show the reduction; it follows from the code.

## Residue

- Momonosuke 310610 (PRB-01 OP01-041 reprint): the datastore has the card only as jollyrogerfoil, alternateart and fullart rows, each claimed by its own CardTrader blueprint, and 310610 sends no id. Listed in the upstream CSVs.
- Four of the five Offline Regional blueprints carry no live listing today, so those rows fix the blueprint level only.
- The 19 Welcome Deck 2024 blueprints with no resolvable id are Scryfall reprints deleted as never printed; they now skip silently.
