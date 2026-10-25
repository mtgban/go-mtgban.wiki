# 2026-10-24 sweep: Star City Games reads the vendor id in the product's finish

_#1284 was reworked after review: the vendor id stays first for every game, read with MatchIDFinish in the product's finish and taken when its printing carries the sku's number. The per-listing moves below are unchanged by the rework except Fractal Creation OMN2-040 Cold Foil, which now lands on the Extended Art Marvel cold foil (omn040_696803_coldfoil) its id names._

_Evidence for [mtgban/go-mtgban#1284](https://github.com/mtgban/go-mtgban/pull/1284), measured in the 2026-10-24 sweep._


Per-listing diff of the production-path replay of the 2026-10-24 SCG catalog, master 7644dbf33 versus the branch tip. Datastores meta 2026-10-23. Harness: a production-path SCG catalog replay (matches each catalog row through the scraper resolver, one TSV per game).

## Counts

| game | change | listings |
|---|---|---|
| fleshandblood | card | 17 |
| fleshandblood | finish/print-run | 2346 |
| fleshandblood | landed->skipped | 8 |
| fleshandblood | refused->landed | 1 |
| lorcana | card | 4 |
| lorcana | finish/print-run | 12 |
| lorcana | landed->skipped | 16 |
| lorcana | refused->landed | 1 |
| riftbound | card | 55 |
| riftbound | landed->refused | 5 |
| magic | refused->landed | 2 |

## fleshandblood: card and verdict moves

| sku | name | master | tip |
|---|---|---|---|
| SGL-FAB-AJV-011-ENN | Mangle | landed: Mangle ADJV AJC011 nonfoil English  ajc011_596250 | landed: Mangle AJV AJV011 nonfoil English  ajv011 |
| SGL-FAB-MPW-002_006-ENN | Dawnblade, Resplendent // Olympia | landed: Dawnblade, Resplendent MPW MPW002 nonfoil English  mpw002_690433 | skipped: unsupported |
| SGL-FAB-MPW-004_003-ENN | Hala // Hala, Bladesaint of the Vow | landed: Hala MPW MPW004 nonfoil English  mpw004_690436 | skipped: unsupported |
| SGL-FAB-MPW-007_004-ENN | Golden Grail // Hala | landed: Golden Grail MPW MPW007 nonfoil English  mpw007_690441 | skipped: unsupported |
| SGL-FAB-OMN-002_001-ENN | Zyggy // Zyggy Starlight | landed: Zyggy OMN OMN002 nonfoil English  omn002_694901 | landed: Zyggy Starlight // Zyggy OMN OMN001//OMN002 nonfoil English  omn001-omn002_724627 |
| SGL-FAB-OMN-003_095-ENN | Aphrodias // Oscilio, Scion of the Third Age | landed: Aphrodias OMN OMN003 nonfoil English  omn003_682842 | landed: Aphrodias // Oscilio, Scion Of The Third Age OMN OMN003//OMN095 nonfoil English  omn003-omn095_724635 |
| SGL-FAB-OMN-048_047-ENN | Aurora, Emissary of Lightning // Aurora, Legacy of Tempest | landed: Aurora, Emissary of Lightning OMN OMN048 nonfoil English  omn048_692538 | landed: Aurora, Legacy of Tempest // Aurora, Emissary of Lightning OMN OMN047//OMN048 nonfoil English  omn047-omn048_724643 |
| SGL-FAB-OMN-048_096-ENN | Aurora, Emissary of Lightning // Volzar, Meteor Storm | landed: Aurora, Emissary of Lightning OMN OMN048 nonfoil English  omn048_692538 | landed: Aurora, Emissary of Lightning // Volzar, Meteor Storm OMN OMN048//OMN096 nonfoil English  omn048-omn096_724647 |
| SGL-FAB-OMN-049_002-ENN | Scorpio, Comet Tail // Zyggy | landed: Scorpio, Comet Tail OMN OMN049 nonfoil English  omn049_692540 | landed: Scorpio, Comet Tail // Zyggy OMN OMN049//OMN002 nonfoil English  omn049-omn002_724649 |
| SGL-FAB-OMN-094_095-ENN | Oscilio, Forked Continuum // Oscilio, Scion of the Third Age | landed: Oscilio, Forked Continuum OMN OMN094 nonfoil English  omn094_682859 | landed: Oscilio, Scion Of The Third Age // Oscilio, Forked Continuum OMN OMN095//OMN094 nonfoil English  omn095-omn094_724660 |
| SGL-FAB-OMN-173-ENN | Heaven's Claws (Yellow) | landed: Heaven's Claws (Blue) OMN OMN174 nonfoil English  omn174_695228 | landed: Heaven's Claws (Yellow) OMN OMN173 nonfoil English  omn173_695227 |
| SGL-FAB-OMN-174-ENN | Heaven's Claws (Blue) | landed: Heaven's Claws (Yellow) OMN OMN173 nonfoil English  omn173_695227 | landed: Heaven's Claws (Blue) OMN OMN174 nonfoil English  omn174_695228 |
| SGL-FAB-OMN-202_203-ENN | Embodiment of Lightning // Lightning Flow | landed: Embodiment Of Lightning OMN OMN202 nonfoil English  omn202_695258 | landed: Embodiment Of Lightning // Lightning Flow OMN OMN202//OMN203 nonfoil English  omn202-omn203_724665 |
| SGL-FAB-OUT-237_091-ENN | Ponder // Riptide, Lurker of the Deep | landed: Ponder OUT OUT237 nonfoil English  out237_488541 | skipped: unsupported |
| SGL-FAB-PRM-LSS_003-ENC | Taylor | landed: Taylor PR LSS003-CF coldfoil English  lss003-cf_562481_coldfoil | landed: Taylor PR LSS003 coldfoil English  lss003_coldfoil |
| SGL-FAB-ROS-026_162-ENN | Embodiment of Lightning // Runechant | landed: Embodiment of Lightning ROS ROS026 nonfoil English  ros026_565402 | skipped: unsupported |
| SGL-FAB-ROS-027a-ENN | Sanctuary of Aria | landed: Sanctuary of Aria ROS ROS027 nonfoil English  ros027_581068 | skipped: unsupported |
| SGL-FAB-ROS-027b-ENN | Sanctuary of Aria | landed: Sanctuary of Aria ROS ROS027 nonfoil English  ros027_581068 | skipped: unsupported |
| SGL-FAB-ROS-237_027-ENN | Ponder // Sanctuary of Aria | landed: Ponder ROS ROS237 nonfoil English  ros237_567112 | skipped: unsupported |
| SGL-FAB-SAR-001-ENN | Arakni, Web of Deceit | landed: Arakni, Web of Deceit SAC2 SAR001 nonfoil English extendedart sar001_676508 | landed: Arakni, Web of Deceit SAC1 SAR001 nonfoil English  sar001_664864 |
| SGL-FAB-SEA-142-ENN | Saltwater Swell (Yellow) | landed: Saltwater Swell (Blue) HS SEA143 nonfoil English  sea143_633285 | landed: Saltwater Swell (Yellow) HS SEA142 nonfoil English  sea142_633284 |
| SGL-FAB-SEA-142-ENR | Saltwater Swell (Yellow) | landed: Saltwater Swell (Blue) HS SEA143 rainbowfoil English  sea143_633285_rainbowfoil | landed: Saltwater Swell (Yellow) HS SEA142 rainbowfoil English  sea142_633284_rainbowfoil |
| SGL-FAB-SEA-143-ENN | Saltwater Swell (Blue) | landed: Saltwater Swell (Yellow) HS SEA142 nonfoil English  sea142_633284 | landed: Saltwater Swell (Blue) HS SEA143 nonfoil English  sea143_633285 |
| SGL-FAB-SEA-143-ENR | Saltwater Swell (Blue) | landed: Saltwater Swell (Yellow) HS SEA142 rainbowfoil English  sea142_633284_rainbowfoil | landed: Saltwater Swell (Blue) HS SEA143 rainbowfoil English  sea143_633285_rainbowfoil |
| SGL-FAB-SEA-244_245-ENN | Gold / Goldkiss Rum // Gold / Goldkiss Rum | refused: unknown card name | landed: Goldkiss Rum // Gold HS SEA245 nonfoil English  sea245_651392 |
| SGL-FAB-SUP2-009b-ENC | Pleiades, Superstar | landed: Pleiades, Superstar SUP SUP009 coldfoil English marvel sup009_641659_coldfoil | landed: Hinewhitu, Hautipua SUP SUP009 coldfoil English pleiadessuperstar+marvel sup009_653922_coldfoil |

## lorcana: card and verdict moves

| sku | name | master | tip |
|---|---|---|---|
| SGL-LOR-001-007M-ENC | Heihei - Boat Snack | landed: HeiHei - Boat Snack 1 7 coldfoil English  7_coldfoil | skipped: unsupported |
| SGL-LOR-001-007M-ENN | Heihei - Boat Snack | landed: HeiHei - Boat Snack 1 7 nonfoil English  7 | skipped: unsupported |
| SGL-LOR-001-062M-ENC | Befuddle | landed: Befuddle 1 62 coldfoil English  62_coldfoil | skipped: unsupported |
| SGL-LOR-001-062M-ENN | Befuddle | landed: Befuddle 1 62 nonfoil English  62 | skipped: unsupported |
| SGL-LOR-001-143M-ENC | Chief Tui - Respected Leader | landed: Chief Tui - Respected Leader 1 143 coldfoil English  143_coldfoil | skipped: unsupported |
| SGL-LOR-001-143M-ENN | Chief Tui - Respected Leader | landed: Chief Tui - Respected Leader 1 143 nonfoil English  143 | skipped: unsupported |
| SGL-LOR-001-153M-ENC | Merlin - Self-Appointed Mentor | landed: Merlin - Self-Appointed Mentor 1 153 coldfoil English  153_coldfoil | skipped: unsupported |
| SGL-LOR-001-153M-ENN | Merlin - Self-Appointed Mentor | landed: Merlin - Self-Appointed Mentor 1 153 nonfoil English  153 | skipped: unsupported |
| SGL-LOR-001-156M-ENC | Philoctetes - Trainer of Heroes | landed: Philoctetes - Trainer of Heroes 1 156 coldfoil English  156_coldfoil | skipped: unsupported |
| SGL-LOR-001-156M-ENN | Philoctetes - Trainer of Heroes | landed: Philoctetes - Trainer of Heroes 1 156 nonfoil English  156 | skipped: unsupported |
| SGL-LOR-001-165M-ENC | Work Together | landed: Work Together 1 165 coldfoil English  165_coldfoil | skipped: unsupported |
| SGL-LOR-001-165M-ENN | Work Together | landed: Work Together 1 165 nonfoil English  165 | skipped: unsupported |
| SGL-LOR-002-039M-ENC | Elsa - Gloves Off | landed: Elsa - Gloves Off 2 39 coldfoil English  255_coldfoil | landed: Elsa - Gloves Off (Errata Version) 2 39 coldfoil English errata m-618771_coldfoil |
| SGL-LOR-002-039M-ENN | Elsa - Gloves Off | landed: Elsa - Gloves Off 2 39 nonfoil English  255 | landed: Elsa - Gloves Off (Errata Version) 2 39 nonfoil English errata m-618771 |
| SGL-LOR-002-073b-ENC | Bucky - Squirrel Squeak Tutor | landed: Bucky - Squirrel Squeak Tutor 2 73 coldfoil English  289_coldfoil | landed: Bucky - Squirrel Squeak Tutor (Errata Version) 2 73 coldfoil English errata m-597095_coldfoil |
| SGL-LOR-002-107M-ENC | Felicia - Always Hungry | landed: Felicia - Always Hungry 2 107 coldfoil English  323_coldfoil | skipped: unsupported |
| SGL-LOR-002-107M-ENN | Felicia - Always Hungry | landed: Felicia - Always Hungry 2 107 nonfoil English  323 | skipped: unsupported |
| SGL-LOR-002-117M-ENC | Mulan - Soldier in Training | landed: Mulan - Soldier in Training 2 117 coldfoil English  333_coldfoil | skipped: unsupported |
| SGL-LOR-002-117M-ENN | Mulan - Soldier in Training | landed: Mulan - Soldier in Training 2 117 nonfoil English  333 | skipped: unsupported |
| SGL-LOR-PRM-P03_005-ENK | Maleficent - Monstrous Dragon | landed: Maleficent - Monstrous Dragon D23 5 holofoil English d23+lava 663_holofoil | landed: Maleficent - Monstrous Dragon DLPC 5 holofoil English organizedplay+storechampionship+magma 2183_holofoil |
| SGL-LOR-PRM-P04_014-ENC | If I Didn't Have You | refused: unknown variant | landed: If I Didn't Have You DLPC 14 holofoil English organizedplay 3222_holofoil |

## riftbound: card and verdict moves

| sku | name | master | tip |
|---|---|---|---|
| SGL-RIFT-OGN-299s-ENA | Kai'Sa - Daughter of the Void | landed: Daughter of the Void OGN 299 foil English overnumbered ogn-299-298_foil | landed: Daughter of the Void OGN 299* foil English signature ogn-299-star-298_foil |
| SGL-RIFT-OGN-300s-ENA | Volibear - Relentless Storm | landed: Relentless Storm OGN 300 foil English overnumbered ogn-300-298_foil | landed: Relentless Storm OGN 300* foil English signature ogn-300-star-298_foil |
| SGL-RIFT-OGN-301s-ENA | Jinx - Loose Cannon | landed: Loose Cannon OGN 301 foil English overnumbered ogn-301-298_foil | landed: Loose Cannon OGN 301* foil English signature ogn-301-star-298_foil |
| SGL-RIFT-OGN-302s-ENA | Darius - Hand of Noxus | landed: Hand of Noxus OGN 302 foil English overnumbered ogn-302-298_foil | landed: Hand of Noxus OGN 302* foil English signature ogn-302-star-298_foil |
| SGL-RIFT-OGN-303s-ENA | Ahri - Nine-Tailed Fox | landed: Nine-Tailed Fox OGN 303 foil English overnumbered ogn-303-298_foil | landed: Nine-Tailed Fox OGN 303* foil English signature ogn-303-star-298_foil |
| SGL-RIFT-OGN-304s-ENA | Lee Sin - Blind Monk | landed: Blind Monk OGN 304 foil English overnumbered ogn-304-298_foil | landed: Blind Monk OGN 304* foil English signature ogn-304-star-298_foil |
| SGL-RIFT-OGN-305s-ENA | Yasuo - Unforgiven | landed: Unforgiven OGN 305 foil English overnumbered ogn-305-298_foil | landed: Unforgiven OGN 305* foil English signature ogn-305-star-298_foil |
| SGL-RIFT-OGN-306s-ENA | Leona - Radiant Dawn | landed: Radiant Dawn OGN 306 foil English overnumbered ogn-306-298_foil | landed: Radiant Dawn OGN 306* foil English signature ogn-306-star-298_foil |
| SGL-RIFT-OGN-307s-ENA | Teemo - Swift Scout | landed: Swift Scout OGN 307 foil English overnumbered ogn-307-298_foil | landed: Swift Scout OGN 307* foil English signature ogn-307-star-298_foil |
| SGL-RIFT-OGN-308s-ENA | Viktor - Herald of the Arcane | landed: Herald of the Arcane OGN 308 foil English overnumbered ogn-308-298_foil | landed: Herald of the Arcane OGN 308* foil English signature ogn-308-star-298_foil |
| SGL-RIFT-OGN-309s-ENA | Miss Fortune - Bounty Hunter | landed: Bounty Hunter OGN 309 foil English overnumbered ogn-309-298_foil | landed: Bounty Hunter OGN 309* foil English signature ogn-309-star-298_foil |
| SGL-RIFT-OGN-310s-ENA | Sett - The Boss | landed: The Boss OGN 310 foil English overnumbered ogn-310-298_foil | landed: The Boss OGN 310* foil English signature ogn-310-star-298_foil |
| SGL-RIFT-PRM-JDG_OGN_111-ENF | Heimerdinger - Inventor | landed: Heimerdinger, Inventor PR 111a foil English  pr-678051_foil | landed: Heimerdinger, Inventor JDG 111 foil English  jdg-668439_foil |
| SGL-RIFT-PRM-RLS_OGN_202-ENF | Jinx - Rebel | landed: Jinx, Rebel PR 202 foil English  pr-678052_foil | landed: Jinx, Rebel OPP 202 foil English  opp-662882_foil |
| SGL-RIFT-RAD-168s-ENA | Ekko - Boy Who Shattered Time | landed: Boy Who Shattered Time RAD 168 foil English overnumbered rad-168-167_foil | landed: Boy Who Shattered Time RAD 168* foil English signature rad-724638_foil |
| SGL-RIFT-RAD-169s-ENA | Ziggs - Hexplosives Expert | landed: Hexplosives Expert RAD 169 foil English overnumbered rad-169-167_foil | landed: Hexplosives Expert RAD 169* foil English signature rad-724656_foil |
| SGL-RIFT-RAD-170s-ENA | Mordekaiser - Iron Revenant | landed: Iron Revenant RAD 170 foil English overnumbered rad-170-167_foil | landed: Iron Revenant RAD 170* foil English signature rad-724651_foil |
| SGL-RIFT-RAD-171s-ENA | Orianna - Lady of Clockwork | landed: Lady of Clockwork RAD 171 foil English overnumbered rad-171-167_foil | landed: Lady of Clockwork RAD 171* foil English signature rad-724653_foil |
| SGL-RIFT-RAD-172s-ENA | K'Sante - Pride of Nazumah | landed: Pride of Nazumah RAD 172 foil English overnumbered rad-172-167_foil | landed: Pride of Nazumah RAD 172* foil English signature rad-724650_foil |
| SGL-RIFT-RAD-173s-ENA | Riven - The Exile | landed: The Exile RAD 173 foil English overnumbered rad-173-167_foil | landed: The Exile RAD 173* foil English signature rad-724654_foil |
| SGL-RIFT-RAD-174s-ENA | Seraphine - Starry-Eyed Songstress | landed: Starry-Eyed Songstress RAD 174 foil English overnumbered rad-174-167_foil | landed: Starry-Eyed Songstress RAD 174* foil English signature rad-724655_foil |
| SGL-RIFT-RAD-175s-ENA | Evelynn - Agony's Embrace | landed: Agony's Embrace RAD 175 foil English overnumbered rad-175-167_foil | landed: Agony's Embrace RAD 175* foil English signature rad-724642_foil |
| SGL-RIFT-SFD-223s-ENA | Vayne - Hunter | landed: Vayne SFD 223 foil English overnumbered sfd-223-221_foil | landed: Vayne SFD 223* foil English signature sfd-223-star-221_foil |
| SGL-RIFT-SFD-224s-ENA | Aphelios - Exalted | landed: Aphelios SFD 224 foil English overnumbered sfd-224-221_foil | landed: Aphelios SFD 224* foil English signature sfd-224-star-221_foil |
| SGL-RIFT-SFD-225s-ENA | Irelia - Fervent | landed: Irelia SFD 225 foil English overnumbered sfd-225-221_foil | landed: Irelia SFD 225* foil English signature sfd-225-star-221_foil |
| SGL-RIFT-SFD-227s-ENA | Ahri - Inquisitive | landed: Ahri SFD 227 foil English overnumbered sfd-227-221_foil | landed: Ahri SFD 227* foil English signature sfd-227-star-221_foil |
| SGL-RIFT-SFD-228s-ENA | Bard - Mercurial | landed: Bard SFD 228 foil English overnumbered sfd-228-221_foil | landed: Bard SFD 228* foil English signature sfd-228-star-221_foil |
| SGL-RIFT-SFD-230s-ENA | Teemo - Strategist | landed: Teemo SFD 230 foil English overnumbered sfd-230-221_foil | landed: Teemo SFD 230* foil English signature sfd-230-star-221_foil |
| SGL-RIFT-SFD-232s-ENA | Sett - Brawler | landed: Sett SFD 232 foil English overnumbered sfd-232-221_foil | landed: Sett SFD 232* foil English signature sfd-232-star-221_foil |
| SGL-RIFT-SFD-233s-ENA | Yone - Blademaster | landed: Yone SFD 233 foil English overnumbered sfd-233-221_foil | landed: Yone SFD 233* foil English signature sfd-233-star-221_foil |
| SGL-RIFT-SFD-235s-ENA | Yasuo - Windrider | landed: Yasuo SFD 235 foil English overnumbered sfd-235-221_foil | landed: Yasuo SFD 235* foil English signature sfd-235-star-221_foil |
| SGL-RIFT-SFD-236s-ENA | Darius - Executioner | landed: Darius SFD 236 foil English overnumbered sfd-236-221_foil | landed: Darius SFD 236* foil English signature sfd-236-star-221_foil |
| SGL-RIFT-SFD-237s-ENA | Karma - Channeler | landed: Karma SFD 237 foil English overnumbered sfd-237-221_foil | landed: Karma SFD 237* foil English signature sfd-237-star-221_foil |
| SGL-RIFT-SFD-239s-ENA | Soraka - Wanderer | landed: Soraka SFD 239 foil English overnumbered sfd-239-221_foil | landed: Soraka SFD 239* foil English signature sfd-239-star-221_foil |
| SGL-RIFT-UNL-226s-ENA | Jhin - Virtuoso | landed: Virtuoso UNL 226 foil English overnumbered unl-226-219_foil | landed: Virtuoso UNL 226* foil English signature unl-226-star-219_foil |
| SGL-RIFT-UNL-227s-ENA | Rengar - Pridestalker | landed: Pridestalker UNL 227 foil English overnumbered unl-227-219_foil | landed: Pridestalker UNL 227* foil English signature unl-227-star-219_foil |
| SGL-RIFT-UNL-228s-ENA | Pyke - Bloodharbor Ripper | landed: Bloodharbor Ripper UNL 228 foil English overnumbered unl-228-219_foil | landed: Bloodharbor Ripper UNL 228* foil English signature unl-228-star-219_foil |
| SGL-RIFT-UNL-229s-ENA | Vi - Piltover Enforcer | landed: Piltover Enforcer UNL 229 foil English overnumbered unl-229-219_foil | landed: Piltover Enforcer UNL 229* foil English signature unl-229-star-219_foil |
| SGL-RIFT-UNL-230s-ENA | Lillia - Bashful Bloom | landed: Bashful Bloom UNL 230 foil English overnumbered unl-230-219_foil | landed: Bashful Bloom UNL 230* foil English signature unl-230-star-219_foil |
| SGL-RIFT-UNL-231s-ENA | Master Yi - Wuju Master | landed: Wuju Master UNL 231 foil English overnumbered unl-231-219_foil | landed: Wuju Master UNL 231* foil English signature unl-231-star-219_foil |
| SGL-RIFT-UNL-232s-ENA | Vex - Gloomist | landed: Gloomist UNL 232 foil English overnumbered unl-232-219_foil | landed: Gloomist UNL 232* foil English signature unl-232-star-219_foil |
| SGL-RIFT-UNL-233s-ENA | Ivern - Green Father | landed: Green Father UNL 233 foil English overnumbered unl-233-219_foil | landed: Green Father UNL 233* foil English signature unl-233-star-219_foil |
| SGL-RIFT-UNL-234s-ENA | Diana - Scorn of the Moon | landed: Scorn of the Moon UNL 234 foil English overnumbered unl-234-219_foil | landed: Scorn of the Moon UNL 234* foil English signature unl-234-star-219_foil |
| SGL-RIFT-UNL-235s-ENA | LeBlanc - Deceiver | landed: Deceiver UNL 235 foil English overnumbered unl-235-219_foil | landed: Deceiver UNL 235* foil English signature unl-235-star-219_foil |
| SGL-RIFT-UNL-236s-ENA | Kha'Zix - Voidreaver | landed: Voidreaver UNL 236 foil English overnumbered unl-236-219_foil | landed: Voidreaver UNL 236* foil English signature unl-236-star-219_foil |
| SGL-RIFT-UNL-237s-ENA | Poppy - Keeper of the Hammer | landed: Keeper of the Hammer UNL 237 foil English overnumbered unl-237-219_foil | landed: Keeper of the Hammer UNL 237* foil English signature unl-237-star-219_foil |
| SGL-RIFT-UNL-T04_T08-ENN | {Buff} // {XP Tracker} | landed: XP Tracker // Buff UNL T8 nonfoil English  unl-696621 | refused: unknown card name |
| SGL-RIFT-VEN-189s-ENA | Akali - Rogue Assassin | landed: Rogue Assassin VEN 189 foil English overnumbered ven-189-166_foil | landed: Rogue Assassin VEN 189* foil English signature ven-189-star-166_foil |
| SGL-RIFT-VEN-190s-ENA | Renekton - Butcher of the Sands | landed: Butcher of the Sands VEN 190 foil English overnumbered ven-190-166_foil | landed: Butcher of the Sands VEN 190* foil English signature ven-190-star-166_foil |
| SGL-RIFT-VEN-191s-ENA | Zed - Master of Shadows | landed: Master of Shadows VEN 191 foil English overnumbered ven-191-166_foil | landed: Master of Shadows VEN 191* foil English signature ven-191-star-166_foil |
| SGL-RIFT-VEN-192s-ENA | Nasus - Curator of the Sands | landed: Curator of the Sands VEN 192 foil English overnumbered ven-192-166_foil | landed: Curator of the Sands VEN 192* foil English signature ven-192-star-166_foil |
| SGL-RIFT-VEN-193s-ENA | Shen - Eye of Twilight | landed: Eye of Twilight VEN 193 foil English overnumbered ven-193-166_foil | landed: Eye of Twilight VEN 193* foil English signature ven-193-star-166_foil |
| SGL-RIFT-VEN-194s-ENA | Jayce - Defender of Tomorrow | landed: Defender of Tomorrow VEN 194 foil English overnumbered ven-194-166_foil | landed: Defender of Tomorrow VEN 194* foil English signature ven-194-star-166_foil |
| SGL-RIFT-VEN-195s-ENA | Mel - Soul's Reflection | landed: Soul's Reflection VEN 195 foil English overnumbered ven-195-166_foil | landed: Soul's Reflection VEN 195* foil English signature ven-195-star-166_foil |
| SGL-RIFT-VEN-196s-ENA | Ambessa - Matriarch of War | landed: Matriarch of War VEN 196 foil English overnumbered ven-196-166_foil | landed: Matriarch of War VEN 196* foil English signature ven-196-star-166_foil |
| SGL-RIFT-VEN-197s-ENA | Kennen - Heart of the Tempest | landed: Heart of the Tempest VEN 197 foil English overnumbered ven-197-166_foil | landed: Heart of the Tempest VEN 197* foil English signature ven-197-star-166_foil |
| SGL-RIFT-VEN-T01_T02-ENN | {Empowered} // {Gold Token} | landed: Empowered // Gold VEN T1 nonfoil English  ven-709918 | refused: unknown card name |
| SGL-RIFT-VEN-T01_T03-ENN | {Empowered} // {Mech Token} | landed: Empowered // Mech VEN T1 nonfoil English  ven-723244 | refused: unknown card name |
| SGL-RIFT-VEN-T01_T04-ENN | {Empowered} // {Recruit Token} | landed: Empowered // Gold VEN T1 nonfoil English  ven-709918 | refused: unknown card name |
| SGL-RIFT-VEN-T01_T06-ENN | {Empowered} // {Tentacle Token} | landed: Empowered // Gold VEN T1 nonfoil English  ven-709918 | refused: unknown card name |

## magic: card and verdict moves

| sku | name | master | tip |
|---|---|---|---|
| SGL-MTG-TRK-083-ENF | Suurok-Class Science Vessek | refused: unknown card name | landed: Suurok-Class Science Vessel TRK 83 foil English  13f0ea7a-ca62-536e-87da-fc47657a7963_f |
| SGL-MTG-TRK-083-ENN | Suurok-Class Science Vessek | refused: unknown card name | landed: Suurok-Class Science Vessel TRK 83 nonfoil English  13f0ea7a-ca62-536e-87da-fc47657a7963 |
