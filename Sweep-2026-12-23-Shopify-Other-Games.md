# Sweep 2026-12-23: Shopify stores, the other games, gained and moved listings

_Evidence for [mtgban/go-mtgban#1927](https://github.com/mtgban/go-mtgban/pull/1927), measured in the 2026-12-23 sweep._


Replay of one capture of each shop through the scraper, master 332398477 against the pull request tip 615aad26a, on the same datastores, for the seven games besides Magic. One line per distinct listing that changed, grouped by shop: title, variant, SKU, where it was before and where it is now (set, number, finish, promo types, TCGplayer product id), price. A refusal is cut to its first words.

## Totals

| Game | Transition | Rows |
|---|---|---|
| Pokemon | Moved to another printing | 11 |
| Pokemon | Landed to refused | 1 |
| Pokemon | Refused to landed | 678 |
| Pokemon | Refused to foreign (unpriced before and after) | 589 |
| Yu-Gi-Oh | Moved to another printing | 31 |
| Yu-Gi-Oh | Refused to landed | 715 |
| Yu-Gi-Oh | Unread to landed | 5 |
| One Piece | Moved to another printing | 2 |
| One Piece | Refused to landed | 51 |
| One Piece | Skipped to refused aloud (DON!! cards naming no number) | 59 |
| Gundam | Refused to landed | 17 |
| Riftbound | Refused to landed | 5 |
| Lorcana | Refused to landed | 1 |

Flesh and Blood does not change. The one row that goes from landed to refused is a staff copy that was priced as the players' copy.

## Pokemon

### Moved to another printing (11)

spankys

```
Rocket's Sneasel - 5/009 [Winner] [Best of Promos] | Near Mint | PKM-BOP-N-DGUG7OWKKV-1 | PR-1455|005|nonfoil|88793 -> PR-1455|005|nonfoil|winner+organizedplay|107877 | 62.39
Morpeko V-Union - SWSH218 [Set of 4] [SWSH Sword & Shield Promo Cards] - Holofoil | Near Mint Holofoil | PKM-SSSPC-SWSH218-H-KF1BVK15PH-1 | SWSD|SWSH218|holofoil|268447 -> SWSD|SWSH218|holofoil|268450 | 14.72
Koraidon - 91 (Prerelease) [Staff] [SV: Scarlet & Violet Promo Cards] - Holofoil | Near Mint Holofoil | PKM-SSVPC-091-H-MTJTWZAE8L-1 | SVP|091|holofoil|prerelease|543952 -> SVP|091|holofoil|prerelease+staff+organizedplay|548308 | 25.11
Miraidon - 92 (Prerelease) [Staff] [SV: Scarlet & Violet Promo Cards] - Holofoil | Near Mint Holofoil | PKM-SSVPC-092-H-CPWGFONXJ5-1 | SVP|092|holofoil|prerelease|543953 -> SVP|092|holofoil|prerelease+staff+organizedplay|548309 | 27.07
Zacian - 15 (Prerelease) [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint Holofoil | PKM-MMEP-015-H-UAMNOFUFCN-1 | MEP|015|holofoil|663189 -> MEP|015|holofoil|staff+organizedplay|663190 | 29.68
Flygon - 16 (Prerelease) [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint Holofoil | PKM-MMEP-016-H-F9SZBFWEXE-1 | MEP|016|holofoil|663191 -> MEP|016|holofoil|staff+organizedplay|663192 | 37.09
Ceruledge - 14 (Prerelease) [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint Holofoil | PKM-MMEP-014-H-FHDE5WAH0W-1 | MEP|014|holofoil|663187 -> MEP|014|holofoil|staff+organizedplay|663188 | 58.83
Delphox - 74 [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint | PKM-MMEP-074-H-D5EX4U7CE8-1 | MEP|074|holofoil|694679 -> MEP|074|holofoil|staff+organizedplay|694680 | 26.7
Enamorus - 113 [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint | PKM-MMEP-113-H-UKZKCH2AAY-1 | MEP|113|holofoil|730451 -> MEP|113|holofoil|staff+organizedplay|730452 | 21.31
Masquerain - 111 [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint | PKM-MMEP-111-H-7VUONXKWBH-1 | MEP|111|holofoil|730455 -> MEP|111|holofoil|staff+organizedplay|730456 | 18.57
Magmortar - 112 [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint | PKM-MMEP-112-H-SPCEGMZ0BT-1 | MEP|112|holofoil|730453 -> MEP|112|holofoil|staff+organizedplay|730454 | 32.89
```

### Landed to refused (1)

spankys

```
Toxtricity - 17 (Prerelease) [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint Holofoil | PKM-MMEP-017-H-SIBICCXNVU-1 | MEP|017|holofoil|prerelease|663193 -> refused: unknown variant | 42.01
```

### Refused to landed (678)

fusiongaming

```
Sealeo (37/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Sealeo (37/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|37|reverseholofoil|89031 | 36.8
Magneton (16/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | 0PokeEXPow-3Magneton (16/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|16|reverseholofoil|87106 | 15.9
Aron (42/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Aron (42/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|42|reverseholofoil|83635 | 43.8
Master Ball (78/108) (Stamped) [EX: Power Keepers] | Damaged Reverse Holofoil | 0PokeEXPow-4Master Ball (78/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|78|reverseholofoil|87255 | 3.8
Fire Energy [Sword & Shield: Brilliant Stars] | Near Mint Reverse Holofoil | 0PokeSWSHBrill-F5Fire Energy [Sword & Shield: Brilliant Stars] | refused: no number in the title of "Fire Energy" -> BRS|reverseholofoil|264248 | 0.5
Wurmple (70/92) (Stamped) [EX: Legend Maker] | Damaged Reverse Holofoil | 0PokeEXLeg-4Wurmple (70/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|70|reverseholofoil|90650 | 13.5
Voltorb (68/92) (Stamped) [EX: Legend Maker] | Lightly Played Reverse Holofoil | 0PokeEXLeg-1Voltorb (68/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|68|reverseholofoil|90417 | 39.8
Tentacool (66/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | 0PokeEXLeg-2Tentacool (66/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|66|reverseholofoil|89867 | 41.3
Seedot (61/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | 0PokeEXLeg-2Seedot (61/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|61|reverseholofoil|89040 | 43
Power Tree (76/92) (Stamped) [EX: Legend Maker] | Near Mint Reverse Holofoil | 0PokeEXLeg-0Power Tree (76/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|76|reverseholofoil|88355 | 9.6
Pinsir (24/92) (Stamped) [EX: Legend Maker] | Lightly Played Reverse Holofoil | 0PokeEXLeg-1Pinsir (24/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|24|reverseholofoil|88136 | 42
Omastar (23/92) (Stamped) [EX: Legend Maker] | Lightly Played Reverse Holofoil | 0PokeEXLeg-1Omastar (23/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|23|reverseholofoil|87868 | 63.5
Nuzleaf (41/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | 0PokeEXLeg-2Nuzleaf (41/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|41|reverseholofoil|87822 | 33.1
Magnemite (59/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | 0PokeEXLeg-2Magnemite (59/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|59|reverseholofoil|87079 | 31.2
Grimer (54/92) (Stamped) [EX: Legend Maker] | Near Mint Reverse Holofoil | 0PokeEXLeg-0Grimer (54/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|54|reverseholofoil|85910 | 69.9
Geodude (53/92) (Stamped) [EX: Legend Maker] | Lightly Played Reverse Holofoil | 0PokeEXLeg-1Geodude (53/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|53|reverseholofoil|85689 | 40.9
Delcatty (4/92) (Stamped) [EX: Legend Maker] | Heavily Played Reverse Holofoil | 0PokeEXLeg-3Delcatty (4/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|4|reverseholofoil|84738 | 45.6
Bellsprout (49/92) (Stamped) [EX: Legend Maker] | Damaged Reverse Holofoil | 0PokeEXLeg-4Bellsprout (49/92) (Stamped) [EX: Legend Maker] | refused: unknown variant -> LM|49|reverseholofoil|83808 | 3.6
Rare Candy (90/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Rare Candy (90/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|90|reverseholofoil|88591 | 95.2
Professor Cozmo's Discovery (89/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Professor Cozmo's Discovery (89/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|89|reverseholofoil|88386 | 11.3
Kingdra (10/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Kingdra (10/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|10|reverseholofoil|deltaspecies|86450 | 634.6
Horsea (66/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Near Mint Reverse Holofoil | 0PokeEXHol-0Horsea (66/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|66|reverseholofoil|deltaspecies|86194 | 75.5
Holon's Castform (44/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Holon's Castform (44/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|44|reverseholofoil|86154 | 49
Gloom (42/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Gloom (42/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|42|reverseholofoil|deltaspecies|85788 | 58.1
Gloom (42/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Moderately Played Reverse Holofoil | 0PokeEXHol-2Gloom (42/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|42|reverseholofoil|deltaspecies|85788 | 53.2
Exeggutor (41/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Exeggutor (41/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|41|reverseholofoil|deltaspecies|85364 | 57
Corphish (62/110) (Stamped) [EX: Holon Phantoms] | Moderately Played Reverse Holofoil | 0PokeEXHol-2Corphish (62/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|62|reverseholofoil|84433 | 29.6
Corphish (62/110) (Stamped) [EX: Holon Phantoms] | Heavily Played Reverse Holofoil | 0PokeEXHol-3Corphish (62/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|62|reverseholofoil|84433 | 20.4
Combusken (39/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Combusken (39/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|39|reverseholofoil|84406 | 49
Chimecho (37/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Damaged Reverse Holofoil | 0PokeEXHol-4Chimecho (37/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|37|reverseholofoil|deltaspecies|84297 | 35.1
Barboach (60/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Barboach (60/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|60|reverseholofoil|83728 | 28.6
Aron (58/110) (Stamped) [EX: Holon Phantoms] | Heavily Played Reverse Holofoil | 0PokeEXHol-3Aron (58/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|58|reverseholofoil|83633 | 17.6
Absol (18/110) (Stamped) [EX: Holon Phantoms] | Lightly Played Reverse Holofoil | 0PokeEXHol-1Absol (18/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|18|reverseholofoil|83452 | 120.8
Absol (18/110) (Stamped) [EX: Holon Phantoms] | Damaged Reverse Holofoil | 0PokeEXHol-4Absol (18/110) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|18|reverseholofoil|83452 | 63.6
Taillow (66/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Near Mint Reverse Holofoil | 0PokeEXDragF-0Taillow (66/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|66|reverseholofoil|deltaspecies|89738 | 24.6
Smoochum (64/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Near Mint Reverse Holofoil | 0PokeEXDragF-0Smoochum (64/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|64|reverseholofoil|deltaspecies|89365 | 37.6
Shelgon (38/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | 0PokeEXDragF-2Shelgon (38/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|38|reverseholofoil|deltaspecies|89134 | 37.5
Seel (62/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | 0PokeEXDragF-2Seel (62/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|62|reverseholofoil|deltaspecies|89055 | 27.5
Pupitar (58/101) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Pupitar (58/101) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|58|reverseholofoil|88450 | 17.7
Pinsir (9/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Pinsir (9/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|9|reverseholofoil|deltaspecies|88141 | 49.3
Nidorino (35/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Lightly Played Reverse Holofoil | 0PokeEXDragF-1Nidorino (35/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|35|reverseholofoil|deltaspecies|87749 | 65.3
Natu (55/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Natu (55/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|55|reverseholofoil|deltaspecies|87689 | 35
Mr. Stone's Project (77/101) (Stamped) [EX: Dragon Frontiers] | Near Mint Reverse Holofoil | 0PokeEXDragF-0Mr. Stone's Project (77/101) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|77|reverseholofoil|87602 | 29.6
Ledyba (53/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | 0PokeEXDragF-2Ledyba (53/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|53|reverseholofoil|deltaspecies|86707 | 32.5
Larvitar (52/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Lightly Played Reverse Holofoil | 0PokeEXDragF-1Larvitar (52/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|52|reverseholofoil|deltaspecies|86647 | 76.7
Island Hermit (76/101) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Island Hermit (76/101) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|76|reverseholofoil|86291 | 12.2
Horsea (31/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Horsea (31/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|31|reverseholofoil|deltaspecies|86195 | 48.7
Holon Energy GL (85/101) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | 0PokeEXDragF-3Holon Energy GL (85/101) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|85|reverseholofoil|86139 | 6.7
Elekid (48/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Lightly Played Reverse Holofoil | 0PokeEXDragF-1Elekid (48/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|48|reverseholofoil|deltaspecies|85173 | 35.8
Dratini (46/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | 0PokeEXDragF-2Dratini (46/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | refused: unknown variant -> DF|46|reverseholofoil|deltaspecies|84942 | 64
Volbeat (56/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | 0PokeEXDel-1Volbeat (56/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|56|reverseholofoil|90398 | 50.4
Tyranitar (16/113) (Delta Species) (Stamped) [EX: Delta Species] | Heavily Played Reverse Holofoil | 0PokeEXDel-3Tyranitar (16/113) (Delta Species) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|16|reverseholofoil|deltaspecies|90123 | 342.8
Super Scoop Up (100/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | 0PokeEXDel-1Super Scoop Up (100/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|100|reverseholofoil|89637 | 13.9
Slowking (28/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | 0PokeEXDel-1Slowking (28/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|28|reverseholofoil|89315 | 175.1
Magnemite (74/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | 0PokeEXDel-1Magnemite (74/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|74|reverseholofoil|87078 | 34.3
Magnemite (74/113) (Stamped) [EX: Delta Species] | Moderately Played Reverse Holofoil | 0PokeEXDel-2Magnemite (74/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|74|reverseholofoil|87078 | 31.4
Drowzee (67/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | 0PokeEXDel-1Drowzee (67/113) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|67|reverseholofoil|84975 | 133.8
Crobat (2/113) (Delta Species) (Stamped) [EX: Delta Species] | Moderately Played Reverse Holofoil | 0PokeEXDel-2Crobat (2/113) (Delta Species) (Stamped) [EX: Delta Species] | refused: unknown variant -> DS|2|reverseholofoil|deltaspecies|84490 | 94.2
Wingull (70/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Wingull (70/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|70|reverseholofoil|90608 | 28.8
Wingull (70/100) (Stamped) [EX: Crystal Guardians] | Damaged Reverse Holofoil | 0PokeEXCry-4Wingull (70/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|70|reverseholofoil|90608 | 15.2
Wigglytuff (13/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Wigglytuff (13/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|13|reverseholofoil|90597 | 55.3
Wartortle (43/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Wartortle (43/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|43|reverseholofoil|90488 | 153.3
Torchic (66/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Torchic (66/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|66|reverseholofoil|89958 | 118.7
Squirtle (63/100) (Stamped) [EX: Crystal Guardians] | Heavily Played Reverse Holofoil | 0PokeEXCry-3Squirtle (63/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|63|reverseholofoil|89491 | 116.9
Spearow (61/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Spearow (61/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|61|reverseholofoil|89440 | 23.6
Spearow (61/100) (Stamped) [EX: Crystal Guardians] | Heavily Played Reverse Holofoil | 0PokeEXCry-3Spearow (61/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|61|reverseholofoil|89440 | 16.3
Seedot (60/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Seedot (60/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|60|reverseholofoil|89041 | 8
PokeNav (83/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1PokeNav (83/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|83|reverseholofoil|88245 | 5.1
Mudkip (57/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Mudkip (57/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|57|reverseholofoil|87611 | 195.8
Meditite (56/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Meditite (56/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|56|reverseholofoil|87282 | 26.5
Marshtomp (24/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Marshtomp (24/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|24|reverseholofoil|87237 | 66.8
Lairon (36/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Lairon (36/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|36|reverseholofoil|86578 | 57.8
Ivysaur (35/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Ivysaur (35/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|35|reverseholofoil|86301 | 97.7
Grovyle (32/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Grovyle (32/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|32|reverseholofoil|85939 | 45.3
Energy Search (86/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Energy Search (86/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|86|reverseholofoil|85244 | 9.5
Duskull (51/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Duskull (51/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|51|reverseholofoil|85048 | 69
Dual Ball (78/100) (Stamped) [EX: Crystal Guardians] | Damaged Reverse Holofoil | 0PokeEXCry-4Dual Ball (78/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|78|reverseholofoil|84987 | 5.4
Diglett (50/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Diglett (50/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|50|reverseholofoil|84822 | 95.9
Crystal Beach (75/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Crystal Beach (75/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|75|reverseholofoil|84516 | 13.7
Cessation Crystal (74/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | 0PokeEXCry-2Cessation Crystal (74/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|74|reverseholofoil|84158 | 20.6
Cacnea (47/100) (Stamped) [EX: Crystal Guardians] | Lightly Played Reverse Holofoil | 0PokeEXCry-1Cacnea (47/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|47|reverseholofoil|84073 | 26.6
Banette (1/100) (Stamped) [EX: Crystal Guardians] | Heavily Played Reverse Holofoil | 0PokeEXCry-3Banette (1/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|1|reverseholofoil|83720 | 35.1
Aron (44/100) (Stamped) [EX: Crystal Guardians] | Near Mint Reverse Holofoil | 0PokeEXCry-0Aron (44/100) (Stamped) [EX: Crystal Guardians] | refused: unknown variant -> CG|44|reverseholofoil|83634 | 32.6
Flygon (7/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | Moderately Played Reverse Holofoil | 0PokeEXHol-2Flygon (7/110) (Delta Species) (Stamped) [EX: Holon Phantoms] | refused: unknown variant -> HP|7|reverseholofoil|deltaspecies|85529 | 243.4
Grass Energy (2006 Unnumbered) [League & Championship Cards] | Near Mint | NONUMBER-GRASS-2006-EN-NH-1 | refused: no number in the title of "Grass Energy" -> PR-1539|nonfoil|220260 | 0.9
Grass Energy (2006 Unnumbered) [League & Championship Cards] | Lightly Played | NONUMBER-GRASS-2006-EN-NH-2 | refused: no number in the title of "Grass Energy" -> PR-1539|nonfoil|220260 | 0.9
Grass Energy (2006 Unnumbered) [League & Championship Cards] | Moderately Played | NONUMBER-GRASS-2006-EN-NH-3 | refused: no number in the title of "Grass Energy" -> PR-1539|nonfoil|220260 | 0.8
Psychic Energy (2005 Unnumbered) [League & Championship Cards] | Lightly Played | NONUMBER-PSYCHIC-2005-EN-NH-2 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|220258 | 0.7
Psychic Energy (2005 Unnumbered) [League & Championship Cards] | Moderately Played | NONUMBER-PSYCHIC-2005-EN-NH-3 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|220258 | 0.6
Psychic Energy (2005 Unnumbered) [League & Championship Cards] | Heavily Played | NONUMBER-PSYCHIC-2005-EN-NH-4 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|220258 | 0.4
Psychic Energy (2005 Unnumbered) [League & Championship Cards] | Damaged | NONUMBER-PSYCHIC-2005-EN-NH-5 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|220258 | 0.4
Water Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Heavily Played | NONUMBER-WATER-2007-EN-NH-4 | refused: no number in the title of "Water Energy" -> PR-1539|nonfoil|dpstylenonholo|214326 | 0.3
Water Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Damaged | NONUMBER-WATER-2007-EN-NH-5 | refused: no number in the title of "Water Energy" -> PR-1539|nonfoil|dpstylenonholo|214326 | 0.25
Lightning Energy (Unnumbered 2017) (Wave Foil) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Reverse Holofoil | NONUMBER-LIGHTNING-2017-EN-RH-3 | refused: no number in the title of "Lightning Energy" -> PR-1840|reverseholofoil|wavefoil|208685 | 5.3
Metal Energy [Sword & Shield: Base Set] | Near Mint | 0PokeSWSHBase-0Metal Energy [Sword & Shield: Base Set] | refused: no number in the title of "Metal Energy" -> SSH|nonfoil|208036 | 0.3
Metal Energy [Sword & Shield: Base Set] | Moderately Played | 0PokeSWSHBase-2Metal Energy [Sword & Shield: Base Set] | refused: no number in the title of "Metal Energy" -> SSH|nonfoil|208036 | 0.3
Lightning Energy [Sword & Shield: Base Set] | Near Mint | 0PokeSWSHBase-0Lightning Energy [Sword & Shield: Base Set] | refused: no number in the title of "Lightning Energy" -> SSH|nonfoil|208035 | 0.4
Fire Energy [Sword & Shield: Base Set] | Near Mint Reverse Holofoil | 0PokeSWSHBase-F5Fire Energy [Sword & Shield: Base Set] | refused: no number in the title of "Fire Energy" -> SSH|reverseholofoil|208033 | 0.9
Fire Energy [Sword & Shield: Base Set] | Moderately Played Reverse Holofoil | 0PokeSWSHBase-F7Fire Energy [Sword & Shield: Base Set] | refused: no number in the title of "Fire Energy" -> SSH|reverseholofoil|208033 | 0.8
Fighting Energy [Sword & Shield: Base Set] | Near Mint Reverse Holofoil | 0PokeSWSHBase-F5Fighting Energy [Sword & Shield: Base Set] | refused: no number in the title of "Fighting Energy" -> SSH|reverseholofoil|208032 | 1.2
Fighting Energy [Sword & Shield: Base Set] | Lightly Played Reverse Holofoil | 0PokeSWSHBase-F6Fighting Energy [Sword & Shield: Base Set] | refused: no number in the title of "Fighting Energy" -> SSH|reverseholofoil|208032 | 1.1
Kangaskhan [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Kangaskhan [Trading Card Game Classic] | refused: no number in the title of "Kangaskhan" -> CL-23323|017|holofoil|528005 | 4.3
Lt. Surge's Rattata [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Lt. Surge's Rattata [Trading Card Game Classic] | refused: no number in the title of "Lt. Surge's Rattata" -> CL-23323|015|holofoil|528003 | 4.1
Magikarp [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Magikarp [Trading Card Game Classic] | refused: no number in the title of "Magikarp" -> CL-23323|006|holofoil|527991 | 18.5
Scorching Charcoal [Trading Card Game Classic] | Lightly Played Holofoil | 0PokeUNIQAlt-1Scorching Charcoal [Trading Card Game Classic] | refused: no number in the title of "Scorching Charcoal" -> CL-23323|026|holofoil|527972 | 0.47
Clefable [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Clefable [Trading Card Game Classic] | refused: no number in the title of "Clefable" -> CL-23323|014|holofoil|527949 | 12.6
Clefairy [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Clefairy [Trading Card Game Classic] | refused: no number in the title of "Clefairy" -> CL-23323|013|holofoil|527948 | 16.5
Zapdos [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Zapdos [Trading Card Game Classic] | refused: no number in the title of "Zapdos" -> CL-23323|012|holofoil|527947 | 15.5
Electrode [Trading Card Game Classic] | Lightly Played Holofoil | 0PokeUNIQAlt-1Electrode [Trading Card Game Classic] | refused: no number in the title of "Electrode" -> CL-23323|011|holofoil|527946 | 5.2
Raichu [Trading Card Game Classic] | Lightly Played Holofoil | 0PokeUNIQAlt-1Raichu [Trading Card Game Classic] | refused: no number in the title of "Raichu" -> CL-23323|009|holofoil|527944 | 11.3
Magmar [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Magmar [Trading Card Game Classic] | refused: no number in the title of "Magmar" -> CL-23323|006|holofoil|527941 | 5.1
Ponyta [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Ponyta [Trading Card Game Classic] | refused: no number in the title of "Ponyta" -> CL-23323|004|holofoil|527939 | 8.3
Snorlax [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Snorlax [Trading Card Game Classic] | refused: no number in the title of "Snorlax" -> CL-23323|016|holofoil|527903 | 28.1
Hitmonlee [Trading Card Game Classic] | Lightly Played Holofoil | 0PokeUNIQAlt-1Hitmonlee [Trading Card Game Classic] | refused: no number in the title of "Hitmonlee" -> CL-23323|011|holofoil|527898 | 18.7
Pinsir [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Pinsir [Trading Card Game Classic] | refused: no number in the title of "Pinsir" -> CL-23323|007|holofoil|527891 | 1.9
Parasect [Trading Card Game Classic] | Near Mint Holofoil | 0PokeUNIQAlt-0Parasect [Trading Card Game Classic] | refused: no number in the title of "Parasect" -> CL-23323|005|holofoil|527887 | 1.8
Smeargle (48/115) (Stamped) [EX: Unseen Forces] | Lightly Played Reverse Holofoil | 0PokeEXUns-1Smeargle (48/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|48|reverseholofoil|89354 | 99.8
Sitrus Berry (91/115) (Stamped) [EX: Unseen Forces] | Near Mint Reverse Holofoil | 0PokeEXUns-0Sitrus Berry (91/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|91|reverseholofoil|89231 | 21
Poliwhirl (68/115) (Stamped) [EX: Unseen Forces] | Moderately Played Reverse Holofoil | 0PokeEXUns-2Poliwhirl (68/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|68|reverseholofoil|88266 | 107
Noctowl (43/115) (Stamped) [EX: Unseen Forces] | Damaged Reverse Holofoil | 0PokeEXUns-4Noctowl (43/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|43|reverseholofoil|87792 | 27.6
Murkrow (30/115) (Stamped) [EX: Unseen Forces] | Moderately Played Reverse Holofoil | 0PokeEXUns-2Murkrow (30/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|30|reverseholofoil|87651 | 116.9
Lanturn (40/115) (Stamped) [EX: Unseen Forces] | Lightly Played Reverse Holofoil | 0PokeEXUns-1Lanturn (40/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|40|reverseholofoil|86605 | 51.8
Feraligatr (4/115) (Stamped) [EX: Unseen Forces] | Moderately Played Reverse Holofoil | 0PokeEXUns-2Feraligatr (4/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|4|reverseholofoil|85417 | 552.1
Energy Search (94/115) (Stamped) [EX: Unseen Forces] | Moderately Played Reverse Holofoil | 0PokeEXUns-2Energy Search (94/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|94|reverseholofoil|85241 | 16.1
Chikorita (51/115) (Stamped) [EX: Unseen Forces] | Lightly Played Reverse Holofoil | 0PokeEXUns-1Chikorita (51/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|51|reverseholofoil|84277 | 84.6
Bayleef (35/115) (Stamped) [EX: Unseen Forces] | Moderately Played Reverse Holofoil | 0PokeEXUns-2Bayleef (35/115) (Stamped) [EX: Unseen Forces] | refused: unknown variant -> UF|35|reverseholofoil|83746 | 51
Venture Bomb (93/109) (Stamped) [EX: Team Rocket Returns] | Lightly Played Reverse Holofoil | 0PokeEXTR-1Venture Bomb (93/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|93|reverseholofoil|90310 | 65.6
Venture Bomb (93/109) (Stamped) [EX: Team Rocket Returns] | Moderately Played Reverse Holofoil | 0PokeEXTR-2Venture Bomb (93/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|93|reverseholofoil|90310 | 60
Slugma (77/109) (Stamped) [EX: Team Rocket Returns] | Moderately Played Reverse Holofoil | 0PokeEXTR-2Slugma (77/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|77|reverseholofoil|89341 | 42
Rocket's Tricky Gym (90/109) (Stamped) [EX: Team Rocket Returns] | Damaged Reverse Holofoil | 0PokeEXTR-4Rocket's Tricky Gym (90/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|90|reverseholofoil|88798 | 17.7
Rattata (72/109) (Stamped) [EX: Team Rocket Returns] | Damaged Reverse Holofoil | 0PokeEXTR-4Rattata (72/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|72|reverseholofoil|88617 | 64.3
Azumarill (1/109) (Stamped) [EX: Team Rocket Returns] | Moderately Played Reverse Holofoil | 0PokeEXTR-2Azumarill (1/109) (Stamped) [EX: Team Rocket Returns] | refused: unknown variant -> RR-1428|1|reverseholofoil|83682 | 132
Snorunt (64/108) (Stamped) [EX: Power Keepers] | Lightly Played Reverse Holofoil | 0PokeEXPow-1Snorunt (64/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|64|reverseholofoil|89401 | 30
Seviper (23/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Seviper (23/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|23|reverseholofoil|89085 | 25.3
Seviper (23/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | 0PokeEXPow-3Seviper (23/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|23|reverseholofoil|89085 | 17.5
Phoebe's Stadium (79/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Phoebe's Stadium (79/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|79|reverseholofoil|88010 | 7.3
Multi Energy (89/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | 0PokeEXPow-3Multi Energy (89/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|89|reverseholofoil|87633 | 5.8
Medicham (34/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Medicham (34/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|34|reverseholofoil|87274 | 23.9
Magnemite (54/108) (Stamped) [EX: Power Keepers] | Lightly Played Reverse Holofoil | 0PokeEXPow-1Magnemite (54/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|54|reverseholofoil|87080 | 40.8
Magnemite (54/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | 0PokeEXPow-3Magnemite (54/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|54|reverseholofoil|87080 | 25.8
Great Ball (77/108) (Stamped) [EX: Power Keepers] | Lightly Played Reverse Holofoil | 0PokeEXPow-1Great Ball (77/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|77|reverseholofoil|85897 | 12.5
Energy Recycle System (73/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Energy Recycle System (73/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|73|reverseholofoil|85218 | 6.2
Cacturne (27/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | 0PokeEXPow-3Cacturne (27/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|27|reverseholofoil|84079 | 19
Blaziken (5/108) (Stamped) [EX: Power Keepers] | Near Mint Reverse Holofoil | 0PokeEXPow-0Blaziken (5/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|5|reverseholofoil|83908 | 380
Battle Frontier (71/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Battle Frontier (71/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|71|reverseholofoil|83741 | 10.5
Banette (4/108) (Stamped) [EX: Power Keepers] | Near Mint Reverse Holofoil | 0PokeEXPow-0Banette (4/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|4|reverseholofoil|83721 | 33.5
Baltoy (44/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | 0PokeEXPow-2Baltoy (44/108) (Stamped) [EX: Power Keepers] | refused: unknown variant -> PK|44|reverseholofoil|83715 | 26
Numel (57/106) (Stamped) [EX: Emerald] | Lightly Played Reverse Holofoil | 0PokeEXEmer-1Numel (57/106) (Stamped) [EX: Emerald] | refused: unknown variant -> EM|57|reverseholofoil|87810 | 72.9
Meditite (55/106) (Stamped) [EX: Emerald] | Lightly Played Reverse Holofoil | 0PokeEXEmer-1Meditite (55/106) (Stamped) [EX: Emerald] | refused: unknown variant -> EM|55|reverseholofoil|87281 | 35.8
Feebas (50/106) (Stamped) [EX: Emerald] | Damaged Reverse Holofoil | 0PokeEXEmer-4Feebas (50/106) (Stamped) [EX: Emerald] | refused: unknown variant -> EM|50|reverseholofoil|85403 | 46.9
Chimecho (12/106) (Stamped) [EX: Emerald] | Moderately Played Reverse Holofoil | 0PokeEXEmer-2Chimecho (12/106) (Stamped) [EX: Emerald] | refused: unknown variant -> EM|12|reverseholofoil|84294 | 56.7
Battle Frontier (75/106) (Stamped) [EX: Emerald] | Heavily Played Reverse Holofoil | 0PokeEXEmer-3Battle Frontier (75/106) (Stamped) [EX: Emerald] | refused: unknown variant -> EM|75|reverseholofoil|83740 | 38.1
Zubat (83/107) (Stamped) [EX: Deoxys] | Heavily Played Reverse Holofoil | 0PokeEXDeo-3Zubat (83/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|83|reverseholofoil|90772 | 55.8
Taillow (80/107) (Stamped) [EX: Deoxys] | Lightly Played Reverse Holofoil | 0PokeEXDeo-1Taillow (80/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|80|reverseholofoil|89732 | 35.4
Slakoth (73/107) (Stamped) [EX: Deoxys] | Moderately Played Reverse Holofoil | 0PokeEXDeo-2Slakoth (73/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|73|reverseholofoil|89296 | 43.6
Silcoon (46/107) (Stamped) [EX: Deoxys] | Lightly Played Reverse Holofoil | 0PokeEXDeo-1Silcoon (46/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|46|reverseholofoil|89211 | 25.9
Masquerain (39/107) (Stamped) [EX: Deoxys] | Lightly Played Reverse Holofoil | 0PokeEXDeo-1Masquerain (39/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|39|reverseholofoil|87246 | 55.6
Lombre (34/107) (Stamped) [EX: Deoxys] | Heavily Played Reverse Holofoil | 0PokeEXDeo-3Lombre (34/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|34|reverseholofoil|86817 | 29.8
Golbat (31/107) (Stamped) [EX: Deoxys] | Moderately Played Reverse Holofoil | 0PokeEXDeo-2Golbat (31/107) (Stamped) [EX: Deoxys] | refused: unknown variant -> DX|31|reverseholofoil|85794 | 65.4
Psychic Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Lightly Played Reverse Holofoil | 0PokeSUNTeam-F6Psychic Energy (2019 Unnumbered) [Sun & Moon: Team Up] | refused: no number in the title of "Psychic Energy" -> SM9|reverseholofoil|184432 | 1.8
Grass Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Near Mint Reverse Holofoil | 0PokeSUNTeam-F5Grass Energy (2019 Unnumbered) [Sun & Moon: Team Up] | refused: no number in the title of "Grass Energy" -> SM9|reverseholofoil|184429 | 1.2
Psychic Energy (2011 Unnumbered) [League & Championship Cards] | Near Mint Holofoil | NONUMBER-PSYCHIC-2011-EN-HF-1 | refused: no number in the title of "Psychic Energy" -> PR-1539|holofoil|149398 | 1.4
Psychic Energy (2011 Unnumbered) [League & Championship Cards] | Lightly Played Holofoil | NONUMBER-PSYCHIC-2011-EN-HF-2 | refused: no number in the title of "Psychic Energy" -> PR-1539|holofoil|149398 | 1.3
Water Energy (2011 Unnumbered) [League & Championship Cards] | Near Mint | NONUMBER-WATER-2011-EN-NH-1 | refused: no number in the title of "Water Energy" -> PR-1539|nonfoil|149397 | 0.3
Water Energy (2011 Unnumbered) [League & Championship Cards] | Lightly Played | NONUMBER-WATER-2011-EN-NH-2 | refused: no number in the title of "Water Energy" -> PR-1539|nonfoil|149397 | 0.3
Lightning Energy (2011 Unnumbered) [League & Championship Cards] | Near Mint | NONUMBER-LIGHTNING-2011-EN-NH-1 | refused: no number in the title of "Lightning Energy" -> PR-1539|nonfoil|149394 | 0.25
Lightning Energy (2011 Unnumbered) [League & Championship Cards] | Lightly Played | NONUMBER-LIGHTNING-2011-EN-NH-2 | refused: no number in the title of "Lightning Energy" -> PR-1539|nonfoil|149394 | 0.24
Grass Energy (2011 Unnumbered) [League & Championship Cards] | Moderately Played Holofoil | NONUMBER-GRASS-2011-EN-HF-3 | refused: no number in the title of "Grass Energy" -> PR-1539|holofoil|149393 | 0.9
Grass Energy (2011 Unnumbered) [League & Championship Cards] | Heavily Played Holofoil | NONUMBER-GRASS-2011-EN-HF-4 | refused: no number in the title of "Grass Energy" -> PR-1539|holofoil|149393 | 0.6
Lightning Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Damaged | NONUMBER-LIGHTNING-2007-EN-NH-5 | refused: no number in the title of "Lightning Energy" -> PR-1539|nonfoil|dpstylenonholo|145610 | 0.5
Darkness Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played | NONUMBER-DARKNESS-2013-EN-NH-3 | refused: no number in the title of "Darkness Energy" -> PR-1840|nonfoil|135029 | 0.43
Metal Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Holofoil | NONUMBER-METAL-2013-EN-HF-3 | refused: no number in the title of "Metal Energy" -> PR-1840|holofoil|135028 | 5.8
Grass Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Heavily Played Holofoil | NONUMBER-GRASS-2013-EN-HF-4 | refused: no number in the title of "Grass Energy" -> PR-1840|holofoil|135027 | 2.7
Grass Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Damaged Holofoil | NONUMBER-GRASS-2013-EN-HF-5 | refused: no number in the title of "Grass Energy" -> PR-1840|holofoil|135027 | 2.3
Grass Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played | NONUMBER-GRASS-2013-EN-NH-3 | refused: no number in the title of "Grass Energy" -> PR-1840|nonfoil|135027 | 0.43
Water Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Near Mint Holofoil | NONUMBER-WATER-2013-EN-HF-1 | refused: no number in the title of "Water Energy" -> PR-1840|holofoil|127167 | 0.5
Water Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Lightly Played Holofoil | NONUMBER-WATER-2013-EN-HF-2 | refused: no number in the title of "Water Energy" -> PR-1840|holofoil|127167 | 0.5
Water Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Holofoil | NONUMBER-WATER-2013-EN-HF-3 | refused: no number in the title of "Water Energy" -> PR-1840|holofoil|127167 | 0.4
Fighting Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Lightly Played Holofoil | NONUMBER-FIGHTING-2013-EN-HF-2 | refused: no number in the title of "Fighting Energy" -> PR-1840|holofoil|126305 | 4.9
Lightning Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Lightly Played Holofoil | NONUMBER-LIGHTNING-2013-EN-HF-2 | refused: no number in the title of "Lightning Energy" -> PR-1840|holofoil|126304 | 0.5
Lightning Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Holofoil | NONUMBER-LIGHTNING-2013-EN-HF-3 | refused: no number in the title of "Lightning Energy" -> PR-1840|holofoil|126304 | 0.5
Lightning Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played | NONUMBER-LIGHTNING-2013-EN-NH-3 | refused: no number in the title of "Lightning Energy" -> PR-1840|nonfoil|126304 | 0.4
Psychic Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Lightly Played Holofoil | NONUMBER-PSYCHIC-2013-EN-HF-2 | refused: no number in the title of "Psychic Energy" -> PR-1840|holofoil|126303 | 0.8
Psychic Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Holofoil | NONUMBER-PSYCHIC-2013-EN-HF-3 | refused: no number in the title of "Psychic Energy" -> PR-1840|holofoil|126303 | 0.7
Psychic Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Heavily Played Holofoil | NONUMBER-PSYCHIC-2013-EN-HF-4 | refused: no number in the title of "Psychic Energy" -> PR-1840|holofoil|126303 | 0.5
Psychic Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played | NONUMBER-PSYCHIC-2013-EN-NH-3 | refused: no number in the title of "Psychic Energy" -> PR-1840|nonfoil|126303 | 0.4
Fire Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played | NONUMBER-FIRE-2013-EN-NH-3 | refused: no number in the title of "Fire Energy" -> PR-1840|nonfoil|126302 | 0.3
Psychic Energy [Sun & Moon: Base Set] | Heavily Played Reverse Holofoil | 0PokeSUNBase-F8Psychic Energy [Sun & Moon: Base Set] | refused: no number in the title of "Psychic Energy" -> SM01|reverseholofoil|127388 | 1.1
Metal Energy [Sun & Moon: Base Set] | Near Mint | 0PokeSUNBase-0Metal Energy [Sun & Moon: Base Set] | refused: no number in the title of "Metal Energy" -> SM01|nonfoil|127387 | 0.4
Lightning Energy [Sun & Moon: Base Set] | Near Mint | 0PokeSUNBase-0Lightning Energy [Sun & Moon: Base Set] | refused: no number in the title of "Lightning Energy" -> SM01|nonfoil|127386 | 0.4
Lightning Energy [Sun & Moon: Base Set] | Lightly Played | 0PokeSUNBase-1Lightning Energy [Sun & Moon: Base Set] | refused: no number in the title of "Lightning Energy" -> SM01|nonfoil|127386 | 0.3
Fighting Energy [Sun & Moon: Base Set] | Lightly Played | 0PokeSUNBase-1Fighting Energy [Sun & Moon: Base Set] | refused: no number in the title of "Fighting Energy" -> SM01|nonfoil|127385 | 0.3
Riolu (6/61) [Diamond & Pearl: Trainer Kit - Lucario] | Lightly Played | 0PokeTKHS-1Riolu (6/61) [Diamond & Pearl: Trainer Kit - Lucario] | refused: unknown variant -> PR-1541|6|nonfoil|88753 | 1.4
Riolu (6/61) [Diamond & Pearl: Trainer Kit - Lucario] | Damaged | 0PokeTKHS-4Riolu (6/61) [Diamond & Pearl: Trainer Kit - Lucario] | refused: unknown variant -> PR-1541|6|nonfoil|88753 | 0.7
Psychic Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Damaged | NONUMBER-PSYCHIC-2007-EN-NH-5 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|dpstylenonholo|131070 | 0.4
Grass Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Heavily Played | NONUMBER-GRASS-2007-EN-NH-4 | refused: no number in the title of "Grass Energy" -> PR-1539|nonfoil|dpstylenonholo|131069 | 0.2
Grass Energy (2007 Unnumbered D P Style) [League & Championship Cards] | Damaged | NONUMBER-GRASS-2007-EN-NH-5 | refused: no number in the title of "Grass Energy" -> PR-1539|nonfoil|dpstylenonholo|131069 | 0.2
Psychic Energy (2007 2008 League Promo) [League & Championship Cards] | Damaged Holofoil | 0PokeUNIQAlt-4Psychic Energy (2007 2008 League Promo) [League & Championship Cards] | refused: no number in the title of "Psychic Energy" -> PR-1539|holofoil|20072008+leaguepromo+organizedplay|108626 | 6.1
Water Energy (2007 2008 League Promo) [League & Championship Cards] | Moderately Played Holofoil | 0PokeUNIQAlt-2Water Energy (2007 2008 League Promo) [League & Championship Cards] | refused: no number in the title of "Water Energy" -> PR-1539|holofoil|20072008+leaguepromo+organizedplay|108625 | 6
Basic Water Energy [Scarlet & Violet: Shrouded Fable] | Near Mint Reverse Holofoil | 0PokeSCVShro-F5Basic Water Energy [Scarlet & Violet: Shrouded Fable] | refused: no number in the title of "Basic Water Energy" -> SFA|3|reverseholofoil|563014 | 0.7
Misty's Staryu (046/180) [Scarlet & Violet: Destined Rivals] | Near Mint | 0PokeSCVDest-0Misty's Staryu (046/180) [Scarlet & Violet: Destined Rivals] | refused: unknown variant -> DRI|046|nonfoil|630813 | 0.3
Alakazam (003) [Mega Evolutions: Black Star Promos] | Lightly Played | 0PokeUNIQ1MEBSP-1Alakazam (003) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Alakazam|MEP|003|holofoil in "Normal" -> MEP|003|holofoil|654597 | 37.7
Alakazam (003) [Mega Evolutions: Black Star Promos] | Moderately Played | 0PokeUNIQ1MEBSP-2Alakazam (003) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Alakazam|MEP|003|holofoil in "Normal" -> MEP|003|holofoil|654597 | 34.6
Inteleon (002) [Mega Evolutions: Black Star Promos] | Near Mint | 0PokeUNIQ1MEBSP-0Inteleon (002) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Inteleon|MEP|002|holofoil in "Normal" -> MEP|002|holofoil|654596 | 19.2
Meganium (001) [Mega Evolutions: Black Star Promos] | Lightly Played | 0PokeUNIQ1MEBSP-1Meganium (001) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Meganium|MEP|001|holofoil in "Normal" -> MEP|001|holofoil|654594 | 44
Mewtwo V-Union (Set of 4) [Sword & Shield: Black Star Promos] | Near Mint Holofoil | 0PokeUNIQ1SWBSP-0Mewtwo V-Union (Set of 4) [Sword & Shield: Black Star Promos] | refused: no number in the title of "Mewtwo V-Union" -> SWSD|holofoil|248895 | 85
Greninja V-Union (Set of 4) [Sword & Shield: Black Star Promos] | Lightly Played Holofoil | 0PokeUNIQ1SWBSP-1Greninja V-Union (Set of 4) [Sword & Shield: Black Star Promos] | refused: no number in the title of "Greninja V-Union" -> SWSD|holofoil|248896 | 44
Barbaracle (065) [Mega Evolutions: Black Star Promos] | Lightly Played | 0PokeUNIQ1MEBSP-1Barbaracle (065) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Barbaracle|MEP|065|holofoil in "Norma -> MEP|065|holofoil|685495 | 16.7
Serperior (064) [Mega Evolutions: Black Star Promos] | Near Mint | 0PokeUNIQ1MEBSP-0Serperior (064) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Serperior|MEP|064|holofoil in "Normal -> MEP|064|holofoil|685494 | 14.5
Doublade (067) [Mega Evolutions: Black Star Promos] | Near Mint | 0PokeUNIQ1MEBSP-0Doublade (067) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Doublade|MEP|067|holofoil in "Normal" -> MEP|067|holofoil|685497 | 9
Doublade (067) [Mega Evolutions: Black Star Promos] | Lightly Played | 0PokeUNIQ1MEBSP-1Doublade (067) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Doublade|MEP|067|holofoil in "Normal" -> MEP|067|holofoil|685497 | 8
Doublade (067) [Mega Evolutions: Black Star Promos] | Heavily Played | 0PokeUNIQ1MEBSP-3Doublade (067) [Mega Evolutions: Black Star Promos] | refused: several printings fit: Doublade|MEP|067|holofoil in "Normal" -> MEP|067|holofoil|685497 | 5
```

gamezilla

```
Rainbow Energy (WotC League Promo) [League & Championship Cards] | NM Saint John Holofoil | WOTC-LEAGUE-RAINBOW-EN-HF-3 | refused: no number in the title of "Rainbow Energy" -> PR-1539|holofoil|wotcleaguepromo+organizedplay|125567 | 39.7
Grass Energy [Sun & Moon: Base Set] | LP+ Fredericton | SM1-GRASS-EN-NH-4 | refused: no number in the title of "Grass Energy" -> SM01|nonfoil|127381 | 0.4
Fire Energy [Sun & Moon: Base Set] | LP+ Fredericton | SM1-FIRE-EN-NH-4 | refused: no number in the title of "Fire Energy" -> SM01|nonfoil|127382 | 0.4
Fighting Energy [Sun & Moon: Base Set] | LP+ Fredericton | SM1-FIGHT-EN-NH-4 | refused: no number in the title of "Fighting Energy" -> SM01|nonfoil|127385 | 0.4
Fire Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | LP Saint John Holofoil | NONUMBER-FIRE-2013-EN-HF-5 | refused: no number in the title of "Fire Energy" -> PR-1840|holofoil|126302 | 0.5
Lightning Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | LP Saint John Holofoil | NONUMBER-LIGHTNING-2013-EN-HF-5 | refused: no number in the title of "Lightning Energy" -> PR-1840|holofoil|126304 | 0.5
Water Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | LP Saint John Holofoil | NONUMBER-WATER-2013-EN-HF-5 | refused: no number in the title of "Water Energy" -> PR-1840|holofoil|127167 | 0.4
Darkness Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | LP Saint John Holofoil | NONUMBER-DARKNESS-2013-EN-HF-5 | refused: no number in the title of "Darkness Energy" -> PR-1840|holofoil|135029 | 3.59
Fighting Energy (2019 Unnumbered) [Sun & Moon: Team Up] | LP+ Fredericton | SM9-FIGHT-EN-NH-4 | refused: no number in the title of "Fighting Energy" -> SM9|nonfoil|184428 | 0.4
Grass Energy (2019 Unnumbered) [Sun & Moon: Team Up] | LP+ Fredericton | SM9-GRASS-EN-NH-4 | refused: no number in the title of "Grass Energy" -> SM9|nonfoil|184429 | 0.4
Fighting Energy (2005 Unnumbered) [League & Championship Cards] | LP Saint John | NONUMBER-FIGHTING-2005-EN-NH-5 | refused: no number in the title of "Fighting Energy" -> PR-1539|nonfoil|178490 | 3.59
Grass Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-GRASS-EN-NH-4 | refused: no number in the title of "Grass Energy" -> SSH|nonfoil|208034 | 0.4
Fighting Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-FIGHT-EN-NH-4 | refused: no number in the title of "Fighting Energy" -> SSH|nonfoil|208032 | 0.4
Fire Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-FIRE-EN-NH-4 | refused: no number in the title of "Fire Energy" -> SSH|nonfoil|208033 | 0.4
Lightning Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-LIGHT-EN-NH-4 | refused: no number in the title of "Lightning Energy" -> SSH|nonfoil|208035 | 0.4
Darkness Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-DARK-EN-NH-4 | refused: no number in the title of "Darkness Energy" -> SSH|nonfoil|208031 | 0.4
Psychic Energy [Sword & Shield: Base Set] | LP+ Fredericton | SWSH1-PSYCH-EN-NH-4 | refused: no number in the title of "Psychic Energy" -> SSH|nonfoil|208037 | 0.4
Psychic Energy (2005 Unnumbered) [League & Championship Cards] | LP Saint John | NONUMBER-PSYCHIC-2005-EN-NH-5 | refused: no number in the title of "Psychic Energy" -> PR-1539|nonfoil|220258 | 0.4
Feebas (49/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | LP+ Fredericton Reverse Holofoil | EX15-49/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|49|reverseholofoil|deltaspecies|85407 | 55.7
Baltoy (59/110) (Stamped) [EX: Holon Phantoms] | LP+ Fredericton Reverse Holofoil | EX13-59/110-STAMP-EN-RH-4 | refused: unknown variant -> HP|59|reverseholofoil|83714 | 29.2
Spheal (65/92) (Stamped) [EX: Legend Maker] | LP Saint John Reverse Holofoil | EX12-65/92-STAMP-EN-RH-5 | refused: unknown variant -> LM|65|reverseholofoil|89446 | 50
Grass Energy [Sword & Shield: Brilliant Stars] | LP+ Fredericton | SWSH9-GRASS-EN-NH-4 | refused: no number in the title of "Grass Energy" -> BRS|nonfoil|264247 | 0.4
Fighting Energy [Sword & Shield: Brilliant Stars] | LP+ Fredericton | SWSH9-FIGHT-EN-NH-4 | refused: no number in the title of "Fighting Energy" -> BRS|nonfoil|264252 | 0.4
Fire Energy [Sword & Shield: Brilliant Stars] | LP+ Fredericton | SWSH9-FIRE-EN-NH-4 | refused: no number in the title of "Fire Energy" -> BRS|nonfoil|264248 | 0.4
Psychic Energy [Sword & Shield: Brilliant Stars] | LP+ Fredericton | SWSH9-PSYCH-EN-NH-4 | refused: no number in the title of "Psychic Energy" -> BRS|nonfoil|264251 | 0.4
Electrike (47/106) (Stamped) [EX: Emerald] | LP+ Fredericton Reverse Holofoil | EX9-47/106-STAMPED-EN-RH-4 | refused: unknown variant -> EM|47|reverseholofoil|85134 | 56.2
Rocket's Poke Ball (89/109) (Stamped) [EX: Team Rocket Returns] | LP+ Fredericton Reverse Holofoil | EX7-89/109-STAMPED-EN-RH-4 | refused: unknown variant -> RR-1428|89|reverseholofoil|88784 | 50.7
Drops in the Ocean [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-021/034-CLB-EN-HF-1 | refused: no number in the title of "Drops in the Ocean" -> CL-23323|021|holofoil|528026 | 0.4
Drops in the Ocean [Trading Card Game Classic] | NM Saint John Holofoil | CL-021/034-CLB-EN-HF-3 | refused: no number in the title of "Drops in the Ocean" -> CL-23323|021|holofoil|528026 | 0.4
Mr. Mime [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-013/034-CLB-EN-HF-1 | refused: no number in the title of "Mr. Mime" -> CL-23323|013|holofoil|528184 | 2.6
Suicune ex [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-010/034-CLB-EN-HF-1 | refused: no number in the title of "Suicune ex" -> CL-23323|010|holofoil|527998 | 1.4
Ho-oh ex [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-007/034-CLC-EN-HF-1 | refused: no number in the title of "Ho-oh ex" -> CL-23323|007|holofoil|527942 | 1.2
Scorching Charcoal [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-026/034-CLC-EN-HF-1 | refused: no number in the title of "Scorching Charcoal" -> CL-23323|026|holofoil|527972 | 0.4
Scorching Charcoal [Trading Card Game Classic] | NM Saint John Holofoil | CL-026/034-CLC-EN-HF-3 | refused: no number in the title of "Scorching Charcoal" -> CL-23323|026|holofoil|527972 | 0.4
Sun Seed [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-026/034-CLV-EN-HF-1 | refused: no number in the title of "Sun Seed" -> CL-23323|027|holofoil|527918 | 0.4
Sun Seed [Trading Card Game Classic] | NM Saint John Holofoil | CL-026/034-CLV-EN-HF-3 | refused: no number in the title of "Sun Seed" -> CL-23323|027|holofoil|527918 | 0.4
Lugia ex [Trading Card Game Classic] | LP+ Moncton Holofoil | CL-017/034-CLV-EN-HF-1 | refused: no number in the title of "Lugia ex" -> CL-23323|017|holofoil|527905 | 2.3
Cyclizar (096) [Scarlet & Violet: Black Star Promos] | LP+ Fredericton | SVP-96-EN-NH-4 | refused: several printings fit: Cyclizar|SVP|096|holofoil in "Normal" -> SVP|096|holofoil|544214 | 3.99
Basic Fire Energy - 002 [Mega Evolution Energies] | LP+ Fredericton | MEE-2-EN-NH-4 | refused: several printings fit: Basic Fire Energy|MEE|002|holofoil in -> MEE|2|nonfoil|656264 | 0.4
```

hairyt

```
Tinkatink (025) [Scarlet & Violet: Black Star Promos] | Near Mint | SVP-025-EN-NH-1 | refused: several printings fit: Tinkatink|SVP|025|holofoil in "Normal -> SVP|025|holofoil|cosmosholo|499996 | 0.7
Water Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Lightly Played Reverse Holofoil | SM9-WATER-EN-RH-2 | refused: no number in the title of "Water Energy" -> SM9|reverseholofoil|184424 | 0.9
Grass Energy [Sun & Moon: Base Set] | Near Mint | SM1-GRASS-EN-NH-1 | refused: no number in the title of "Grass Energy" -> SM01|nonfoil|127381 | 0.3
Fire Energy [Sun & Moon: Base Set] | Near Mint | SM1-FIRE-EN-NH-1 | refused: no number in the title of "Fire Energy" -> SM01|nonfoil|127382 | 0.3
Darkness Energy [Sun & Moon: Base Set] | Near Mint | SM1-DARK-EN-NH-1 | refused: no number in the title of "Darkness Energy" -> SM01|nonfoil|127383 | 0.3
Fighting Energy [Sun & Moon: Base Set] | Near Mint | SM1-FIGHT-EN-NH-1 | refused: no number in the title of "Fighting Energy" -> SM01|nonfoil|127385 | 0.3
Lightning Energy [Sun & Moon: Base Set] | Near Mint | SM1-LIGHT-EN-NH-1 | refused: no number in the title of "Lightning Energy" -> SM01|nonfoil|127386 | 0.3
Metal Energy [Sun & Moon: Base Set] | Near Mint | SM1-METAL-EN-NH-1 | refused: no number in the title of "Metal Energy" -> SM01|nonfoil|127387 | 0.3
Water Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Moderately Played Holofoil | NONUMBER-WATER-2013-EN-HF-3 | refused: no number in the title of "Water Energy" -> PR-1840|holofoil|127167 | 0.4
Grass Energy (Unnumbered 2013) (Theme Deck Exclusive) [Unnumbered Energies] | Near Mint | NONUMBER-GRASS-2013-EN-NH-1 | refused: no number in the title of "Grass Energy" -> PR-1840|nonfoil|135027 | 0.5
Grass Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Lightly Played Reverse Holofoil | SM9-GRASS-EN-RH-2 | refused: no number in the title of "Grass Energy" -> SM9|reverseholofoil|184429 | 0.9
Lightning Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Near Mint Reverse Holofoil | SM9-LIGHT-EN-RH-1 | refused: no number in the title of "Lightning Energy" -> SM9|reverseholofoil|184430 | 1.1
Lightning Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Moderately Played Reverse Holofoil | SM9-LIGHT-EN-RH-3 | refused: no number in the title of "Lightning Energy" -> SM9|reverseholofoil|184430 | 0.9
Psychic Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Near Mint Reverse Holofoil | SM9-PSYCH-EN-RH-1 | refused: no number in the title of "Psychic Energy" -> SM9|reverseholofoil|184432 | 1.5
Fighting Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Lightly Played Reverse Holofoil | SM9-FIGHT-EN-RH-2 | refused: no number in the title of "Fighting Energy" -> SM9|reverseholofoil|184428 | 0.7
Fighting Energy (2019 Unnumbered) [Sun & Moon: Team Up] | Moderately Played Reverse Holofoil | SM9-FIGHT-EN-RH-3 | refused: no number in the title of "Fighting Energy" -> SM9|reverseholofoil|184428 | 0.6
Darkness Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-DARK-EN-NH-1 | refused: no number in the title of "Darkness Energy" -> SSH|nonfoil|208031 | 0.3
Fire Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-FIRE-EN-NH-1 | refused: no number in the title of "Fire Energy" -> SSH|nonfoil|208033 | 0.3
Fighting Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-FIGHT-EN-NH-1 | refused: no number in the title of "Fighting Energy" -> SSH|nonfoil|208032 | 0.25
Fighting Energy [Sword & Shield: Base Set] | Near Mint Reverse Holofoil | SWSH1-FIGHT-EN-RH-1 | refused: no number in the title of "Fighting Energy" -> SSH|reverseholofoil|208032 | 1
Fighting Energy [Sword & Shield: Base Set] | Lightly Played Reverse Holofoil | SWSH1-FIGHT-EN-RH-2 | refused: no number in the title of "Fighting Energy" -> SSH|reverseholofoil|208032 | 0.9
Grass Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-GRASS-EN-NH-1 | refused: no number in the title of "Grass Energy" -> SSH|nonfoil|208034 | 0.3
Lightning Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-LIGHT-EN-NH-1 | refused: no number in the title of "Lightning Energy" -> SSH|nonfoil|208035 | 0.25
Metal Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-METAL-EN-NH-1 | refused: no number in the title of "Metal Energy" -> SSH|nonfoil|208036 | 0.25
Metal Energy [Sword & Shield: Base Set] | Lightly Played Reverse Holofoil | SWSH1-METAL-EN-RH-2 | refused: no number in the title of "Metal Energy" -> SSH|reverseholofoil|208036 | 0.6
Psychic Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-PSYCH-EN-NH-1 | refused: no number in the title of "Psychic Energy" -> SSH|nonfoil|208037 | 0.3
Water Energy [Sword & Shield: Base Set] | Near Mint | SWSH1-WATER-EN-NH-1 | refused: no number in the title of "Water Energy" -> SSH|nonfoil|208038 | 0.25
Water Energy [Sword & Shield: Base Set] | Near Mint Reverse Holofoil | SWSH1-WATER-EN-RH-1 | refused: no number in the title of "Water Energy" -> SSH|reverseholofoil|208038 | 0.8
Psychic Energy (Mewtwo Deck) [Battle Academy 2020] | Near Mint | BAC20-MEWTWO-EN-NH-1 | refused: no number in the title of "Psychic Energy" -> BTA|nonfoil|stamped|219192 | 0.5
Charmander (49/100) (Delta Species) (Stamped) [EX: Crystal Guardians] | Damaged Reverse Holofoil | EX14-49/100-STAMP-EN-RH-5 | refused: unknown variant -> CG|49|reverseholofoil|deltaspecies|84220 | 55
Crystal Beach (75/100) (Stamped) [EX: Crystal Guardians] | Damaged Reverse Holofoil | EX14-75/100-STAMP-EN-RH-5 | refused: unknown variant -> CG|75|reverseholofoil|84516 | 6.2
Fearow (18/100) (Delta Species) (Stamped) [EX: Crystal Guardians] | Heavily Played Reverse Holofoil | EX14-18/100-STAMP-EN-RH-4 | refused: unknown variant -> CG|18|reverseholofoil|deltaspecies|85400 | 20
Spearow (61/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | EX14-61/100-STAMP-EN-RH-3 | refused: unknown variant -> CG|61|reverseholofoil|89440 | 15
Numel (59/100) (Stamped) [EX: Crystal Guardians] | Moderately Played Reverse Holofoil | EX14-59/100-STAMP-EN-RH-3 | refused: unknown variant -> CG|59|reverseholofoil|87813 | 15
Bayleef (26/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | EX15-26/101-STAMP-EN-RH-3 | refused: unknown variant -> DF|26|reverseholofoil|deltaspecies|83750 | 30
Bagon (43/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | EX15-43/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|43|reverseholofoil|deltaspecies|83705 | 15
Feraligatr (2/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | EX15-2/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|2|reverseholofoil|deltaspecies|85423 | 80
Ponyta (78/113) (Stamped) [EX: Delta Species] | Lightly Played Reverse Holofoil | EX11-78/113-STAMP-EN-RH-2 | refused: unknown variant -> DS|78|reverseholofoil|88286 | 60
Chikorita (44/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Damaged Reverse Holofoil | EX15-44/101-STAMP-EN-RH-5 | refused: unknown variant -> DF|44|reverseholofoil|deltaspecies|84281 | 30
Swellow (32/113) (Stamped) [EX: Delta Species] | Damaged Reverse Holofoil | EX11-32/113-STAMP-EN-RH-5 | refused: unknown variant -> DS|32|reverseholofoil|89693 | 10.6
Dratini (66/113) (Delta Species) (Stamped) [EX: Delta Species] | Heavily Played Reverse Holofoil | EX11-66/113-STAMP-EN-RH-4 | refused: unknown variant -> DS|66|reverseholofoil|deltaspecies|84941 | 40
Seel (62/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | EX15-62/101-STAMP-EN-RH-3 | refused: unknown variant -> DF|62|reverseholofoil|deltaspecies|89055 | 19.8
Vibrava (24/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | EX15-24/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|24|reverseholofoil|deltaspecies|90341 | 20
Vulpix (70/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | EX15-70/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|70|reverseholofoil|deltaspecies|90449 | 25
Natu (55/101) (Delta Species) (Stamped) [EX: Dragon Frontiers] | Moderately Played Reverse Holofoil | EX15-55/101-STAMP-EN-RH-3 | refused: unknown variant -> DF|55|reverseholofoil|deltaspecies|87689 | 15
Holon Mentor (75/101) (Stamped) [EX: Dragon Frontiers] | Heavily Played Reverse Holofoil | EX15-75/101-STAMP-EN-RH-4 | refused: unknown variant -> DF|75|reverseholofoil|86148 | 17.9
Metal Energy (95/110) (Stamped) [EX: Holon Phantoms] | Heavily Played Reverse Holofoil | EX13-95/110-STAMP-EN-RH-4 | refused: unknown variant -> HP|95|reverseholofoil|87360 | 6
Registeel (29/110) (Stamped) [EX: Holon Phantoms] | Moderately Played Reverse Holofoil | EX13-29/110-STAMP-EN-RH-3 | refused: unknown variant -> HP|29|reverseholofoil|88676 | 30
Lairon (38/92) (Stamped) [EX: Legend Maker] | Heavily Played Reverse Holofoil | EX12-38/92-STAMP-EN-RH-4 | refused: unknown variant -> LM|38|reverseholofoil|86576 | 20
Machamp (9/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | EX12-9/92-STAMP-EN-RH-3 | refused: unknown variant -> LM|9|reverseholofoil|86963 | 50
Magnemite (59/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | EX12-59/92-STAMP-EN-RH-3 | refused: unknown variant -> LM|59|reverseholofoil|87079 | 20
Magneton (22/92) (Stamped) [EX: Legend Maker] | Moderately Played Reverse Holofoil | EX12-22/92-STAMP-EN-RH-3 | refused: unknown variant -> LM|22|reverseholofoil|87105 | 35
Magneton (22/92) (Stamped) [EX: Legend Maker] | Heavily Played Reverse Holofoil | EX12-22/92-STAMP-EN-RH-4 | refused: unknown variant -> LM|22|reverseholofoil|87105 | 15
Darkness Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-DARK-EN-NH-1 | refused: no number in the title of "Darkness Energy" -> BRS|nonfoil|264253 | 0.25
Fighting Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-FIGHT-EN-NH-1 | refused: no number in the title of "Fighting Energy" -> BRS|nonfoil|264252 | 0.25
Fire Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-FIRE-EN-NH-1 | refused: no number in the title of "Fire Energy" -> BRS|nonfoil|264248 | 0.25
Grass Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-GRASS-EN-NH-1 | refused: no number in the title of "Grass Energy" -> BRS|nonfoil|264247 | 0.25
Grass Energy [Sword & Shield: Brilliant Stars] | Lightly Played Reverse Holofoil | SWSH9-GRASS-EN-RH-2 | refused: no number in the title of "Grass Energy" -> BRS|reverseholofoil|264247 | 0.5
Lightning Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-LIGHT-EN-NH-1 | refused: no number in the title of "Lightning Energy" -> BRS|nonfoil|264250 | 0.25
Metal Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-METAL-EN-NH-1 | refused: no number in the title of "Metal Energy" -> BRS|nonfoil|264254 | 0.25
Psychic Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-PSYCH-EN-NH-1 | refused: no number in the title of "Psychic Energy" -> BRS|nonfoil|264251 | 0.25
Water Energy [Sword & Shield: Brilliant Stars] | Near Mint | SWSH9-WATER-EN-NH-1 | refused: no number in the title of "Water Energy" -> BRS|nonfoil|264249 | 0.25
Hoothoot (59/115) (Stamped) [EX: Unseen Forces] | Damaged Reverse Holofoil | EX10-59/115-STAMP-EN-RH-5 | refused: unknown variant -> UF|59|reverseholofoil|86171 | 11
Sunkern (76/115) (Stamped) [EX: Unseen Forces] | Lightly Played Reverse Holofoil | EX10-76/115-STAMP-EN-RH-2 | refused: unknown variant -> UF|76|reverseholofoil|89620 | 30
Goldeen (61/107) (Stamped) [EX: Deoxys] | Moderately Played Reverse Holofoil | EX8-61/107-STAMPED-EN-RH-3 | refused: unknown variant -> DX|61|reverseholofoil|85806 | 25
Beldum (55/107) (Stamped) [EX: Deoxys] | Heavily Played Reverse Holofoil | EX8-55/107-STAMPED-EN-RH-4 | refused: unknown variant -> DX|55|reverseholofoil|83785 | 10
Corphish (57/107) (Stamped) [EX: Deoxys] | Heavily Played Reverse Holofoil | EX8-57/107-STAMPED-EN-RH-4 | refused: unknown variant -> DX|57|reverseholofoil|84432 | 10
Wynaut (70/108) (Stamped) [EX: Power Keepers] | Heavily Played Reverse Holofoil | EX16-70/108-STAMPED-EN-RH-4 | refused: unknown variant -> PK|70|reverseholofoil|90656 | 19.9
Raichu (12/108) (Stamped) [EX: Power Keepers] | Moderately Played Reverse Holofoil | EX16-12/108-STAMPED-EN-RH-3 | refused: unknown variant -> PK|12|reverseholofoil|88509 | 65
Chimecho (12/106) (Stamped) [EX: Emerald] | Damaged Reverse Holofoil | EX9-12/106-STAMPED-EN-RH-5 | refused: unknown variant -> EM|12|reverseholofoil|84294 | 13.2
Oddish (64/115) (Stamped) [EX: Unseen Forces] | Lightly Played Reverse Holofoil | EX10-64/115-STAMPED-EN-RH-2 | refused: unknown variant -> UF|64|reverseholofoil|87842 | 40
Koffing (61/109) (Stamped) [EX: Team Rocket Returns] | Heavily Played Reverse Holofoil | EX7-61/109-STAMPED-EN-RH-4 | refused: unknown variant -> RR-1428|61|reverseholofoil|86493 | 20
Basic Water Energy [Trading Card Game Classic] | Near Mint Holofoil | CL-033/034-CLB-EN-HF-1 | refused: no number in the title of "Basic Water Energy" -> CL-23323|033|holofoil|528201 | 1.1
Scorching Charcoal [Trading Card Game Classic] | Near Mint Holofoil | CL-026/034-CLC-EN-HF-1 | refused: no number in the title of "Scorching Charcoal" -> CL-23323|026|holofoil|527972 | 0.4
Basic Fire Energy [Trading Card Game Classic] | Near Mint Holofoil | CL-033/034-CLC-EN-HF-1 | refused: no number in the title of "Basic Fire Energy" -> CL-23323|033|holofoil|527983 | 1.5
Basic Lightning Energy [Trading Card Game Classic] | Near Mint Holofoil | CL-034/034-CLC-EN-HF-1 | refused: no number in the title of "Basic Lightning Energy" -> CL-23323|034|holofoil|527984 | 1.3
Drops in the Ocean [Trading Card Game Classic] | Near Mint Holofoil | CL-021/034-CLB-EN-HF-1 | refused: no number in the title of "Drops in the Ocean" -> CL-23323|021|holofoil|528026 | 0.4
Ho-oh ex [Trading Card Game Classic] | Near Mint Holofoil | CL-007/034-CLC-EN-HF-1 | refused: no number in the title of "Ho-oh ex" -> CL-23323|007|holofoil|527942 | 1.2
Zapdos [Trading Card Game Classic] | Near Mint Holofoil | CL-012/034-CLC-EN-HF-1 | refused: no number in the title of "Zapdos" -> CL-23323|012|holofoil|527947 | 14.5
Basic Grass Energy [Trading Card Game Classic] | Near Mint Holofoil | CL-033/034-CLV-EN-HF-1 | refused: no number in the title of "Basic Grass Energy" -> CL-23323|033|holofoil|527924 | 1.2
Ponyta [Trading Card Game Classic] | Near Mint Holofoil | CL-004/034-CLC-EN-HF-1 | refused: no number in the title of "Ponyta" -> CL-23323|004|holofoil|527939 | 7.7
Sun Seed [Trading Card Game Classic] | Near Mint Holofoil | CL-026/034-CLV-EN-HF-1 | refused: no number in the title of "Sun Seed" -> CL-23323|027|holofoil|527918 | 0.4
Basic Fighting Energy [Trading Card Game Classic] | Near Mint Holofoil | CL-034/034-CLV-EN-HF-1 | refused: no number in the title of "Basic Fighting Energy" -> CL-23323|034|holofoil|527925 | 1
Alakazam (003) [Mega Evolution Promo] | Near Mint | MEP-003-EN-NH-1 | refused: several printings fit: Alakazam|MEP|003|holofoil in "Normal" -> MEP|003|holofoil|654597 | 25
Alakazam (003) [Mega Evolution Promo] | Moderately Played | MEP-003-EN-NH-3 | refused: several printings fit: Alakazam|MEP|003|holofoil in "Normal" -> MEP|003|holofoil|654597 | 15
Inteleon (002) [Mega Evolution Promo] | Near Mint | MEP-002-EN-NH-1 | refused: several printings fit: Inteleon|MEP|002|holofoil in "Normal" -> MEP|002|holofoil|654596 | 16.8
```

spankys

```
Greninja - 40/122 (Pokemon League) [3rd Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-SBG39E3LUB-2 | refused: aliasing detected ~ Greninja|PR-1539|040|reverseholofoil|Eng -> PR-1539|040|reverseholofoil|pokemonleague+3rdplace+organizedplay|133416 | 35.28
Greninja - 40/122 (Pokemon League) [1st Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-LR4CTHYSP7-2 | refused: aliasing detected ~ Greninja|PR-1539|040|reverseholofoil|Eng -> PR-1539|040|reverseholofoil|pokemonleague+1stplace+organizedplay|133414 | 105.48
Greninja - 40/122 (Pokemon League) [4th Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-IAQSRFTPFP-2 | refused: aliasing detected ~ Greninja|PR-1539|040|reverseholofoil|Eng -> PR-1539|040|reverseholofoil|pokemonleague+4thplace+organizedplay|133417 | 62.73
Lugia EX (Team Plasma) - 102/113 [BW Legendary Treasures] - Holofoil | Near Mint Holofoil | PKM-LT-102-H-QOSKMDEH9X-1 | refused: no number in the title of "Lugia EX" -> LTR|102|holofoil|teamplasma|86915 | 140
Dialga EX (Team Plasma) - 65/101 [BW Plasma Blast] - Holofoil | Near Mint Holofoil | PKM-PB-H-CVNCA5TQE3-1 | refused: no number in the title of "Dialga EX" -> PLB|65|holofoil|teamplasma|84808 | 41.26
G Booster (Team Plasma) - 92/101 [BW Plasma Blast] - Holofoil | Near Mint Holofoil | PKM-PB-H-6YK6WPFJUI-1 | refused: no number in the title of "G Booster" -> PLB|92|holofoil|teamplasma|85595 | 5.86
Genesect EX (Team Plasma) - 11/101 [BW Plasma Blast] - Holofoil | Near Mint Holofoil | PKM-PB-H-LYXCE4A7PX-1 | refused: no number in the title of "Genesect EX" -> PLB|11|holofoil|teamplasma|85665 | 33.46
Heatran EX (Team Plasma) - 13/116 [BW Plasma Freeze] - Holofoil | Near Mint Holofoil | PKM-PF-H-N10KCSTBPA-1 | refused: no number in the title of "Heatran EX" -> PLF|13|holofoil|teamplasma|86052 | 21.65
Jolteon (Team Plasma) - 34/116 [BW Plasma Freeze] | Lightly Played | PKM-PF-034-N-WAUCLSUZC1-7 | refused: no number in the title of "Jolteon" -> PLF|34|nonfoil|teamplasma|86350 | 2.85
Colress (Team Plasma) - 135/135 (135 Full Art) [BW Plasma Storm] - Holofoil | Near Mint Holofoil | PKM-PS-H-DO3QAFW9JB-1 | refused: no number in the title of "Colress" -> PLS|135|holofoil|teamplasma+fullart|84390 | 90.91
Giratina (Team Plasma) - 62/135 [BW Plasma Storm] | Near Mint | PKM-PS-062-N-8D9MSEMM60-1 | refused: no number in the title of "Giratina" -> PLS|62|nonfoil|teamplasma|85738 | 13.06
Lugia EX (Team Plasma) - 108/135 [BW Plasma Storm] - Holofoil | Near Mint Holofoil | PKM-PS-H-OOLIXNI917-1 | refused: no number in the title of "Lugia EX" -> PLS|108|holofoil|teamplasma|86913 | 164.52
Moltres EX (Team Plasma) - 14/135 [BW Plasma Storm] - Holofoil | Near Mint Holofoil | PKM-PS-014-H-TREOARXYZD-1 | refused: no number in the title of "Moltres EX" -> PLS|14|holofoil|teamplasma|87568 | 26.39
Moltres EX (Team Plasma) - 14/135 [BW Plasma Storm] - Holofoil | Moderately Played Holofoil | PKM-PS-014-H-TREOARXYZD-2 | refused: no number in the title of "Moltres EX" -> PLS|14|holofoil|teamplasma|87568 | 5.17
Magnezone (Prime) - 96/102 [HGSS Triumphant] - Holofoil | Moderately Played Holofoil | PKM-T-096-H-APANKE5MBU-2 | refused: no number in the title of "Magnezone" -> TM|96|holofoil|87118 | 54.95
Unown [F] - 56/106 [DP Great Encounters] | Near Mint | PKM-GE-N-RDDOZYKHCA-1 | refused: no number in the title of "Unown" -> GE|56|nonfoil|90208 | 2.12
Unown [G] - 57/106 [DP Great Encounters] | Near Mint | PKM-GE-057-N-DDELBOBJRV-1 | refused: no number in the title of "Unown" -> GE|57|nonfoil|90210 | 7.72
Unown [G] - 57/106 [DP Great Encounters] | Near Mint Reverse Holofoil | PKM-GE-057-N-DDELBOBJRV-4 | refused: no number in the title of "Unown" -> GE|57|reverseholofoil|90210 | 25
Unown [G] - 57/106 [DP Great Encounters] | Lightly Played Reverse Holofoil | PKM-GE-057-N-DDELBOBJRV-8 | refused: no number in the title of "Unown" -> GE|57|reverseholofoil|90210 | 17.06
Unown [H] - 29/106 [DP Great Encounters] | Near Mint | PKM-GE-N-TUNA3RYMGC-1 | refused: no number in the title of "Unown" -> GE|29|nonfoil|90212 | 18.67
Unown [L] - 91/106 [DP Great Encounters] | Near Mint | PKM-GE-N-S5O3OZ8TVE-1 | refused: no number in the title of "Unown" -> GE|91|nonfoil|90220 | 1.77
Meganium (Delta Species) - 4/101 [EX Dragon Frontiers] - Holofoil | Near Mint Holofoil | PKM-DF-H-JOVYHDHG9Z-1 | refused: no number in the title of "Meganium" -> DF|4|holofoil|deltaspecies|87297 | 64.35
Meganium (Delta Species) - 4/101 [EX Dragon Frontiers] - Holofoil | Lightly Played Holofoil | PKM-DF-H-JOVYHDHG9Z-4 | refused: no number in the title of "Meganium" -> DF|4|holofoil|deltaspecies|87297 | 42.15
Dragonair (Delta Species) - 28/101 [EX Dragon Frontiers] | Near Mint | PKM-DF-N-5KCXSX4P9J-1 | refused: no number in the title of "Dragonair" -> DF|28|nonfoil|deltaspecies|84907 | 8.67
Typhlosion (Delta Species) - 12/101 [EX Dragon Frontiers] - Holofoil | Near Mint Holofoil | PKM-DF-012-H-55HEA3JIPA-1 | refused: no number in the title of "Typhlosion" -> DF|12|holofoil|deltaspecies|90110 | 85.05
Typhlosion (Delta Species) - 12/101 [EX Dragon Frontiers] - Holofoil | Moderately Played Holofoil | PKM-DF-012-H-55HEA3JIPA-2 | refused: no number in the title of "Typhlosion" -> DF|12|holofoil|deltaspecies|90110 | 31.81
Typhlosion (Delta Species) - 12/101 [EX Dragon Frontiers] - Holofoil | Heavily Played Holofoil | PKM-DF-012-H-55HEA3JIPA-3 | refused: no number in the title of "Typhlosion" -> DF|12|holofoil|deltaspecies|90110 | 17.55
Ludicolo (Delta Species) - 6/100 [EX Crystal Guardians] - Holofoil | Near Mint Holofoil | PKM-CG-H-T1VGFARRCZ-1 | refused: no number in the title of "Ludicolo" -> CG|6|holofoil|deltaspecies|86902 | 68.98
Crobat (Delta Species) - 2/113 [EX Delta Species] - Holofoil | Near Mint Holofoil | PKM-DS-002-H-FQH0KTXFYA-1 | refused: no number in the title of "Crobat" -> DS|2|holofoil|deltaspecies|84490 | 40
Latios (Delta Species) - 9/113 [EX Delta Species] - Holofoil | Near Mint Holofoil | PKM-DS-009-H-QSAPKZI0FA-1 | refused: no number in the title of "Latios" -> DS|9|holofoil|deltaspecies|86669 | 400
Salamence (Delta Species) - 14/113 [EX Delta Species] - Holofoil | Near Mint Holofoil | PKM-DS-014-H-RNZZRP6XZ9-1 | refused: no number in the title of "Salamence" -> DS|14|holofoil|deltaspecies|88902 | 80
Starmie (Delta Species) - 015/113 [EX Delta Species] - Holofoil | Near Mint Holofoil | PKM-DS-015-H-SCMCPNVBUS-1 | refused: no number in the title of "Starmie" -> DS|15|holofoil|deltaspecies|89540 | 44.13
Unown [J] - 38/53 [WoTC Promo] | Moderately Played | PKM-WP-038-N-YLNGOMVWC4-2 | refused: no number in the title of "Unown" -> PR-1418|38|nonfoil|90215 | 9.83
Deoxys (Delta Species - Speed Forme) - 6/110 [EX Holon Phantoms] - Holofoil | Near Mint Holofoil | PKM-HP-H-UIGWNTBM3H-1 | refused: no number in the title of "Deoxys" -> HP|6|holofoil|deltaspecies|84767 | 185.47
Exeggutor (Delta Species) - 41/110 [EX Holon Phantoms] | Near Mint | PKM-HP-N-OY4VMA4EHI-1 | refused: no number in the title of "Exeggutor" -> HP|41|nonfoil|deltaspecies|85364 | 6.23
Omastar (Delta Species) - 13/110 [EX Holon Phantoms] - Holofoil | Moderately Played Holofoil | PKM-HP-H-IRZWXBAONJ-2 | refused: no number in the title of "Omastar" -> HP|13|holofoil|deltaspecies|87872 | 14.38
Pichu (Delta Species) - 76/110 [EX Holon Phantoms] | Near Mint | PKM-HP-076-N-BHFMYNPC18-1 | refused: no number in the title of "Pichu" -> HP|76|nonfoil|deltaspecies|88023 | 11.72
Pichu (Delta Species) - 76/110 [EX Holon Phantoms] | Moderately Played | PKM-HP-076-N-BHFMYNPC18-2 | refused: no number in the title of "Pichu" -> HP|76|nonfoil|deltaspecies|88023 | 3.48
Unown [P] - 33/100 [DP Majestic Dawn] | Near Mint | PKM-MD-N-FI5QOK3OE5-1 | refused: no number in the title of "Unown" -> MD|33|nonfoil|90228 | 7.76
Unown [Q] - 49/100 [DP Majestic Dawn] | Near Mint | PKM-MD-049-N-HO3HHTHOJO-1 | refused: no number in the title of "Unown" -> MD|49|nonfoil|90230 | 6.22
Unown [A] - 14/75 [WOTC Neo Discovery] - Unlimited Holofoil | Near Mint Holofoil | PKM-ND-014-UH-U6FJROSHVE-1 | refused: no number in the title of "Unown" -> N2|14|unlimitedholofoil|90196 | 21.53
Charmander (Delta Species) - 10/017 [POP Series 5] | Near Mint | PKM-PS5-N-XULK5FH9AX-1 | refused: no number in the title of "Charmander" -> POP-1439|010|nonfoil|deltaspecies|84221 | 47.79
Charmeleon (Delta Species) - 5/017 [POP Series 5] | Lightly Played | PKM-PS5-N-DFMPGCRA22-4 | refused: no number in the title of "Charmeleon" -> POP-1439|005|nonfoil|deltaspecies|84237 | 72
Meowth (Delta Species) - 11/017 [POP Series 5] | Lightly Played | PKM-PS5-011-N-9E11XWQ4QT-4 | refused: no number in the title of "Meowth" -> POP-1439|011|nonfoil|deltaspecies|87330 | 15.78
Pelipper (Delta Species) - 14/017 [POP Series 5] | Near Mint | PKM-PS5-014-N-GAJ908QWHK-1 | refused: no number in the title of "Pelipper" -> POP-1439|014|nonfoil|deltaspecies|87981 | 5.05
Pelipper (Delta Species) - 14/017 [POP Series 5] | Lightly Played | PKM-PS5-014-N-GAJ908QWHK-7 | refused: no number in the title of "Pelipper" -> POP-1439|014|nonfoil|deltaspecies|87981 | 2
Pikachu (Delta Species) - 13/017 [POP Series 5] | Lightly Played | PKM-PS5-013-N-ITPSTSS0KX-4 | refused: no number in the title of "Pikachu" -> POP-1439|013|nonfoil|deltaspecies|88110 | 45.7
Zangoose (Delta Species) - 15/017 [POP Series 5] | Lightly Played | PKM-PS5-015-N-E2ZVCXSOTE-7 | refused: no number in the title of "Zangoose" -> POP-1439|015|nonfoil|deltaspecies|90709 | 2.65
Marowak - 78/162 (Pokemon League) [3rd Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-SYYCL4XHXO-2 | refused: aliasing detected ~ Marowak|PR-1539|078|reverseholofoil|Engl -> PR-1539|078|reverseholofoil|pokemonleague+3rdplace+organizedplay|126190 | 12.68
Marowak - 78/162 (Pokemon League) [4th Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-W4UW2UEGWD-2 | refused: aliasing detected ~ Marowak|PR-1539|078|reverseholofoil|Engl -> PR-1539|078|reverseholofoil|pokemonleague+4thplace+organizedplay|126191 | 2.57
Team Plasma Ball (Team Plasma) - 105/116 [BW Plasma Freeze] | Lightly Played Reverse Holofoil | PKM-PF-105-N-TOEHGHRO1X-8 | refused: no number in the title of "Team Plasma Ball" -> PLF|105|reverseholofoil|teamplasma|89848 | 2.47
Zapdos EX (Team Plasma) - 48/135 [BW Plasma Storm] - Holofoil | Near Mint Holofoil | PKM-PS-048-H-FTCI573Z99-1 | refused: no number in the title of "Zapdos EX" -> PLS|48|holofoil|teamplasma|90725 | 36.85
Unown (?) - 82/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-CAUFHGSMTR-1 | refused: no number in the title of "Unown" -> LA|82|nonfoil|90195 | 4.74
Unown (J) - 76/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-QPKVDBGC0F-1 | refused: no number in the title of "Unown" -> LA|76|nonfoil|90216 | 4.69
Unown (R) - 77/146 [DP Legends Awakened] | Near Mint | PKM-LA-077-N-FYAUCZKS1T-1 | refused: no number in the title of "Unown" -> LA|77|nonfoil|90231 | 11.35
Unown (R) - 77/146 [DP Legends Awakened] | Lightly Played Reverse Holofoil | PKM-LA-077-N-FYAUCZKS1T-8 | refused: no number in the title of "Unown" -> LA|77|reverseholofoil|90231 | 13.45
Unown (U) - 78/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-RWYP60CZSZ-1 | refused: no number in the title of "Unown" -> LA|78|nonfoil|90237 | 1.61
Unown (V) - 79/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-GDVTM9WJEB-1 | refused: no number in the title of "Unown" -> LA|79|nonfoil|90239 | 1.28
Unown (W) - 80/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-TEQIHHGCPA-1 | refused: no number in the title of "Unown" -> LA|80|nonfoil|90241 | 3.18
Unown (Y) - 81/146 [DP Legends Awakened] | Near Mint | PKM-LA-N-K5ZIQN17AK-1 | refused: no number in the title of "Unown" -> LA|81|nonfoil|90245 | 1.99
Unown [A] - 65/130 [DP Diamond and Pearl] | Near Mint | PKM-DAP-065-N-HOXZG2LUT0-1 | refused: no number in the title of "Unown" -> DP|65|nonfoil|90198 | 2.98
Unown [A] - 65/130 [DP Diamond and Pearl] | Lightly Played Reverse Holofoil | PKM-DAP-065-N-HOXZG2LUT0-8 | refused: no number in the title of "Unown" -> DP|65|reverseholofoil|90198 | 10.99
Unown [B] - 66/130 [DP Diamond and Pearl] | Near Mint | PKM-DAP-066-N-E0MCKISAKT-1 | refused: no number in the title of "Unown" -> DP|66|nonfoil|90200 | 1.66
Unown [D] - 68/130 [DP Diamond and Pearl] | Near Mint | PKM-DAP-068-N-IGBWCKHKL5-1 | refused: no number in the title of "Unown" -> DP|68|nonfoil|90204 | 1.68
Unown [D] - 68/130 [DP Diamond and Pearl] | Lightly Played Reverse Holofoil | PKM-DAP-068-N-IGBWCKHKL5-8 | refused: no number in the title of "Unown" -> DP|68|reverseholofoil|90204 | 4.57
Tyranitar (Delta Species) - 16/113 [EX Delta Species] - Holofoil | Near Mint Holofoil | PKM-DS-016-H-CSPTBW93TT-1 | refused: no number in the title of "Tyranitar" -> DS|16|holofoil|deltaspecies|90123 | 499.99
Unown [E] - 65/123 [DP Mysterious Treasures] | Near Mint | PKM-MT-N-HMKXMQAHJX-1 | refused: no number in the title of "Unown" -> MT|65|nonfoil|90206 | 1.36
Unown [E] - 65/123 [DP Mysterious Treasures] | Lightly Played Reverse Holofoil | PKM-MT-N-HMKXMQAHJX-8 | refused: no number in the title of "Unown" -> MT|65|reverseholofoil|90206 | 2.45
Unown [I] - 37/123 [DP Mysterious Treasures] | Lightly Played Reverse Holofoil | PKM-MT-N-GGPDD5WHRC-8 | refused: no number in the title of "Unown" -> MT|37|reverseholofoil|90214 | 11.05
Unown [M] - 66/123 [DP Mysterious Treasures] | Near Mint | PKM-MT-N-JMHDO39XUG-1 | refused: no number in the title of "Unown" -> MT|66|nonfoil|90222 | 1.17
Unown [M] - 66/123 [DP Mysterious Treasures] | Near Mint Reverse Holofoil | PKM-MT-N-JMHDO39XUG-4 | refused: no number in the title of "Unown" -> MT|66|reverseholofoil|90222 | 7.45
Unown [T] - 67/123 [DP Mysterious Treasures] | Near Mint | PKM-MT-067-N-AZB2GIUPSN-1 | refused: no number in the title of "Unown" -> MT|67|nonfoil|90235 | 1.73
Unown [T] - 67/123 [DP Mysterious Treasures] | Lightly Played Reverse Holofoil | PKM-MT-067-N-AZB2GIUPSN-8 | refused: no number in the title of "Unown" -> MT|67|reverseholofoil|90235 | 5.34
Unown [K] - 68/132 [DP Secret Wonders] | Near Mint | PKM-SW-N-INVPRNJKAL-1 | refused: no number in the title of "Unown" -> SW|68|nonfoil|90218 | 1.28
Unown [O] - 70/132 [DP Secret Wonders] | Near Mint | PKM-SW-070-N-NOPVY7SEEE-1 | refused: no number in the title of "Unown" -> SW|70|nonfoil|90226 | 1.28
Unown [O] - 70/132 [DP Secret Wonders] | Near Mint Reverse Holofoil | PKM-SW-070-N-NOPVY7SEEE-4 | refused: no number in the title of "Unown" -> SW|70|reverseholofoil|90226 | 15
Unown [X] - 71/132 [DP Secret Wonders] | Near Mint | PKM-SW-071-N-SVOH06SFLB-1 | refused: no number in the title of "Unown" -> SW|71|nonfoil|90243 | 4.05
Unown [Z] - 72/132 [DP Secret Wonders] | Near Mint | PKM-SW-N-X75G4SD2AS-1 | refused: no number in the title of "Unown" -> SW|72|nonfoil|90247 | 2.01
Deino - 97/113 (Pokemon League) [2nd Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played | PKM-LCC-RH-XJQTYHNMTB-2 | refused: aliasing detected ~ Deino|PR-1539|097|reverseholofoil|Englis -> PR-1539|097|reverseholofoil|pokemonleague+2ndplace+organizedplay|212985 | 13.26
Frozen City (Team Plasma) - 100/116 (League Promo) [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-SEEYAMCNCQ-2 | refused: no number in the title of "Frozen City" -> PR-1539|100|reverseholofoil|leaguepromo+teamplasma+organizedplay|221297 | 5.96
Avalugg - 31/106 (Pokemon League) [4th Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-SVDVSWJ7Q6-2 | refused: aliasing detected ~ Avalugg|PR-1539|031|reverseholofoil|Engl -> PR-1539|031|reverseholofoil|pokemonleague+4thplace+organizedplay|227710 | 3.94
Pumpkaboo - 56/146 (Pokemon League) [4th Place] [League & Championship Cards] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-LCC-RH-PZUFADFULP-2 | refused: aliasing detected ~ Pumpkaboo|PR-1539|056|reverseholofoil|En -> PR-1539|056|reverseholofoil|pokemonleague+4thplace+organizedplay|230930 | 4.69
Unown [S] - 87/105 [WOTC Neo Destiny] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-087-1E-ZS4V0TSKI6-1 | refused: no number in the title of "Unown" -> N4|087|1stedition|90232 | 9.1
Unown [V] - 89/105 [WOTC Neo Destiny] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-089-1E-YDIOD0NIWG-1 | refused: no number in the title of "Unown" -> N4|089|1stedition|90238 | 5.8
Unown [L] - 86/105 [WOTC Neo Destiny] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-086-1E-RWTTKSO01Z-1 | refused: no number in the title of "Unown" -> N4|086|1stedition|90219 | 2.99
Unown [D] - 47/75 [WOTC Neo Discovery] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-047-1E-4FGLCOE3F4-1 | refused: no number in the title of "Unown" -> N2|47|1stedition|90203 | 4.14
Unown [I] - 68/75 [WOTC Neo Discovery] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-068-1E-09RYQO0BTN-1 | refused: no number in the title of "Unown" -> N2|68|1stedition|90213 | 2.9
Unown [Y] - 40/64 [WOTC Neo Revelation] - 1st Edition | Near Mint 1st Edition Normal | PKM-NR-040-1E-CXAP3MGLP8-1 | refused: no number in the title of "Unown" -> N3|40|1stedition|90244 | 6.78
Unown [B] - 39/64 [WOTC Neo Revelation] - 1st Edition | Near Mint 1st Edition Normal | PKM-NR-039-1E-2EADJWDBMJ-1 | refused: no number in the title of "Unown" -> N3|39|1stedition|90199 | 7.38
Unown [K] - 58/64 [WOTC Neo Revelation] - 1st Edition | Near Mint 1st Edition Normal | PKM-NR-058-1E-7K3AVGJJJA-1 | refused: no number in the title of "Unown" -> N3|58|1stedition|90217 | 3.02
Unown [T] - 88/105 [WOTC Neo Destiny] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-088-1E-W0FYNUA415-1 | refused: no number in the title of "Unown" -> N4|088|1stedition|90234 | 4.86
Unown [E] - 67/75 [WOTC Neo Discovery] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-067-1E-VPLFBP7S0V-1 | refused: no number in the title of "Unown" -> N2|67|1stedition|90205 | 3.58
Unown [F] - 48/75 [WOTC Neo Discovery] - 1st Edition | Near Mint 1st Edition Normal | PKM-ND-048-1E-CCXRKOZJPQ-1 | refused: no number in the title of "Unown" -> N2|48|1stedition|90207 | 5.46
Gardevoir ex (Delta Species) - 93/101 [SWSH Celebrations: Classic Collection] - Holofoil | Near Mint Holofoil | PKM-CCC-093-H-8WOAS6GI29-1 | refused: no number in the title of "Gardevoir ex" -> CCC|93|holofoil|deltaspecies|250331 | 8.93
Kingler (Delta Species) - 22/100 [EX Crystal Guardians] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-CG-RH-EVIYUNAEEW-1 | refused: no number in the title of "Kingler" -> CG|22|reverseholofoil|deltaspecies|86458 | 66.57
Larvitar (Delta Species) - 73/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-073-RH-XPMEWJEFPL-1 | refused: no number in the title of "Larvitar" -> DS|73|reverseholofoil|deltaspecies|86646 | 75
Bagon (Delta Species) - 058/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-058-RH-79KSTIFVBZ-1 | refused: no number in the title of "Bagon" -> DS|58|reverseholofoil|deltaspecies|83704 | 75
Dragonair (Delta Species) - 41/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-041-RH-YN1ZN5Y8D9-1 | refused: no number in the title of "Dragonair" -> DS|041|reverseholofoil|deltaspecies|84905 | 175
Bagon (Delta Species) - 057/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-057-RH-GAYCKX4BY8-1 | refused: no number in the title of "Bagon" -> DS|57|reverseholofoil|deltaspecies|83703 | 65
Shelgon (Delta Species) - 054/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-054-RH-L4OKABSRJO-1 | refused: no number in the title of "Shelgon" -> DS|54|reverseholofoil|deltaspecies|89133 | 40
Sandslash (Delta Species) - 27/113 [EX Delta Species] - Reverse Holofoil | Near Mint Reverse Holofoil | PKM-DS-027-RH-VG4KRWOZTD-1 | refused: no number in the title of "Sandslash" -> DS|27|reverseholofoil|deltaspecies|88936 | 75
Dratini (Delta Species) - 46/101 [EX Dragon Frontiers] - Reverse Holofoil | Moderately Played Reverse Holofoil | PKM-DF-046-RH-T4AABLBZDJ-2 | refused: no number in the title of "Dratini" -> DF|46|reverseholofoil|deltaspecies|84942 | 32.65
Pikachu V-Union [Set of 4] [SWSH Sword & Shield Promo Cards] - Holofoil | Near Mint Holofoil | PKM-SSSPC-H-GEQSTKTUSE-1 | refused: no number in the title of "Pikachu V-Union" -> SWSD|holofoil|251099 | 28.26
Zacian V-UNION [Set of 4] [SWSH Sword & Shield Promo Cards] - Holofoil | Near Mint Holofoil | PKM-SSSPC-H-LLPP6SKGVA-1 | refused: no number in the title of "Zacian V-UNION" -> SWSD|holofoil|247376 | 16.82
Exeggutor (Delta Species) - 41/110 (Prerelease) [Nintendo Promos] | Near Mint Normal | PKM-NP-N-RWV1ANB8TY-1 | refused: no number in the title of "Exeggutor" -> PR-1423|41|nonfoil|prerelease+deltaspecies|286614 | 62.14
Pikachu (Blue Border) [My First Battle] | Near Mint | PKM-MFB-N-CIEWSGRIOV-1 | refused: no number in the title of "Pikachu" -> G23330|nonfoil|blueborder|524061 | 38.95
Lunatone - 4 [Staff] [ME: Mega Evolution Promo] - Holofoil | Near Mint Holofoil | PKM-MMEP-004-H-DHFPIACNYA-1 | refused: unknown finish: Lunatone|MEP|004|nonfoil in Holofoil -> MEP|004|holofoil|staff+organizedplay|656825 | 60.82
Grass Energy (2017 Unnumbered) (Wave Foil) [Deck Exclusives] - Reverse Holofoil | Near Mint Reverse Holofoil | PR-GRASS-EN-RH-1 | refused: no number in the title of "Grass Energy" -> PR-1840|reverseholofoil|wavefoil|662712 | 7.93
Bouffalant (Prerelease) [Staff] 136 [SV Scarlet & Violet Promo Cards]  - Holofoil | Near Mint | PKM-SSVPC-136-H-QFLCWFXS3B-1 | refused: no number in the title of "Bouffalant" -> SVP|136|holofoil|prerelease+staff+organizedplay|580337 | 31.24
Genesect EX (Team Plasma) - 11/101 [ME: 30th Celebration Classic Collection] - Holofoil | Near Mint | PKM-M3CCC-011-H-8OOVDEBNF9-1 | refused: no number in the title of "Genesect EX" -> 30C-24837|11|holofoil|teamplasma|716158 | 3.52
Gengar (Prime) - 94/102 [ME: 30th Celebration Classic Collection] - Holofoil | Near Mint | PKM-M3CCC-094-H-WA9HPIUMQR-1 | refused: no number in the title of "Gengar" -> 30C-24837|94|holofoil|716198 | 36.04
Ultra Ball [STAFF PROMO] (North America International Championship) 131/132 [League & Championship Cards]  - Reverse Holofoil (Copy) | Near Mint |  | refused: no number in the title of "Ultra Ball" -> PR-1539|131|reverseholofoil|northamericainternationalchampionship+staff+organizedplay|710359 | 80
```

totalcards

```
Pokemon - XY - Generations - Venusaur-EX - 1/115 | NM | PKMSCGEN-1-NM | refused: unknown variant -> GEN|1|holofoil|113659 | 6.95
Pokemon - XY - Generations - Leafeon-EX - 10/115 | Default Title | PKMSCGEN-10 | refused: unknown variant -> GEN|10|holofoil|113668 | 29.95
Pokemon - XY - Generations - Charizard-EX - 11/115 | EX | PKMSCGEN-11-EX | refused: unknown variant -> GEN|11|holofoil|113669 | 11.95
Pokemon - XY - Generations - Vaporeon-EX - 24/115 | EX | PKMSCGEN-24-EX | refused: unknown variant -> GEN|24|holofoil|113682 | 12.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Exeggcute - 001/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP001-NM | refused: unknown finish: Exeggcute|PRE|001|holofoil in Reverse Holofo -> PRE|001|holofoil|pokeballpattern|610536 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Exeggcute - 001/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP001-EX | refused: unknown finish: Exeggcute|PRE|001|holofoil in Reverse Holofo -> PRE|001|holofoil|pokeballpattern|610536 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Exeggcute - 001/131 - (Reverse Holo Poke Ball) | LP | PKMSC-SV8-5-RP001-LP | refused: unknown finish: Exeggcute|PRE|001|holofoil in Reverse Holofo -> PRE|001|holofoil|pokeballpattern|610536 | 3.25
Pokemon - Scarlet & Violet - Prismatic Evolutions - Exeggutor - 002/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP002-NM | refused: unknown finish: Exeggutor|PRE|002|holofoil in Reverse Holofo -> PRE|002|holofoil|pokeballpattern|610537 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Exeggutor - 002/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP002-EX | refused: unknown finish: Exeggutor|PRE|002|holofoil in Reverse Holofo -> PRE|002|holofoil|pokeballpattern|610537 | 4.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Budew - 004/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP004 | refused: unknown finish: Budew|PRE|004|holofoil in Reverse Holofoil -> PRE|004|holofoil|pokeballpattern|610539 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Cottonee - 007/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP007 | refused: unknown finish: Cottonee|PRE|007|holofoil in Reverse Holofoi -> PRE|007|holofoil|pokeballpattern|610541 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Whimsicott - 008/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP008-NM | refused: unknown finish: Whimsicott|PRE|008|holofoil in Reverse Holof -> PRE|008|holofoil|pokeballpattern|610542 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Whimsicott - 008/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP008-EX | refused: unknown finish: Whimsicott|PRE|008|holofoil in Reverse Holof -> PRE|008|holofoil|pokeballpattern|610542 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Applin - 009/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP009-NM | refused: unknown finish: Applin|PRE|009|holofoil in Reverse Holofoil -> PRE|009|holofoil|pokeballpattern|610543 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Applin - 009/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP009-EX | refused: unknown finish: Applin|PRE|009|holofoil in Reverse Holofoil -> PRE|009|holofoil|pokeballpattern|610543 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Litleo - 015/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP015 | refused: unknown finish: Litleo|PRE|015|holofoil in Reverse Holofoil -> PRE|015|holofoil|pokeballpattern|610546 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Pyroar - 016/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP016-EX | refused: unknown finish: Pyroar|PRE|016|holofoil in Reverse Holofoil -> PRE|016|holofoil|pokeballpattern|610547 | 1.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Slowking - 019/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP019-NM | refused: unknown finish: Slowking|PRE|019|holofoil in Reverse Holofoi -> PRE|019|holofoil|pokeballpattern|610549 | 4.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Seaking - 021/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP021-EX | refused: unknown finish: Seaking|PRE|021|holofoil in Reverse Holofoil -> PRE|021|holofoil|pokeballpattern|610551 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Jolteon - 029/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP029 | refused: unknown finish: Jolteon|PRE|029|holofoil in Reverse Holofoil -> PRE|029|holofoil|pokeballpattern|610555 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Spritzee - 038/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP038-NM | refused: unknown finish: Spritzee|PRE|038|holofoil in Reverse Holofoi -> PRE|038|holofoil|pokeballpattern|610561 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Aromatisse - 039/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP039-NM | refused: unknown finish: Aromatisse|PRE|039|holofoil in Reverse Holof -> PRE|039|holofoil|pokeballpattern|610562 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Flutter Mane - 043/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP043-EX | refused: unknown finish: Flutter Mane|PRE|043|holofoil in Reverse Hol -> PRE|043|holofoil|pokeballpattern|610565 | 2.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Fezandipiti - 045/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP045-NM | refused: unknown finish: Fezandipiti|PRE|045|holofoil in Reverse Holo -> PRE|045|holofoil|pokeballpattern|610567 | 1.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Fezandipiti - 045/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP045-EX | refused: unknown finish: Fezandipiti|PRE|045|holofoil in Reverse Holo -> PRE|045|holofoil|pokeballpattern|610567 | 1.45
Pokemon - Scarlet & Violet - Prismatic Evolutions - Iron Boulder - 046/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP046-NM | refused: unknown finish: Iron Boulder|PRE|046|holofoil in Reverse Hol -> PRE|046|holofoil|pokeballpattern|610568 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Iron Boulder - 046/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP046-EX | refused: unknown finish: Iron Boulder|PRE|046|holofoil in Reverse Hol -> PRE|046|holofoil|pokeballpattern|610568 | 1.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Larvitar - 047/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP047 | refused: unknown finish: Larvitar|PRE|047|holofoil in Reverse Holofoi -> PRE|047|holofoil|pokeballpattern|610569 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Pupitar - 048/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP048 | refused: unknown finish: Pupitar|PRE|048|holofoil in Reverse Holofoil -> PRE|048|holofoil|pokeballpattern|610570 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Groudon - 049/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP049-NM | refused: unknown finish: Groudon|PRE|049|holofoil in Reverse Holofoil -> PRE|049|holofoil|pokeballpattern|610571 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Groudon - 049/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP049-EX | refused: unknown finish: Groudon|PRE|049|holofoil in Reverse Holofoil -> PRE|049|holofoil|pokeballpattern|610571 | 1.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Hippowdon - 053/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP053-NM | refused: unknown finish: Hippowdon|PRE|053|holofoil in Reverse Holofo -> PRE|053|holofoil|pokeballpattern|610574 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Hippowdon - 053/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP053-EX | refused: unknown finish: Hippowdon|PRE|053|holofoil in Reverse Holofo -> PRE|053|holofoil|pokeballpattern|610574 | 3.45
Pokemon - Scarlet & Violet - Prismatic Evolutions - Bloodmoon Ursaluna - 054/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP054 | refused: unknown finish: Bloodmoon Ursaluna|PRE|054|holofoil in Rever -> PRE|054|holofoil|pokeballpattern|610575 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Great Tusk - 055/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP055-NM | refused: unknown finish: Great Tusk|PRE|055|holofoil in Reverse Holof -> PRE|055|holofoil|pokeballpattern|610576 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Great Tusk - 055/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP055-EX | refused: unknown finish: Great Tusk|PRE|055|holofoil in Reverse Holof -> PRE|055|holofoil|pokeballpattern|610576 | 1.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Okidogi - 057/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP057 | refused: unknown finish: Okidogi|PRE|057|holofoil in Reverse Holofoil -> PRE|057|holofoil|pokeballpattern|610577 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Sneasel - 061/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP061-NM | refused: unknown finish: Sneasel|PRE|061|holofoil in Reverse Holofoil -> PRE|061|holofoil|pokeballpattern|610579 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Sneasel - 061/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP061-EX | refused: unknown finish: Sneasel|PRE|061|holofoil in Reverse Holofoil -> PRE|061|holofoil|pokeballpattern|610579 | 3.45
Pokemon - Scarlet & Violet - Prismatic Evolutions - Houndour - 062/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP062-NM | refused: unknown finish: Houndour|PRE|062|holofoil in Reverse Holofoi -> PRE|062|holofoil|pokeballpattern|610580 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Houndour - 062/131 - (Reverse Holo Poke Ball) | PO | PKMSC-SV8-5-RP062-PO | refused: unknown finish: Houndour|PRE|062|holofoil in Reverse Holofoi -> PRE|062|holofoil|pokeballpattern|610580 | 2.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Roaring Moon - 065/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP065-NM | refused: unknown finish: Roaring Moon|PRE|065|holofoil in Reverse Hol -> PRE|065|holofoil|pokeballpattern|610582 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Roaring Moon - 065/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP065-EX | refused: unknown finish: Roaring Moon|PRE|065|holofoil in Reverse Hol -> PRE|065|holofoil|pokeballpattern|610582 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Bronzor - 066/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP066-NM | refused: unknown finish: Bronzor|PRE|066|holofoil in Reverse Holofoil -> PRE|066|holofoil|pokeballpattern|610583 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Bronzor - 066/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP066-EX | refused: unknown finish: Bronzor|PRE|066|holofoil in Reverse Holofoil -> PRE|066|holofoil|pokeballpattern|610583 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Bronzong - 067/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP067 | refused: unknown finish: Bronzong|PRE|067|holofoil in Reverse Holofoi -> PRE|067|holofoil|pokeballpattern|610584 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Heatran - 068/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP068-NM | refused: unknown finish: Heatran|PRE|068|holofoil in Reverse Holofoil -> PRE|068|holofoil|pokeballpattern|610585 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Heatran - 068/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP068-EX | refused: unknown finish: Heatran|PRE|068|holofoil in Reverse Holofoil -> PRE|068|holofoil|pokeballpattern|610585 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Duraludon - 069/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP069-NM | refused: unknown finish: Duraludon|PRE|069|holofoil in Reverse Holofo -> PRE|069|holofoil|pokeballpattern|610586 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Archaludon - 070/131 - (Reverse Holo Poke Ball) | MT | PKMSC-SV8-5-RP070-MT | refused: unknown finish: Archaludon|PRE|070|holofoil in Reverse Holof -> PRE|070|holofoil|pokeballpattern|610587 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Archaludon - 070/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP070-NM | refused: unknown finish: Archaludon|PRE|070|holofoil in Reverse Holof -> PRE|070|holofoil|pokeballpattern|610587 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Eevee - 074/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP074 | refused: unknown finish: Eevee|PRE|074|holofoil in Reverse Holofoil -> PRE|074|holofoil|pokeballpattern|610590 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Hoothoot - 077/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP077 | refused: unknown finish: Hoothoot|PRE|077|holofoil in Reverse Holofoi -> PRE|077|holofoil|pokeballpattern|610591 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Noctowl - 078/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP078-EX | refused: unknown finish: Noctowl|PRE|078|holofoil in Reverse Holofoil -> PRE|078|holofoil|pokeballpattern|610592 | 4.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Dunsparce - 079/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP079-NM | refused: unknown finish: Dunsparce|PRE|079|holofoil in Reverse Holofo -> PRE|079|holofoil|pokeballpattern|610593 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Miltank - 081/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP081-NM | refused: unknown finish: Miltank|PRE|081|holofoil in Reverse Holofoil -> PRE|081|holofoil|pokeballpattern|610595 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Miltank - 081/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP081-EX | refused: unknown finish: Miltank|PRE|081|holofoil in Reverse Holofoil -> PRE|081|holofoil|pokeballpattern|610595 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Buneary - 083/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP083-NM | refused: unknown finish: Buneary|PRE|083|holofoil in Reverse Holofoil -> PRE|083|holofoil|pokeballpattern|610596 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Lopunny - 084/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP084 | refused: unknown finish: Lopunny|PRE|084|holofoil in Reverse Holofoil -> PRE|084|holofoil|pokeballpattern|610597 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Fan Rotom - 085/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP085-NM | refused: unknown finish: Fan Rotom|PRE|085|holofoil in Reverse Holofo -> PRE|085|holofoil|pokeballpattern|610598 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Shaymin - 087/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP087-NM | refused: unknown finish: Shaymin|PRE|087|holofoil in Reverse Holofoil -> PRE|087|holofoil|pokeballpattern|610600 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Shaymin - 087/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP087-EX | refused: unknown finish: Shaymin|PRE|087|holofoil in Reverse Holofoil -> PRE|087|holofoil|pokeballpattern|610600 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Furfrou - 088/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP088-NM | refused: unknown finish: Furfrou|PRE|088|holofoil in Reverse Holofoil -> PRE|088|holofoil|pokeballpattern|610601 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Furfrou - 088/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP088-EX | refused: unknown finish: Furfrou|PRE|088|holofoil in Reverse Holofoil -> PRE|088|holofoil|pokeballpattern|610601 | 3.45
Pokemon - Scarlet & Violet - Prismatic Evolutions - Hawlucha - 089/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP089-NM | refused: unknown finish: Hawlucha|PRE|089|holofoil in Reverse Holofoi -> PRE|089|holofoil|pokeballpattern|610602 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Hawlucha - 089/131 - (Reverse Holo Poke Ball) | GD | PKMSC-SV8-5-RP089-GD | refused: unknown finish: Hawlucha|PRE|089|holofoil in Reverse Holofoi -> PRE|089|holofoil|pokeballpattern|610602 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Noibat - 090/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP090-NM | refused: unknown finish: Noibat|PRE|090|holofoil in Reverse Holofoil -> PRE|090|holofoil|pokeballpattern|610603 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Noibat - 090/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP090-EX | refused: unknown finish: Noibat|PRE|090|holofoil in Reverse Holofoil -> PRE|090|holofoil|pokeballpattern|610603 | 3.45
Pokemon - Scarlet & Violet - Prismatic Evolutions - Amarys - 093/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP093 | refused: unknown finish: Amarys|PRE|093|holofoil in Reverse Holofoil -> PRE|093|holofoil|pokeballpattern|610604 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Area Zero Underdepths - 094/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP094 | refused: unknown finish: Area Zero Underdepths|PRE|094|holofoil in Re -> PRE|094|holofoil|pokeballpattern|610605 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Binding Mochi - 095/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP095-NM | refused: unknown finish: Binding Mochi|PRE|095|holofoil in Reverse Ho -> PRE|095|holofoil|pokeballpattern|610606 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Binding Mochi - 095/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP095-EX | refused: unknown finish: Binding Mochi|PRE|095|holofoil in Reverse Ho -> PRE|095|holofoil|pokeballpattern|610606 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Black Belt's Training - 096/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP096 | refused: unknown finish: Black Belt's Training|PRE|096|holofoil in Re -> PRE|096|holofoil|pokeballpattern|610607 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Black Belt's Training - 097/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP097-NM | refused: unknown finish: Black Belt's Training|PRE|097|holofoil in Re -> PRE|097|holofoil|pokeballpattern|610608 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Black Belt's Training - 097/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP097-EX | refused: unknown finish: Black Belt's Training|PRE|097|holofoil in Re -> PRE|097|holofoil|pokeballpattern|610608 | 2.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Black Belt's Training - 098/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP098 | refused: unknown finish: Black Belt's Training|PRE|098|holofoil in Re -> PRE|098|holofoil|pokeballpattern|610609 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Black Belt's Training - 099/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP099-NM | refused: unknown finish: Black Belt's Training|PRE|099|holofoil in Re -> PRE|099|holofoil|pokeballpattern|610610 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Buddy-Buddy Poffin - 101/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP101-NM | refused: unknown finish: Buddy-Buddy Poffin|PRE|101|holofoil in Rever -> PRE|101|holofoil|pokeballpattern|610612 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Buddy-Buddy Poffin - 101/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP101-EX | refused: unknown finish: Buddy-Buddy Poffin|PRE|101|holofoil in Rever -> PRE|101|holofoil|pokeballpattern|610612 | 4.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Carmine - 103/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP103-NM | refused: unknown finish: Carmine|PRE|103|holofoil in Reverse Holofoil -> PRE|103|holofoil|pokeballpattern|610614 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Carmine - 103/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP103-EX | refused: unknown finish: Carmine|PRE|103|holofoil in Reverse Holofoil -> PRE|103|holofoil|pokeballpattern|610614 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Carmine - 103/131 - (Reverse Holo Poke Ball) | LP | PKMSC-SV8-5-RP103-LP | refused: unknown finish: Carmine|PRE|103|holofoil in Reverse Holofoil -> PRE|103|holofoil|pokeballpattern|610614 | 3.25
Pokemon - Scarlet & Violet - Prismatic Evolutions - Ciphermaniac's Codebreaking - 104/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP104 | refused: unknown finish: Ciphermaniac's Codebreaking|PRE|104|holofoil -> PRE|104|holofoil|pokeballpattern|610615 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Earthen Vessel - 106/131 - (Reverse Holo Poke Ball) | MT | PKMSC-SV8-5-RP106-MT | refused: unknown finish: Earthen Vessel|PRE|106|holofoil in Reverse H -> PRE|106|holofoil|pokeballpattern|610617 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Earthen Vessel - 106/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP106-NM | refused: unknown finish: Earthen Vessel|PRE|106|holofoil in Reverse H -> PRE|106|holofoil|pokeballpattern|610617 | 4.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Earthen Vessel - 106/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP106-EX | refused: unknown finish: Earthen Vessel|PRE|106|holofoil in Reverse H -> PRE|106|holofoil|pokeballpattern|610617 | 4.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Explorer's Guidance - 107/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP107-NM | refused: unknown finish: Explorer's Guidance|PRE|107|holofoil in Reve -> PRE|107|holofoil|pokeballpattern|610618 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Festival Grounds - 108/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP108-NM | refused: unknown finish: Festival Grounds|PRE|108|holofoil in Reverse -> PRE|108|holofoil|pokeballpattern|610619 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Friends in Paldea - 109/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP109-NM | refused: unknown finish: Friends in Paldea|PRE|109|holofoil in Revers -> PRE|109|holofoil|pokeballpattern|610620 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Friends in Paldea - 109/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP109-EX | refused: unknown finish: Friends in Paldea|PRE|109|holofoil in Revers -> PRE|109|holofoil|pokeballpattern|610620 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Glass Trumpet - 110/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP110-NM | refused: unknown finish: Glass Trumpet|PRE|110|holofoil in Reverse Ho -> PRE|110|holofoil|pokeballpattern|610621 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Glass Trumpet - 110/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP110-EX | refused: unknown finish: Glass Trumpet|PRE|110|holofoil in Reverse Ho -> PRE|110|holofoil|pokeballpattern|610621 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Glass Trumpet - 110/131 - (Reverse Holo Poke Ball) | PO | PKMSC-SV8-5-RP110-PO | refused: unknown finish: Glass Trumpet|PRE|110|holofoil in Reverse Ho -> PRE|110|holofoil|pokeballpattern|610621 | 2.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Haban Berry - 111/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP111-NM | refused: unknown finish: Haban Berry|PRE|111|holofoil in Reverse Holo -> PRE|111|holofoil|pokeballpattern|610622 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Haban Berry - 111/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP111-EX | refused: unknown finish: Haban Berry|PRE|111|holofoil in Reverse Holo -> PRE|111|holofoil|pokeballpattern|610622 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Janine's Secret Art - 112/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP112 | refused: unknown finish: Janine's Secret Art|PRE|112|holofoil in Reve -> PRE|112|holofoil|pokeballpattern|610623 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Kieran - 113/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP113 | refused: unknown finish: Kieran|PRE|113|holofoil in Reverse Holofoil -> PRE|113|holofoil|pokeballpattern|610624 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Lacey - 114/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP114-NM | refused: unknown finish: Lacey|PRE|114|holofoil in Reverse Holofoil -> PRE|114|holofoil|pokeballpattern|610625 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Lacey - 114/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP114-EX | refused: unknown finish: Lacey|PRE|114|holofoil in Reverse Holofoil -> PRE|114|holofoil|pokeballpattern|610625 | 2.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Larry's Skill - 115/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP115 | refused: unknown finish: Larry's Skill|PRE|115|holofoil in Reverse Ho -> PRE|115|holofoil|pokeballpattern|610626 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Ogre's Mask - 118/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP118 | refused: unknown finish: Ogre's Mask|PRE|118|holofoil in Reverse Holo -> PRE|118|holofoil|pokeballpattern|610627 | 0.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor Sada's Vitality - 120/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP120-NM | refused: unknown finish: Professor Sada's Vitality|PRE|120|holofoil i -> PRE|120|holofoil|pokeballpattern|610628 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor Sada's Vitality - 120/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP120-EX | refused: unknown finish: Professor Sada's Vitality|PRE|120|holofoil i -> PRE|120|holofoil|pokeballpattern|610628 | 3.75
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor Turo's Scenario - 121/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP121-NM | refused: unknown finish: Professor Turo's Scenario|PRE|121|holofoil i -> PRE|121|holofoil|pokeballpattern|610629 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor's Research [Professor Oak] - 122/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP122 | refused: unknown finish: Professor's Research (Professor Oak)|PRE|122 -> PRE|122|holofoil|pokeballpattern|610630 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor's Research [Professor Elm] - 123/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP123 | refused: unknown finish: Professor's Research|PRE|123|holofoil in Rev -> PRE|123|holofoil|pokeballpattern|610631 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor's Research [Professor Rowan] - 124/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP124 | refused: unknown finish: Professor's Research|PRE|124|holofoil in Rev -> PRE|124|holofoil|pokeballpattern|610632 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor's Research [Professor Sycamore] - 125/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP125-NM | refused: unknown finish: Professor's Research|PRE|125|holofoil in Rev -> PRE|125|holofoil|pokeballpattern|610633 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Professor's Research [Professor Sycamore] - 125/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP125-EX | refused: unknown finish: Professor's Research|PRE|125|holofoil in Rev -> PRE|125|holofoil|pokeballpattern|610633 | 1.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Rescue Board - 126/131 - (Reverse Holo Poke Ball) | MT | PKMSC-SV8-5-RP126-MT | refused: unknown finish: Rescue Board|PRE|126|holofoil in Reverse Hol -> PRE|126|holofoil|pokeballpattern|610634 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Rescue Board - 126/131 - (Reverse Holo Poke Ball) | NM | PKMSC-SV8-5-RP126-NM | refused: unknown finish: Rescue Board|PRE|126|holofoil in Reverse Hol -> PRE|126|holofoil|pokeballpattern|610634 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Rescue Board - 126/131 - (Reverse Holo Poke Ball) | EX | PKMSC-SV8-5-RP126-EX | refused: unknown finish: Rescue Board|PRE|126|holofoil in Reverse Hol -> PRE|126|holofoil|pokeballpattern|610634 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Roto-Stick - 127/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP127 | refused: unknown finish: Roto-Stick|PRE|127|holofoil in Reverse Holof -> PRE|127|holofoil|pokeballpattern|610635 | 2.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Techno Radar - 130/131 - (Reverse Holo Poke Ball) | Default Title | PKMSC-SV8-5-RP130 | refused: unknown finish: Techno Radar|PRE|130|holofoil in Reverse Hol -> PRE|130|holofoil|pokeballpattern|610636 | 3.95
Pokemon - Scarlet & Violet - Prismatic Evolutions - Regigigas - 086/131 - (Reverse Holo Master Ball) | NM | PKMSC-SV8-5-RM086-NM | refused: unknown finish: Regigigas|PRE|086|holofoil in Reverse Holofo -> PRE|086|holofoil|masterballpattern|610700 | 3.95
Pokemon - Scarlet & Violet - Black Bolt - Pansage (Reverse Holo Pokeball) - 004/086 | Default Title | PKMSC-SV10-5-BB-004-RHPB | refused: unknown finish: Pansage|BLK|004|holofoil in Reverse Holofoil -> BLK|004|holofoil|pokeballpattern|642698 | 2.95
Pokemon - Scarlet & Violet - Black Bolt - Karrablast (Reverse Holo Pokeball) - 009/086 | Default Title | PKMSC-SV10-5-BB-009-RHPB | refused: unknown finish: Karrablast|BLK|009|holofoil in Reverse Holof -> BLK|009|holofoil|pokeballpattern|642703 | 2.95
Pokemon - Scarlet & Violet - Black Bolt - Foongus (Reverse Holo Masterball) - 010/086 | Default Title | PKMSC-SV10-5-BB-010-RHMB | refused: unknown finish: Foongus|BLK|010|holofoil in Reverse Holofoil -> BLK|010|holofoil|masterballpattern|642632 | 9.95
Pokemon - Scarlet & Violet - Black Bolt - Victini (Reverse Holo Masterball) - 012/086 | Default Title | PKMSC-SV10-5-BB-012-RHMB | refused: unknown finish: Victini|BLK|012|holofoil in Reverse Holofoil -> BLK|012|holofoil|masterballpattern|642634 | 29.95
Pokemon - Scarlet & Violet - Black Bolt - Darumaka (Reverse Holo Pokeball) - 013/086 | Default Title | PKMSC-SV10-5-BB-013-RHPB | refused: unknown finish: Darumaka|BLK|013|holofoil in Reverse Holofoi -> BLK|013|holofoil|pokeballpattern|642707 | 2.95
Pokemon - Scarlet & Violet - Black Bolt - Darumaka (Reverse Holo Masterball) - 013/086 | Default Title | PKMSC-SV10-5-BB-013-RHMB | refused: unknown finish: Darumaka|BLK|013|holofoil in Reverse Holofoi -> BLK|013|holofoil|masterballpattern|642635 | 4.95
Pokemon - Scarlet & Violet - Black Bolt - Larvesta (Reverse Holo Pokeball) - 015/086 | Default Title | PKMSC-SV10-5-BB-015-RHPB | refused: unknown finish: Larvesta|BLK|015|holofoil in Reverse Holofoi -> BLK|015|holofoil|pokeballpattern|642712 | 2.95
Pokemon - Scarlet & Violet - Black Bolt - Panpour (Reverse Holo Masterball) - 017/086 | Default Title | PKMSC-SV10-5-BB-017-RHMB | refused: unknown finish: Panpour|BLK|017|holofoil in Reverse Holofoil -> BLK|017|holofoil|masterballpattern|642642 | 5.95
Pokemon - Scarlet & Violet - Black Bolt - Tympole (Reverse Holo Pokeball) - 019/086 | Default Title | PKMSC-SV10-5-BB-019-RHPB | refused: unknown finish: Tympole|BLK|019|holofoil in Reverse Holofoil -> BLK|019|holofoil|pokeballpattern|642716 | 2.95
Pokemon - Scarlet & Violet - Black Bolt - Tympole (Reverse Holo Masterball) - 019/086 | Default Title | PKMSC-SV10-5-BB-019-RHMB | refused: unknown finish: Tympole|BLK|019|holofoil in Reverse Holofoil -> BLK|019|holofoil|masterballpattern|642644 | 3.95
Pokemon - Scarlet & Violet - Black Bolt - Cubchoo (Reverse Holo Masterball) - 025/086 | Default Title | PKMSC-SV10-5-BB-025-RHMB | refused: unknown finish: Cubchoo|BLK|025|holofoil in Reverse Holofoil -> BLK|025|holofoil|masterballpattern|642650 | 5.95
Pokemon - Scarlet & Violet - Black Bolt - Golett (Reverse Holo Pokeball) - 042/086 | Default Title | PKMSC-SV10-5-BB-042-RHPB | refused: unknown finish: Golett|BLK|042|holofoil in Reverse Holofoil -> BLK|042|holofoil|pokeballpattern|642738 | 2.95
Pokemon - Scarlet & Violet - White Flare - Cottonee (Reverse Holo Pokeball) - 004/086 | Default Title | PKMSC-SV10-5-WF-004-RHPB | refused: unknown finish: Cottonee|WHT|004|holofoil in Reverse Holofoi -> WHT|004|holofoil|pokeballpattern|642365 | 2.95
Pokemon - Scarlet & Violet - White Flare - Shelmet (Reverse Holo Pokeball) - 008/086 | Default Title | PKMSC-SV10-5-WF-008-RHPB | refused: unknown finish: Shelmet|WHT|008|holofoil in Reverse Holofoil -> WHT|008|holofoil|pokeballpattern|642368 | 2.95
Pokemon - Scarlet & Violet - White Flare - Vanillite (Reverse Holo Pokeball) - 027/086 | Default Title | PKMSC-SV10-5-WF-027-RHPB | refused: unknown finish: Vanillite|WHT|027|holofoil in Reverse Holofo -> WHT|027|holofoil|pokeballpattern|642383 | 2.95
Pokemon - Scarlet & Violet - White Flare - Vanillite (Reverse Holo Masterball) - 027/086 | Default Title | PKMSC-SV10-5-WF-027-RHMB | refused: unknown finish: Vanillite|WHT|027|holofoil in Reverse Holofo -> WHT|027|holofoil|masterballpattern|642311 | 6.95
Pokemon - Scarlet & Violet - White Flare - Woobat (Reverse Holo Pokeball) - 036/086 | Default Title | PKMSC-SV10-5-WF-036-RHPB | refused: unknown finish: Woobat|WHT|036|holofoil in Reverse Holofoil -> WHT|036|holofoil|pokeballpattern|642391 | 2.95
Pokemon - Scarlet & Violet - White Flare - Yamask (Reverse Holo Pokeball) - 039/086 | Default Title | PKMSC-SV10-5-WF-039-RHPB | refused: unknown finish: Yamask|WHT|039|holofoil in Reverse Holofoil -> WHT|039|holofoil|pokeballpattern|642394 | 2.95
Pokemon - Scarlet & Violet - White Flare - Gothita (Reverse Holo Masterball) - 041/086 | Default Title | PKMSC-SV10-5-WF-041-RHMB | refused: unknown finish: Gothita|WHT|041|holofoil in Reverse Holofoil -> WHT|041|holofoil|masterballpattern|642324 | 4.95
Pokemon - Scarlet & Violet - White Flare - Roggenrola (Reverse Holo Pokeball) - 046/086 | Default Title | PKMSC-SV10-5-WF-046-RHPB | refused: unknown finish: Roggenrola|WHT|046|holofoil in Reverse Holof -> WHT|046|holofoil|pokeballpattern|642400 | 2.95
Pokemon - Scarlet & Violet - White Flare - Mienfoo (Reverse Holo Masterball) - 052/086 | Default Title | PKMSC-SV10-5-WF-052-RHMB | refused: unknown finish: Mienfoo|WHT|052|holofoil in Reverse Holofoil -> WHT|052|holofoil|masterballpattern|642334 | 3.95
Pokemon - Scarlet & Violet - White Flare - Scraggy (Reverse Holo Pokeball) - 057/086 | Default Title | PKMSC-SV10-5-WF-057-RHPB | refused: unknown finish: Scraggy|WHT|057|holofoil in Reverse Holofoil -> WHT|057|holofoil|pokeballpattern|642411 | 2.95
Pokemon - Scarlet & Violet - White Flare - Ferroseed (Reverse Holo Masterball) - 068/086 | Default Title | PKMSC-SV10-5-WF-068-RHMB | refused: unknown finish: Ferroseed|WHT|068|holofoil in Reverse Holofo -> WHT|068|holofoil|masterballpattern|642347 | 3.95
Pokemon - Scarlet & Violet - White Flare - Tool Scrapper (Reverse Holo Pokeball) - 085/086 | Default Title | PKMSC-SV10-5-WF-085-RHPB | refused: unknown finish: Tool Scrapper|WHT|085|holofoil in Reverse Ho -> WHT|085|holofoil|pokeballpattern|645190 | 1.45
Pokemon - Mega Evolution - Phantasmal Flames - Mega Heracross ex - 004/132 | NM | POKSC-ME2-004-NM | refused: unknown variant -> PFL|004|holofoil|662186 | 1.95
Pokemon - Mega Evolution - Phantasmal Flames - Nymble - 009/132 | Default Title | POKSC-ME2-009 | refused: unknown variant -> PFL|009|nonfoil|662203 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Lokix - 010/132 | Default Title | POKSC-ME2-010 | refused: unknown variant -> PFL|010|nonfoil|662176 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Mega Charizard X ex - 013/132 | NM | POKSC-ME2-013-NM | refused: unknown variant -> PFL|013|holofoil|662182 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Darumaka - 015/132 | Default Title | POKSC-ME2-015 | refused: unknown variant -> PFL|015|nonfoil|662147 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Darmanitan - 016/132 | Default Title | POKSC-ME2-016 | refused: unknown variant -> PFL|016|nonfoil|662146 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Oricorio ex - 018/132 | NM | POKSC-ME2-018-NM | refused: unknown variant -> PFL|018|holofoil|662206 | 1.75
Pokemon - Mega Evolution - Phantasmal Flames - Charcadet - 019/132 | Default Title | POKSC-ME2-019 | refused: unknown variant -> PFL|019|nonfoil|662142 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Ceruledge - 020/132 | Default Title | POKSC-ME2-020 | refused: unknown variant -> PFL|020|nonfoil|662141 | 0.25
Pokemon - Mega Evolution - Phantasmal Flames - Seel - 021/132 | Default Title | POKSC-ME2-021 | refused: unknown variant -> PFL|021|nonfoil|662226 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Swinub - 023/132 | Default Title | POKSC-ME2-023 | refused: unknown variant -> PFL|023|nonfoil|662230 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Piloswine - 024/132 | Default Title | POKSC-ME2-024 | refused: unknown variant -> PFL|024|nonfoil|662213 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Mamoswine - 025/132 | Default Title | POKSC-ME2-025 | refused: unknown variant -> PFL|025|nonfoil|662181 | 0.25
Pokemon - Mega Evolution - Phantasmal Flames - Prinplup - 028/132 | Default Title | POKSC-ME2-028 | refused: unknown variant -> PFL|028|nonfoil|662216 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Rotom ex - 029/132 | Default Title | POKSC-ME2-029 | refused: unknown variant -> PFL|029|holofoil|662220 | 2.95
Pokemon - Mega Evolution - Phantasmal Flames - Pawmi - 032/132 | Default Title | POKSC-ME2-032 | refused: unknown variant -> PFL|032|nonfoil|662210 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Pawmo - 033/132 | Default Title | POKSC-ME2-033 | refused: unknown variant -> PFL|033|nonfoil|662211 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Mismagius ex - 036/132 | Default Title | POKSC-ME2-036 | refused: unknown variant -> PFL|036|holofoil|662199 | 1.95
Pokemon - Mega Evolution - Phantasmal Flames - Mega Diancie ex - 041/132 | NM | POKSC-ME2-041-NM | refused: unknown variant -> PFL|041|holofoil|660379 | 1.95
Pokemon - Mega Evolution - Phantasmal Flames - Milcery - 043/132 | Default Title | POKSC-ME2-043 | refused: unknown variant -> PFL|043|nonfoil|662196 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Brambleghast - 047/132 | Default Title | POKSC-ME2-047 | refused: unknown variant -> PFL|047|nonfoil|662135 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Paldean Tauros - 048/132 | Default Title | POKSC-ME2-048 | refused: unknown variant -> PFL|048|nonfoil|662208 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Gligar - 049/132 | Default Title | POKSC-ME2-049 | refused: unknown variant -> PFL|049|nonfoil|662162 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Gliscor - 050/132 | Default Title | POKSC-ME2-050 | refused: unknown variant -> PFL|050|nonfoil|662163 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Mega Gengar ex - 056/132 | Default Title | POKSC-ME2-056 | refused: unknown variant -> PFL|056|holofoil|660380 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Honchkrow - 058/132 | Default Title | POKSC-ME2-058 | refused: unknown variant -> PFL|058|nonfoil|662169 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Mega Sharpedo ex - 061/132 | Default Title | POKSC-ME2-061 | refused: unknown variant -> PFL|061|holofoil|662191 | 2.95
Pokemon - Mega Evolution - Phantasmal Flames - Seviper - 062/132 | Default Title | POKSC-ME2-062 | refused: unknown variant -> PFL|062|nonfoil|660413 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Sandile - 064/132 | Default Title | POKSC-ME2-064 | refused: unknown variant -> PFL|064|nonfoil|662225 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Krookodile - 066/132 | Default Title | POKSC-ME2-066 | refused: unknown variant -> PFL|066|nonfoil|662174 | 0.25
Pokemon - Mega Evolution - Phantasmal Flames - Empoleon ex - 070/132 | NM | POKSC-ME2-070-NM | refused: unknown variant -> PFL|070|holofoil|662155 | 2.95
Pokemon - Mega Evolution - Phantasmal Flames - Bronzor - 071/132 | Default Title | POKSC-ME2-071 | refused: unknown variant -> PFL|071|nonfoil|662138 | 0.15
Pokemon - Mega Evolution - Phantasmal Flames - Bronzong - 072/132 | Default Title | POKSC-ME2-072 | refused: unknown variant -> PFL|072|nonfoil|662137 | 0.28
Pokemon - Mega Evolution - Phantasmal Flames - Togedemaru - 073/132 | Default Title | POKSC-ME2-073 | refused: unknown variant -> PFL|073|nonfoil|662232 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Archaludon - 075/132 | Default Title | POKSC-ME2-075 | refused: unknown variant -> PFL|075|nonfoil|662129 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Aipom - 078/132 | Default Title | POKSC-ME2-078 | refused: unknown variant -> PFL|078|nonfoil|662126 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Zigzagoon - 081/132 | Default Title | POKSC-ME2-081 | refused: unknown variant -> PFL|081|nonfoil|662246 | 0.18
Pokemon - Mega Evolution - Phantasmal Flames - Linoone - 082/132 | Default Title | POKSC-ME2-082 | refused: unknown variant -> PFL|082|nonfoil|662175 | 0.24
Pokemon - Mega Evolution - Phantasmal Flames - Blowtorch - 086/132 | Default Title | POKSC-ME2-086 | refused: unknown variant -> PFL|086|nonfoil|662132 | 0.45
Pokemon - Mega Evolution - Phantasmal Flames - Firebreather - 089/132 | Default Title | POKSC-ME2-089 | refused: unknown variant -> PFL|089|nonfoil|662157 | 0.45
Pokemon - Mega Evolution - Phantasmal Flames - Grimsley's Move - 090/132 | Default Title | POKSC-ME2-090 | refused: unknown variant -> PFL|090|nonfoil|660418 | 0.45
Pokemon - Mega Evolution - Phantasmal Flames - Punk Helmet - 092/132 | Default Title | POKSC-ME2-092 | refused: unknown variant -> PFL|092|nonfoil|660419 | 0.35
Pokemon - Mega Evolution - Phantasmal Flames - Sacred Charm - 093/132 | Default Title | POKSC-ME2-093 | refused: unknown variant -> PFL|093|nonfoil|662223 | 0.35
Pokemon - Mega Evolution - Phantasmal Flames - Wondrous Patch - 094/132 | Default Title | POKSC-ME2-094 | refused: unknown variant -> PFL|094|nonfoil|662241 | 0.45
Pokemon - Mega Evolution - Phantasmal Flames - Mega Charizard X ex - 109/132 | Default Title | POKSC-ME2-109 | refused: unknown variant -> PFL|109|holofoil|662183 | 29.95
Pokemon - Mega Evolution - Phantasmal Flames - Oricorio ex - 110/132 | Default Title | POKSC-ME2-110 | refused: unknown variant -> PFL|110|holofoil|662207 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Blowtorch - 117/132 | Default Title | POKSC-ME2-117 | refused: unknown variant -> PFL|117|holofoil|662133 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Punk Helmet - 121/132 | Default Title | POKSC-ME2-121 | refused: unknown variant -> PFL|121|holofoil|662218 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Sacred Charm - 122/132 | Default Title | POKSC-ME2-122 | refused: unknown variant -> PFL|122|holofoil|662224 | 3.95
Pokemon - Mega Evolution - Phantasmal Flames - Punk Helmet - 092/132 - (Reverse Holo) | Default Title | POKSC-ME2-092R | refused: unknown variant -> PFL|092|reverseholofoil|660419 | 0.55
```

unioncounty

```
Flutter Mane - Poke Ball Pattern (43) | Non-Foil / Near Mint | cc-sv8pt5-fluttermane-43-pokeballpattern-nm-nf | refused: several printings fit: Flutter Mane|PRE|043|holofoil in "Nor -> PRE|043|holofoil|pokeballpattern|610565 | 1.5
Machamp (8) | Holofoil / Light Played | cc-base1-machamp-8-lp-f | refused: aliasing detected ~ Machamp|BS|008|holofoil|English||rare||| -> PR-1840|008|1steditionholofoil|42425 | 7
Machamp (8) | Holofoil / Poor | cc-base1-machamp-8-po-f | refused: aliasing detected ~ Machamp|BS|008|holofoil|English||rare||| -> PR-1840|008|1steditionholofoil|42425 | 5
Machamp (8) | Holofoil / Played | cc-base1-machamp-8-pl-f | refused: aliasing detected ~ Machamp|BS|008|holofoil|English||rare||| -> PR-1840|008|1steditionholofoil|42425 | 6
Venusaur (15) | Holofoil / Poor | cc-base1-venusaur-15-po-f | refused: aliasing detected ~ Venusaur|BS|015|holofoil|English||holora -> BS|015|holofoil|42355 | 33.5
Gyarados (6) | Holofoil / Poor | cc-base1-gyarados-6-po-f | refused: landed on another printing: "BASE1" 6 "" on Gyarados|RUM|6|n -> BS|006|holofoil|42404 | 10.5
M Venusaur Ex (2) | Holofoil / Near Mint | cc-g1-mvenusaurex-2-nm-f | refused: aliasing detected ~ M Venusaur EX|EVO|2|holofoil|English||ul -> GEN|2|holofoil|113660 | 15
M Venusaur Ex (2) | Holofoil / Good | cc-g1-mvenusaurex-2-g-f | refused: aliasing detected ~ M Venusaur EX|EVO|2|holofoil|English||ul -> GEN|2|holofoil|113660 | 12
Mega Feraligatr Ex (36) | Non-Foil / Near Mint | cc-megp-megaferaligatrex-36-nm-nf | refused: several printings fit: Mega Feraligatr ex|MEP|036|holofoil i -> MEP|036|holofoil|692118 | 1.5
Fennekin (80) | Non-Foil / Near Mint | cc-megp-fennekin-80-nm-nf | refused: several printings fit: Fennekin|MEP|080|holofoil in "Normal" -> MEP|080|holofoil|694694 | 3
Charizard Ex (11) | Holofoil / Good | cc-g1-charizardex-11-g-f | refused: aliasing detected ~ Charizard EX|FLF|11|holofoil|English||ul -> GEN|11|holofoil|113669 | 21
Charizard Ex (11) | Holofoil / Light Played | cc-g1-charizardex-11-lp-f | refused: aliasing detected ~ Charizard EX|FLF|11|holofoil|English||ul -> GEN|11|holofoil|113669 | 18.5
Mega Meganium Ex (34) | Non-Foil / Near Mint | cc-megp-megameganiumex-34-nm-nf | refused: several printings fit: Mega Meganium ex|MEP|034|holofoil in  -> MEP|034|holofoil|692120 | 1.5
Fennekin - Pokemon Center Exclusive (80) | Non-Foil / Near Mint | cc-megp-fennekin-80-pokemoncenterexclusive-nm-nf | refused: several printings fit: Fennekin|MEP|080|holofoil in "Normal" -> MEP|080|holofoil|pokemoncenterexclusive|694695 | 27
Fennekin - Pokemon Center Exclusive (80) | Non-Foil / Excellent | cc-megp-fennekin-80-pokemoncenterexclusive-e-nf | refused: several printings fit: Fennekin|MEP|080|holofoil in "Normal" -> MEP|080|holofoil|pokemoncenterexclusive|694695 | 24.5
Doublade (67) | Non-Foil / Near Mint | cc-megp-doublade-67-nm-nf | refused: several printings fit: Doublade|MEP|067|holofoil in "Normal" -> MEP|067|holofoil|685497 | 7.5
Zarude (88) | Non-Foil / Near Mint | cc-megp-zarude-88-nm-nf | refused: several printings fit: Zarude|MEP|088|holofoil in "Normal" -> MEP|088|holofoil|706193 | 2
Mega Emboar Ex (35) | Non-Foil / Near Mint | cc-megp-megaemboarex-35-nm-nf | refused: several printings fit: Mega Emboar ex|MEP|035|holofoil in "N -> MEP|035|holofoil|692119 | 1.5
Venusaur Ex (1) | Holofoil / Near Mint | cc-g1-venusaurex-1-nm-f | refused: aliasing detected ~ Venusaur EX|EVO|1|holofoil|English||ultr -> GEN|1|holofoil|113659 | 10
Venusaur Ex (1) | Holofoil / Good | cc-g1-venusaurex-1-g-f | refused: aliasing detected ~ Venusaur EX|EVO|1|holofoil|English||ultr -> GEN|1|holofoil|113659 | 8
Bulbasaur (44) | Non-Foil / Good | cc-base1-bulbasaur-44-g-nf | refused: aliasing detected ~ Bulbasaur|BS|044|nonfoil|English||common -> BS|044|nonfoil|42387 | 5
Charmander (46) | Non-Foil / Near Mint | cc-base1-charmander-46-nm-nf | refused: aliasing detected ~ Charmander|BS|046|nonfoil|English||commo -> BS|046|nonfoil|42389 | 4
Clefairy (5) | Holofoil / Light Played | cc-base1-clefairy-5-lp-f | refused: aliasing detected ~ Clefairy|BS|005|holofoil|English||holora -> BS|005|holofoil|42393 | 26
Chansey (3) | Holofoil / Poor | cc-base1-chansey-3-po-f | refused: aliasing detected ~ Chansey|BS|003|holofoil|English||holorar -> BS|003|holofoil|42371 | 15.5
Chansey (3) | Holofoil / Played | cc-base1-chansey-3-pl-f | refused: aliasing detected ~ Chansey|BS|003|holofoil|English||holorar -> BS|003|holofoil|42371 | 19
Hitmonchan (7) | Holofoil / Good | cc-base1-hitmonchan-7-g-f | refused: aliasing detected ~ Hitmonchan|BS|007|holofoil|English||holo -> BS|007|holofoil|42415 | 10
Hitmonchan (7) | Holofoil / Light Played | cc-base1-hitmonchan-7-lp-f | refused: aliasing detected ~ Hitmonchan|BS|007|holofoil|English||holo -> BS|007|holofoil|42415 | 9
Hitmonchan (7) | Holofoil / Played | cc-base1-hitmonchan-7-pl-f | refused: aliasing detected ~ Hitmonchan|BS|007|holofoil|English||holo -> BS|007|holofoil|42415 | 7.5
Hitmonchan (7) | Holofoil / Poor | cc-base1-hitmonchan-7-po-f | refused: aliasing detected ~ Hitmonchan|BS|007|holofoil|English||holo -> BS|007|holofoil|42415 | 6.5
Lillie's Determination - Cosmos Holo (119) | Non-Foil / Near Mint | cc-pps-lilliesdetermination-119-cosmosholo-nm-nf | refused: several printings fit: Lillie's Determination|G22880|119|hol -> G22880|119|holofoil|cosmosholo|703856 | 2.5
Kadabra (32) | Non-Foil / Good | cc-base1-kadabra-32-g-nf | refused: aliasing detected ~ Kadabra|BS|032|nonfoil|English||uncommon -> BS|032|nonfoil|42374 | 3
Dragonair (18) | Non-Foil / Poor | cc-base1-dragonair-18-po-nf | refused: aliasing detected ~ Dragonair|BS|018|nonfoil|English||rare|| -> BS|018|nonfoil|42358 | 5
Dugtrio (19) | Non-Foil / Poor | cc-base1-dugtrio-19-po-nf | refused: aliasing detected ~ Dugtrio|BS|019|nonfoil|English||rare||42 -> BS|019|nonfoil|42359 | 5.5
Electabuzz (20) | Non-Foil / Good | cc-base1-electabuzz-20-g-nf | refused: aliasing detected ~ Electabuzz|BS|020|nonfoil|English||rare| -> BS|020|nonfoil|42361 | 9
Mega Greninja Ex (81) | Non-Foil / Near Mint | cc-megp-megagreninjaex-81-nm-nf | refused: several printings fit: Mega Greninja ex|MEP|081|holofoil in  -> MEP|081|holofoil|704879 | 2
Pikachu (58) | Non-Foil / Poor | cc-base1-pikachu-58-po-nf | refused: landed on another printing: "BASE1" 58 "" on Pikachu|PWCP|58 -> BS|058|nonfoil|42402 | 4
Ponyta - Uk Exclusive Promo (14) | Non-Foil / Good | cc-mcp-ponyta-14-ukexclusivepromo-g-nf | refused: several printings fit: Ponyta|MCAP|014|holofoil in "Normal" -> MCAP|014|holofoil|ukexclusivepromo|635612 | 30
Squirtle (63) | Non-Foil / Good | cc-base1-squirtle-63-g-nf | refused: aliasing detected ~ Squirtle|BS|063|nonfoil|English||common| -> BS|063|nonfoil|42408 | 6
Potion (94) | Non-Foil / Played | cc-base1-potion-94-pl-nf | refused: aliasing detected ~ Potion|BS|094|nonfoil|English||common||4 -> BS|094|nonfoil|42438 | 0.6
Rapidash (15) | Reverse Holo / Near Mint | cc-g1-rapidash-15-nm-rh | refused: aliasing detected ~ Rapidash|FLF|15|reverseholofoil|English| -> GEN|15|reverseholofoil|113673 | 3
```

### Refused to foreign (unpriced before and after) (589)

totalcards

```
Pokemon - Scarlet & Violet - Super Electric Breaker - Scovillain ex - 023/106 | Default Title | PKMJPSCSV8-023 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Super Electric Breaker - Palossand ex - 057/106 | Default Title | PKMJPSCSV8-057 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Super Electric Breaker - Koraidon - 069/106 | Default Title | PKMJPSCSV8-069 | refused: unknown variant -> foreign | 0.18
Pokemon - Scarlet & Violet - Super Electric Breaker - Scramble Switch - 095/106 | Default Title | PKMJPSCSV8-095 | refused: unknown variant -> foreign | 0.95
Pokemon - Scarlet & Violet - Super Electric Breaker - Gravity Mountain - 106/106 | Default Title | PKMJPSCSV8-106 | refused: unknown variant -> foreign | 0.18
Pokemon - Scarlet & Violet - Super Electric Breaker - Scovillain ex - 120/106 | Default Title | PKMJPSCSV8-120 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Super Electric Breaker - Slaking ex - 126/106 | Default Title | PKMJPSCSV8-126 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Super Electric Breaker - Clemont's Quick Wit - 128/106 | Default Title | PKMJPSCSV8-128 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Super Electric Breaker - Clemont's Quick Wit - 134/106 | Default Title | PKMJPSCSV8-134 | refused: unknown variant -> foreign | 7.45
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Eiscue ex - 020/108 | Default Title | PKMJPSCSV3-020 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Glimmora ex - 065/108 | Default Title | PKMJPSCSV3-065 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Revavroom ex - 085/108 | Default Title | PKMJPSCSV3-085 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Eiscue ex - 121/108 | Default Title | PKMJPSCSV3-121 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Eiscueex - 133/108 | Default Title | PKMJPSCSV3-133 | refused: unknown variant -> foreign | 7.95
Pokemon - Scarlet & Violet - Ruler of the Black Flame - Geeta - 137/108 | Default Title | PKMJPSCSV3-137 | refused: unknown variant -> foreign | 5.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Toedscruel ex - 019/190 | NM | PKMJPSCSV4A-019-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Espathra ex - 023/190 | Default Title | PKMJPSCSV4A-023 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wo-Chien ex - 024/190 | NM | PKMJPSCSV4A-024-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wo-Chien ex - 024/190 | EX | PKMJPSCSV4A-024-EX | refused: unknown variant -> foreign | 1.75
Pokemon - Scarlet & Violet - Shiny Treasure ex - Chi-Yu ex - 035/190 | Default Title | PKMJPSCSV4A-035 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Quaquaval ex - 043/190 | NM | PKMJPSCSV4A-043-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Quaquaval ex - 043/190 | LP | PKMJPSCSV4A-043-LP | refused: unknown variant -> foreign | 1.25
Pokemon - Scarlet & Violet - Shiny Treasure ex - Chien-Pao ex - 054/190 | Default Title | PKMJPSCSV4A-054 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Flittle - 093/190 | Default Title | PKMJPSCSV4A-093 | refused: unknown variant -> foreign | 0.28
Pokemon - Scarlet & Violet - Shiny Treasure ex - Glimmora ex - 111/190 | NM | PKMJPSCSV4A-111-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Ting-Lu ex - 113/190 | NM | PKMJPSCSV4A-113-NM | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Koraidon ex - 114/190 | Default Title | PKMJPSCSV4A-114 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Pawniard - 122/190 | Default Title | PKMJPSCSV4A-122 | refused: unknown variant -> foreign | 0.08
Pokemon - Scarlet & Violet - Shiny Treasure ex - Pidgeot ex - 139/190 | NM | PKMJPSCSV4A-139-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Squawkabilly ex - 154/190 | Default Title | PKMJPSCSV4A-154 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Letter of Encouragement - 162/190 | Default Title | PKMJPSCSV4A-162 | refused: unknown variant -> foreign | 0.18
Pokemon - Scarlet & Violet - Shiny Treasure ex - Paldean Student - 179/190 | Default Title | PKMJPSCSV4A-179 | refused: unknown variant -> foreign | 0.08
Pokemon - Scarlet & Violet - Shiny Treasure ex - Oddish - 191/190 | Default Title | PKMJPSCSV4A-191 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Scyther - 194/190 | Default Title | PKMJPSCSV4A-194 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Toedscool - 206/190 | Default Title | PKMJPSCSV4A-206 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Scovillain - 208/190 | Default Title | PKMJPSCSV4A-208 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wugtrio - 227/190 | Default Title | PKMJPSCSV4A-227 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Palafin - 229/190 | Default Title | PKMJPSCSV4A-229 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Baxcalibur - 235/190 | Default Title | PKMJPSCSV4A-235 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Toxtricity - 246/190 | Default Title | PKMJPSCSV4A-246 | refused: unknown variant -> foreign | 3.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Pawmo - 248/190 | Default Title | PKMJPSCSV4A-248 | refused: unknown variant -> foreign | 3.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wattrel - 250/190 | Default Title | PKMJPSCSV4A-250 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Flittle - 270/190 | Default Title | PKMJPSCSV4A-270 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Tinkatuff - 272/190 | Default Title | PKMJPSCSV4A-272 | refused: unknown variant -> foreign | 3.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Primeape - 277/190 | Default Title | PKMJPSCSV4A-277 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Glimmet - 286/190 | NM | PKMJPSCSV4A-286-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Bisharp - 293/190 | Default Title | PKMJPSCSV4A-293 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Maschiff - 295/190 | Default Title | PKMJPSCSV4A-295 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Scizor - 299/190 | Default Title | PKMJPSCSV4A-299 | refused: unknown variant -> foreign | 3.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Varoom - 300/190 | Default Title | PKMJPSCSV4A-300 | refused: unknown variant -> foreign | 0.65
Pokemon - Scarlet & Violet - Shiny Treasure ex - Pidgeotto - 305/190 | Default Title | PKMJPSCSV4A-305 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wingull - 311/190 | Default Title | PKMJPSCSV4A-311 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Flamigo - 319/190 | Default Title | PKMJPSCSV4A-319 | refused: unknown variant -> foreign | 0.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Forretress ex - 320/190 | Default Title | PKMJPSCSV4A-320 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Meowscarada ex - 321/190 | Default Title | PKMJPSCSV4A-321 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Toedscruel ex - 322/190 | Default Title | PKMJPSCSV4A-322 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Espathra ex - 323/190 | Default Title | PKMJPSCSV4A-323 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Skeledirge ex - 324/190 | Default Title | PKMJPSCSV4A-324 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Alakazam ex - 326/190 | Default Title | PKMJPSCSV4A-326 | refused: unknown variant -> foreign | 2.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Glimmora ex - 329/190 | Default Title | PKMJPSCSV4A-329 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Great Tusk ex - 330/190 | Default Title | PKMJPSCSV4A-330 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Paldean Clodsire ex - 332/190 | Default Title | PKMJPSCSV4A-332 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Iron Treads ex - 333/190 | Default Title | PKMJPSCSV4A-333 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Noivern ex - 334/190 | Default Title | PKMJPSCSV4A-334 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Pidgeot ex - 335/190 | Default Title | PKMJPSCSV4A-335 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Wigglytuff ex - 336/190 | Default Title | PKMJPSCSV4A-336 | refused: unknown variant -> foreign | 1.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Squawkabilly ex - 337/190 | Default Title | PKMJPSCSV4A-337 | refused: unknown variant -> foreign | 1.45
Pokemon - Scarlet & Violet - Shiny Treasure ex - Clive - 344/190 | Default Title | PKMJPSCSV4A-344 | refused: unknown variant -> foreign | 2.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Charizard ex - 349/190 | Default Title | PKMJPSCSV4A-349 | refused: unknown variant -> foreign | 169.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Arven - 353/190 | Default Title | PKMJPSCSV4A-353 | refused: unknown variant -> foreign | 8.95
Pokemon - Scarlet & Violet - Shiny Treasure ex - Koraidon ex - 360/190 | Default Title | PKMJPSCSV4A-360 | refused: unknown variant -> foreign | 7.95
Pokemon - Mega Evolution - Nihil Zero - Spinarak - 001/080 | Default Title | PKMJPSCM3-001 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Ariados - 002/080 | Default Title | PKMJPSCM3-002 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Snivy - 004/080 | Default Title | PKMJPSCM3-004 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Servine - 005/080 | Default Title | PKMJPSCM3-005 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Scatterbug - 007/080 | Default Title | PKMJPSCM3-007 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Spewpa - 008/080 | Default Title | PKMJPSCM3-008 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Vivillon - 009/080 | Default Title | PKMJPSCM3-009 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Dartrix - 011/080 | Default Title | PKMJPSCM3-011 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Decidueye ex - 012/080 | Default Title | PKMJPSCM3-012 | refused: unknown variant -> foreign | 1.45
Pokemon - Mega Evolution - Nihil Zero - Fletchinder - 013/080 | Default Title | PKMJPSCM3-013 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Salandit - 015/080 | Default Title | PKMJPSCM3-015 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Turtonator - 017/080 | Default Title | PKMJPSCM3-017 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Seel - 018/080 | Default Title | PKMJPSCM3-018 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Staryu - 020/080 | Default Title | PKMJPSCM3-020 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Volcanion - 024/080 | Default Title | PKMJPSCM3-024 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Mawile - 031/080 | Default Title | PKMJPSCM3-031 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Spritzee - 034/080 | Default Title | PKMJPSCM3-034 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Nosepass - 036/080 | Default Title | PKMJPSCM3-036 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Probopass - 037/080 | Default Title | PKMJPSCM3-037 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Hippopotas - 038/080 | Default Title | PKMJPSCM3-038 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Hippowdon - 039/080 | Default Title | PKMJPSCM3-039 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Binacle - 041/080 | Default Title | PKMJPSCM3-041 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Barbaracle - 042/080 | Default Title | PKMJPSCM3-042 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Skorupi - 050/080 | Default Title | PKMJPSCM3-050 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Drapion - 051/080 | Default Title | PKMJPSCM3-051 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Yveltal ex - 052/080 | Default Title | PKMJPSCM3-052 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Nihil Zero - Mega Skarmory ex - 054/080 | Default Title | PKMJPSCM3-054 | refused: unknown variant -> foreign | 1.45
Pokemon - Mega Evolution - Nihil Zero - Honedge - 055/080 | Default Title | PKMJPSCM3-055 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Doublade - 056/080 | Default Title | PKMJPSCM3-056 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Aegislash - 057/080 | Default Title | PKMJPSCM3-057 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Klefki - 058/080 | Default Title | PKMJPSCM3-058 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Rattata - 059/080 | Default Title | PKMJPSCM3-059 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Bunnelby - 063/080 | Default Title | PKMJPSCM3-063 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Diggersby - 064/080 | Default Title | PKMJPSCM3-064 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Fletchling - 065/080 | Default Title | PKMJPSCM3-065 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Furfrou - 066/080 | Default Title | PKMJPSCM3-066 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Energy Swatter - 067/080 | Default Title | PKMJPSCM3-067 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Antique Jaw Fossil - 068/080 | Default Title | PKMJPSCM3-068 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Antique Sail Fossil - 069/080 | Default Title | PKMJPSCM3-069 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Nihil Zero - Lumiose Galette - 071/080 | Default Title | PKMJPSCM3-071 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Core Memory - 072/080 | Default Title | PKMJPSCM3-072 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Tarragon - 073/080 | Default Title | PKMJPSCM3-073 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Naveen - 074/080 | Default Title | PKMJPSCM3-074 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Rosa's Encouragement - 075/080 | Default Title | PKMJPSCM3-075 | refused: unknown variant -> foreign | 0.28
Pokemon - Mega Evolution - Nihil Zero - Jacinthe - 076/080 | Default Title | PKMJPSCM3-076 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Lumiose City - 077/080 | Default Title | PKMJPSCM3-077 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Nihil Zero - Spewpa - 081/080 | Default Title | PKMJPSCM3-081 | refused: unknown variant -> foreign | 2.55
Pokemon - Mega Evolution - Nihil Zero - Talonflame - 083/080 | Default Title | PKMJPSCM3-083 | refused: unknown variant -> foreign | 2.95
Pokemon - Mega Evolution - Nihil Zero - Clefairy - 086/080 | Default Title | PKMJPSCM3-086 | refused: unknown variant -> foreign | 9.95
Pokemon - Mega Evolution - Nihil Zero - Tyrunt - 089/080 | Default Title | PKMJPSCM3-089 | refused: unknown variant -> foreign | 3.95
Pokemon - Mega Evolution - Nihil Zero - Drapion - 090/080 | Default Title | PKMJPSCM3-090 | refused: unknown variant -> foreign | 3.25
Pokemon - Mega Evolution - Nihil Zero - Salazzle ex - 094/080 | Default Title | PKMJPSCM3-094 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Nihil Zero - Yveltal ex - 098/080 | Default Title | PKMJPSCM3-098 | refused: unknown variant -> foreign | 4.95
Pokemon - Mega Evolution - Nihil Zero - Mega Skarmory ex - 099/080 | Default Title | PKMJPSCM3-099 | refused: unknown variant -> foreign | 4.95
Pokemon - Mega Evolution - Nihil Zero - Sacred Ash - 102/080 | Default Title | PKMJPSCM3-102 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Nihil Zero - Poké Pad - 103/080 | Default Title | PKMJPSCM3-103 | refused: unknown variant -> foreign | 2.95
Pokemon - Mega Evolution - Nihil Zero - Wondrous Patch - 104/080 | Default Title | PKMJPSCM3-104 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Nihil Zero - Lumiose City - 110/080 | Default Title | PKMJPSCM3-110 | refused: unknown variant -> foreign | 1.95
Pokemon - Gem Pack Vol.2 - Vaporeon - 02-01/14 | NM | POK-CBB2C-02-01/14-825313-NM | refused: no number in the title of "Vaporeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Vaporeon - 02-04/14 | NM | POK-CBB2C-02-04/14-825321-NM | refused: no number in the title of "Vaporeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Jolteon - 03-03/14 | NM | POK-CBB2C-03-03/14-825329-NM | refused: no number in the title of "Jolteon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Jolteon - 03-07/14 | NM | POK-CBB2C-03-07/14-825331-NM | refused: no number in the title of "Jolteon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Jolteon - 03-09/14 | NM | POK-CBB2C-03-09/14-825332-NM | refused: no number in the title of "Jolteon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Flareon - 04-01/14 | NM | POK-CBB2C-04-01/14-825349-NM | refused: no number in the title of "Flareon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Flareon - 04-03/14 | NM | POK-CBB2C-04-03/14-825350-NM | refused: no number in the title of "Flareon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Flareon - 04-09/14 | NM | POK-CBB2C-04-09/14-825353-NM | refused: no number in the title of "Flareon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Umbreon - 06-01/15 | NM | POK-CBB2C-06-01/15-825379-NM | refused: no number in the title of "Umbreon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Umbreon - 06-03/15 | NM | POK-CBB2C-06-03/15-825380-NM | refused: no number in the title of "Umbreon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Umbreon - 06-04/15 | NM | POK-CBB2C-06-04/15-825386-NM | refused: no number in the title of "Umbreon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Umbreon - 06-05/15 | NM | POK-CBB2C-06-05/15-825381-NM | refused: no number in the title of "Umbreon" -> foreign | 1.25
Pokemon - Gem Pack Vol.2 - Umbreon - 06-07/15 | NM | POK-CBB2C-06-07/15-825382-NM | refused: no number in the title of "Umbreon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Umbreon - 06-10/15 | NM | POK-CBB2C-06-10/15-825389-NM | refused: no number in the title of "Umbreon" -> foreign | 1.25
Pokemon - Gem Pack Vol.2 - Leafeon - 07-02/14 | NM | POK-CBB2C-07-02/14-825400-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-03/14 | NM | POK-CBB2C-07-03/14-825395-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-04/14 | NM | POK-CBB2C-07-04/14-825401-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-05/14 | NM | POK-CBB2C-07-05/14-825396-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-06/15 | NM | POK-CBB2C-07-06/15-825402-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-07/14 | NM | POK-CBB2C-07-07/14-825397-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-08/15 | NM | POK-CBB2C-07-08/15-825403-NM | refused: no number in the title of "Leafeon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Leafeon - 07-09/14 | NM | POK-CBB2C-07-09/14-825398-NM | refused: no number in the title of "Leafeon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Leafeon - 07-10/14 | NM | POK-CBB2C-07-10/14-825404-NM | refused: no number in the title of "Leafeon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Glaceon - 08-01/14 | NM | POK-CBB2C-08-01/14-825409-NM | refused: no number in the title of "Glaceon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Glaceon - 08-02/14 | NM | POK-CBB2C-08-02/14-825415-NM | refused: no number in the title of "Glaceon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Glaceon - 08-03/14 | NM | POK-CBB2C-08-03/14-825410-NM | refused: no number in the title of "Glaceon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Glaceon - 08-04/14 | NM | POK-CBB2C-08-04/14-825416-NM | refused: no number in the title of "Glaceon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Glaceon - 08-06/14 | NM | POK-CBB2C-08-06/14-825417-NM | refused: no number in the title of "Glaceon" -> foreign | 0.45
Pokemon - Gem Pack Vol.2 - Glaceon - 08-08/14 | NM | POK-CBB2C-08-08/14-825418-NM | refused: no number in the title of "Glaceon" -> foreign | 0.45
Pokemon - Gem Pack Vol.2 - Glaceon - 08-09/14 | NM | POK-CBB2C-08-09/14-825413-NM | refused: no number in the title of "Glaceon" -> foreign | 1.45
Pokemon - Gem Pack Vol.2 - Glaceon VMAX - 08-14/14 | NM | POK-CBB2C-08-14/14-825422-NM | refused: no number in the title of "Glaceon VMAX" -> foreign | 2.25
Pokemon - Gem Pack Vol.2 - Sylveon - 09-01/15 | NM | POK-CBB2C-09-01/15-825423-NM | refused: no number in the title of "Sylveon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Sylveon - 09-02/15 | NM | POK-CBB2C-09-02/15-825429-NM | refused: no number in the title of "Sylveon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Sylveon - 09-03/15 | NM | POK-CBB2C-09-03/15-825424-NM | refused: no number in the title of "Sylveon" -> foreign | 0.95
Pokemon - Gem Pack Vol.2 - Sylveon - 09-04/15 | NM | POK-CBB2C-09-04/15-825430-NM | refused: no number in the title of "Sylveon" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Floragato - 02-02/08 | NM | POK-CBB1C-02-02/08-806299-NM | refused: no number in the title of "Floragato" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Quaxly - 05-05/09 | NM | POK-CBB1C-05-05/09-806329-NM | refused: no number in the title of "Quaxly" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Quaxwell - 06-02/08 | NM | POK-CBB1C-06-02/08-806335-NM | refused: no number in the title of "Quaxwell" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Quaxwell - 06-06/08 | NM | POK-CBB1C-06-06/08-806339-NM | refused: no number in the title of "Quaxwell" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Sudowoodo - 11-02/05 | NM | POK-CBB1C-11-02/05-806367-NM | refused: no number in the title of "Sudowoodo" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Maschiff - 14-02/05 | NM | POK-CBB1C-14-02/05-806382-NM | refused: no number in the title of "Maschiff" -> foreign | 0.95
Pokemon - Gem Pack Vol.1 - Mega Ball - 17-03/04 | NM | POK-CBB1C-17-03/04-806398-NM | refused: no number in the title of "Mega Ball" -> foreign | 1.55
Pokemon - CS3B- Primordial Martial Arts - Torrent - Sandaconda V - 082/122 | NM | POK-CS3B-082-843852-NM | refused: unknown variant -> foreign | 1.25
Pokemon - CS3B- Primordial Martial Arts - Torrent - Passimian - 125/122 | NM | POK-CS3B-125-843897-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CS2a - Vivid Portrayals - Obsidian - Coalossal V - 060/115 | NM | POK-CS2A-060-845008-NM | refused: unknown variant -> foreign | 2.95
Pokemon - CS2a - Vivid Portrayals - Obsidian - Swanna - 117/115 | NM | POK-CS2A-117-845070-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CS2a - Vivid Portrayals - Obsidian - Cape of Toughness - 140/115 | NM | POK-CS2A-140-845093-NM | refused: unknown variant -> foreign | 2.45
Pokemon - CS4a - Nine Colors Gathering - Medicham V - 080/132 | NM | POK-CS4A-080-834440-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CS4a - Nine Colors Gathering - Umbreon V - 084/132 | NM | POK-CS4A-084-834444-NM | refused: unknown variant -> foreign | 2.95
Pokemon - CS4a - Nine Colors Gathering - Duraludon V - 106/132 | NM | POK-CS4A-106-834466-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CS4a - Nine Colors Gathering - Espeon V - 145/132 | NM | POK-CS4A-145-834505-NM | refused: unknown variant -> foreign | 4.95
Pokemon - CS4a - Nine Colors Gathering - Umbreon VMAX - 173/132 | NM | POK-CS4A-173-834536-NM | refused: unknown variant -> foreign | 599.95
Pokemon - Collect 151 - Kangaskhan ex - 115/151 | NM | POK-151C-115-819181-NM | refused: unknown variant -> foreign | 1.45
Pokemon - Collect 151 - Vileplume - 159/151 | NM | POK-151C-159-819224-NM | refused: unknown variant -> foreign | 4.95
Pokemon - Collect 151 - Blastoise ex - 176/151 | NM | POK-151C-176-819238-NM | refused: unknown variant -> foreign | 4.95
Pokemon - CSM1.5 - Battle Elite - Zeraora GX - 010/060 | NM | POK-CSM15-010-849014-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CSM2.5 - Striking Competition - Charizard & Braixen GX - 006/061 | LP | POK-CSM25-006-848688-LP | refused: unknown variant -> foreign | 12.95
Pokemon - CS4b - Nine Colors Gathering - Origin - Boltund VMAX - 045/132 | NM | POK-CS4B-045-834616-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CS4b - Nine Colors Gathering - Origin - Schoolboy - 151/132 | NM | POK-CS4B-151-834772-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CS6a - Azure Shadow - Roar - Regieleki V - 074/131 | NM | POK-CS6A-074-841543-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Gengar - 03-01/07 | NM | POK-CBB3C-03-01/07-850165-NM | refused: no number in the title of "Gengar" -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Gengar - 03-02/07 | NM | POK-CBB3C-03-02/07-850166-NM | refused: no number in the title of "Gengar" -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Absol - 08-02/07 | NM | POK-CBB3C-08-02/07-850201-NM | refused: no number in the title of "Absol" -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Absol - 08-05/07 | NM | POK-CBB3C-08-05/07-850204-NM | refused: no number in the title of "Absol" -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Absol - 08-06/07 | NM | POK-CBB3C-08-06/07-850205-NM | refused: no number in the title of "Absol" -> foreign | 0.95
Pokemon - Gem Pack Vol.3 - Lycanroc ex - 12-07/07 | NM | POK-CBB3C-12-07/07-850234-NM | refused: no number in the title of "Lycanroc ex" -> foreign | 0.75
Pokemon - CSV6 - True Mystery - Bombirdier ex - 112/128 | NM | POK-CSV6-112-858093-NM | refused: unknown variant -> foreign | 0.95
Pokemon - CSV6 - True Mystery - Bombirdier ex - 145/128 | NM | POK-CSV6-145-858127-NM | refused: unknown variant -> foreign | 2.95
Pokemon - CS5a - Brave Enchanting Stars - Brave - Hisuian Samurott VSTAR - 086/127 | NM | POK-CS5A-086-842115-NM | refused: unknown variant -> foreign | 1.25
Pokemon - CS5a - Brave Enchanting Stars - Brave - Cyllene - 165/127 | NM | POK-CS5A-165-842192-NM | refused: unknown variant -> foreign | 2.95
Pokemon - CS6b - Azure Shadow - Pursuit - Whimsicott V - 041/131 | NM | POK-CS6B-041-841694-NM | refused: unknown variant -> foreign | 2.95
Pokemon - CS6b - Azure Shadow - Pursuit - Whimsicott VSTAR - 042/131 | NM | POK-CS6B-042-841695-NM | refused: unknown variant -> foreign | 1.55
Pokemon - CS6b - Azure Shadow - Pursuit - Skuntank V - 088/131 | NM | POK-CS6B-088-841748-NM | refused: unknown variant -> foreign | 1.25
Pokemon - CS6b - Azure Shadow - Pursuit - Drapion VSTAR - 090/131 | NM | POK-CS6B-090-841750-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CS5b - Brave Enchanting Stars - Charm - Origin Forme Palkia V - 050/128 | NM | POK-CS5B-050-842456-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CSV5 - Dark Crystal Blaze - Toedscruel ex - 010 | Default Title | POK-CSV5-010-848387 | refused: unknown variant -> foreign | 1.45
Pokemon - CSV5 - Dark Crystal Blaze - Glimmora ex - 073 | Default Title | POK-CSV5-073-848491 | refused: unknown variant -> foreign | 0.95
Pokemon - CSV5 - Dark Crystal Blaze - Aegislash ex - 101 | Default Title | POK-CSV5-101-848564 | refused: unknown variant -> foreign | 1.95
Pokemon - CSV5 - Dark Crystal Blaze - Toxtricity ex - 143 | Default Title | POK-CSV5-143-848633 | refused: unknown variant -> foreign | 0.95
Pokemon - CSV5 - Dark Crystal Blaze - Glimmora ex - 144 | Default Title | POK-CSV5-144-848634 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Abyss Eye - Grubbin - 002/081 | Default Title | POK-M5-002-888186 | refused: landed on another printing: "Mega Evolution - Abyss Eye" 002 -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Fomantis - 003/081 | Default Title | POK-M5-003-888227 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Lurantis ex - 004/081 | Default Title | POK-M5-004-888240 | refused: unknown variant -> foreign | 1.45
Pokemon - Mega Evolution - Abyss Eye - Poltchageist - 005/081 | Default Title | POK-M5-005-888241 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Sinistcha - 006/081 | Default Title | POK-M5-006-888243 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Heatran - 007/081 | Default Title | POK-M5-007-888244 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Sizzlipede - 008/081 | Default Title | POK-M5-008-888245 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Centiskorch - 009/081 | Default Title | POK-M5-009-888246 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Charcadet - 010/081 | Default Title | POK-M5-010-888247 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Seaking - 013/081 | Default Title | POK-M5-013-888250 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Relicanth - 016/081 | Default Title | POK-M5-016-888253 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Popplio - 017/081 | Default Title | POK-M5-017-888255 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Brionne - 018/081 | Default Title | POK-M5-018-888257 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Finizen - 020/081 | Default Title | POK-M5-020-888262 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Palafin - 021/081 | Default Title | POK-M5-021-888263 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Electrike - 022/081 | Default Title | POK-M5-022-888264 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Manectric - 023/081 | Default Title | POK-M5-023-888265 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Charjabug - 024/081 | Default Title | POK-M5-024-888266 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Vikavolt - 025/081 | Default Title | POK-M5-025-888267 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Miraidon - 027/081 | Default Title | POK-M5-027-888270 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Jynx - 030/081 | Default Title | POK-M5-030-888273 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Shuppet - 031/081 | Default Title | POK-M5-031-888274 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Litwick - 034/081 | Default Title | POK-M5-034-888277 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Lampent - 035/081 | Default Title | POK-M5-035-888278 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Mega Chandelure ex - 036/081 | Default Title | POK-M5-036-888279 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Abyss Eye - Dhelmise - 037/081 | Default Title | POK-M5-037-888280 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Marshadow - 038/081 | Default Title | POK-M5-038-888281 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Annihilape - 039/081 | Default Title | POK-M5-039-888283 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Mankey - 040/081 | Default Title | POK-M5-040-888285 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Primeape - 041/081 | Default Title | POK-M5-041-888286 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Cranidos - 042/081 | Default Title | POK-M5-042-888297 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Rampardos ex - 043/081 | Default Title | POK-M5-043-888298 | refused: unknown variant -> foreign | 1.45
Pokemon - Mega Evolution - Abyss Eye - Drilbur - 044/081 | Default Title | POK-M5-044-888299 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Koraidon - 045/081 | Default Title | POK-M5-045-888300 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Vullaby - 047/081 | Default Title | POK-M5-047-888302 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Mandibuzz - 048/081 | Default Title | POK-M5-048-888303 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Inkay - 049/081 | Default Title | POK-M5-049-888304 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Malamar - 050/081 | Default Title | POK-M5-050-888305 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Nickit - 051/081 | Default Title | POK-M5-051-888306 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Thievul - 052/081 | Default Title | POK-M5-052-888307 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Zarude - 054/081 | Default Title | POK-M5-054-888310 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Maschiff - 055/081 | Default Title | POK-M5-055-888311 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Mabosstiff - 056/081 | Default Title | POK-M5-056-888313 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Skarmory - 058/081 | Default Title | POK-M5-058-888318 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Shieldon - 059/081 | Default Title | POK-M5-059-888321 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Bronzor - 061/081 | Default Title | POK-M5-061-888324 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Bronzong - 062/081 | Default Title | POK-M5-062-888325 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Pikipek - 064/081 | Default Title | POK-M5-064-888328 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Trumbeak - 065/081 | Default Title | POK-M5-065-888329 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Toucannon - 066/081 | Default Title | POK-M5-066-888330 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Type: Null - 067/081 | Default Title | POK-M5-067-888334 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Bombirdier - 069/081 | Default Title | POK-M5-069-888337 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Dark Bell - 070/081 | Default Title | POK-M5-070-888339 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Antique Skull Fossil - 071/081 | Default Title | POK-M5-071-888343 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Antique Armor Fossil - 072/081 | Default Title | POK-M5-072-888344 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Terrific Bomb - 073/081 | Default Title | POK-M5-073-888345 | refused: unknown card name -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Retry Badge - 074/081 | Default Title | POK-M5-074-888346 | refused: unknown card name -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Gladion's Showdown - 076/081 | Default Title | POK-M5-076-888348 | refused: unknown card name -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Rust Syndicate Grunt - 077/081 | Default Title | POK-M5-077-888349 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Gwynn - 078/081 | Default Title | POK-M5-078-888350 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Abyss Eye - Fossil Excavation Site - 079/081 | Default Title | POK-M5-079-888351 | refused: unknown card name -> foreign | 0.08
Pokemon - Mega Evolution - Abyss Eye - Fomantis - 082/081 | Default Title | POK-M5-082-888627 | refused: unknown variant -> foreign | 3.95
Pokemon - Mega Evolution - Abyss Eye - Slowbro - 087/081 | Default Title | POK-M5-087-888632 | refused: unknown variant -> foreign | 3.45
Pokemon - Mega Evolution - Abyss Eye - Zarude - 090/081 | Default Title | POK-M5-090-888635 | refused: unknown variant -> foreign | 1.45
Pokemon - Mega Evolution - Abyss Eye - Energy Switch - 103/081 | Default Title | POK-M5-103-888648 | refused: unknown variant -> foreign | 2.95
Pokemon - Gem Pack Vol.5 - Magneton - 03-01/07 | Default Title | POK-CBB5C-03-01/07-884476 | refused: no number in the title of "Magneton" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Magneton - 03-05/07 | Default Title | POK-CBB5C-03-05/07-884482 | refused: no number in the title of "Magneton" -> foreign | 1.45
Pokemon - Gem Pack Vol.5 - Chansey - 04-02/07 | Default Title | POK-CBB5C-04-02/07-884490 | refused: no number in the title of "Chansey" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Horsea - 05-01/07 | Default Title | POK-CBB5C-05-01/07-884505 | refused: no number in the title of "Horsea" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Horsea - 05-02/07 | Default Title | POK-CBB5C-05-02/07-884506 | refused: no number in the title of "Horsea" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Sunflora - 06-01/07 | Default Title | POK-CBB5C-06-01/07-884513 | refused: no number in the title of "Sunflora" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Sunflora - 06-02/07 | Default Title | POK-CBB5C-06-02/07-884514 | refused: no number in the title of "Sunflora" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Sunflora - 06-04/07 | Default Title | POK-CBB5C-06-04/07-884516 | refused: no number in the title of "Sunflora" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Skarmory - 07-01/07 | Default Title | POK-CBB5C-07-01/07-884520 | refused: no number in the title of "Skarmory" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Skarmory - 07-04/07 | Default Title | POK-CBB5C-07-04/07-884523 | refused: no number in the title of "Skarmory" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Houndoom - 08-01/07 | Default Title | POK-CBB5C-08-01/07-884527 | refused: no number in the title of "Houndoom" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Phanpy - 09-01/07 | Default Title | POK-CBB5C-09-01/07-884534 | refused: no number in the title of "Phanpy" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Phanpy - 09-02/07 | Default Title | POK-CBB5C-09-02/07-884535 | refused: no number in the title of "Phanpy" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Vibrava - 10-07/07 | Default Title | POK-CBB5C-10-07/07-884547 | refused: no number in the title of "Vibrava" -> foreign | 3.95
Pokemon - Gem Pack Vol.5 - Chimecho - 11-01/07 | Default Title | POK-CBB5C-11-01/07-884548 | refused: no number in the title of "Chimecho" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Chimecho - 11-07/07 | Default Title | POK-CBB5C-11-07/07-884554 | refused: no number in the title of "Chimecho" -> foreign | 4.95
Pokemon - Gem Pack Vol.5 - Spheal - 12-01/07 | Default Title | POK-CBB5C-12-01/07-884555 | refused: no number in the title of "Spheal" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Spheal - 12-06/07 | Default Title | POK-CBB5C-12-06/07-884560 | refused: no number in the title of "Spheal" -> foreign | 2.45
Pokemon - Gem Pack Vol.5 - Latios - 13-01/07 | Default Title | POK-CBB5C-13-01/07-884562 | refused: no number in the title of "Latios" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Timburr - 14-02/07 | Default Title | POK-CBB5C-14-02/07-884570 | refused: no number in the title of "Timburr" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Timburr - 14-05/07 | Default Title | POK-CBB5C-14-05/07-884575 | refused: no number in the title of "Timburr" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Stunfisk - 16-01/07 | Default Title | POK-CBB5C-16-01/07-884591 | refused: no number in the title of "Stunfisk" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Stunfisk - 16-02/07 | Default Title | POK-CBB5C-16-02/07-884592 | refused: no number in the title of "Stunfisk" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Stunfisk - 16-03/07 | Default Title | POK-CBB5C-16-03/07-884593 | refused: no number in the title of "Stunfisk" -> foreign | 0.45
Pokemon - Gem Pack Vol.5 - Braviary - 17-02/07 | Default Title | POK-CBB5C-17-02/07-884599 | refused: no number in the title of "Braviary" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Braviary - 17-04/07 | Default Title | POK-CBB5C-17-04/07-884601 | refused: no number in the title of "Braviary" -> foreign | 0.45
Pokemon - Gem Pack Vol.5 - Braviary - 17-05/07 | Default Title | POK-CBB5C-17-05/07-884602 | refused: no number in the title of "Braviary" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Braviary - 17-07/07 | Default Title | POK-CBB5C-17-07/07-884605 | refused: no number in the title of "Braviary" -> foreign | 12.95
Pokemon - Gem Pack Vol.5 - Vivillon - 18-02/07 | Default Title | POK-CBB5C-18-02/07-884608 | refused: no number in the title of "Vivillon" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Raboot - 19-01/07 | Default Title | POK-CBB5C-19-01/07-884614 | refused: no number in the title of "Raboot" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Raboot - 19-02/07 | Default Title | POK-CBB5C-19-02/07-884615 | refused: no number in the title of "Raboot" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Applin - 20-01/07 | Default Title | POK-CBB5C-20-01/07-884622 | refused: no number in the title of "Applin" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Applin - 20-04/07 | Default Title | POK-CBB5C-20-04/07-884625 | refused: no number in the title of "Applin" -> foreign | 0.45
Pokemon - Gem Pack Vol.5 - Milcery - 21-01/07 | Default Title | POK-CBB5C-21-01/07-884629 | refused: no number in the title of "Milcery" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Milcery - 21-02/07 | Default Title | POK-CBB5C-21-02/07-884630 | refused: no number in the title of "Milcery" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Milcery - 21-05/07 | Default Title | POK-CBB5C-21-05/07-884633 | refused: no number in the title of "Milcery" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Floragato - 22-01/07 | Default Title | POK-CBB5C-22-01/07-884636 | refused: no number in the title of "Floragato" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Floragato - 22-02/07 | Default Title | POK-CBB5C-22-02/07-884637 | refused: no number in the title of "Floragato" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Crocalor - 23-07/07 | Default Title | POK-CBB5C-23-07/07-884649 | refused: no number in the title of "Crocalor" -> foreign | 10.95
Pokemon - Gem Pack Vol.5 - Quaxwell - 24-03/07 | Default Title | POK-CBB5C-24-03/07-884652 | refused: no number in the title of "Quaxwell" -> foreign | 0.45
Pokemon - Gem Pack Vol.5 - Ceruledge - 25-01/07 | Default Title | POK-CBB5C-25-01/07-884657 | refused: no number in the title of "Ceruledge" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Ceruledge - 25-05/07 | Default Title | POK-CBB5C-25-05/07-884661 | refused: no number in the title of "Ceruledge" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Wattrel - 26-01/07 | Default Title | POK-CBB5C-26-01/07-884664 | refused: no number in the title of "Wattrel" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Wattrel - 26-02/07 | Default Title | POK-CBB5C-26-02/07-884665 | refused: no number in the title of "Wattrel" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Wattrel - 26-05/07 | Default Title | POK-CBB5C-26-05/07-884668 | refused: no number in the title of "Wattrel" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Cetitan - 27-05/07 | Default Title | POK-CBB5C-27-05/07-884675 | refused: no number in the title of "Cetitan" -> foreign | 0.65
Pokemon - Gem Pack Vol.5 - Tatsugiri - 28-01/07 | Default Title | POK-CBB5C-28-01/07-884685 | refused: no number in the title of "Tatsugiri" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Tatsugiri - 28-02/07 | Default Title | POK-CBB5C-28-02/07-884686 | refused: no number in the title of "Tatsugiri" -> foreign | 0.28
Pokemon - Gem Pack Vol.5 - Tatsugiri - 28-05/07 | Default Title | POK-CBB5C-28-05/07-884689 | refused: no number in the title of "Tatsugiri" -> foreign | 0.65
Pokemon - Brilliant Illusions - Decidueye - 016/207 | Default Title | POK-CSV8-016-876998 | refused: unknown variant -> foreign | 0.95
Pokemon - Brilliant Illusions - Wellspring Mask Ogerpon ex - 067/207 | Default Title | POK-CSV8-067-877049 | refused: unknown variant -> foreign | 0.95
Pokemon - Brilliant Illusions - Okidogi ex - 133/207 | Default Title | POK-CSV8-133-877124 | refused: unknown variant -> foreign | 0.75
Pokemon - Brilliant Illusions - Blissey ex - 165/207 | Default Title | POK-CSV8-165-877156 | refused: unknown variant -> foreign | 3.95
Pokemon - Brilliant Illusions - Larvesta - 208/207 | Default Title | POK-CSV8-208-877199 | refused: unknown variant -> foreign | 3.95
Pokemon - Brilliant Illusions - Feebas - 209/207 | Default Title | POK-CSV8-209-877200 | refused: unknown variant -> foreign | 6.95
Pokemon - Brilliant Illusions - Cornerstone Mask Ogerpon ex - 246/207 | Default Title | POK-CSV8-246-877237 | refused: unknown variant -> foreign | 7.95
Pokemon - Gem Pack Vol.4 - Chatot - 10-07/07 | Default Title | POK-CBB4C-10-07/07-871667 | refused: no number in the title of "Chatot" -> foreign | 5.95
Pokemon - Gem Pack Vol.4 - Charjabug - 21-02/07 | Default Title | POK-CBB4C-21-02/07-871739 | refused: no number in the title of "Charjabug" -> foreign | 0.95
Pokemon - Gem Pack Vol.4 - Meltan - 24-07/07 | Default Title | POK-CBB4C-24-07/07-871765 | refused: no number in the title of "Meltan" -> foreign | 3.45
Pokemon - Blade Awakened - Magcargo ex - 035/204 | Default Title | POK-CSV7-035-866666 | refused: unknown variant -> foreign | 1.95
Pokemon - Blade Awakened - Iron Boulder ex - 134/204 | Default Title | POK-CSV7-134-867056 | refused: unknown variant -> foreign | 0.75
Pokemon - Blade Awakened - Explorer's Guidance - 232/204 | Default Title | POK-CSV7-232-867154 | refused: unknown variant -> foreign | 4.95
Pokemon - CSV9: Stellar Crystal - Durant ex - 001/208 | NM | POK-CSV9-001-887724-NM | refused: unknown variant -> foreign | 0.45
Pokemon - CSV9: Stellar Crystal - Hydrapple ex - 001/208 | NM | POK-CSV9-001-887731-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CSV9: Stellar Crystal - Sinistcha ex - 001/208 | NM | POK-CSV9-001-887738-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CSV9: Stellar Crystal - Cinderace ex - 001/208 | NM | POK-CSV9-001-887747-NM | refused: unknown variant -> foreign | 0.95
Pokemon - CSV9: Stellar Crystal - Galvantula ex - 001/208 | NM | POK-CSV9-001-887782-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CSV9: Stellar Crystal - Galvantula ex - 001/208 | EX | POK-CSV9-001-887782-EX | refused: unknown variant -> foreign | 1.75
Pokemon - CSV9: Stellar Crystal - Koraidon - 112/208 | NM | POK-CSV9-001-887832-NM | refused: unknown variant -> foreign | 0.75
Pokemon - CSV9: Stellar Crystal - Zacian ex - 001/208 | NM | POK-CSV9-001-887859-NM | refused: unknown variant -> foreign | 0.95
Pokemon - CSV9: Stellar Crystal - Alolan Exeggutor ex - 001/208 | NM | POK-CSV9-001-887864-NM | refused: unknown variant -> foreign | 1.75
Pokemon - CSV9: Stellar Crystal - Tatsugiri ex - 001/208 | NM | POK-CSV9-001-887872-NM | refused: unknown variant -> foreign | 1.45
Pokemon - CSV9: Stellar Crystal - Cyclizar ex - 001/208 | NM | POK-CSV9-001-887893-NM | refused: unknown variant -> foreign | 0.45
Pokemon - CSV9: Stellar Crystal - Energy Search Pro - 001/208 | NM | POK-CSV9-001-887896-NM | refused: unknown variant -> foreign | 0.95
Pokemon - CSV9: Stellar Crystal - Brilliant Blender - 001/208 | NM | POK-CSV9-001-887903-NM | refused: unknown variant -> foreign | 1.25
Pokemon - CSV9: Stellar Crystal - Precious Trolley - 001/208 | NM | POK-CSV9-001-887906-NM | refused: unknown variant -> foreign | 3.95
Pokemon - CSV9: Stellar Crystal - Miracle Headset - 001/208 | NM | POK-CSV9-001-887907-NM | refused: unknown variant -> foreign | 1.75
Pokemon - CSV9: Stellar Crystal - Megaton Blower - 001/208 | NM | POK-CSV9-001-887908-NM | refused: unknown variant -> foreign | 0.75
Pokemon - CSV9: Stellar Crystal - Cresselia - 001/208 | NM | POK-CSV9-001-887931-NM | refused: unknown variant -> foreign | 1.95
Pokemon - CSV9: Stellar Crystal - Archaludon - 001/208 | NM | POK-CSV9-001-887933-NM | refused: unknown variant -> foreign | 2.95
Pokemon - VMAX Rising - Rillaboom VMAX - 09/070 | Default Title | POK-S1A-0000009-466539 | refused: unknown variant -> foreign | 4.95
Pokemon - Terastal Grand Gathering - Leafeon ex - 006/208 | NM | POK-CSV9.5-006-892285-NM | refused: unknown variant -> foreign | 1.25
Pokemon - Terastal Grand Gathering - Teal Mask Ogerpon ex - 021/208 | NM | POK-CSV9.5-021-892304-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Garchomp ex - 045/208 | NM | POK-CSV9.5-045-892329-NM | refused: unknown variant -> foreign | 1.45
Pokemon - Terastal Grand Gathering - Palafin ex - 052/208 | NM | POK-CSV9.5-052-892336-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Wellspring Mask Ogerpon ex - 056/208 | NM | POK-CSV9.5-056-892340-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Iron Hands ex - 060/208 | NM | POK-CSV9.5-060-892344-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Iron Valiant ex - 081/208 | NM | POK-CSV9.5-081-892475-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Iron Crown ex - 085/208 | NM | POK-CSV9.5-085-892479-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Sandy Shocks ex - 099/208 | NM | POK-CSV9.5-099-892495-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Cornerstone Mask Ogerpon ex - 102/208 | NM | POK-CSV9.5-102-892498-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Umbreon ex - 104/208 | NM | POK-CSV9.5-104-892500-NM | refused: unknown variant -> foreign | 1.95
Pokemon - Terastal Grand Gathering - Pecharunt ex - 116/208 | NM | POK-CSV9.5-116-892512-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Raging Bolt ex - 138/208 | NM | POK-CSV9.5-138-892534-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Terapagos ex - 156/208 | NM | POK-CSV9.5-156-892552-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Bloodmoon Ursaluna ex - 154/208 | NM | POK-CSV9.5-154-892550-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Gholdengo ex - 131/208 | NM | POK-CSV9.5-131-892527-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Dragapult ex - 134/208 | NM | POK-CSV9.5-134-892530-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Treasure Tracker - 166/208 | NM | POK-CSV9.5-166-892562-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Maximum Belt - 179/208 | NM | POK-CSV9.5-179-892575-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Earthen Vessel - 162/208 | NM | POK-CSV9.5-162-892558-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Terastal Grand Gathering - Eevee ex - 245/208 | NM | POK-CSV9.5-245-892643-NM | refused: unknown variant -> foreign | 23.95
Pokemon - Terastal Grand Gathering - Legacy Energy - 208/208 | NM | POK-CSV9.5-208-892604-NM | refused: unknown variant -> foreign | 0.95
Pokemon - Gem 6 - Alolan Dugtrio - 01-01/07 | NM | POKSC-CBB6C-01-01/07-902019-NM | refused: no number in the title of "Alolan Dugtrio" -> foreign | 0.1
Pokemon - Gem 6 - Alolan Dugtrio - 01-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-01-02/07-902020-NM | refused: no number in the title of "Alolan Dugtrio" -> foreign | 0.09
Pokemon - Gem 6 - Exeggcute - 03-01/07 | NM | POKSC-CBB6C-03-01/07-902033-NM | refused: no number in the title of "Exeggcute" -> foreign | 0.1
Pokemon - Gem 6 - Exeggcute - 03-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-03-02/07-902034-NM | refused: no number in the title of "Exeggcute" -> foreign | 0.09
Pokemon - Gem 6 - Exeggcute - 03-03/07 | NM | POKSC-CBB6C-03-03/07-902035-NM | refused: no number in the title of "Exeggcute" -> foreign | 0.1
Pokemon - Gem 6 - Exeggcute - 03-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-03-05/07-902037-NM | refused: no number in the title of "Exeggcute" -> foreign | 0.12
Pokemon - Gem 6 - Ledian - 04-01/07 | NM | POKSC-CBB6C-04-01/07-902040-NM | refused: no number in the title of "Ledian" -> foreign | 0.1
Pokemon - Gem 6 - Slakoth - 05-01/07 | NM | POKSC-CBB6C-05-01/07-902047-NM | refused: no number in the title of "Slakoth" -> foreign | 0.1
Pokemon - Gem 6 - Slakoth - 05-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-05-02/07-902048-NM | refused: no number in the title of "Slakoth" -> foreign | 0.09
Pokemon - Gem 6 - Slakoth - 05-04/07 | NM | POKSC-CBB6C-05-04/07-902050-NM | refused: no number in the title of "Slakoth" -> foreign | 0.15
Pokemon - Gem 6 - Slakoth - 05-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-05-05/07-902051-NM | refused: no number in the title of "Slakoth" -> foreign | 0.15
Pokemon - Gem 6 - Lairon - 06-01/07 | NM | POKSC-CBB6C-06-01/07-902054-NM | refused: no number in the title of "Lairon" -> foreign | 0.1
Pokemon - Gem 6 - Lairon - 06-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-06-02/07-902055-NM | refused: no number in the title of "Lairon" -> foreign | 0.09
Pokemon - Gem 6 - Lairon - 06-04/07 | NM | POKSC-CBB6C-06-04/07-902057-NM | refused: no number in the title of "Lairon" -> foreign | 0.2
Pokemon - Gem 6 - Lairon - 06-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-06-05/07-902058-NM | refused: no number in the title of "Lairon" -> foreign | 0.15
Pokemon - Gem 6 - Meditite - 07-01/07 | NM | POKSC-CBB6C-07-01/07-902061-NM | refused: no number in the title of "Meditite" -> foreign | 0.1
Pokemon - Gem 6 - Meditite - 07-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-07-02/07-902062-NM | refused: no number in the title of "Meditite" -> foreign | 0.09
Pokemon - Gem 6 - Meditite - 07-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-07-05/07-902065-NM | refused: no number in the title of "Meditite" -> foreign | 0.15
Pokemon - Gem 6 - Gulpin - 08-01/07 | NM | POKSC-CBB6C-08-01/07-902068-NM | refused: no number in the title of "Gulpin" -> foreign | 0.1
Pokemon - Gem 6 - Gulpin - 08-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-08-02/07-902069-NM | refused: no number in the title of "Gulpin" -> foreign | 0.09
Pokemon - Gem 6 - Gulpin - 08-03/07 | NM | POKSC-CBB6C-08-03/07-902070-NM | refused: no number in the title of "Gulpin" -> foreign | 0.15
Pokemon - Gem 6 - Gulpin - 08-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-08-05/07-902072-NM | refused: no number in the title of "Gulpin" -> foreign | 0.2
Pokemon - Gem 6 - Lileep - 09-01/07 | NM | POKSC-CBB6C-09-01/07-902075-NM | refused: no number in the title of "Lileep" -> foreign | 0.1
Pokemon - Gem 6 - Castform Sunny Form - 10-01/07 | NM | POKSC-CBB6C-10-01/07-902082-NM | refused: no number in the title of "Castform Sunny Form" -> foreign | 0.1
Pokemon - Gem 6 - Castform Sunny Form - 10-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-10-02/07-902083-NM | refused: no number in the title of "Castform Sunny Form" -> foreign | 0.09
Pokemon - Gem 6 - Castform Sunny Form - 10-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-10-05/07-902086-NM | refused: no number in the title of "Castform Sunny Form" -> foreign | 0.2
Pokemon - Gem 6 - Kecleon - 11-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-11-02/07-902090-NM | refused: no number in the title of "Kecleon" -> foreign | 0.1
Pokemon - Gem 6 - Mesprit - 12-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-12-02/07-902097-NM | refused: no number in the title of "Mesprit" -> foreign | 0.1
Pokemon - Gem 6 - Mesprit - 12-03/07 | NM | POKSC-CBB6C-12-03/07-902098-NM | refused: no number in the title of "Mesprit" -> foreign | 0.15
Pokemon - Gem 6 - Mesprit - 12-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-12-05/07-902100-NM | refused: no number in the title of "Mesprit" -> foreign | 0.2
Pokemon - Gem 6 - Reuniclus - 13-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-13-02/07-902104-NM | refused: no number in the title of "Reuniclus" -> foreign | 0.09
Pokemon - Gem 6 - Reuniclus - 13-04/07 | NM | POKSC-CBB6C-13-04/07-902106-NM | refused: no number in the title of "Reuniclus" -> foreign | 0.15
Pokemon - Gem 6 - Reuniclus - 13-07/07 | NM | POKSC-CBB6C-13-07/07-902109-NM | refused: no number in the title of "Reuniclus" -> foreign | 19.95
Pokemon - Gem 6 - Crabominable - 14-01/07 | NM | POKSC-CBB6C-14-01/07-902110-NM | refused: no number in the title of "Crabominable" -> foreign | 0.1
Pokemon - Gem 6 - Crabominable - 14-03/07 | NM | POKSC-CBB6C-14-03/07-902112-NM | refused: no number in the title of "Crabominable" -> foreign | 0.15
Pokemon - Gem 6 - Crabominable - 14-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-14-05/07-902114-NM | refused: no number in the title of "Crabominable" -> foreign | 0.2
Pokemon - Gem 6 - Shiinotic - 15-01/07 | NM | POKSC-CBB6C-15-01/07-902117-NM | refused: no number in the title of "Shiinotic" -> foreign | 0.1
Pokemon - Gem 6 - Shiinotic - 15-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-15-02/07-902118-NM | refused: no number in the title of "Shiinotic" -> foreign | 0.09
Pokemon - Gem 6 - Shiinotic - 15-03/07 | NM | POKSC-CBB6C-15-03/07-902119-NM | refused: no number in the title of "Shiinotic" -> foreign | 0.15
Pokemon - Gem 6 - Shiinotic - 15-04/07 | NM | POKSC-CBB6C-15-04/07-902120-NM | refused: no number in the title of "Shiinotic" -> foreign | 0.15
Pokemon - Gem 6 - Shiinotic - 15-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-15-05/07-902121-NM | refused: no number in the title of "Shiinotic" -> foreign | 0.2
Pokemon - Gem 6 - Bruxish - 17-01/07 | NM | POKSC-CBB6C-17-01/07-902131-NM | refused: no number in the title of "Bruxish" -> foreign | 0.1
Pokemon - Gem 6 - Bruxish - 17-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-17-05/07-902135-NM | refused: no number in the title of "Bruxish" -> foreign | 0.2
Pokemon - Gem 6 - Bruxish - 17-07/07 | NM | POKSC-CBB6C-17-07/07-902137-NM | refused: no number in the title of "Bruxish" -> foreign | 9.95
Pokemon - Gem 6 - Tapu Bulu - 18-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-18-02/07-902139-NM | refused: no number in the title of "Tapu Bulu" -> foreign | 0.09
Pokemon - Gem 6 - Tapu Bulu - 18-03/07 | NM | POKSC-CBB6C-18-03/07-902140-NM | refused: no number in the title of "Tapu Bulu" -> foreign | 0.15
Pokemon - Gem 6 - Tapu Bulu - 18-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-18-05/07-902142-NM | refused: no number in the title of "Tapu Bulu" -> foreign | 0.2
Pokemon - Gem 6 - Applin - 19-01/07 | NM | POKSC-CBB6C-19-01/07-901445-NM | refused: no number in the title of "Applin" -> foreign | 0.1
Pokemon - Gem 6 - Appletun - 21-01/07 | NM | POKSC-CBB6C-21-01/07-902152-NM | refused: no number in the title of "Appletun" -> foreign | 0.1
Pokemon - Gem 6 - Appletun - 21-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-21-02/07-902153-NM | refused: no number in the title of "Appletun" -> foreign | 0.09
Pokemon - Gem 6 - Appletun - 21-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-21-05/07-902156-NM | refused: no number in the title of "Appletun" -> foreign | 0.2
Pokemon - Gem 6 - Clobbopus - 22-01/07 | NM | POKSC-CBB6C-22-01/07-902159-NM | refused: no number in the title of "Clobbopus" -> foreign | 0.1
Pokemon - Gem 6 - Clobbopus - 22-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-22-05/07-902163-NM | refused: no number in the title of "Clobbopus" -> foreign | 0.2
Pokemon - Gem 6 - Cufant - 23-01/07 | NM | POKSC-CBB6C-23-01/07-902166-NM | refused: no number in the title of "Cufant" -> foreign | 0.1
Pokemon - Gem 6 - Cufant - 23-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-23-02/07-902167-NM | refused: no number in the title of "Cufant" -> foreign | 0.09
Pokemon - Gem 6 - Cufant - 23-03/07 | NM | POKSC-CBB6C-23-03/07-902168-NM | refused: no number in the title of "Cufant" -> foreign | 0.15
Pokemon - Gem 6 - Cufant - 23-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-23-05/07-902170-NM | refused: no number in the title of "Cufant" -> foreign | 0.2
Pokemon - Gem 6 - Dipplin - 24-01/07 | NM | POKSC-CBB6C-24-01/07-902173-NM | refused: no number in the title of "Dipplin" -> foreign | 0.1
Pokemon - Gem 6 - Dipplin - 24-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-24-02/07-902174-NM | refused: no number in the title of "Dipplin" -> foreign | 0.09
Pokemon - Gem 6 - Dipplin - 24-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-24-05/07-902177-NM | refused: no number in the title of "Dipplin" -> foreign | 0.2
Pokemon - Gem 6 - Dipplin - 24-07/07 | NM | POKSC-CBB6C-24-07/07-902179-NM | refused: no number in the title of "Dipplin" -> foreign | 19.95
Pokemon - Gem 6 - Poltchageist - 25-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-25-02/07-902181-NM | refused: no number in the title of "Poltchageist" -> foreign | 0.09
Pokemon - Gem 6 - Okidogi - 26-01/07 | NM | POKSC-CBB6C-26-01/07-902187-NM | refused: no number in the title of "Okidogi" -> foreign | 0.1
Pokemon - Gem 6 - Okidogi - 26-02/07 (Poke Ball Reverse) | NM | POKSC-CBB6C-26-02/07-902188-NM | refused: no number in the title of "Okidogi" -> foreign | 0.09
Pokemon - Gem 6 - Okidogi - 26-03/07 | NM | POKSC-CBB6C-26-03/07-902189-NM | refused: no number in the title of "Okidogi" -> foreign | 0.15
Pokemon - Gem 6 - Munkidori - 27-05/07 (Master Ball Reverse) | NM | POKSC-CBB6C-27-05/07-902198-NM | refused: no number in the title of "Munkidori" -> foreign | 0.2
Pokemon - Gem 6 - Fezandipiti - 28-01/07 | NM | POKSC-CBB6C-28-01/07-902201-NM | refused: no number in the title of "Fezandipiti" -> foreign | 0.1
Pokemon - Gem 6 - Fezandipiti - 28-04/07 | NM | POKSC-CBB6C-28-04/07-902204-NM | refused: no number in the title of "Fezandipiti" -> foreign | 0.15
Pokemon - CS4.1: Brilliant Energy Promo Pack - Eternatus VMAX - 019/004 | Default Title | POKSC-CS41-019-844313 | refused: unknown variant -> foreign | 4.95
Pokemon - Mega Evolution - Aura Seeker - Bellsprout - 001/078 | Default Title | PKMSC-M7-001 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Weepinbell - 002/078 | Default Title | PKMSC-M7-002 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Victreebel - 003/078 | Default Title | PKMSC-M7-003 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Yanma - 004/078 | Default Title | PKMSC-M7-004 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Yanmega - 005/078 | Default Title | PKMSC-M7-005 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Treecko - 006/078 | Default Title | PKMSC-M7-006 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Grovyle - 007/078 | Default Title | PKMSC-M7-007 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Sceptile ex - 008/078 | Default Title | PKMSC-M7-008 | refused: unknown variant -> foreign | 1.95
Pokemon - Mega Evolution - Aura Seeker - Karrablast - 009/078 | Default Title | PKMSC-M7-009 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Shelmet - 010/078 | Default Title | PKMSC-M7-010 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Accelgor - 011/078 | Default Title | PKMSC-M7-011 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Vulpix - 012/078 | Default Title | PKMSC-M7-012 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Ninetales - 013/078 | Default Title | PKMSC-M7-013 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Wartortle - 015/078 | Default Title | PKMSC-M7-015 | refused: aliasing detected ~ Wartortle|PLB|15|nonfoil|English||uncomm -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Wooper - 017/078 | Default Title | PKMSC-M7-017 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Buizel - 019/078 | Default Title | PKMSC-M7-019 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Floatzel ex - 020/078 | Default Title | PKMSC-M7-020 | refused: unknown card name -> foreign | 1.95
Pokemon - Mega Evolution - Aura Seeker - Cryogonal - 021/078 | Default Title | PKMSC-M7-021 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Oricorio - 022/078 | Default Title | PKMSC-M7-022 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Pawmi - 023/078 | Default Title | PKMSC-M7-023 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Pawmo - 024/078 | Default Title | PKMSC-M7-024 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Pawmot - 025/078 | Default Title | PKMSC-M7-025 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Natu - 026/078 | Default Title | PKMSC-M7-026 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Xatu - 027/078 | Default Title | PKMSC-M7-027 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Meditite - 028/078 | Default Title | PKMSC-M7-028 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Medicham - 029/078 | Default Title | PKMSC-M7-029 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Sigilyph ex - 031/078 | Default Title | PKMSC-M7-031 | refused: unknown card name -> foreign | 1.95
Pokemon - Mega Evolution - Aura Seeker - Meloetta - 032/078 | Default Title | PKMSC-M7-032 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Oranguru - 033/078 | Default Title | PKMSC-M7-033 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Hattrem - 035/078 | Default Title | PKMSC-M7-035 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Hitmontop - 040/078 | Default Title | PKMSC-M7-040 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Trapinch - 041/078 | Default Title | PKMSC-M7-041 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Barboach - 042/078 | Default Title | PKMSC-M7-042 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Whiscash - 043/078 | Default Title | PKMSC-M7-043 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Riolu - 044/078 | Default Title | PKMSC-M7-044 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Throh - 045/078 | Default Title | PKMSC-M7-045 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Hawlucha - 046/078 | Default Title | PKMSC-M7-046 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Falinks - 047/078 | Default Title | PKMSC-M7-047 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Single Strike Urshifu - 049/078 | Default Title | PKMSC-M7-049 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Rapid Strike Urshifu - 050/078 | Default Title | PKMSC-M7-050 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Inkay - 051/078 | Default Title | PKMSC-M7-051 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Malamar - 052/078 | Default Title | PKMSC-M7-052 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Glimmet - 053/078 | Default Title | PKMSC-M7-053 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Mega Glimmora ex - 054/078 | Default Title | PKMSC-M7-054 | refused: unknown card name -> foreign | 1.95
Pokemon - Mega Evolution - Aura Seeker - Ting-Lu - 055/078 | Default Title | PKMSC-M7-055 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Mawile - 056/078 | Default Title | PKMSC-M7-056 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Escavalier - 058/078 | Default Title | PKMSC-M7-058 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Varoom - 060/078 | Default Title | PKMSC-M7-060 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Revavroom - 061/078 | Default Title | PKMSC-M7-061 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Orthworm - 062/078 | Default Title | PKMSC-M7-062 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Vibrava - 063/078 | Default Title | PKMSC-M7-063 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Flygon - 064/078 | Default Title | PKMSC-M7-064 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Gible - 065/078 | Default Title | PKMSC-M7-065 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Gabite - 066/078 | Default Title | PKMSC-M7-066 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Mega Garchomp Z ex - 067/078 | Default Title | PKMSC-M7-067 | refused: unknown card name -> foreign | 5.95
Pokemon - Mega Evolution - Aura Seeker - Drampa - 068/078 | Default Title | PKMSC-M7-068 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Meowth - 069/078 | Default Title | PKMSC-M7-069 | refused: unknown variant -> foreign | 0.08
Pokemon - Mega Evolution - Aura Seeker - Kecleon - 071/078 | Default Title | PKMSC-M7-071 | refused: unknown variant -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Regigigas - 073/078 | Default Title | PKMSC-M7-073 | refused: unknown variant -> foreign | 0.95
Pokemon - Mega Evolution - Aura Seeker - Bonding Sash - 074/078 | Default Title | PKMSC-M7-074 | refused: unknown card name -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Korrina's Seriousness - 075/078 | Default Title | PKMSC-M7-075 | refused: unknown card name -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Crasher Wake's Fervor - 076/078 | Default Title | PKMSC-M7-076 | refused: unknown card name -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Reporter - 077/078 | Default Title | PKMSC-M7-077 | refused: unknown card name -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Fighting Arena - 078/078 | Default Title | PKMSC-M7-078 | refused: unknown card name -> foreign | 0.18
Pokemon - Mega Evolution - Aura Seeker - Buizel - 082/078 | Default Title | PKMSC-M7-082 | refused: unknown variant -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Oranguru - 083/078 | Default Title | PKMSC-M7-083 | refused: unknown variant -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Hawlucha - 086/078 | Default Title | PKMSC-M7-086 | refused: unknown variant -> foreign | 5.95
Pokemon - Mega Evolution - Aura Seeker - Glimmet - 088/078 | Default Title | PKMSC-M7-088 | refused: unknown variant -> foreign | 5.95
Pokemon - Mega Evolution - Aura Seeker - Regigigas - 090/078 | Default Title | PKMSC-M7-090 | refused: unknown variant -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Floatzel ex - 092/078 | Default Title | PKMSC-M7-092 | refused: unknown card name -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Sigilyph ex - 094/078 | Default Title | PKMSC-M7-094 | refused: unknown card name -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Pokégear 3.0 - 099/078 | Default Title | PKMSC-M7-099 | refused: unknown variant -> foreign | 7.95
Pokemon - Mega Evolution - Aura Seeker - Bonding Sash - 100/078 | Default Title | PKMSC-M7-100 | refused: unknown card name -> foreign | 4.95
Pokemon - Mega Evolution - Aura Seeker - Crasher Wake's Fervor - 102/078 | Default Title | PKMSC-M7-102 | refused: unknown card name -> foreign | 9.95
Pokemon - Mega Evolution - Aura Seeker - Reporter - 103/078 | Default Title | PKMSC-M7-103 | refused: unknown card name -> foreign | 14.95
Pokemon - Mega Evolution - Aura Seeker - Shadowy Darkness Energy - 106/078 | Default Title | PKMSC-M7-106 | refused: unknown variant -> foreign | 3.95
Pokemon - Mega Evolution - Aura Seeker - Magnetic Metal Energy - 107/078 | Default Title | PKMSC-M7-107 | refused: unknown variant -> foreign | 2.95
Pokemon - Mega Evolution - Aura Seeker - Mega Garchomp Z ex - 111/078 | Default Title | PKMSC-M7-111 | refused: unknown card name -> foreign | 44.95
Pokemon - S-P: Sword & Shield Promos - Arceus V - 267/S-P | Default Title | POKSC-S-P-267-574302 | refused: no number in the title of "Arceus V" -> foreign | 14.95
Pokemon - 30th Celebration Premium Deck Set - Zeraora - 042/040 | Default Title | POKSC-MF-042-908409 | refused: unknown variant -> foreign | 5.95
Pokemon - 30th Celebration Premium Deck Set - Victini - 041/040 | Default Title | POKSC-MF-041-908408 | refused: unknown variant -> foreign | 12.95
Pokemon - Rebellion Crash - Malamar V - 103/096 | Default Title | POKSC-S2-103-464244 | refused: unknown variant -> foreign | 3.95
Pokemon - Rebellion Crash - Eldegoss V - 097/096 | Default Title | POKSC-S2-097-463904 | refused: unknown variant -> foreign | 3.45
Pokemon - VMAX Rising - Boltund V - 074/070 | Default Title | POKSC-S1A-074-466684 | refused: unknown variant -> foreign | 3.95
Pokemon - Silver Lance - Liepard V - 077/070 | Default Title | POKSC-S6H-077-560954 | refused: unknown variant -> foreign | 2.45
Pokemon - Gem Pack Vol. 7 - Lycanroc - 21 07/07 | Default Title | POKSC-CBB7C-21-922844 | refused: unknown card name -> foreign | 3.25
Pokemon - M-P Promos - Scorbunny - 123/M-P | Default Title | POKSC-MP-PROMO-123-891852 | refused: no number in the title of "Scorbunny" -> foreign | 4.25
Pokemon - M-P Promos - Rowlet - 119/M-P | Default Title | POKSC-MP-PROMO-119-891837 | refused: no number in the title of "Rowlet" -> foreign | 3.95
Pokemon - 30th Anniversary Celebration: First Partner Illustration Collection - Oshawott - 015/30th-P | Default Title | POKSC-30TH-CH-015-886588 | refused: no number in the title of "Oshawott" -> foreign | 3.95
Pokemon - M-P Promos - Popplio - 121/M-P | Default Title | POKSC-MP-PROMO-121-891850 | refused: no number in the title of "Popplio" -> foreign | 3.95
Pokemon - M-P Promos - Turtwig - 110/M-P | Default Title | POKSC-MP-PROMO-110-891806 | refused: no number in the title of "Turtwig" -> foreign | 3.95
Pokemon - M-P Promos - Chespin - 116/M-P | Default Title | POKSC-MP-PROMO-116-891898 | refused: no number in the title of "Chespin" -> foreign | 3.95
Pokemon - 30th Anniversary Celebration: First Partner Illustration Collection - Tepig - 014/30th-P | Default Title | POKSC-30TH-CH-014-886587 | refused: no number in the title of "Tepig" -> foreign | 4.45
Pokemon - 30th Anniversary Celebration: First Partner Illustration Collection - Sprigatito - 025/30th-P | Default Title | POKSC-30TH-CH-025-897855 | refused: no number in the title of "Sprigatito" -> foreign | 8.95
Pokemon - 30th Anniversary Celebration: First Partner Illustration Collection - Fennekin - 017/30th-P | Default Title | POKSC-30TH-CH-017-897853 | refused: no number in the title of "Fennekin" -> foreign | 8.95
Pokemon - CS4.1: Brilliant Energy Promo Pack - Orbeetle V - 012/004 | Default Title | POKSC-CS41-012-844304 | refused: unknown variant -> foreign | 5.95
Pokemon - CSM2c: Shining Synergy - Summon - Charizard GX - 005/150 | Default Title | POKSC-CSM2C-005-851286 | refused: unknown variant -> foreign | 14.95
Pokemon - CSM1c: Storming Emergence - Abundant - Lapras GX - 015/151 | Default Title | POKSC-CSM1C-015-853580 | refused: unknown variant -> foreign | 4.95
Pokemon - MEGA Start Deck 100 Battle Collection - Iron Boulder ex - 429/742 | Default Title | POKSC-MC-429-863731 | refused: unknown variant -> foreign | 0.95
Pokemon - MEGA Start Deck 100 Battle Collection - Iron Leaves ex - 077/742 | Default Title | POKSC-MC-077-863368 | refused: unknown variant -> foreign | 1.45
Pokemon - 30th Celebration Premium Deck Set - Espeon ex - 014/040 | Default Title | POKSC-MF-014-908376 | refused: unknown variant -> foreign | 2.95
Pokemon - M-P Promos - Sprigatito - 125/M-P | Default Title | POKSC-MP-PROMO-125-894872 | refused: no number in the title of "Sprigatito" -> foreign | 2.95
Pokemon - M-P Promos - Chikorita - 104/M-P | Default Title | POKSC-MP-PROMO-104-891802 | refused: no number in the title of "Chikorita" -> foreign | 3.95
Pokemon - M-P Promos - Totodile - 106/M-P | Default Title | POKSC-MP-PROMO-106-891804 | refused: no number in the title of "Totodile" -> foreign | 3.95
Pokemon - M-P Promos - Cyndaquil - 105/M-P | Default Title | POKSC-MP-PROMO-105-891803 | refused: no number in the title of "Cyndaquil" -> foreign | 3.95
Pokemon - M-P Promos - Torchic - 108/M-P | Default Title | POKSC-MP-PROMO-108-891896 | refused: no number in the title of "Torchic" -> foreign | 3.95
Pokemon - Collection Sun - Solgaleo GX - 040/060 | Default Title | POKSC-SM1S-040-561717 | refused: unknown variant -> foreign | 3.95
Pokemon - Darkness that Consumes Light - Marshadow GX - 033/051 | Default Title | POKSC-SM3N-033-561033 | refused: unknown variant -> foreign | 5.45
Pokemon - Collection Sun - Lapras GX - 016/060 | Default Title | POKSC-SM1S-016-561693 | refused: unknown variant -> foreign | 4.45
Pokemon - Facing a New Trial - Salazzle GX - 010/049 | Default Title | POKSC-SM2PLUS-010-561213 | refused: unknown variant -> foreign | 3.45
Pokemon - Islands Await You - Turtonator GX - 009 | Default Title | POKSC-SM2K-009-561475 | refused: unknown variant -> foreign | 2.45
Pokemon - Islands Await You - Tapu Koko GX - 022 | Default Title | POKSC-SM2K-022-561488 | refused: unknown variant -> foreign | 2.45
Pokemon - Islands Await You - Alolan Ninetales GX - 013 | Default Title | POKSC-SM2K-013-561479 | refused: unknown variant -> foreign | 5.45
Pokemon - Collection Sun - Gumshoos GX - 050/060 | Default Title | POKSC-SM1S-050-561727 | refused: unknown variant -> foreign | 2.95
Pokemon - Facing a New Trial - Lycanroc GX - 062/049 | Default Title | POKSC-SM2PLUS-062-561332 | refused: unknown variant -> foreign | 59.95
Pokemon - Darkness that Consumes Light - Marshadow GX - 060/051 | Default Title | POKSC-SM3N-060-561060 | refused: unknown variant -> foreign | 34.95
Pokemon - Islands Await You - Alolan Ninetales GX - 057 | Default Title | POKSC-SM2K-057-561523 | refused: unknown variant -> foreign | 119.95
Pokemon - M-P Promos - Litten - 120/M-P | Default Title | POKSC-MP-PROMO-120-891847 | refused: no number in the title of "Litten" -> foreign | 3.95
Pokemon - SM-P: Sun & Moon Promos - Sapporo's Pikachu - 005/SM-P | Default Title | POKSC-SM-P-005-468384 | refused: no number in the title of "Sapporo's Pikachu" -> foreign | 549.95
Pokemon - Expansion Pack 20th Anniversary - Pidgeot ex - 062/087 | First Edition | POKSC-EP20-062-562518-FIRST | refused: unknown variant -> foreign | 8.95
Pokemon - Expansion Pack 20th Anniversary - M Blastoise ex - 022/087 | First Edition | POKSC-EP20-022-562478-FIRST | refused: unknown variant -> foreign | 39.95
Pokemon - To Have Seen the Battle Rainbow - Charizard GX - 011/051 | Default Title | POKSC-SM3H-011-561075 | refused: unknown variant -> foreign | 24.95
Pokemon - PokéKyun Collection - Pikachu - 010/032 | First Edition | POKSC-CP3-010-563125-FIRST | refused: unknown variant -> foreign | 1499.95
Pokemon - Expansion Pack 20th Anniversary - M Pidgeot ex - 063/087 | First Edition | POKSC-EP20-063-562519-FIRST | refused: unknown variant -> foreign | 14.95
Pokemon - XY Promos - Charizard ex - 276/XY-P | Default Title | POKSC-PXY-276/XY-P-554098 | refused: no number in the title of "Charizard ex" -> foreign | 5499.95
Pokemon - Expansion Pack 20th Anniversary - Mew Lv.8 - 051/087 | First Edition | POKSC-EP20-051-562507-FIRST | refused: unknown variant -> foreign | 164.95
Pokemon - Expansion Pack 20th Anniversary - Charizard - 011/087 | First Edition | POKSC-EP20-011-562467-FIRST | refused: unknown variant -> foreign | 249.95
Pokemon - Expansion Pack 20th Anniversary - M Pidgeot ex - 097/087 | First Edition | POKSC-EP20-097-562553-FIRST | refused: unknown variant -> foreign | 124.95
Pokemon - PokéKyun Collection - Flabébé - 021/032 | First Edition | POKSC-CP3-021-563136-FIRST | refused: unknown variant -> foreign | 6.95
Pokemon - PokéKyun Collection - Swablu - 028/032 | First Edition | POKSC-CP3-028-563143-FIRST | refused: unknown variant -> foreign | 14.95
Pokemon - PokéKyun Collection - Floette - 022/032 | First Edition | POKSC-CP3-022-563137-FIRST | refused: unknown variant -> foreign | 19.95
Pokemon - Expansion Pack 20th Anniversary - Raichu - 034/087 | First Edition | POKSC-EP20-034-562490-FIRST | refused: unknown variant -> foreign | 29.95
Pokemon - Expansion Pack 20th Anniversary - Poliwrath - 025/087 | First Edition | POKSC-EP20-025-562481-FIRST | refused: unknown variant -> foreign | 7.95
Pokemon - Expansion Pack 20th Anniversary - Magneton - 036/087 | First Edition | POKSC-EP20-036-562492-FIRST | refused: unknown variant -> foreign | 4.95
Pokemon - Expansion Pack 20th Anniversary - Ninetales - 015/087 | First Edition | POKSC-EP20-015-562471-FIRST | refused: unknown variant -> foreign | 8.95
Pokemon - Expansion Pack 20th Anniversary - Gyarados - 032/087 | First Edition | POKSC-EP20-032-562488-FIRST | refused: unknown variant -> foreign | 21.95
Pokemon - Expansion Pack 20th Anniversary - Clefairy - 061 | First Edition | POKSC-EP20-061-562517-FIRST | refused: unknown variant -> foreign | 6.95
Pokemon - Expansion Pack 20th Anniversary - Hitmonchan - 060/087 | First Edition | POKSC-EP20-060-562516-FIRST | refused: unknown variant -> foreign | 4.95
Pokemon - Expansion Pack 20th Anniversary - Nidoking - 043/087 | First Edition | POKSC-EP20-043-562499-FIRST | refused: unknown variant -> foreign | 6.95
Pokemon - Expansion Pack 20th Anniversary - Zapdos - 040/087 | First Edition | POKSC-EP20-040-562496-FIRST | refused: unknown variant -> foreign | 19.95
Pokemon - Expansion Pack 20th Anniversary - Chansey - 068/087 | First Edition | POKSC-EP20-068-562524-FIRST | refused: unknown variant -> foreign | 7.95
Pokemon - VMAX Climax - Umbreon V - 100/184 | Default Title | POKSC-S8B-100-586616 | refused: unknown variant -> foreign | 3.95
Pokemon - CS4.5: Final Flame Dance - Suicune V - 007/131 | Default Title | POKSC-CS45-007-841870 | refused: unknown variant -> foreign | 1.45
```

## Yu-Gi-Oh

### Moved to another printing (31)

totalcards

```
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Legendary Knight Hermos (Ultra Rare) DLCS-EN003-Green | Default Title | YGOSCDLCS-EN003-Green | DLCS|DLCS-EN003|1stedition|221524 -> DLCS|DLCS-EN003|1stedition|222270 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Legendary Knight Hermos (Ultra Rare) DLCS-EN003-Purple | Default Title | YGOSCDLCS-EN003-Purple | DLCS|DLCS-EN003|1stedition|221524 -> DLCS|DLCS-EN003|1stedition|222271 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Legendary Knight Critias (Ultra Rare) DLCS-EN002-Green | Default Title | YGOSCDLCS-EN002-Green | DLCS|DLCS-EN002|1stedition|221522 -> DLCS|DLCS-EN002|1stedition|222267 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Kuribandit (Ultra Rare) DLCS-EN004-Green | Default Title | YGOSCDLCS-EN004-Green | DLCS|DLCS-EN004|1stedition|221525 -> DLCS|DLCS-EN004|1stedition|222264 | 0.45
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Mathematician (Ultra Rare) DLCS-EN025-Blue | Default Title | YGOSCDLCS-EN025-Blue | DLCS|DLCS-EN025|1stedition|221555 -> DLCS|DLCS-EN025|1stedition|222275 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Mathematician (Ultra Rare) DLCS-EN025-Purple | Default Title | YGOSCDLCS-EN025-Purple | DLCS|DLCS-EN025|1stedition|221555 -> DLCS|DLCS-EN025|1stedition|222277 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Mathematician (Ultra Rare) DLCS-EN025-Green | Default Title | YGOSCDLCS-EN025-Green | DLCS|DLCS-EN025|1stedition|221555 -> DLCS|DLCS-EN025|1stedition|222276 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Black Sonic (Ultra Rare) DLCS-EN032-Green | Default Title | YGOSCDLCS-EN032-Green | DLCS|DLCS-EN032|1stedition|221562 -> DLCS|DLCS-EN032|1stedition|222239 | 1.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Black Sonic (Ultra Rare) DLCS-EN032-Purple | Default Title | YGOSCDLCS-EN032-Purple | DLCS|DLCS-EN032|1stedition|221562 -> DLCS|DLCS-EN032|1stedition|222240 | 1.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Rank-Up-Magic Quick Chaos (Ultra Rare) DLCS-EN044-Purple | Default Title | YGOSCDLCS-EN044-Purple | DLCS|DLCS-EN044|1stedition|221574 -> DLCS|DLCS-EN044|1stedition|222298 | 0.55
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Paladin of Dark Dragon (Ultra Rare) DLCS-EN069-Blue | Default Title | YGOSCDLCS-EN069-Blue | DLCS|DLCS-EN069|1stedition|221609 -> DLCS|DLCS-EN069|1stedition|222290 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Number 24: Dragulas the Vampiric Dragon (Ultra Rare) DLCS-EN118-Blue | Default Title | YGOSCDLCS-EN118-Blue | DLCS|DLCS-EN118|1stedition|221687 -> DLCS|DLCS-EN118|1stedition|222284 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Number 45: Crumble Logos the Prophet of Demolition (Ultra Rare) DLCS-EN119-Blue | Default Title | YGOSCDLCS-EN119-Blue | DLCS|DLCS-EN119|1stedition|221688 -> DLCS|DLCS-EN119|1stedition|222287 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Galaxy-Eyes Cipher Dragon (Ultra Rare) DLCS-EN125-Purple | Default Title | YGOSCDLCS-EN125-Purple | DLCS|DLCS-EN125|1stedition|221700 -> DLCS|DLCS-EN125|1stedition|222262 | 3.45
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Galaxy-Eyes Cipher Dragon (Ultra Rare) DLCS-EN125-Green | Default Title | YGOSCDLCS-EN125-Green | DLCS|DLCS-EN125|1stedition|221700 -> DLCS|DLCS-EN125|1stedition|222261 | 3.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Flower Cardian Lightshower (Ultra Rare) DLCS-EN135-Blue | Default Title | YGOSCDLCS-EN135-Blue | DLCS|DLCS-EN135|1stedition|221713 -> DLCS|DLCS-EN135|1stedition|222254 | 0.95
Yu-Gi-Oh! - Dragons of Legend: The Complete Series - Flower Cardian Lightshower (Ultra Rare) DLCS-EN135-Purple | Default Title | YGOSCDLCS-EN135-Purple | DLCS|DLCS-EN135|1stedition|221713 -> DLCS|DLCS-EN135|1stedition|222256 | 0.95
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Blue-Eyes Spirit Dragon (Ultra Rare) LDS2-EN020-Blue | Default Title | YGOSCLDS2-EN020-Blue | LDS2|LDS2-EN020|1stedition|230249 -> LDS2|LDS2-EN020|1stedition|230778 | 1.95
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Cyber Dragon Nachster (Ultra Rare) LDS2-EN032-Purple | Default Title | YGOSCLDS2-EN032-Purple | LDS2|LDS2-EN032|1stedition|230266 -> LDS2|LDS2-EN032|1stedition|230789 | 2.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Blackwing - Simoon the Poison Wind (Ultra Rare) LDS2-EN040-Blue | Default Title | YGOSCLDS2-EN040-Blue | LDS2|LDS2-EN040|1stedition|230275 -> LDS2|LDS2-EN040|1stedition|230796 | 1.45
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Blue Rose Dragon (Ultra Rare) LDS2-EN104-Blue | Default Title | YGOSCLDS2-EN104-Blue | LDS2|LDS2-EN104|1stedition|230349 -> LDS2|LDS2-EN104|1stedition|230820 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Blue Rose Dragon (Ultra Rare) LDS2-EN104-Green | Default Title | YGOSCLDS2-EN104-Green | LDS2|LDS2-EN104|1stedition|230349 -> LDS2|LDS2-EN104|1stedition|230821 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - White Rose Dragon (Ultra Rare) LDS2-EN109-Green | Default Title | YGOSCLDS2-EN109-Green | LDS2|LDS2-EN109|1stedition|230354 -> LDS2|LDS2-EN109|1stedition|230827 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Blue Rose Dragon (Ultra Rare) LDS2-EN104-Purple | Default Title | YGOSCLDS2-EN104-Purple | LDS2|LDS2-EN104|1stedition|230349 -> LDS2|LDS2-EN104|1stedition|230822 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - White Rose Dragon (Ultra Rare) LDS2-EN109-Blue | Default Title | YGOSCLDS2-EN109-Blue | LDS2|LDS2-EN109|1stedition|230354 -> LDS2|LDS2-EN109|1stedition|230826 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Black Rose Dragon (Ultra Rare) LDS2-EN110-Blue | Default Title | YGOSCLDS2-EN110-Blue | LDS2|LDS2-EN110|1stedition|230355 -> LDS2|LDS2-EN110|1stedition|230829 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Black Rose Dragon (Ultra Rare) LDS2-EN110-Green | Default Title | YGOSCLDS2-EN110-Green | LDS2|LDS2-EN110|1stedition|230355 -> LDS2|LDS2-EN110|1stedition|230830 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Black Rose Dragon (Ultra Rare) LDS2-EN110-Purple | Default Title | YGOSCLDS2-EN110-Purple | LDS2|LDS2-EN110|1stedition|230355 -> LDS2|LDS2-EN110|1stedition|230831 | 1.75
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Super Express Bullet Train (Ultra Rare) LDS2-EN121-Blue | Default Title | YGOSCLDS2-EN121-Blue | LDS2|LDS2-EN121|1stedition|230366 -> LDS2|LDS2-EN121|1stedition|230841 | 2.25
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Super Express Bullet Train (Ultra Rare) LDS2-EN121-Green | Default Title | YGOSCLDS2-EN121-Green | LDS2|LDS2-EN121|1stedition|230366 -> LDS2|LDS2-EN121|1stedition|230842 | 2.25
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Super Express Bullet Train (Ultra Rare) LDS2-EN121-Purple | Default Title | YGOSCLDS2-EN121-Purple | LDS2|LDS2-EN121|1stedition|230366 -> LDS2|LDS2-EN121|1stedition|230843 | 0.95
```

### Refused to landed (715)

fusiongaming

```
Twin Swords of Flashing Light - Tryce [DCR-EN037] Common | Heavily Played Unlimited | DCR-EN037-EN-UL-4 | refused: aliasing detected ~ Twin Swords of Flashing Light - Tryce|DC -> DCR-EN|DCR-EN037|unlimited|476845 | 0.5
Right Arm of the Forbidden One [LOB-EN122] Ultra Rare | Damaged Unlimited | LOB-EN122-EN-UL-5 | refused: aliasing detected ~ Right Arm of the Forbidden One|LOB-EN|LO -> LOB-EN|LOB-EN122|unlimited|476448 | 17.1
Pandemonium [DCR-EN094] Common | Lightly Played Unlimited | DCR-EN094-EN-UL-2 | refused: aliasing detected ~ Pandemonium|DCR-EN|DCR-EN094|unlimited|E -> DCR-EN|DCR-EN094|unlimited|476902 | 0.8
Non-Spellcasting Area [DCR-EN043] Common | Moderately Played Unlimited | DCR-EN043-EN-UL-3 | refused: aliasing detected ~ Non-Spellcasting Area|DCR-EN|DCR-EN043|u -> DCR-EN|DCR-EN043|unlimited|476852 | 0.8
Fairy Meteor Crush [PSV-EN063] Super Rare | Lightly Played Unlimited | PSV-EN063-EN-UL-2 | refused: aliasing detected ~ Fairy Meteor Crush|PSV-EN|PSV-EN063|unli -> PSV-EN|PSV-EN063|unlimited|476318 | 7.2
Elegant Egotist [MRD-EN024] Rare | Lightly Played Unlimited | MRD-EN024-EN-UL-2 | refused: aliasing detected ~ Elegant Egotist|MRD-EN|MRD-EN024|unlimit -> MRD-EN|MRD-EN024|unlimited|476358 | 1.1
Different Dimension Gate [DCR-EN044] Rare | Moderately Played Unlimited | DCR-EN044-EN-UL-3 | refused: aliasing detected ~ Different Dimension Gate|DCR-EN|DCR-EN04 -> DCR-EN|DCR-EN044|unlimited|476848 | 62.4
Desrook Archfiend [DCR-EN070] Common | Moderately Played Unlimited | DCR-EN070-EN-UL-3 | refused: aliasing detected ~ Desrook Archfiend|DCR-EN|DCR-EN070|unlim -> DCR-EN|DCR-EN070|unlimited|476882 | 3.8
Catapult Turtle [MRD-EN075] Super Rare | Heavily Played Unlimited | MRD-EN075-EN-UL-4 | refused: aliasing detected ~ Catapult Turtle|MRD-EN|MRD-EN075|unlimit -> MRD-EN|MRD-EN075|unlimited|476622 | 4.4
Salvage [IOC-EN096] Common | Heavily Played Unlimited | IOC-EN096-EN-UL-4 | refused: aliasing detected ~ Salvage|IOC-EN|IOC-EN096|unlimited|Engli -> IOC-EN|IOC-EN096|unlimited|477018 | 0.8
DNA Transplant [IOC-EN108] Common | Damaged Unlimited | IOC-EN108-EN-UL-5 | refused: aliasing detected ~ DNA Transplant|IOC-EN|IOC-EN108|unlimite -> IOC-EN|IOC-EN108|unlimited|477026 | 0.3
Cursed Seal of the Forbidden Spell [IOC-EN049] Common | Lightly Played Unlimited | IOC-EN049-EN-UL-2 | refused: aliasing detected ~ Cursed Seal of the Forbidden Spell|IOC-E -> IOC-EN|IOC-EN049|unlimited|476971 | 0.9
Cursed Seal of the Forbidden Spell [IOC-EN049] Common | Moderately Played Unlimited | IOC-EN049-EN-UL-3 | refused: aliasing detected ~ Cursed Seal of the Forbidden Spell|IOC-E -> IOC-EN|IOC-EN049|unlimited|476971 | 0.8
Anti-Aircraft Flower [IOC-EN076] Common | Moderately Played Unlimited | IOC-EN076-EN-UL-3 | refused: aliasing detected ~ Anti-Aircraft Flower|IOC-EN|IOC-EN076|un -> IOC-EN|IOC-EN076|unlimited|476998 | 0.6
Helios Trice Megistus [LODT-EN095] Super Rare | Lightly Played Unlimited | LODT-EN095-1ST-EN-UL-2 | refused: aliasing detected ~ Helios Trice Megistus|LODT|LODT-EN095|un -> LODT|LODT-EN095|unlimited|26789 | 1.4
Owner's Seal [LODT-EN094] Rare | Moderately Played Unlimited | LODT-EN094-1ST-EN-UL-3 | refused: aliasing detected ~ Owner's Seal|LODT|LODT-EN094|unlimited|E -> LODT|LODT-EN094|unlimited|26788 | 1.1
Vanquishing Light [LODT-EN089] Super Rare | Moderately Played Unlimited | LODT-EN089-1ST-EN-UL-3 | refused: aliasing detected ~ Vanquishing Light|LODT|LODT-EN089|unlimi -> LODT|LODT-EN089|unlimited|26783 | 0.87
Super-Ancient Dinobeast [LODT-EN088] Ultra Rare | Moderately Played Unlimited | LODT-EN088-UR-EN-UL-3 | refused: aliasing detected ~ Super-Ancient Dinobeast|LODT|LODT-EN088| -> LODT|LODT-EN088|unlimited|26782 | 1.1
Nimble Musasabi [LODT-EN086] Rare | Moderately Played Unlimited | LODT-EN086-1ST-EN-UL-3 | refused: aliasing detected ~ Nimble Musasabi|LODT|LODT-EN086|unlimite -> LODT|LODT-EN086|unlimited|26780 | 0.4
Summon Limit [LODT-EN079] Common | Near Mint Unlimited | LODT-EN079-1ST-EN-UL-1 | refused: aliasing detected ~ Summon Limit|LODT|LODT-EN079|unlimited|E -> LODT|LODT-EN079|unlimited|26773 | 0.99
Summon Limit [LODT-EN079] Common | Lightly Played Unlimited | LODT-EN079-1ST-EN-UL-2 | refused: aliasing detected ~ Summon Limit|LODT|LODT-EN079|unlimited|E -> LODT|LODT-EN079|unlimited|26773 | 0.59
Summon Limit [LODT-EN079] Common | Moderately Played Unlimited | LODT-EN079-1ST-EN-UL-3 | refused: aliasing detected ~ Summon Limit|LODT|LODT-EN079|unlimited|E -> LODT|LODT-EN079|unlimited|26773 | 0.4
Froggy Forcefield [LODT-EN073] Rare | Lightly Played Unlimited | LODT-EN073-1ST-EN-UL-2 | refused: aliasing detected ~ Froggy Forcefield|LODT|LODT-EN073|unlimi -> LODT|LODT-EN073|unlimited|26767 | 1.7
Froggy Forcefield [LODT-EN073] Rare | Moderately Played Unlimited | LODT-EN073-1ST-EN-UL-3 | refused: aliasing detected ~ Froggy Forcefield|LODT|LODT-EN073|unlimi -> LODT|LODT-EN073|unlimited|26767 | 1.5
Light Spiral [LODT-EN070] Common | Moderately Played Unlimited | LODT-EN070-1ST-EN-UL-3 | refused: aliasing detected ~ Light Spiral|LODT|LODT-EN070|unlimited|E -> LODT|LODT-EN070|unlimited|26764 | 0.2
Limit Reverse [LODT-EN063] Common | Near Mint Unlimited | LODT-EN063-1ST-EN-UL-1 | refused: aliasing detected ~ Limit Reverse|LODT|LODT-EN063|unlimited| -> LODT|LODT-EN063|unlimited|26757 | 0.99
Limit Reverse [LODT-EN063] Common | Lightly Played Unlimited | LODT-EN063-1ST-EN-UL-2 | refused: aliasing detected ~ Limit Reverse|LODT|LODT-EN063|unlimited| -> LODT|LODT-EN063|unlimited|26757 | 0.59
Limit Reverse [LODT-EN063] Common | Moderately Played Unlimited | LODT-EN063-1ST-EN-UL-3 | refused: aliasing detected ~ Limit Reverse|LODT|LODT-EN063|unlimited| -> LODT|LODT-EN063|unlimited|26757 | 0.4
Light of Redemption [LODT-EN057] Super Rare | Lightly Played Unlimited | LODT-EN057-1ST-EN-UL-2 | refused: aliasing detected ~ Light of Redemption|LODT|LODT-EN057|unli -> LODT|LODT-EN057|unlimited|26751 | 0.59
Light of Redemption [LODT-EN057] Super Rare | Moderately Played Unlimited | LODT-EN057-1ST-EN-UL-3 | refused: aliasing detected ~ Light of Redemption|LODT|LODT-EN057|unli -> LODT|LODT-EN057|unlimited|26751 | 0.4
Cup of Ace [LODT-EN050] Common | Lightly Played Unlimited | LODT-EN050-1ST-EN-UL-2 | refused: aliasing detected ~ Cup of Ace|LODT|LODT-EN050|unlimited|Eng -> LODT|LODT-EN050|unlimited|26744 | 0.6
Cup of Ace [LODT-EN050] Common | Moderately Played Unlimited | LODT-EN050-1ST-EN-UL-3 | refused: aliasing detected ~ Cup of Ace|LODT|LODT-EN050|unlimited|Eng -> LODT|LODT-EN050|unlimited|26744 | 0.6
Cup of Ace [LODT-EN050] Common | Heavily Played Unlimited | LODT-EN050-1ST-EN-UL-4 | refused: aliasing detected ~ Cup of Ace|LODT|LODT-EN050|unlimited|Eng -> LODT|LODT-EN050|unlimited|26744 | 0.4
Simorgh, Bird of Ancestry [LODT-EN039] Rare | Lightly Played Unlimited | LODT-EN039-1ST-EN-UL-2 | refused: aliasing detected ~ Simorgh, Bird of Ancestry|LODT|LODT-EN03 -> LODT|LODT-EN039|unlimited|26733 | 1
The Lady in Wight [LODT-EN038] Common | Heavily Played Unlimited | LODT-EN038-1ST-EN-UL-4 | refused: aliasing detected ~ The Lady in Wight|LODT|LODT-EN038|unlimi -> LODT|LODT-EN038|unlimited|26732 | 0.9
The Lady in Wight [LODT-EN038] Common | Damaged Unlimited | LODT-EN038-1ST-EN-UL-5 | refused: aliasing detected ~ The Lady in Wight|LODT|LODT-EN038|unlimi -> LODT|LODT-EN038|unlimited|26732 | 0.7
Golden Ladybug [LODT-EN036] Rare | Moderately Played Unlimited | LODT-EN036-1ST-EN-UL-3 | refused: aliasing detected ~ Golden Ladybug|LODT|LODT-EN036|unlimited -> LODT|LODT-EN036|unlimited|26730 | 1
Diskblade Rider [LODT-EN035] Rare | Near Mint Unlimited | LODT-EN035-1ST-EN-UL-1 | refused: aliasing detected ~ Diskblade Rider|LODT|LODT-EN035|unlimite -> LODT|LODT-EN035|unlimited|26729 | 0.49
Interplanetary Invader 'A' [LODT-EN034] Common | Lightly Played Unlimited | LODT-EN034-1ST-EN-UL-2 | refused: aliasing detected ~ Interplanetary Invader 'A'|LODT|LODT-EN0 -> LODT|LODT-EN034|unlimited|26728 | 0.29
Interplanetary Invader 'A' [LODT-EN034] Common | Moderately Played Unlimited | LODT-EN034-1ST-EN-UL-3 | refused: aliasing detected ~ Interplanetary Invader 'A'|LODT|LODT-EN0 -> LODT|LODT-EN034|unlimited|26728 | 0.2
Interplanetary Invader 'A' [LODT-EN034] Common | Heavily Played Unlimited | LODT-EN034-1ST-EN-UL-4 | refused: aliasing detected ~ Interplanetary Invader 'A'|LODT|LODT-EN0 -> LODT|LODT-EN034|unlimited|26728 | 0.12
Batteryman Micro-Cell [LODT-EN032] Common | Lightly Played Unlimited | LODT-EN032-1ST-EN-UL-2 | refused: aliasing detected ~ Batteryman Micro-Cell|LODT|LODT-EN032|un -> LODT|LODT-EN032|unlimited|26726 | 0.29
Batteryman Micro-Cell [LODT-EN032] Common | Moderately Played Unlimited | LODT-EN032-1ST-EN-UL-3 | refused: aliasing detected ~ Batteryman Micro-Cell|LODT|LODT-EN032|un -> LODT|LODT-EN032|unlimited|26726 | 0.2
Batteryman Charger [LODT-EN030] Common | Lightly Played Unlimited | LODT-EN030-1ST-EN-UL-2 | refused: aliasing detected ~ Batteryman Charger|LODT|LODT-EN030|unlim -> LODT|LODT-EN030|unlimited|26724 | 0.29
Batteryman Charger [LODT-EN030] Common | Moderately Played Unlimited | LODT-EN030-1ST-EN-UL-3 | refused: aliasing detected ~ Batteryman Charger|LODT|LODT-EN030|unlim -> LODT|LODT-EN030|unlimited|26724 | 0.2
Unifrog [LODT-EN029] Common | Lightly Played Unlimited | LODT-EN029-1ST-EN-UL-2 | refused: aliasing detected ~ Unifrog|LODT|LODT-EN029|unlimited|Englis -> LODT|LODT-EN029|unlimited|26723 | 1.8
Unifrog [LODT-EN029] Common | Moderately Played Unlimited | LODT-EN029-1ST-EN-UL-3 | refused: aliasing detected ~ Unifrog|LODT|LODT-EN029|unlimited|Englis -> LODT|LODT-EN029|unlimited|26723 | 1.6
Gragonith, Lightsworn Dragon [LODT-EN025] Common | Moderately Played Unlimited | LODT-EN025-1ST-EN-UL-3 | refused: aliasing detected ~ Gragonith, Lightsworn Dragon|LODT|LODT-E -> LODT|LODT-EN025|unlimited|26719 | 0.2
Garoth, Lightsworn Warrior [LODT-EN020] Common | Moderately Played Unlimited | LODT-EN020-1ST-EN-UL-3 | refused: aliasing detected ~ Garoth, Lightsworn Warrior|LODT|LODT-EN0 -> LODT|LODT-EN020|unlimited|26714 | 0.2
Garoth, Lightsworn Warrior [LODT-EN020] Common | Heavily Played Unlimited | LODT-EN020-1ST-EN-UL-4 | refused: aliasing detected ~ Garoth, Lightsworn Warrior|LODT|LODT-EN0 -> LODT|LODT-EN020|unlimited|26714 | 0.12
Jain, Lightsworn Paladin [LODT-EN018] Common | Moderately Played Unlimited | LODT-EN018-1ST-EN-UL-3 | refused: aliasing detected ~ Jain, Lightsworn Paladin|LODT|LODT-EN018 -> LODT|LODT-EN018|unlimited|26712 | 0.2
Jain, Lightsworn Paladin [LODT-EN018] Common | Heavily Played Unlimited | LODT-EN018-1ST-EN-UL-4 | refused: aliasing detected ~ Jain, Lightsworn Paladin|LODT|LODT-EN018 -> LODT|LODT-EN018|unlimited|26712 | 0.12
Arcana Force XVIII - The Moon [LODT-EN015] Common | Moderately Played Unlimited | LODT-EN015-1ST-EN-UL-3 | refused: aliasing detected ~ Arcana Force XVIII - The Moon|LODT|LODT- -> LODT|LODT-EN015|unlimited|26709 | 0.2
Arcana Force XVIII - The Moon [LODT-EN015] Common | Heavily Played Unlimited | LODT-EN015-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force XVIII - The Moon|LODT|LODT- -> LODT|LODT-EN015|unlimited|26709 | 0.12
Arcana Force VI - The Lovers [LODT-EN012] Common | Moderately Played Unlimited | LODT-EN012-1ST-EN-UL-3 | refused: aliasing detected ~ Arcana Force VI - The Lovers|LODT|LODT-E -> LODT|LODT-EN012|unlimited|26706 | 0.2
Arcana Force VI - The Lovers [LODT-EN012] Common | Heavily Played Unlimited | LODT-EN012-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force VI - The Lovers|LODT|LODT-E -> LODT|LODT-EN012|unlimited|26706 | 0.12
Arcana Force I - The Magician [LODT-EN009] Common | Moderately Played Unlimited | LODT-EN009-1ST-EN-UL-3 | refused: aliasing detected ~ Arcana Force I - The Magician|LODT|LODT- -> LODT|LODT-EN009|unlimited|26703 | 0.2
Volcanic Queen [LODT-EN005] Common | Lightly Played Unlimited | LODT-EN005-1ST-EN-UL-2 | refused: aliasing detected ~ Volcanic Queen|LODT|LODT-EN005|unlimited -> LODT|LODT-EN005|unlimited|26699 | 0.59
Volcanic Queen [LODT-EN005] Common | Moderately Played Unlimited | LODT-EN005-1ST-EN-UL-3 | refused: aliasing detected ~ Volcanic Queen|LODT|LODT-EN005|unlimited -> LODT|LODT-EN005|unlimited|26699 | 0.4
Volcanic Queen [LODT-EN005] Common | Heavily Played Unlimited | LODT-EN005-1ST-EN-UL-4 | refused: aliasing detected ~ Volcanic Queen|LODT|LODT-EN005|unlimited -> LODT|LODT-EN005|unlimited|26699 | 0.25
Volcanic Queen [LODT-EN005] Common | Damaged Unlimited | LODT-EN005-1ST-EN-UL-5 | refused: aliasing detected ~ Volcanic Queen|LODT|LODT-EN005|unlimited -> LODT|LODT-EN005|unlimited|26699 | 0.11
Miracle Flipper [LODT-EN003] Common | Moderately Played Unlimited | LODT-EN003-1ST-EN-UL-3 | refused: aliasing detected ~ Miracle Flipper|LODT|LODT-EN003|unlimite -> LODT|LODT-EN003|unlimited|26697 | 0.2
Cross Porter [LODT-EN002] Common | Moderately Played Unlimited | LODT-EN002-1ST-EN-UL-3 | refused: aliasing detected ~ Cross Porter|LODT|LODT-EN002|unlimited|E -> LODT|LODT-EN002|unlimited|26696 | 0.4
Owner's Seal (25th Anniversary) [LODT-EN094] Rare | Near Mint Unlimited | LODT-EN094-REPRINT-EN-UL-1 | refused: aliasing detected ~ Owner's Seal|LODT|LODT-EN094|unlimited|E -> LODT-23579|LODT-EN094|unlimited|562279 | 0.99
Owner's Seal (25th Anniversary) [LODT-EN094] Rare | Lightly Played Unlimited | LODT-EN094-REPRINT-EN-UL-2 | refused: aliasing detected ~ Owner's Seal|LODT|LODT-EN094|unlimited|E -> LODT-23579|LODT-EN094|unlimited|562279 | 0.6
Nimble Musasabi (25th Anniversary) [LODT-EN086] Rare | Near Mint Unlimited | LODT-EN086-REPRINT-EN-UL-1 | refused: aliasing detected ~ Nimble Musasabi|LODT|LODT-EN086|unlimite -> LODT-23579|LODT-EN086|unlimited|562270 | 0.99
Nimble Musasabi (25th Anniversary) [LODT-EN086] Rare | Lightly Played Unlimited | LODT-EN086-REPRINT-EN-UL-2 | refused: aliasing detected ~ Nimble Musasabi|LODT|LODT-EN086|unlimite -> LODT-23579|LODT-EN086|unlimited|562270 | 0.3
Maniacal Servant (25th Anniversary) [LODT-EN085] Rare | Near Mint Unlimited | LODT-EN085-REPRINT-EN-UL-1 | refused: aliasing detected ~ Maniacal Servant|LODT|LODT-EN085|unlimit -> LODT-23579|LODT-EN085|unlimited|562269 | 0.99
Magical Exemplar (25th Anniversary) [LODT-EN084] Super Rare | Near Mint Unlimited | LODT-EN084-REPRINT-EN-UL-1 | refused: aliasing detected ~ Magical Exemplar|LODT|LODT-EN084|unlimit -> LODT-23579|LODT-EN084|unlimited|562268 | 0.99
Magical Exemplar (25th Anniversary) [LODT-EN084] Super Rare | Lightly Played Unlimited | LODT-EN084-REPRINT-EN-UL-2 | refused: aliasing detected ~ Magical Exemplar|LODT|LODT-EN084|unlimit -> LODT-23579|LODT-EN084|unlimited|562268 | 0.95
Summon Limit (25th Anniversary) [LODT-EN079] Common | Near Mint Unlimited | LODT-EN079-REPRINT-EN-UL-1 | refused: aliasing detected ~ Summon Limit|LODT|LODT-EN079|unlimited|E -> LODT-23579|LODT-EN079|unlimited|562263 | 0.49
Golden Bamboo Sword (25th Anniversary) [LODT-EN062] Common | Near Mint Unlimited | LODT-EN062-REPRINT-EN-UL-1 | refused: aliasing detected ~ Golden Bamboo Sword|LODT|LODT-EN062|unli -> LODT-23579|LODT-EN062|unlimited|562246 | 0.49
Golden Bamboo Sword (25th Anniversary) [LODT-EN062] Common | Lightly Played Unlimited | LODT-EN062-REPRINT-EN-UL-2 | refused: aliasing detected ~ Golden Bamboo Sword|LODT|LODT-EN062|unli -> LODT-23579|LODT-EN062|unlimited|562246 | 0.5
Cup of Ace (25th Anniversary) [LODT-EN050] Common | Near Mint Unlimited | LODT-EN050-REPRINT-EN-UL-1 | refused: aliasing detected ~ Cup of Ace|LODT|LODT-EN050|unlimited|Eng -> LODT-23579|LODT-EN050|unlimited|562233 | 0.49
Cup of Ace (25th Anniversary) [LODT-EN050] Common | Lightly Played Unlimited | LODT-EN050-REPRINT-EN-UL-2 | refused: aliasing detected ~ Cup of Ace|LODT|LODT-EN050|unlimited|Eng -> LODT-23579|LODT-EN050|unlimited|562233 | 0.5
Phantom Dragon (25th Anniversary) [LODT-EN041] Ultra Rare | Near Mint Unlimited | LODT-EN041-REPRINT-EN-UL-1 | refused: aliasing detected ~ Phantom Dragon|LODT|LODT-EN041|unlimited -> LODT-23579|LODT-EN041|unlimited|562221 | 4.7
Batteryman Micro-Cell (25th Anniversary) [LODT-EN032] Common | Near Mint Unlimited | LODT-EN032-REPRINT-EN-UL-1 | refused: aliasing detected ~ Batteryman Micro-Cell|LODT|LODT-EN032|un -> LODT-23579|LODT-EN032|unlimited|562212 | 0.49
Unifrog (25th Anniversary) [LODT-EN029] Common | Near Mint Unlimited | LODT-EN029-REPRINT-EN-UL-1 | refused: aliasing detected ~ Unifrog|LODT|LODT-EN029|unlimited|Englis -> LODT-23579|LODT-EN029|unlimited|562209 | 1.1
Gragonith, Lightsworn Dragon (25th Anniversary) [LODT-EN025] Common | Near Mint Unlimited | LODT-EN025-REPRINT-EN-UL-1 | refused: aliasing detected ~ Gragonith, Lightsworn Dragon|LODT|LODT-E -> LODT-23579|LODT-EN025|unlimited|562205 | 0.49
Gragonith, Lightsworn Dragon (25th Anniversary) [LODT-EN025] Common | Lightly Played Unlimited | LODT-EN025-REPRINT-EN-UL-2 | refused: aliasing detected ~ Gragonith, Lightsworn Dragon|LODT|LODT-E -> LODT-23579|LODT-EN025|unlimited|562205 | 0.4
Garoth, Lightsworn Warrior (25th Anniversary) [LODT-EN020] Common | Near Mint Unlimited | LODT-EN020-REPRINT-EN-UL-1 | refused: aliasing detected ~ Garoth, Lightsworn Warrior|LODT|LODT-EN0 -> LODT-23579|LODT-EN020|unlimited|562199 | 0.49
Garoth, Lightsworn Warrior (25th Anniversary) [LODT-EN020] Common | Lightly Played Unlimited | LODT-EN020-REPRINT-EN-UL-2 | refused: aliasing detected ~ Garoth, Lightsworn Warrior|LODT|LODT-EN0 -> LODT-23579|LODT-EN020|unlimited|562199 | 0.24
Jain, Lightsworn Paladin (25th Anniversary) [LODT-EN018] Common | Near Mint Unlimited | LODT-EN018-REPRINT-EN-UL-1 | refused: aliasing detected ~ Jain, Lightsworn Paladin|LODT|LODT-EN018 -> LODT-23579|LODT-EN018|unlimited|562196 | 0.49
Jinzo - Lord (25th Anniversary) [LODT-EN007] Super Rare | Near Mint Unlimited | LODT-EN007-REPRINT-EN-UL-1 | refused: aliasing detected ~ Jinzo - Lord|LODT|LODT-EN007|unlimited|E -> LODT-23579|LODT-EN007|unlimited|562184 | 1.2
Cross Porter (25th Anniversary) [LODT-EN002] Common | Near Mint Unlimited | LODT-EN002-REPRINT-EN-UL-1 | refused: aliasing detected ~ Cross Porter|LODT|LODT-EN002|unlimited|E -> LODT-23579|LODT-EN002|unlimited|562179 | 0.49
Cross Porter (25th Anniversary) [LODT-EN002] Common | Lightly Played Unlimited | LODT-EN002-REPRINT-EN-UL-2 | refused: aliasing detected ~ Cross Porter|LODT|LODT-EN002|unlimited|E -> LODT-23579|LODT-EN002|unlimited|562179 | 0.4
Cross Porter (25th Anniversary) [LODT-EN002] Common | Moderately Played Unlimited | LODT-EN002-REPRINT-EN-UL-3 | refused: aliasing detected ~ Cross Porter|LODT|LODT-EN002|unlimited|E -> LODT-23579|LODT-EN002|unlimited|562179 | 0.4
Mother Grizzly [RP01-EN073] Common | Moderately Played Unlimited | RP01-EN073-EN-UL-3 | refused: aliasing detected ~ Mother Grizzly|RP01|RP01-EN073|unlimited -> RP01|RP01-EN073|unlimited|78143 | 0.7
Shining Angel [RP01-EN072] Common | Lightly Played Unlimited | RP01-EN072-EN-UL-2 | refused: aliasing detected ~ Shining Angel|RP01|RP01-EN072|unlimited| -> RP01|RP01-EN072|unlimited|78142 | 1.4
Toon Summoned Skull [RP01-EN064] Common | Moderately Played Unlimited | RP01-EN064-EN-UL-3 | refused: aliasing detected ~ Toon Summoned Skull|RP01|RP01-EN064|unli -> RP01|RP01-EN064|unlimited|78134 | 1.1
Cannon Soldier [RP01-EN041] Common | Moderately Played Unlimited | RP01-EN041-EN-UL-3 | refused: aliasing detected ~ Cannon Soldier|RP01|RP01-EN041|unlimited -> RP01|RP01-EN041|unlimited|78111 | 1.5
Mask of Darkness [RP01-EN027] Common | Lightly Played Unlimited | RP01-EN027-EN-UL-2 | refused: aliasing detected ~ Mask of Darkness|RP01|RP01-EN027|unlimit -> RP01|RP01-EN027|unlimited|78097 | 0.4
Hane-Hane [RP01-EN015] Common | Lightly Played Unlimited | RP01-EN015-EN-UL-2 | refused: aliasing detected ~ Hane-Hane|RP01|RP01-EN015|unlimited|Engl -> RP01|RP01-EN015|unlimited|78085 | 0.44
Azure-Eyes Silver Dragon [SDBE-EN040] Ultra Rare | Moderately Played Unlimited | SDBE-EN040-1ST-EN-UL-3 | refused: aliasing detected ~ Azure-Eyes Silver Dragon|SDBE|SDBE-EN040 -> SDBE|SDBE-EN040|unlimited|71265 | 0.4
Compulsory Evacuation Device [SDBE-EN038] Common | Lightly Played Unlimited | SDBE-EN038-1ST-EN-UL-2 | refused: aliasing detected ~ Compulsory Evacuation Device|SDBE|SDBE-E -> SDBE|SDBE-EN038|unlimited|71263 | 0.24
Compulsory Evacuation Device [SDBE-EN038] Common | Moderately Played Unlimited | SDBE-EN038-1ST-EN-UL-3 | refused: aliasing detected ~ Compulsory Evacuation Device|SDBE|SDBE-E -> SDBE|SDBE-EN038|unlimited|71263 | 0.2
Call of the Haunted [SDBE-EN037] Common | Near Mint Unlimited | SDBE-EN037-1ST-EN-UL-1 | refused: aliasing detected ~ Call of the Haunted|SDBE|SDBE-EN037|unli -> SDBE|SDBE-EN037|unlimited|71262 | 0.25
Call of the Haunted [SDBE-EN037] Common | Lightly Played Unlimited | SDBE-EN037-1ST-EN-UL-2 | refused: aliasing detected ~ Call of the Haunted|SDBE|SDBE-EN037|unli -> SDBE|SDBE-EN037|unlimited|71262 | 0.24
Call of the Haunted [SDBE-EN037] Common | Moderately Played Unlimited | SDBE-EN037-1ST-EN-UL-3 | refused: aliasing detected ~ Call of the Haunted|SDBE|SDBE-EN037|unli -> SDBE|SDBE-EN037|unlimited|71262 | 0.2
Call of the Haunted [SDBE-EN037] Common | Heavily Played Unlimited | SDBE-EN037-1ST-EN-UL-4 | refused: aliasing detected ~ Call of the Haunted|SDBE|SDBE-EN037|unli -> SDBE|SDBE-EN037|unlimited|71262 | 0.11
Fiendish Chain [SDBE-EN034] Common | Near Mint Unlimited | SDBE-EN034-1ST-EN-UL-1 | refused: aliasing detected ~ Fiendish Chain|SDBE|SDBE-EN034|unlimited -> SDBE|SDBE-EN034|unlimited|71259 | 0.49
Fiendish Chain [SDBE-EN034] Common | Moderately Played Unlimited | SDBE-EN034-1ST-EN-UL-3 | refused: aliasing detected ~ Fiendish Chain|SDBE|SDBE-EN034|unlimited -> SDBE|SDBE-EN034|unlimited|71259 | 0.39
Castle of Dragon Souls [SDBE-EN033] Common | Heavily Played Unlimited | SDBE-EN033-1ST-EN-UL-4 | refused: aliasing detected ~ Castle of Dragon Souls|SDBE|SDBE-EN033|u -> SDBE|SDBE-EN033|unlimited|71258 | 0.11
Enemy Controller [SDBE-EN032] Common | Near Mint Unlimited | SDBE-EN032-1ST-EN-UL-1 | refused: aliasing detected ~ Enemy Controller|SDBE|SDBE-EN032|unlimit -> SDBE|SDBE-EN032|unlimited|71257 | 0.25
Enemy Controller [SDBE-EN032] Common | Lightly Played Unlimited | SDBE-EN032-1ST-EN-UL-2 | refused: aliasing detected ~ Enemy Controller|SDBE|SDBE-EN032|unlimit -> SDBE|SDBE-EN032|unlimited|71257 | 0.24
Enemy Controller [SDBE-EN032] Common | Moderately Played Unlimited | SDBE-EN032-1ST-EN-UL-3 | refused: aliasing detected ~ Enemy Controller|SDBE|SDBE-EN032|unlimit -> SDBE|SDBE-EN032|unlimited|71257 | 0.2
Swords of Revealing Light [SDBE-EN031] Common | Near Mint Unlimited | SDBE-EN031-1ST-EN-UL-1 | refused: aliasing detected ~ Swords of Revealing Light|SDBE|SDBE-EN03 -> SDBE|SDBE-EN031|unlimited|71256 | 0.25
Swords of Revealing Light [SDBE-EN031] Common | Lightly Played Unlimited | SDBE-EN031-1ST-EN-UL-2 | refused: aliasing detected ~ Swords of Revealing Light|SDBE|SDBE-EN03 -> SDBE|SDBE-EN031|unlimited|71256 | 0.44
Swords of Revealing Light [SDBE-EN031] Common | Moderately Played Unlimited | SDBE-EN031-1ST-EN-UL-3 | refused: aliasing detected ~ Swords of Revealing Light|SDBE|SDBE-EN03 -> SDBE|SDBE-EN031|unlimited|71256 | 0.39
Monster Reborn [SDBE-EN028] Common | Lightly Played Unlimited | SDBE-EN028-1ST-EN-UL-2 | refused: aliasing detected ~ Monster Reborn|SDBE|SDBE-EN028|unlimited -> SDBE|SDBE-EN028|unlimited|71253 | 0.89
Monster Reborn [SDBE-EN028] Common | Moderately Played Unlimited | SDBE-EN028-1ST-EN-UL-3 | refused: aliasing detected ~ Monster Reborn|SDBE|SDBE-EN028|unlimited -> SDBE|SDBE-EN028|unlimited|71253 | 0.79
Monster Reborn [SDBE-EN028] Common | Heavily Played Unlimited | SDBE-EN028-1ST-EN-UL-4 | refused: aliasing detected ~ Monster Reborn|SDBE|SDBE-EN028|unlimited -> SDBE|SDBE-EN028|unlimited|71253 | 0.4
One for One [SDBE-EN027] Common | Lightly Played Unlimited | SDBE-EN027-1ST-EN-UL-2 | refused: aliasing detected ~ One for One|SDBE|SDBE-EN027|unlimited|En -> SDBE|SDBE-EN027|unlimited|71252 | 0.5
One for One [SDBE-EN027] Common | Moderately Played Unlimited | SDBE-EN027-1ST-EN-UL-3 | refused: aliasing detected ~ One for One|SDBE|SDBE-EN027|unlimited|En -> SDBE|SDBE-EN027|unlimited|71252 | 0.5
One for One [SDBE-EN027] Common | Heavily Played Unlimited | SDBE-EN027-1ST-EN-UL-4 | refused: aliasing detected ~ One for One|SDBE|SDBE-EN027|unlimited|En -> SDBE|SDBE-EN027|unlimited|71252 | 0.3
Trade-In [SDBE-EN024] Common | Near Mint Unlimited | SDBE-EN024-1ST-EN-UL-1 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.49
Trade-In [SDBE-EN024] Common | Lightly Played Unlimited | SDBE-EN024-1ST-EN-UL-2 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.44
Trade-In [SDBE-EN024] Common | Moderately Played Unlimited | SDBE-EN024-1ST-EN-UL-3 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.39
Trade-In [SDBE-EN024] Common | Heavily Played Unlimited | SDBE-EN024-1ST-EN-UL-4 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.2
Burst Stream of Destruction [SDBE-EN021] Common | Near Mint Unlimited | SDBE-EN021-1ST-EN-UL-1 | refused: aliasing detected ~ Burst Stream of Destruction|SDBE|SDBE-EN -> SDBE|SDBE-EN021|unlimited|71246 | 0.25
Burst Stream of Destruction [SDBE-EN021] Common | Lightly Played Unlimited | SDBE-EN021-1ST-EN-UL-2 | refused: aliasing detected ~ Burst Stream of Destruction|SDBE|SDBE-EN -> SDBE|SDBE-EN021|unlimited|71246 | 0.24
Burst Stream of Destruction [SDBE-EN021] Common | Moderately Played Unlimited | SDBE-EN021-1ST-EN-UL-3 | refused: aliasing detected ~ Burst Stream of Destruction|SDBE|SDBE-EN -> SDBE|SDBE-EN021|unlimited|71246 | 0.2
Silver's Cry [SDBE-EN020] Common | Near Mint Unlimited | SDBE-EN020-1ST-EN-UL-1 | refused: aliasing detected ~ Silver's Cry|SDBE|SDBE-EN020|unlimited|E -> SDBE|SDBE-EN020|unlimited|71245 | 0.49
Silver's Cry [SDBE-EN020] Common | Moderately Played Unlimited | SDBE-EN020-1ST-EN-UL-3 | refused: aliasing detected ~ Silver's Cry|SDBE|SDBE-EN020|unlimited|E -> SDBE|SDBE-EN020|unlimited|71245 | 0.39
Dragon Shrine [SDBE-EN019] Super Rare | Heavily Played Unlimited | SDBE-EN019-1ST-EN-UL-4 | refused: aliasing detected ~ Dragon Shrine|SDBE|SDBE-EN019|unlimited| -> SDBE|SDBE-EN019|unlimited|71244 | 0.6
Shining Angel [SDBE-EN018] Common | Near Mint Unlimited | SDBE-EN018-1ST-EN-UL-1 | refused: aliasing detected ~ Shining Angel|SDBE|SDBE-EN018|unlimited| -> SDBE|SDBE-EN018|unlimited|71243 | 0.49
Shining Angel [SDBE-EN018] Common | Lightly Played Unlimited | SDBE-EN018-1ST-EN-UL-2 | refused: aliasing detected ~ Shining Angel|SDBE|SDBE-EN018|unlimited| -> SDBE|SDBE-EN018|unlimited|71243 | 0.44
Shining Angel [SDBE-EN018] Common | Moderately Played Unlimited | SDBE-EN018-1ST-EN-UL-3 | refused: aliasing detected ~ Shining Angel|SDBE|SDBE-EN018|unlimited| -> SDBE|SDBE-EN018|unlimited|71243 | 0.39
Shining Angel [SDBE-EN018] Common | Heavily Played Unlimited | SDBE-EN018-1ST-EN-UL-4 | refused: aliasing detected ~ Shining Angel|SDBE|SDBE-EN018|unlimited| -> SDBE|SDBE-EN018|unlimited|71243 | 0.2
Honest [SDBE-EN017] Common | Near Mint Unlimited | SDBE-EN017-1ST-EN-UL-1 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.49
Honest [SDBE-EN017] Common | Lightly Played Unlimited | SDBE-EN017-1ST-EN-UL-2 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.44
Honest [SDBE-EN017] Common | Moderately Played Unlimited | SDBE-EN017-1ST-EN-UL-3 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.39
Honest [SDBE-EN017] Common | Heavily Played Unlimited | SDBE-EN017-1ST-EN-UL-4 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.2
Honest [SDBE-EN017] Common | Damaged Unlimited | SDBE-EN017-1ST-EN-UL-5 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.12
Kaiser Sea Horse [SDBE-EN016] Common | Moderately Played Unlimited | SDBE-EN016-1ST-EN-UL-3 | refused: aliasing detected ~ Kaiser Sea Horse|SDBE|SDBE-EN016|unlimit -> SDBE|SDBE-EN016|unlimited|71241 | 0.2
Herald of Creation [SDBE-EN015] Common | Near Mint Unlimited | SDBE-EN015-1ST-EN-UL-1 | refused: aliasing detected ~ Herald of Creation|SDBE|SDBE-EN015|unlim -> SDBE|SDBE-EN015|unlimited|71240 | 0.25
Herald of Creation [SDBE-EN015] Common | Lightly Played Unlimited | SDBE-EN015-1ST-EN-UL-2 | refused: aliasing detected ~ Herald of Creation|SDBE|SDBE-EN015|unlim -> SDBE|SDBE-EN015|unlimited|71240 | 0.24
The White Stone of Legend [SDBE-EN013] Common | Near Mint Unlimited | SDBE-EN013-1ST-EN-UL-1 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.49
The White Stone of Legend [SDBE-EN013] Common | Lightly Played Unlimited | SDBE-EN013-1ST-EN-UL-2 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.44
The White Stone of Legend [SDBE-EN013] Common | Moderately Played Unlimited | SDBE-EN013-1ST-EN-UL-3 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.39
The White Stone of Legend [SDBE-EN013] Common | Heavily Played Unlimited | SDBE-EN013-1ST-EN-UL-4 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.2
The White Stone of Legend [SDBE-EN013] Common | Damaged Unlimited | SDBE-EN013-1ST-EN-UL-5 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.12
Divine Dragon Apocralyph [SDBE-EN012] Common | Lightly Played Unlimited | SDBE-EN012-1ST-EN-UL-2 | refused: aliasing detected ~ Divine Dragon Apocralyph|SDBE|SDBE-EN012 -> SDBE|SDBE-EN012|unlimited|71237 | 0.24
Hieratic Dragon of Tefnuit [SDBE-EN010] Common | Near Mint Unlimited | SDBE-EN010-1ST-EN-UL-1 | refused: aliasing detected ~ Hieratic Dragon of Tefnuit|SDBE|SDBE-EN0 -> SDBE|SDBE-EN010|unlimited|71235 | 0.25
Hieratic Dragon of Tefnuit [SDBE-EN010] Common | Lightly Played Unlimited | SDBE-EN010-1ST-EN-UL-2 | refused: aliasing detected ~ Hieratic Dragon of Tefnuit|SDBE|SDBE-EN0 -> SDBE|SDBE-EN010|unlimited|71235 | 0.24
Hieratic Dragon of Tefnuit [SDBE-EN010] Common | Moderately Played Unlimited | SDBE-EN010-1ST-EN-UL-3 | refused: aliasing detected ~ Hieratic Dragon of Tefnuit|SDBE|SDBE-EN0 -> SDBE|SDBE-EN010|unlimited|71235 | 0.2
Hieratic Dragon of Tefnuit [SDBE-EN010] Common | Damaged Unlimited | SDBE-EN010-1ST-EN-UL-5 | refused: aliasing detected ~ Hieratic Dragon of Tefnuit|SDBE|SDBE-EN0 -> SDBE|SDBE-EN010|unlimited|71235 | 0.06
Kaiser Glider [SDBE-EN009] Common | Lightly Played Unlimited | SDBE-EN009-1ST-EN-UL-2 | refused: aliasing detected ~ Kaiser Glider|SDBE|SDBE-EN009|unlimited| -> SDBE|SDBE-EN009|unlimited|71234 | 0.24
Darkstorm Dragon [SDBE-EN008] Common | Near Mint Unlimited | SDBE-EN008-1ST-EN-UL-1 | refused: aliasing detected ~ Darkstorm Dragon|SDBE|SDBE-EN008|unlimit -> SDBE|SDBE-EN008|unlimited|71233 | 0.25
Darkstorm Dragon [SDBE-EN008] Common | Heavily Played Unlimited | SDBE-EN008-1ST-EN-UL-4 | refused: aliasing detected ~ Darkstorm Dragon|SDBE|SDBE-EN008|unlimit -> SDBE|SDBE-EN008|unlimited|71233 | 0.11
Rider of the Storm Winds [SDBE-EN007] Common | Moderately Played Unlimited | SDBE-EN007-1ST-EN-UL-3 | refused: aliasing detected ~ Rider of the Storm Winds|SDBE|SDBE-EN007 -> SDBE|SDBE-EN007|unlimited|71232 | 0.2
Rider of the Storm Winds [SDBE-EN007] Common | Heavily Played Unlimited | SDBE-EN007-1ST-EN-UL-4 | refused: aliasing detected ~ Rider of the Storm Winds|SDBE|SDBE-EN007 -> SDBE|SDBE-EN007|unlimited|71232 | 0.11
Maiden with Eyes of Blue [SDBE-EN006] Super Rare | Lightly Played Unlimited | SDBE-EN006-1ST-EN-UL-2 | refused: aliasing detected ~ Maiden with Eyes of Blue|SDBE|SDBE-EN006 -> SDBE|SDBE-EN006|unlimited|71231 | 0.44
Maiden with Eyes of Blue [SDBE-EN006] Super Rare | Moderately Played Unlimited | SDBE-EN006-1ST-EN-UL-3 | refused: aliasing detected ~ Maiden with Eyes of Blue|SDBE|SDBE-EN006 -> SDBE|SDBE-EN006|unlimited|71231 | 0.39
Maiden with Eyes of Blue [SDBE-EN006] Super Rare | Heavily Played Unlimited | SDBE-EN006-1ST-EN-UL-4 | refused: aliasing detected ~ Maiden with Eyes of Blue|SDBE|SDBE-EN006 -> SDBE|SDBE-EN006|unlimited|71231 | 0.2
Trade-In [SDBE-EN024] Common | Near Mint Unlimited | SDBE-EN024-1ST-EN-UL-1 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.25
Honest [SDBE-EN017] Common | Lightly Played Unlimited | SDBE-EN017-1ST-EN-UL-2 | refused: aliasing detected ~ Honest|SDBE|SDBE-EN017|unlimited|English -> SDBE|SDBE-EN017|unlimited|71242 | 0.24
The White Stone of Legend [SDBE-EN013] Common | Near Mint Unlimited | SDBE-EN013-1ST-EN-UL-1 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.25
Trade-In (25th Anniversary) [LDK2-ENK28] Common | Near Mint Unlimited | LDK2-ENK28-REPRINT-EN-UL-1 | refused: aliasing detected ~ Trade-In|LDK2|LDK2-ENK28|unlimited|Engli -> LDK2-23469|LDK2-ENK28|unlimited|543106 | 0.25
Torrential Tribute (25th Anniversary) [LDK2-ENJ38] Common | Near Mint Unlimited | LDK2-ENJ38-REPRINT-EN-UL-1 | refused: aliasing detected ~ Torrential Tribute|LDK2|LDK2-ENJ38|unlim -> LDK2-23469|LDK2-ENJ38|unlimited|543071 | 0.4
Torrential Tribute (25th Anniversary) [LDK2-ENJ38] Common | Lightly Played Unlimited | LDK2-ENJ38-REPRINT-EN-UL-2 | refused: aliasing detected ~ Torrential Tribute|LDK2|LDK2-ENJ38|unlim -> LDK2-23469|LDK2-ENJ38|unlimited|543071 | 0.4
The White Stone of Legend (25th Anniversary) [LDK2-ENK04] Common | Near Mint Unlimited | LDK2-ENK04-REPRINT-EN-UL-1 | refused: aliasing detected ~ The White Stone of Legend|LDK2|LDK2-ENK0 -> LDK2-23469|LDK2-ENK04|unlimited|543082 | 0.25
The White Stone of Ancients (25th Anniversary) [LDK2-ENK05] Common | Near Mint Unlimited | LDK2-ENK05-REPRINT-EN-UL-1 | refused: aliasing detected ~ The White Stone of Ancients|LDK2|LDK2-EN -> LDK2-23469|LDK2-ENK05|unlimited|543083 | 0.3
Silent Magician LV4 (25th Anniversary) [LDK2-ENY14] Common | Near Mint Unlimited | LDK2-ENY14-REPRINT-EN-UL-1 | refused: aliasing detected ~ Silent Magician LV4|LDK2|LDK2-ENY14|unli -> LDK2-23469|LDK2-ENY14|unlimited|543142 | 0.25
Shrink (25th Anniversary) [LDK2-ENK24] Common | Near Mint Unlimited | LDK2-ENK24-REPRINT-EN-UL-1 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2-23469|LDK2-ENK24|unlimited|543102 | 0.25
Scapegoat (25th Anniversary) [LDK2-ENJ28] Common | Near Mint Unlimited | LDK2-ENJ28-REPRINT-EN-UL-1 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2-23469|LDK2-ENJ28|unlimited|543061 | 0.3
Scapegoat (25th Anniversary) [LDK2-ENJ28] Common | Lightly Played Unlimited | LDK2-ENJ28-REPRINT-EN-UL-2 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2-23469|LDK2-ENJ28|unlimited|543061 | 0.3
Protector with Eyes of Blue (25th Anniversary) [LDK2-ENK07] Common | Near Mint Unlimited | LDK2-ENK07-REPRINT-EN-UL-1 | refused: aliasing detected ~ Protector with Eyes of Blue|LDK2|LDK2-EN -> LDK2-23469|LDK2-ENK07|unlimited|543085 | 0.25
Obliterate!!! (25th Anniversary) [LDK2-ENY03] Ultra Rare | Near Mint Unlimited | LDK2-ENY03-REPRINT-EN-UL-1 | refused: aliasing detected ~ Obliterate!!!|LDK2|LDK2-ENY03|unlimited| -> LDK2-23469|LDK2-ENY03|unlimited|543131 | 0.4
Mystical Space Typhoon (25th Anniversary) [LDK2-ENJ32] Common | Near Mint Unlimited | LDK2-ENJ32-REPRINT-EN-UL-1 | refused: aliasing detected ~ Mystical Space Typhoon|LDK2|LDK2-ENJ32|u -> LDK2-23469|LDK2-ENJ32|unlimited|543065 | 0.6
Master with Eyes of Blue (25th Anniversary) [LDK2-ENK08] Common | Near Mint Unlimited | LDK2-ENK08-REPRINT-EN-UL-1 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2-23469|LDK2-ENK08|unlimited|543086 | 0.25
Magical Hats (25th Anniversary) [LDK2-ENY36] Common | Near Mint Unlimited | LDK2-ENY36-REPRINT-EN-UL-1 | refused: aliasing detected ~ Magical Hats|LDK2|LDK2-ENY36|unlimited|E -> LDK2-23469|LDK2-ENY36|unlimited|543164 | 0.25
Gravity Bind (25th Anniversary) [LDK2-ENY40] Common | Near Mint Unlimited | LDK2-ENY40-REPRINT-EN-UL-1 | refused: aliasing detected ~ Gravity Bind|LDK2|LDK2-ENY40|unlimited|E -> LDK2-23469|LDK2-ENY40|unlimited|543168 | 0.6
Gold Sarcophagus (25th Anniversary) [LDK2-ENY22] Common | Lightly Played Unlimited | LDK2-ENY22-REPRINT-EN-UL-2 | refused: aliasing detected ~ Gold Sarcophagus|LDK2|LDK2-ENY22|unlimit -> LDK2-23469|LDK2-ENY22|unlimited|543150 | 0.24
Foolish Burial (25th Anniversary) [LDK2-ENJ29] Common | Near Mint Unlimited | LDK2-ENJ29-REPRINT-EN-UL-1 | refused: aliasing detected ~ Foolish Burial|LDK2|LDK2-ENJ29|unlimited -> LDK2-23469|LDK2-ENJ29|unlimited|543062 | 0.5
Enemy Controller (25th Anniversary) [LDK2-ENK23] Common | Near Mint Unlimited | LDK2-ENK23-REPRINT-EN-UL-1 | refused: aliasing detected ~ Enemy Controller|LDK2|LDK2-ENK23|unlimit -> LDK2-23469|LDK2-ENK23|unlimited|543101 | 0.25
Dragon Spirit of White (25th Anniversary) [LDK2-ENK02] Common | Near Mint Unlimited | LDK2-ENK02-REPRINT-EN-UL-1 | refused: aliasing detected ~ Dragon Spirit of White|LDK2|LDK2-ENK02|u -> LDK2-23469|LDK2-ENK02|unlimited|543080 | 0.25
Dark Factory of Mass Production (25th Anniversary) [LDK2-ENY31] Common | Near Mint Unlimited | LDK2-ENY31-REPRINT-EN-UL-1 | refused: aliasing detected ~ Dark Factory of Mass Production|LDK2|LDK -> LDK2-23469|LDK2-ENY31|unlimited|543159 | 0.25
Call of the Haunted (25th Anniversary) [LDK2-ENJ37] Common | Near Mint Unlimited | LDK2-ENJ37-REPRINT-EN-UL-1 | refused: aliasing detected ~ Call of the Haunted|LDK2|LDK2-ENJ37|unli -> LDK2-23469|LDK2-ENJ37|unlimited|543070 | 0.25
Backup Soldier (25th Anniversary) [LDK2-ENY39] Common | Near Mint Unlimited | LDK2-ENY39-REPRINT-EN-UL-1 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2-23469|LDK2-ENY39|unlimited|543167 | 0.25
Backup Soldier (25th Anniversary) [LDK2-ENY39] Common | Lightly Played Unlimited | LDK2-ENY39-REPRINT-EN-UL-2 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2-23469|LDK2-ENY39|unlimited|543167 | 0.24
Swords of Revealing Light [YGLD-ENC25] Common | Near Mint Unlimited | YGLD-ENC25-EN-UL-1 | refused: aliasing detected ~ Swords of Revealing Light|YGLD|YGLD-ENC2 -> YGLD|YGLD-ENC25|unlimited|108309 | 0.99
Swords of Revealing Light [YGLD-ENC25] Common | Lightly Played Unlimited | YGLD-ENC25-EN-UL-2 | refused: aliasing detected ~ Swords of Revealing Light|YGLD|YGLD-ENC2 -> YGLD|YGLD-ENC25|unlimited|108309 | 0.89
Monster Reborn [YGLD-ENC24] Common | Near Mint Unlimited | YGLD-ENC24-EN-UL-1 | refused: aliasing detected ~ Monster Reborn|YGLD|YGLD-ENC24|unlimited -> YGLD|YGLD-ENC24|unlimited|108308 | 0.99
Monster Reborn [YGLD-ENC24] Common | Moderately Played Unlimited | YGLD-ENC24-EN-UL-3 | refused: aliasing detected ~ Monster Reborn|YGLD|YGLD-ENC24|unlimited -> YGLD|YGLD-ENC24|unlimited|108308 | 0.79
Kuriboh [YGLD-ENC23] Common | Lightly Played Unlimited | YGLD-ENC23-EN-UL-2 | refused: aliasing detected ~ Kuriboh|YGLD|YGLD-ENC23|unlimited|Englis -> YGLD|YGLD-ENC23|unlimited|108307 | 0.44
Kuriboh [YGLD-ENC23] Common | Moderately Played Unlimited | YGLD-ENC23-EN-UL-3 | refused: aliasing detected ~ Kuriboh|YGLD|YGLD-ENC23|unlimited|Englis -> YGLD|YGLD-ENC23|unlimited|108307 | 0.39
Marshmallon [YGLD-ENC22] Common | Near Mint Unlimited | YGLD-ENC22-EN-UL-1 | refused: aliasing detected ~ Marshmallon|YGLD|YGLD-ENC22|unlimited|En -> YGLD|YGLD-ENC22|unlimited|108306 | 0.49
Marshmallon [YGLD-ENC22] Common | Lightly Played Unlimited | YGLD-ENC22-EN-UL-2 | refused: aliasing detected ~ Marshmallon|YGLD|YGLD-ENC22|unlimited|En -> YGLD|YGLD-ENC22|unlimited|108306 | 0.44
Marshmallon [YGLD-ENC22] Common | Moderately Played Unlimited | YGLD-ENC22-EN-UL-3 | refused: aliasing detected ~ Marshmallon|YGLD|YGLD-ENC22|unlimited|En -> YGLD|YGLD-ENC22|unlimited|108306 | 0.39
Token (Joey) [LDK2-ENT03] Ultra Rare | Heavily Played Limited | LDK2-ENT03-EN-LI-4 | refused: aliasing detected ~ Token: Joey|LDK2|LDK2-ENT03|limited|Engl -> LDK2|LDK2-ENT03|limited|123610 | 1
Torrential Tribute [LDK2-ENJ38] Common | Near Mint Unlimited | LDK2-ENJ38-EN-UL-1 | refused: aliasing detected ~ Torrential Tribute|LDK2|LDK2-ENJ38|unlim -> LDK2|LDK2-ENJ38|unlimited|123604 | 0.49
Torrential Tribute [LDK2-ENJ38] Common | Moderately Played Unlimited | LDK2-ENJ38-EN-UL-3 | refused: aliasing detected ~ Torrential Tribute|LDK2|LDK2-ENJ38|unlim -> LDK2|LDK2-ENJ38|unlimited|123604 | 0.39
Call of the Haunted [LDK2-ENJ37] Common | Lightly Played Unlimited | LDK2-ENJ37-EN-UL-2 | refused: aliasing detected ~ Call of the Haunted|LDK2|LDK2-ENJ37|unli -> LDK2|LDK2-ENJ37|unlimited|123603 | 0.44
Call of the Haunted [LDK2-ENJ37] Common | Moderately Played Unlimited | LDK2-ENJ37-EN-UL-3 | refused: aliasing detected ~ Call of the Haunted|LDK2|LDK2-ENJ37|unli -> LDK2|LDK2-ENJ37|unlimited|123603 | 0.39
Kunai with Chain [LDK2-ENJ36] Common | Near Mint Unlimited | LDK2-ENJ36-EN-UL-1 | refused: aliasing detected ~ Kunai with Chain|LDK2|LDK2-ENJ36|unlimit -> LDK2|LDK2-ENJ36|unlimited|123602 | 0.25
Mystical Space Typhoon [LDK2-ENJ32] Common | Near Mint Unlimited | LDK2-ENJ32-EN-UL-1 | refused: aliasing detected ~ Mystical Space Typhoon|LDK2|LDK2-ENJ32|u -> LDK2|LDK2-ENJ32|unlimited|123598 | 0.99
Mystical Space Typhoon [LDK2-ENJ32] Common | Lightly Played Unlimited | LDK2-ENJ32-EN-UL-2 | refused: aliasing detected ~ Mystical Space Typhoon|LDK2|LDK2-ENJ32|u -> LDK2|LDK2-ENJ32|unlimited|123598 | 0.89
Foolish Burial [LDK2-ENJ29] Common | Near Mint Unlimited | LDK2-ENJ29-EN-UL-1 | refused: aliasing detected ~ Foolish Burial|LDK2|LDK2-ENJ29|unlimited -> LDK2|LDK2-ENJ29|unlimited|123596 | 0.99
Foolish Burial [LDK2-ENJ29] Common | Lightly Played Unlimited | LDK2-ENJ29-EN-UL-2 | refused: aliasing detected ~ Foolish Burial|LDK2|LDK2-ENJ29|unlimited -> LDK2|LDK2-ENJ29|unlimited|123596 | 0.89
Foolish Burial [LDK2-ENJ29] Common | Moderately Played Unlimited | LDK2-ENJ29-EN-UL-3 | refused: aliasing detected ~ Foolish Burial|LDK2|LDK2-ENJ29|unlimited -> LDK2|LDK2-ENJ29|unlimited|123596 | 0.79
Scapegoat [LDK2-ENJ28] Common | Near Mint Unlimited | LDK2-ENJ28-EN-UL-1 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2|LDK2-ENJ28|unlimited|123595 | 0.25
Scapegoat [LDK2-ENJ28] Common | Moderately Played Unlimited | LDK2-ENJ28-EN-UL-3 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2|LDK2-ENJ28|unlimited|123595 | 0.2
Cards of the Red Stone [LDK2-ENJ25] Common | Near Mint Unlimited | LDK2-ENJ25-EN-UL-1 | refused: aliasing detected ~ Cards of the Red Stone|LDK2|LDK2-ENJ25|u -> LDK2|LDK2-ENJ25|unlimited|123591 | 0.49
Cards of the Red Stone [LDK2-ENJ25] Common | Lightly Played Unlimited | LDK2-ENJ25-EN-UL-2 | refused: aliasing detected ~ Cards of the Red Stone|LDK2|LDK2-ENJ25|u -> LDK2|LDK2-ENJ25|unlimited|123591 | 0.44
Inferno Fire Blast [LDK2-ENJ23] Common | Lightly Played Unlimited | LDK2-ENJ23-EN-UL-2 | refused: aliasing detected ~ Inferno Fire Blast|LDK2|LDK2-ENJ23|unlim -> LDK2|LDK2-ENJ23|unlimited|123589 | 0.24
Inferno Fire Blast [LDK2-ENJ23] Common | Moderately Played Unlimited | LDK2-ENJ23-EN-UL-3 | refused: aliasing detected ~ Inferno Fire Blast|LDK2|LDK2-ENJ23|unlim -> LDK2|LDK2-ENJ23|unlimited|123589 | 0.2
Dark Valkyria [LDK2-ENJ19] Common | Lightly Played Unlimited | LDK2-ENJ19-EN-UL-2 | refused: aliasing detected ~ Dark Valkyria|LDK2|LDK2-ENJ19|unlimited| -> LDK2|LDK2-ENJ19|unlimited|123585 | 0.44
Blazewing Butterfly [LDK2-ENJ18] Common | Moderately Played Unlimited | LDK2-ENJ18-EN-UL-3 | refused: aliasing detected ~ Blazewing Butterfly|LDK2|LDK2-ENJ18|unli -> LDK2|LDK2-ENJ18|unlimited|123584 | 0.2
Phoenix Gearfried [LDK2-ENJ16] Common | Near Mint Unlimited | LDK2-ENJ16-EN-UL-1 | refused: aliasing detected ~ Phoenix Gearfried|LDK2|LDK2-ENJ16|unlimi -> LDK2|LDK2-ENJ16|unlimited|123582 | 0.49
Phoenix Gearfried [LDK2-ENJ16] Common | Lightly Played Unlimited | LDK2-ENJ16-EN-UL-2 | refused: aliasing detected ~ Phoenix Gearfried|LDK2|LDK2-ENJ16|unlimi -> LDK2|LDK2-ENJ16|unlimited|123582 | 0.44
Alpha The Magnet Warrior [RP02-EN089] Rare | Damaged Unlimited | RP02-EN089-EN-UL-5 | refused: aliasing detected ~ Alpha The Magnet Warrior|RP02|RP02-EN089 -> RP02|RP02-EN089|unlimited|78261 | 1.1
Reckless Greed [RP02-EN071] Common | Lightly Played Unlimited | RP02-EN071-EN-UL-2 | refused: aliasing detected ~ Reckless Greed|RP02|RP02-EN071|unlimited -> RP02|RP02-EN071|unlimited|78243 | 0.89
Reckless Greed [RP02-EN071] Common | Moderately Played Unlimited | RP02-EN071-EN-UL-3 | refused: aliasing detected ~ Reckless Greed|RP02|RP02-EN071|unlimited -> RP02|RP02-EN071|unlimited|78243 | 0.79
Book of Moon [RP02-EN070] Common | Damaged Unlimited | RP02-EN070-EN-UL-5 | refused: aliasing detected ~ Book of Moon|RP02|RP02-EN070|unlimited|E -> RP02|RP02-EN070|unlimited|78242 | 0.3
Don Zaloog [RP02-EN068] Rare | Lightly Played Unlimited | RP02-EN068-EN-UL-2 | refused: aliasing detected ~ Don Zaloog|RP02|RP02-EN068|unlimited|Eng -> RP02|RP02-EN068|unlimited|78240 | 3.8
Don Zaloog [RP02-EN068] Rare | Moderately Played Unlimited | RP02-EN068-EN-UL-3 | refused: aliasing detected ~ Don Zaloog|RP02|RP02-EN068|unlimited|Eng -> RP02|RP02-EN068|unlimited|78240 | 3.5
Injection Fairy Lily [RP02-EN065] Ultra Rare | Lightly Played Unlimited | RP02-EN065-EN-UL-2 | refused: aliasing detected ~ Injection Fairy Lily|RP02|RP02-EN065|unl -> RP02|RP02-EN065|unlimited|78236 | 27.55
Bottomless Trap Hole [RP02-EN064] Common | Moderately Played Unlimited | RP02-EN064-EN-UL-3 | refused: aliasing detected ~ Bottomless Trap Hole|RP02|RP02-EN064|unl -> RP02|RP02-EN064|unlimited|78235 | 0.8
Creature Swap [RP02-EN063] Common | Moderately Played Unlimited | RP02-EN063-EN-UL-3 | refused: aliasing detected ~ Creature Swap|RP02|RP02-EN063|unlimited| -> RP02|RP02-EN063|unlimited|78234 | 0.79
A Legendary Ocean [RP02-EN062] Common | Lightly Played Unlimited | RP02-EN062-EN-UL-2 | refused: aliasing detected ~ A Legendary Ocean|RP02|RP02-EN062|unlimi -> RP02|RP02-EN062|unlimited|78233 | 0.89
A Legendary Ocean [RP02-EN062] Common | Moderately Played Unlimited | RP02-EN062-EN-UL-3 | refused: aliasing detected ~ A Legendary Ocean|RP02|RP02-EN062|unlimi -> RP02|RP02-EN062|unlimited|78233 | 0.79
Asura Priest [RP02-EN061] Common | Moderately Played Unlimited | RP02-EN061-EN-UL-3 | refused: aliasing detected ~ Asura Priest|RP02|RP02-EN061|unlimited|E -> RP02|RP02-EN061|unlimited|78232 | 1.2
Freed the Matchless General [RP02-EN054] Rare | Lightly Played Unlimited | RP02-EN054-EN-UL-2 | refused: aliasing detected ~ Freed the Matchless General|RP02|RP02-EN -> RP02|RP02-EN054|unlimited|78225 | 1.8
Opticlops [RP02-EN053] Common | Near Mint Unlimited | RP02-EN053-EN-UL-1 | refused: aliasing detected ~ Opticlops|RP02|RP02-EN053|unlimited|Engl -> RP02|RP02-EN053|unlimited|78224 | 0.25
Yata-Garasu [RP02-EN051] Common | Moderately Played Unlimited | RP02-EN051-EN-UL-3 | refused: aliasing detected ~ Yata-Garasu|RP02|RP02-EN051|unlimited|En -> RP02|RP02-EN051|unlimited|78222 | 0.79
Yata-Garasu [RP02-EN051] Common | Heavily Played Unlimited | RP02-EN051-EN-UL-4 | refused: aliasing detected ~ Yata-Garasu|RP02|RP02-EN051|unlimited|En -> RP02|RP02-EN051|unlimited|78222 | 0.4
Magic Cylinder [RP02-EN050] Rare | Lightly Played Unlimited | RP02-EN050-EN-UL-2 | refused: aliasing detected ~ Magic Cylinder|RP02|RP02-EN050|unlimited -> RP02|RP02-EN050|unlimited|78221 | 2.1
Magic Cylinder [RP02-EN050] Rare | Moderately Played Unlimited | RP02-EN050-EN-UL-3 | refused: aliasing detected ~ Magic Cylinder|RP02|RP02-EN050|unlimited -> RP02|RP02-EN050|unlimited|78221 | 1.9
Magic Cylinder [RP02-EN050] Rare | Damaged Unlimited | RP02-EN050-EN-UL-5 | refused: aliasing detected ~ Magic Cylinder|RP02|RP02-EN050|unlimited -> RP02|RP02-EN050|unlimited|78221 | 1.1
Spirit Message "L" [RP02-EN049] Common | Near Mint Unlimited | RP02-EN049-EN-UL-1 | refused: aliasing detected ~ Spirit Message "L"|RP02|RP02-EN049|unlim -> RP02|RP02-EN049|unlimited|78220 | 0.99
Spirit Message "L" [RP02-EN049] Common | Moderately Played Unlimited | RP02-EN049-EN-UL-3 | refused: aliasing detected ~ Spirit Message "L"|RP02|RP02-EN049|unlim -> RP02|RP02-EN049|unlimited|78220 | 0.79
Spirit Message "A" [RP02-EN048] Common | Lightly Played Unlimited | RP02-EN048-EN-UL-2 | refused: aliasing detected ~ Spirit Message "A"|RP02|RP02-EN048|unlim -> RP02|RP02-EN048|unlimited|78219 | 0.89
Spirit Message "A" [RP02-EN048] Common | Moderately Played Unlimited | RP02-EN048-EN-UL-3 | refused: aliasing detected ~ Spirit Message "A"|RP02|RP02-EN048|unlim -> RP02|RP02-EN048|unlimited|78219 | 0.79
Spirit Message "A" [RP02-EN048] Common | Heavily Played Unlimited | RP02-EN048-EN-UL-4 | refused: aliasing detected ~ Spirit Message "A"|RP02|RP02-EN048|unlim -> RP02|RP02-EN048|unlimited|78219 | 0.4
Spirit Message "N" [RP02-EN047] Common | Lightly Played Unlimited | RP02-EN047-EN-UL-2 | refused: aliasing detected ~ Spirit Message "N"|RP02|RP02-EN047|unlim -> RP02|RP02-EN047|unlimited|78218 | 0.89
Spirit Message "N" [RP02-EN047] Common | Moderately Played Unlimited | RP02-EN047-EN-UL-3 | refused: aliasing detected ~ Spirit Message "N"|RP02|RP02-EN047|unlim -> RP02|RP02-EN047|unlimited|78218 | 0.39
Spirit Message "I" [RP02-EN046] Common | Lightly Played Unlimited | RP02-EN046-EN-UL-2 | refused: aliasing detected ~ Spirit Message "I"|RP02|RP02-EN046|unlim -> RP02|RP02-EN046|unlimited|78217 | 0.89
Spirit Message "I" [RP02-EN046] Common | Moderately Played Unlimited | RP02-EN046-EN-UL-3 | refused: aliasing detected ~ Spirit Message "I"|RP02|RP02-EN046|unlim -> RP02|RP02-EN046|unlimited|78217 | 0.79
Gilasaurus [RP02-EN043] Common | Near Mint Unlimited | RP02-EN043-EN-UL-1 | refused: aliasing detected ~ Gilasaurus|RP02|RP02-EN043|unlimited|Eng -> RP02|RP02-EN043|unlimited|78214 | 0.49
Gilasaurus [RP02-EN043] Common | Lightly Played Unlimited | RP02-EN043-EN-UL-2 | refused: aliasing detected ~ Gilasaurus|RP02|RP02-EN043|unlimited|Eng -> RP02|RP02-EN043|unlimited|78214 | 0.44
Bazoo the Soul-Eater [RP02-EN041] Common | Lightly Played Unlimited | RP02-EN041-EN-UL-2 | refused: aliasing detected ~ Bazoo the Soul-Eater|RP02|RP02-EN041|unl -> RP02|RP02-EN041|unlimited|78212 | 0.44
Jam Defender [RP02-EN036] Super Rare | Moderately Played Unlimited | RP02-EN036-EN-UL-3 | refused: aliasing detected ~ Jam Defender|RP02|RP02-EN036|unlimited|E -> RP02|RP02-EN036|unlimited|78207 | 1.6
Torrential Tribute [RP02-EN034] Common | Moderately Played Unlimited | RP02-EN034-EN-UL-3 | refused: aliasing detected ~ Torrential Tribute|RP02|RP02-EN034|unlim -> RP02|RP02-EN034|unlimited|78205 | 0.8
Tornado Wall [RP02-EN033] Common | Moderately Played Unlimited | RP02-EN033-EN-UL-3 | refused: aliasing detected ~ Tornado Wall|RP02|RP02-EN033|unlimited|E -> RP02|RP02-EN033|unlimited|78204 | 0.6
Curse of the Masked Beast [RP02-EN030] Common | Moderately Played Unlimited | RP02-EN030-EN-UL-3 | refused: aliasing detected ~ Curse of the Masked Beast|RP02|RP02-EN03 -> RP02|RP02-EN030|unlimited|78201 | 0.79
Gemini Elf [RP02-EN026] Common | Moderately Played Unlimited | RP02-EN026-EN-UL-3 | refused: aliasing detected ~ Gemini Elf|RP02|RP02-EN026|unlimited|Eng -> RP02|RP02-EN026|unlimited|78197 | 0.8
Mad Sword Beast [RP02-EN023] Common | Near Mint Unlimited | RP02-EN023-EN-UL-1 | refused: aliasing detected ~ Mad Sword Beast|RP02|RP02-EN023|unlimite -> RP02|RP02-EN023|unlimited|78194 | 0.99
4-Starred Ladybug of Doom [RP02-EN022] Common | Moderately Played Unlimited | RP02-EN022-EN-UL-3 | refused: aliasing detected ~ 4-Starred Ladybug of Doom|RP02|RP02-EN02 -> RP02|RP02-EN022|unlimited|78193 | 0.79
Thousand-Eyes Idol [RP02-EN020] Common | Near Mint Unlimited | RP02-EN020-EN-UL-1 | refused: aliasing detected ~ Thousand-Eyes Idol|RP02|RP02-EN020|unlim -> RP02|RP02-EN020|unlimited|78191 | 0.6
Gravity Bind [RP02-EN018] Common | Damaged Unlimited | RP02-EN018-EN-UL-5 | refused: aliasing detected ~ Gravity Bind|RP02|RP02-EN018|unlimited|E -> RP02|RP02-EN018|unlimited|78189 | 0.5
Insect Imitation [RP02-EN016] Common | Moderately Played Unlimited | RP02-EN016-EN-UL-3 | refused: aliasing detected ~ Insect Imitation|RP02|RP02-EN016|unlimit -> RP02|RP02-EN016|unlimited|78187 | 0.4
Insect Imitation [RP02-EN016] Common | Heavily Played Unlimited | RP02-EN016-EN-UL-4 | refused: aliasing detected ~ Insect Imitation|RP02|RP02-EN016|unlimit -> RP02|RP02-EN016|unlimited|78187 | 0.3
Premature Burial [RP02-EN012] Common | Lightly Played Unlimited | RP02-EN012-EN-UL-2 | refused: aliasing detected ~ Premature Burial|RP02|RP02-EN012|unlimit -> RP02|RP02-EN012|unlimited|78183 | 0.89
Premature Burial [RP02-EN012] Common | Moderately Played Unlimited | RP02-EN012-EN-UL-3 | refused: aliasing detected ~ Premature Burial|RP02|RP02-EN012|unlimit -> RP02|RP02-EN012|unlimited|78183 | 0.79
Magical Hats [RP02-EN010] Rare | Moderately Played Unlimited | RP02-EN010-EN-UL-3 | refused: aliasing detected ~ Magical Hats|RP02|RP02-EN010|unlimited|E -> RP02|RP02-EN010|unlimited|78181 | 1.2
Ceasefire [RP02-EN009] Rare | Heavily Played Unlimited | RP02-EN009-EN-UL-4 | refused: aliasing detected ~ Ceasefire|RP02|RP02-EN009|unlimited|Engl -> RP02|RP02-EN009|unlimited|78180 | 0.8
Appropriate [RP02-EN008] Common | Near Mint Unlimited | RP02-EN008-EN-UL-1 | refused: aliasing detected ~ Appropriate|RP02|RP02-EN008|unlimited|En -> RP02|RP02-EN008|unlimited|78179 | 0.99
Appropriate [RP02-EN008] Common | Moderately Played Unlimited | RP02-EN008-EN-UL-3 | refused: aliasing detected ~ Appropriate|RP02|RP02-EN008|unlimited|En -> RP02|RP02-EN008|unlimited|78179 | 0.79
Call of the Haunted [RP02-EN006] Common | Moderately Played Unlimited | RP02-EN006-EN-UL-3 | refused: aliasing detected ~ Call of the Haunted|RP02|RP02-EN006|unli -> RP02|RP02-EN006|unlimited|78177 | 0.39
Call of the Haunted [RP02-EN006] Common | Heavily Played Unlimited | RP02-EN006-EN-UL-4 | refused: aliasing detected ~ Call of the Haunted|RP02|RP02-EN006|unli -> RP02|RP02-EN006|unlimited|78177 | 0.4
Dust Tornado [RP02-EN005] Common | Moderately Played Unlimited | RP02-EN005-EN-UL-3 | refused: aliasing detected ~ Dust Tornado|RP02|RP02-EN005|unlimited|E -> RP02|RP02-EN005|unlimited|78176 | 0.79
Lightforce Sword [RP02-EN003] Common | Moderately Played Unlimited | RP02-EN003-EN-UL-3 | refused: aliasing detected ~ Lightforce Sword|RP02|RP02-EN003|unlimit -> RP02|RP02-EN003|unlimited|78174 | 0.39
Parasite Paracide [RP02-EN002] Common | Lightly Played Unlimited | RP02-EN002-EN-UL-2 | refused: aliasing detected ~ Parasite Paracide|RP02|RP02-EN002|unlimi -> RP02|RP02-EN002|unlimited|78173 | 0.4
Parasite Paracide [RP02-EN002] Common | Moderately Played Unlimited | RP02-EN002-EN-UL-3 | refused: aliasing detected ~ Parasite Paracide|RP02|RP02-EN002|unlimi -> RP02|RP02-EN002|unlimited|78173 | 0.3
Thousand Knives [PCY-003] Secret Rare | Moderately Played Limited | PCY-003-EN-LI-3 | refused: unknown finish: Thousand Knives|PCY|PCY-003|unlimited in Lim -> PCY|PCY-003|unlimited|22808 | 27.8
Red Gadget [YGLD-ENC17] Common | Lightly Played Unlimited | YGLD-ENC17-EN-UL-2 | refused: aliasing detected ~ Red Gadget|YGLD|YGLD-ENC17|unlimited|Eng -> YGLD|YGLD-ENC17|unlimited|108301 | 0.24
Green Gadget [YGLD-ENC16] Common | Near Mint Unlimited | YGLD-ENC16-EN-UL-1 | refused: aliasing detected ~ Green Gadget|YGLD|YGLD-ENC16|unlimited|E -> YGLD|YGLD-ENC16|unlimited|108300 | 0.25
King's Knight [YGLD-ENC15] Common | Moderately Played Unlimited | YGLD-ENC15-EN-UL-3 | refused: aliasing detected ~ King's Knight|YGLD|YGLD-ENC15|unlimited| -> YGLD|YGLD-ENC15|unlimited|108299 | 0.2
Jack's Knight [YGLD-ENC13] Common | Damaged Unlimited | YGLD-ENC13-EN-UL-5 | refused: aliasing detected ~ Jack's Knight|YGLD|YGLD-ENC13|unlimited| -> YGLD|YGLD-ENC13|unlimited|108297 | 0.06
The Tricky [YGLD-ENC12] Common | Near Mint Unlimited | YGLD-ENC12-EN-UL-1 | refused: aliasing detected ~ The Tricky|YGLD|YGLD-ENC12|unlimited|Eng -> YGLD|YGLD-ENC12|unlimited|108296 | 0.49
Buster Blader [YGLD-ENC11] Common | Lightly Played Unlimited | YGLD-ENC11-EN-UL-2 | refused: aliasing detected ~ Buster Blader|YGLD|YGLD-ENC11|unlimited| -> YGLD|YGLD-ENC11|unlimited|108295 | 0.24
Dark Magician Girl [YGLD-ENC10] Common | Lightly Played Unlimited | YGLD-ENC10-EN-UL-2 | refused: aliasing detected ~ Dark Magician Girl|YGLD|YGLD-ENC10|unlim -> YGLD|YGLD-ENC10|unlimited|108294 | 1.1
Silent Swordsman LV3 [YGLD-ENC08] Common | Lightly Played Unlimited | YGLD-ENC08-EN-UL-2 | refused: aliasing detected ~ Silent Swordsman LV3|YGLD|YGLD-ENC08|unl -> YGLD|YGLD-ENC08|unlimited|108292 | 0.24
Silent Swordsman LV5 [YGLD-ENC07] Common | Lightly Played Unlimited | YGLD-ENC07-EN-UL-2 | refused: aliasing detected ~ Silent Swordsman LV5|YGLD|YGLD-ENC07|unl -> YGLD|YGLD-ENC07|unlimited|108291 | 0.44
Silent Magician LV8 [YGLD-ENC04] Ultra Rare | Moderately Played Unlimited | YGLD-ENC04-EN-UL-3 | refused: aliasing detected ~ Silent Magician LV8|YGLD|YGLD-ENC04|unli -> YGLD|YGLD-ENC04|unlimited|108288 | 0.79
Gandora the Dragon of Destruction [YGLD-ENC03] Common | Heavily Played Unlimited | YGLD-ENC03-EN-UL-4 | refused: aliasing detected ~ Gandora the Dragon of Destruction|YGLD|Y -> YGLD|YGLD-ENC03|unlimited|108287 | 0.2
Tragedy [YGLD-ENB40] Common | Moderately Played Unlimited | YGLD-ENB40-EN-UL-3 | refused: aliasing detected ~ Tragedy|YGLD|YGLD-ENB40|unlimited|Englis -> YGLD|YGLD-ENB40|unlimited|108283 | 0.2
Lightforce Sword [YGLD-ENB37] Common | Moderately Played Unlimited | YGLD-ENB37-EN-UL-3 | refused: aliasing detected ~ Lightforce Sword|YGLD|YGLD-ENB37|unlimit -> YGLD|YGLD-ENB37|unlimited|108280 | 0.39
Exchange [YGLD-ENB28] Common | Lightly Played Unlimited | YGLD-ENB28-EN-UL-2 | refused: aliasing detected ~ Exchange|YGLD|YGLD-ENB28|unlimited|Engli -> YGLD|YGLD-ENB28|unlimited|108271 | 0.44
Card Destruction [YGLD-ENB27] Common | Near Mint Unlimited | YGLD-ENB27-EN-UL-1 | refused: aliasing detected ~ Card Destruction|YGLD|YGLD-ENB27|unlimit -> YGLD|YGLD-ENB27|unlimited|108270 | 0.99
Magical Dimension [YGLD-ENB21] Common | Near Mint Unlimited | YGLD-ENB21-EN-UL-1 | refused: aliasing detected ~ Magical Dimension|YGLD|YGLD-ENB21|unlimi -> YGLD|YGLD-ENB21|unlimited|108264 | 0.49
Dark Magic Curtain [YGLD-ENB18] Common | Near Mint Unlimited | YGLD-ENB18-EN-UL-1 | refused: aliasing detected ~ Dark Magic Curtain|YGLD|YGLD-ENB18|unlim -> YGLD|YGLD-ENB18|unlimited|108261 | 0.49
Beta The Magnet Warrior [YGLD-ENB12] Common | Moderately Played Unlimited | YGLD-ENB12-EN-UL-3 | refused: aliasing detected ~ Beta The Magnet Warrior|YGLD|YGLD-ENB12| -> YGLD|YGLD-ENB12|unlimited|108255 | 0.79
Gazelle the King of Mythical Beasts [YGLD-ENB10] Common | Moderately Played Unlimited | YGLD-ENB10-EN-UL-3 | refused: aliasing detected ~ Gazelle the King of Mythical Beasts|YGLD -> YGLD|YGLD-ENB10|unlimited|108253 | 0.39
Berfomet [YGLD-ENB09] Common | Lightly Played Unlimited | YGLD-ENB09-EN-UL-2 | refused: aliasing detected ~ Berfomet|YGLD|YGLD-ENB09|unlimited|Engli -> YGLD|YGLD-ENB09|unlimited|108252 | 0.44
Jack's Knight [YGLD-ENB06] Common | Lightly Played Unlimited | YGLD-ENB06-EN-UL-2 | refused: aliasing detected ~ Jack's Knight|YGLD|YGLD-ENB06|unlimited| -> YGLD|YGLD-ENB06|unlimited|108249 | 0.24
Burning Land [YGLD-ENA31] Common | Moderately Played Unlimited | YGLD-ENA31-EN-UL-3 | refused: aliasing detected ~ Burning Land|YGLD|YGLD-ENA31|unlimited|E -> YGLD|YGLD-ENA31|unlimited|108233 | 0.2
Left Arm of the Forbidden One [YGLD-ENA21] Ultra Rare | Moderately Played Unlimited | YGLD-ENA21-EN-UL-3 | refused: aliasing detected ~ Left Arm of the Forbidden One|YGLD|YGLD- -> YGLD|YGLD-ENA21|unlimited|108223 | 8.1
Gearfried the Iron Knight [LDK2-ENJ12] Common | Lightly Played Unlimited | LDK2-ENJ12-EN-UL-2 | refused: aliasing detected ~ Gearfried the Iron Knight|LDK2|LDK2-ENJ1 -> LDK2|LDK2-ENJ12|unlimited|123578 | 0.44
Red-Eyes Black Flare Dragon [LDK2-ENJ02] Common | Moderately Played Unlimited | LDK2-ENJ02-EN-UL-3 | refused: aliasing detected ~ Red-Eyes Black Flare Dragon|LDK2|LDK2-EN -> LDK2|LDK2-ENJ02|unlimited|123568 | 0.79
Red-Eyes B. Dragon [LDK2-ENJ01] Common | Lightly Played Unlimited | LDK2-ENJ01-EN-UL-2 | refused: aliasing detected ~ Red-Eyes B. Dragon|LDK2|LDK2-ENJ01|unlim -> LDK2|LDK2-ENJ01|unlimited|123567 | 0.44
Azure-Eyes Silver Dragon [LDK2-ENK39] Common | Near Mint Unlimited | LDK2-ENK39-EN-UL-1 | refused: aliasing detected ~ Azure-Eyes Silver Dragon|LDK2|LDK2-ENK39 -> LDK2|LDK2-ENK39|unlimited|123563 | 0.49
Azure-Eyes Silver Dragon [LDK2-ENK39] Common | Moderately Played Unlimited | LDK2-ENK39-EN-UL-3 | refused: aliasing detected ~ Azure-Eyes Silver Dragon|LDK2|LDK2-ENK39 -> LDK2|LDK2-ENK39|unlimited|123563 | 0.39
Unexpected Dai [LDK2-ENK32] Common | Near Mint Unlimited | LDK2-ENK32-EN-UL-1 | refused: aliasing detected ~ Unexpected Dai|LDK2|LDK2-ENK32|unlimited -> LDK2|LDK2-ENK32|unlimited|123556 | 0.99
Unexpected Dai [LDK2-ENK32] Common | Lightly Played Unlimited | LDK2-ENK32-EN-UL-2 | refused: aliasing detected ~ Unexpected Dai|LDK2|LDK2-ENK32|unlimited -> LDK2|LDK2-ENK32|unlimited|123556 | 0.89
Trade-In [LDK2-ENK28] Common | Lightly Played Unlimited | LDK2-ENK28-EN-UL-2 | refused: aliasing detected ~ Trade-In|LDK2|LDK2-ENK28|unlimited|Engli -> LDK2|LDK2-ENK28|unlimited|123552 | 0.44
Ancient Rules [LDK2-ENK27] Common | Lightly Played Unlimited | LDK2-ENK27-EN-UL-2 | refused: aliasing detected ~ Ancient Rules|LDK2|LDK2-ENK27|unlimited| -> LDK2|LDK2-ENK27|unlimited|123551 | 0.89
Ancient Rules [LDK2-ENK27] Common | Moderately Played Unlimited | LDK2-ENK27-EN-UL-3 | refused: aliasing detected ~ Ancient Rules|LDK2|LDK2-ENK27|unlimited| -> LDK2|LDK2-ENK27|unlimited|123551 | 0.79
The Melody of Awakening Dragon [LDK2-ENK26] Ultra Rare | Lightly Played Unlimited | LDK2-ENK26-EN-UL-2 | refused: aliasing detected ~ The Melody of Awakening Dragon|LDK2|LDK2 -> LDK2|LDK2-ENK26|unlimited|123550 | 0.8
Shrink [LDK2-ENK24] Common | Near Mint Unlimited | LDK2-ENK24-EN-UL-1 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2|LDK2-ENK24|unlimited|123548 | 0.49
Shrink [LDK2-ENK24] Common | Lightly Played Unlimited | LDK2-ENK24-EN-UL-2 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2|LDK2-ENK24|unlimited|123548 | 0.44
Shrink [LDK2-ENK24] Common | Moderately Played Unlimited | LDK2-ENK24-EN-UL-3 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2|LDK2-ENK24|unlimited|123548 | 0.39
Shrink [LDK2-ENK24] Common | Damaged Unlimited | LDK2-ENK24-EN-UL-5 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2|LDK2-ENK24|unlimited|123548 | 0.12
Enemy Controller [LDK2-ENK23] Common | Near Mint Unlimited | LDK2-ENK23-EN-UL-1 | refused: aliasing detected ~ Enemy Controller|LDK2|LDK2-ENK23|unlimit -> LDK2|LDK2-ENK23|unlimited|123547 | 0.49
Enemy Controller [LDK2-ENK23] Common | Lightly Played Unlimited | LDK2-ENK23-EN-UL-2 | refused: aliasing detected ~ Enemy Controller|LDK2|LDK2-ENK23|unlimit -> LDK2|LDK2-ENK23|unlimited|123547 | 0.44
Enemy Controller [LDK2-ENK23] Common | Moderately Played Unlimited | LDK2-ENK23-EN-UL-3 | refused: aliasing detected ~ Enemy Controller|LDK2|LDK2-ENK23|unlimit -> LDK2|LDK2-ENK23|unlimited|123547 | 0.39
Beacon of White [LDK2-ENK20] Common | Lightly Played Unlimited | LDK2-ENK20-EN-UL-2 | refused: aliasing detected ~ Beacon of White|LDK2|LDK2-ENK20|unlimite -> LDK2|LDK2-ENK20|unlimited|123544 | 0.24
Beacon of White [LDK2-ENK20] Common | Heavily Played Unlimited | LDK2-ENK20-EN-UL-4 | refused: aliasing detected ~ Beacon of White|LDK2|LDK2-ENK20|unlimite -> LDK2|LDK2-ENK20|unlimited|123544 | 0.11
Burst Stream of Destruction [LDK2-ENK19] Common | Near Mint Unlimited | LDK2-ENK19-EN-UL-1 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2|LDK2-ENK19|unlimited|123543 | 0.25
Burst Stream of Destruction [LDK2-ENK19] Common | Lightly Played Unlimited | LDK2-ENK19-EN-UL-2 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2|LDK2-ENK19|unlimited|123543 | 0.24
Burst Stream of Destruction [LDK2-ENK19] Common | Moderately Played Unlimited | LDK2-ENK19-EN-UL-3 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2|LDK2-ENK19|unlimited|123543 | 0.2
Burst Stream of Destruction [LDK2-ENK19] Common | Damaged Unlimited | LDK2-ENK19-EN-UL-5 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2|LDK2-ENK19|unlimited|123543 | 0.06
Rider of the Storm Winds [LDK2-ENK18] Common | Lightly Played Unlimited | LDK2-ENK18-EN-UL-2 | refused: aliasing detected ~ Rider of the Storm Winds|LDK2|LDK2-ENK18 -> LDK2|LDK2-ENK18|unlimited|123542 | 0.24
Kidmodo Dragon [LDK2-ENK16] Common | Lightly Played Unlimited | LDK2-ENK16-EN-UL-2 | refused: aliasing detected ~ Kidmodo Dragon|LDK2|LDK2-ENK16|unlimited -> LDK2|LDK2-ENK16|unlimited|123540 | 0.44
Tiger Dragon [LDK2-ENK15] Common | Lightly Played Unlimited | LDK2-ENK15-EN-UL-2 | refused: aliasing detected ~ Tiger Dragon|LDK2|LDK2-ENK15|unlimited|E -> LDK2|LDK2-ENK15|unlimited|123539 | 0.24
Master with Eyes of Blue [LDK2-ENK08] Common | Near Mint Unlimited | LDK2-ENK08-EN-UL-1 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2|LDK2-ENK08|unlimited|123532 | 0.25
Master with Eyes of Blue [LDK2-ENK08] Common | Lightly Played Unlimited | LDK2-ENK08-EN-UL-2 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2|LDK2-ENK08|unlimited|123532 | 0.24
Master with Eyes of Blue [LDK2-ENK08] Common | Moderately Played Unlimited | LDK2-ENK08-EN-UL-3 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2|LDK2-ENK08|unlimited|123532 | 0.2
Master with Eyes of Blue [LDK2-ENK08] Common | Damaged Unlimited | LDK2-ENK08-EN-UL-5 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2|LDK2-ENK08|unlimited|123532 | 0.06
Protector with Eyes of Blue [LDK2-ENK07] Common | Near Mint Unlimited | LDK2-ENK07-EN-UL-1 | refused: aliasing detected ~ Protector with Eyes of Blue|LDK2|LDK2-EN -> LDK2|LDK2-ENK07|unlimited|123531 | 0.25
The White Stone of Ancients [LDK2-ENK05] Common | Near Mint Unlimited | LDK2-ENK05-EN-UL-1 | refused: aliasing detected ~ The White Stone of Ancients|LDK2|LDK2-EN -> LDK2|LDK2-ENK05|unlimited|123529 | 0.4
The White Stone of Ancients [LDK2-ENK05] Common | Moderately Played Unlimited | LDK2-ENK05-EN-UL-3 | refused: aliasing detected ~ The White Stone of Ancients|LDK2|LDK2-EN -> LDK2|LDK2-ENK05|unlimited|123529 | 0.4
The White Stone of Legend [LDK2-ENK04] Common | Lightly Played Unlimited | LDK2-ENK04-EN-UL-2 | refused: aliasing detected ~ The White Stone of Legend|LDK2|LDK2-ENK0 -> LDK2|LDK2-ENK04|unlimited|123528 | 0.44
Dragon Spirit of White [LDK2-ENK02] Common | Near Mint Unlimited | LDK2-ENK02-EN-UL-1 | refused: aliasing detected ~ Dragon Spirit of White|LDK2|LDK2-ENK02|u -> LDK2|LDK2-ENK02|unlimited|123526 | 0.49
Dragon Spirit of White [LDK2-ENK02] Common | Moderately Played Unlimited | LDK2-ENK02-EN-UL-3 | refused: aliasing detected ~ Dragon Spirit of White|LDK2|LDK2-ENK02|u -> LDK2|LDK2-ENK02|unlimited|123526 | 0.39
Token (Yugi) [LDK2-ENT01] Ultra Rare | Heavily Played Limited | LDK2-ENT01-EN-LI-4 | refused: aliasing detected ~ Token: Yugi|LDK2|LDK2-ENT01|limited|Engl -> LDK2|LDK2-ENT01|limited|123524 | 1
Gravity Bind [LDK2-ENY40] Common | Near Mint Unlimited | LDK2-ENY40-EN-UL-1 | refused: aliasing detected ~ Gravity Bind|LDK2|LDK2-ENY40|unlimited|E -> LDK2|LDK2-ENY40|unlimited|123523 | 0.99
Gravity Bind [LDK2-ENY40] Common | Moderately Played Unlimited | LDK2-ENY40-EN-UL-3 | refused: aliasing detected ~ Gravity Bind|LDK2|LDK2-ENY40|unlimited|E -> LDK2|LDK2-ENY40|unlimited|123523 | 0.79
Gravity Bind [LDK2-ENY40] Common | Heavily Played Unlimited | LDK2-ENY40-EN-UL-4 | refused: aliasing detected ~ Gravity Bind|LDK2|LDK2-ENY40|unlimited|E -> LDK2|LDK2-ENY40|unlimited|123523 | 0.4
Backup Soldier [LDK2-ENY39] Common | Near Mint Unlimited | LDK2-ENY39-EN-UL-1 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2|LDK2-ENY39|unlimited|123522 | 0.25
Backup Soldier [LDK2-ENY39] Common | Lightly Played Unlimited | LDK2-ENY39-EN-UL-2 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2|LDK2-ENY39|unlimited|123522 | 0.24
Backup Soldier [LDK2-ENY39] Common | Moderately Played Unlimited | LDK2-ENY39-EN-UL-3 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2|LDK2-ENY39|unlimited|123522 | 0.2
Magic Cylinder [LDK2-ENY37] Common | Near Mint Unlimited | LDK2-ENY37-EN-UL-1 | refused: aliasing detected ~ Magic Cylinder|LDK2|LDK2-ENY37|unlimited -> LDK2|LDK2-ENY37|unlimited|123520 | 0.9
Magical Hats [LDK2-ENY36] Common | Near Mint Unlimited | LDK2-ENY36-EN-UL-1 | refused: aliasing detected ~ Magical Hats|LDK2|LDK2-ENY36|unlimited|E -> LDK2|LDK2-ENY36|unlimited|123519 | 0.49
Magical Hats [LDK2-ENY36] Common | Lightly Played Unlimited | LDK2-ENY36-EN-UL-2 | refused: aliasing detected ~ Magical Hats|LDK2|LDK2-ENY36|unlimited|E -> LDK2|LDK2-ENY36|unlimited|123519 | 0.44
Mirror Force [LDK2-ENY35] Common | Moderately Played Unlimited | LDK2-ENY35-EN-UL-3 | refused: aliasing detected ~ Mirror Force|LDK2|LDK2-ENY35|unlimited|E -> LDK2|LDK2-ENY35|unlimited|123518 | 4.2
Pot of Duality [LDK2-ENY34] Common | Lightly Played Unlimited | LDK2-ENY34-EN-UL-2 | refused: aliasing detected ~ Pot of Duality|LDK2|LDK2-ENY34|unlimited -> LDK2|LDK2-ENY34|unlimited|123517 | 0.89
Magical Dimension [LDK2-ENY24] Common | Near Mint Unlimited | LDK2-ENY24-EN-UL-1 | refused: aliasing detected ~ Magical Dimension|LDK2|LDK2-ENY24|unlimi -> LDK2|LDK2-ENY24|unlimited|123507 | 0.25
Magical Dimension [LDK2-ENY24] Common | Lightly Played Unlimited | LDK2-ENY24-EN-UL-2 | refused: aliasing detected ~ Magical Dimension|LDK2|LDK2-ENY24|unlimi -> LDK2|LDK2-ENY24|unlimited|123507 | 0.24
Magical Dimension [LDK2-ENY24] Common | Moderately Played Unlimited | LDK2-ENY24-EN-UL-3 | refused: aliasing detected ~ Magical Dimension|LDK2|LDK2-ENY24|unlimi -> LDK2|LDK2-ENY24|unlimited|123507 | 0.2
Swords of Revealing Light [LDK2-ENY23] Common | Near Mint Unlimited | LDK2-ENY23-EN-UL-1 | refused: aliasing detected ~ Swords of Revealing Light|LDK2|LDK2-ENY2 -> LDK2|LDK2-ENY23|unlimited|123506 | 0.49
Swords of Revealing Light [LDK2-ENY23] Common | Lightly Played Unlimited | LDK2-ENY23-EN-UL-2 | refused: aliasing detected ~ Swords of Revealing Light|LDK2|LDK2-ENY2 -> LDK2|LDK2-ENY23|unlimited|123506 | 0.44
Swords of Revealing Light [LDK2-ENY23] Common | Moderately Played Unlimited | LDK2-ENY23-EN-UL-3 | refused: aliasing detected ~ Swords of Revealing Light|LDK2|LDK2-ENY2 -> LDK2|LDK2-ENY23|unlimited|123506 | 0.39
Gold Sarcophagus [LDK2-ENY22] Common | Near Mint Unlimited | LDK2-ENY22-EN-UL-1 | refused: aliasing detected ~ Gold Sarcophagus|LDK2|LDK2-ENY22|unlimit -> LDK2|LDK2-ENY22|unlimited|123505 | 0.49
Gold Sarcophagus [LDK2-ENY22] Common | Lightly Played Unlimited | LDK2-ENY22-EN-UL-2 | refused: aliasing detected ~ Gold Sarcophagus|LDK2|LDK2-ENY22|unlimit -> LDK2|LDK2-ENY22|unlimited|123505 | 0.44
Marshmallon [LDK2-ENY20] Common | Near Mint Unlimited | LDK2-ENY20-EN-UL-1 | refused: aliasing detected ~ Marshmallon|LDK2|LDK2-ENY20|unlimited|En -> LDK2|LDK2-ENY20|unlimited|123503 | 0.49
Marshmallon [LDK2-ENY20] Common | Moderately Played Unlimited | LDK2-ENY20-EN-UL-3 | refused: aliasing detected ~ Marshmallon|LDK2|LDK2-ENY20|unlimited|En -> LDK2|LDK2-ENY20|unlimited|123503 | 0.39
Marshmallon [LDK2-ENY20] Common | Damaged Unlimited | LDK2-ENY20-EN-UL-5 | refused: aliasing detected ~ Marshmallon|LDK2|LDK2-ENY20|unlimited|En -> LDK2|LDK2-ENY20|unlimited|123503 | 0.12
Blockman [LDK2-ENY19] Common | Lightly Played Unlimited | LDK2-ENY19-EN-UL-2 | refused: aliasing detected ~ Blockman|LDK2|LDK2-ENY19|unlimited|Engli -> LDK2|LDK2-ENY19|unlimited|123502 | 0.24
Blast Magician [LDK2-ENY18] Common | Damaged Unlimited | LDK2-ENY18-EN-UL-5 | refused: aliasing detected ~ Blast Magician|LDK2|LDK2-ENY18|unlimited -> LDK2|LDK2-ENY18|unlimited|123501 | 0.06
Magician's Valkyria [LDK2-ENY17] Common | Lightly Played Unlimited | LDK2-ENY17-EN-UL-2 | refused: aliasing detected ~ Magician's Valkyria|LDK2|LDK2-ENY17|unli -> LDK2|LDK2-ENY17|unlimited|123500 | 0.6
Magician's Valkyria [LDK2-ENY17] Common | Damaged Unlimited | LDK2-ENY17-EN-UL-5 | refused: aliasing detected ~ Magician's Valkyria|LDK2|LDK2-ENY17|unli -> LDK2|LDK2-ENY17|unlimited|123500 | 0.3
The Tricky [LDK2-ENY15] Common | Near Mint Unlimited | LDK2-ENY15-EN-UL-1 | refused: aliasing detected ~ The Tricky|LDK2|LDK2-ENY15|unlimited|Eng -> LDK2|LDK2-ENY15|unlimited|123498 | 0.49
Silent Magician LV8 [LDK2-ENY13] Common | Moderately Played Unlimited | LDK2-ENY13-EN-UL-3 | refused: aliasing detected ~ Silent Magician LV8|LDK2|LDK2-ENY13|unli -> LDK2|LDK2-ENY13|unlimited|123496 | 0.39
Silent Magician LV8 [LDK2-ENY13] Common | Heavily Played Unlimited | LDK2-ENY13-EN-UL-4 | refused: aliasing detected ~ Silent Magician LV8|LDK2|LDK2-ENY13|unli -> LDK2|LDK2-ENY13|unlimited|123496 | 0.2
Dark Magician Girl [LDK2-ENY11] Common | Moderately Played Unlimited | LDK2-ENY11-EN-UL-3 | refused: aliasing detected ~ Dark Magician Girl|LDK2|LDK2-ENY11|unlim -> LDK2|LDK2-ENY11|unlimited|123494 | 0.79
Dark Magician [LDK2-ENY10] Common | Lightly Played Unlimited | LDK2-ENY10-EN-UL-2 | refused: aliasing detected ~ Dark Magician|LDK2|LDK2-ENY10|unlimited| -> LDK2|LDK2-ENY10|unlimited|123493 | 8.8
Ties of the Brethren [LDK2-ENY02] Ultra Rare | Near Mint Unlimited | LDK2-ENY02-EN-UL-1 | refused: aliasing detected ~ Ties of the Brethren|LDK2|LDK2-ENY02|unl -> LDK2|LDK2-ENY02|unlimited|123485 | 0.49
Ties of the Brethren [LDK2-ENY02] Ultra Rare | Lightly Played Unlimited | LDK2-ENY02-EN-UL-2 | refused: aliasing detected ~ Ties of the Brethren|LDK2|LDK2-ENY02|unl -> LDK2|LDK2-ENY02|unlimited|123485 | 0.44
The Legendary Exodia Incarnate [LDK2-ENY01] Ultra Rare | Lightly Played Unlimited | LDK2-ENY01-EN-UL-2 | refused: aliasing detected ~ The Legendary Exodia Incarnate|LDK2|LDK2 -> LDK2|LDK2-ENY01|unlimited|123484 | 1.5
The Legendary Exodia Incarnate [LDK2-ENY01] Ultra Rare | Moderately Played Unlimited | LDK2-ENY01-EN-UL-3 | refused: aliasing detected ~ The Legendary Exodia Incarnate|LDK2|LDK2 -> LDK2|LDK2-ENY01|unlimited|123484 | 1.3
The Legendary Exodia Incarnate [LDK2-ENY01] Ultra Rare | Damaged Unlimited | LDK2-ENY01-EN-UL-5 | refused: aliasing detected ~ The Legendary Exodia Incarnate|LDK2|LDK2 -> LDK2|LDK2-ENY01|unlimited|123484 | 0.8
Dragunity Legionnaire [LCKC-EN085] Ultra Rare | Lightly Played Unlimited | LCKC-EN085-EN-UL-2 | refused: aliasing detected ~ Dragunity Legionnaire|LC06|LCKC-EN085|un -> LC06|LCKC-EN085|unlimited|162011 | 0.44
Ghost Reaper & Winter Cherries [LCKC-EN079] Ultra Rare | Lightly Played Unlimited | LCKC-EN079-EN-UL-2 | refused: aliasing detected ~ Ghost Reaper & Winter Cherries|LC06|LCKC -> LC06|LCKC-EN079|unlimited|162005 | 0.89
Ghost Reaper & Winter Cherries [LCKC-EN079] Ultra Rare | Moderately Played Unlimited | LCKC-EN079-EN-UL-3 | refused: aliasing detected ~ Ghost Reaper & Winter Cherries|LC06|LCKC -> LC06|LCKC-EN079|unlimited|162005 | 0.79
Dragonic Tactics [LCKC-EN073] Secret Rare | Near Mint Unlimited | LCKC-EN073-EN-UL-1 | refused: aliasing detected ~ Dragonic Tactics|LC06|LCKC-EN073|unlimit -> LC06|LCKC-EN073|unlimited|161999 | 0.49
XYZ-Dragon Cannon [LCKC-EN061] Ultra Rare | Lightly Played Unlimited | LCKC-EN061-EN-UL-2 | refused: aliasing detected ~ XYZ-Dragon Cannon|LC06|LCKC-EN061|unlimi -> LC06|LCKC-EN061|unlimited|161987 | 1.1
Interdimensional Matter Transporter [LCKC-EN052] Secret Rare | Lightly Played Unlimited | LCKC-EN052-EN-UL-2 | refused: aliasing detected ~ Interdimensional Matter Transporter|LC06 -> LC06|LCKC-EN052|unlimited|161978 | 0.89
Rider of the Storm Winds [LCKC-EN017] Ultra Rare | Lightly Played Unlimited | LCKC-EN017-EN-UL-2 | refused: aliasing detected ~ Rider of the Storm Winds|LC06|LCKC-EN017 -> LC06|LCKC-EN017|unlimited|161943 | 0.44
```

gamezilla

```
Vampire Lord [LCKC-EN024] Ultra Rare | LP+ Fredericton Unlimited | LCKC-EN024-1ST-EN-UL-4 | refused: aliasing detected ~ Vampire Lord|LC06|LCKC-EN024|unlimited|E -> LC06|LCKC-EN024|unlimited|161950 | 0.7
Silent Magician LV8 [LDK2-ENY13] Common | LP+ Fredericton Unlimited | LDK2-ENY13-EN-UL-4 | refused: aliasing detected ~ Silent Magician LV8|LDK2|LDK2-ENY13|unli -> LDK2|LDK2-ENY13|unlimited|123496 | 0.4
Silent Magician LV4 [LDK2-ENY14] Common | LP+ Fredericton Unlimited | LDK2-ENY14-EN-UL-4 | refused: aliasing detected ~ Silent Magician LV4|LDK2|LDK2-ENY14|unli -> LDK2|LDK2-ENY14|unlimited|123497 | 0.4
Big Shield Gardna [LDK2-ENY16] Common | LP+ Fredericton Unlimited | LDK2-ENY16-EN-UL-4 | refused: aliasing detected ~ Big Shield Gardna|LDK2|LDK2-ENY16|unlimi -> LDK2|LDK2-ENY16|unlimited|123499 | 0.4
Magician's Valkyria [LDK2-ENY17] Common | LP+ Fredericton Unlimited | LDK2-ENY17-EN-UL-4 | refused: aliasing detected ~ Magician's Valkyria|LDK2|LDK2-ENY17|unli -> LDK2|LDK2-ENY17|unlimited|123500 | 0.6
Blast Magician [LDK2-ENY18] Common | LP+ Fredericton Unlimited | LDK2-ENY18-EN-UL-4 | refused: aliasing detected ~ Blast Magician|LDK2|LDK2-ENY18|unlimited -> LDK2|LDK2-ENY18|unlimited|123501 | 0.4
Marshmallon [LDK2-ENY20] Common | LP+ Fredericton Unlimited | LDK2-ENY20-EN-UL-4 | refused: aliasing detected ~ Marshmallon|LDK2|LDK2-ENY20|unlimited|En -> LDK2|LDK2-ENY20|unlimited|123503 | 0.4
Blockman [LDK2-ENY19] Common | LP+ Fredericton Unlimited | LDK2-ENY19-EN-UL-4 | refused: aliasing detected ~ Blockman|LDK2|LDK2-ENY19|unlimited|Engli -> LDK2|LDK2-ENY19|unlimited|123502 | 0.4
Sangan [LDK2-ENY21] Common | LP+ Fredericton Unlimited | LDK2-ENY21-EN-UL-4 | refused: aliasing detected ~ Sangan|LDK2|LDK2-ENY21|unlimited|English -> LDK2|LDK2-ENY21|unlimited|123504 | 0.6
Swords of Revealing Light [LDK2-ENY23] Common | LP+ Fredericton Unlimited | LDK2-ENY23-EN-UL-4 | refused: aliasing detected ~ Swords of Revealing Light|LDK2|LDK2-ENY2 -> LDK2|LDK2-ENY23|unlimited|123506 | 0.5
Magical Dimension [LDK2-ENY24] Common | LP+ Fredericton Unlimited | LDK2-ENY24-EN-UL-4 | refused: aliasing detected ~ Magical Dimension|LDK2|LDK2-ENY24|unlimi -> LDK2|LDK2-ENY24|unlimited|123507 | 0.4
Magicians Unite [LDK2-ENY25] Common | LP+ Fredericton Unlimited | LDK2-ENY25-EN-UL-4 | refused: aliasing detected ~ Magicians Unite|LDK2|LDK2-ENY25|unlimite -> LDK2|LDK2-ENY25|unlimited|123508 | 0.4
Tricky Spell 4 [LDK2-ENY26] Common | LP+ Fredericton Unlimited | LDK2-ENY26-EN-UL-4 | refused: aliasing detected ~ Tricky Spell 4|LDK2|LDK2-ENY26|unlimited -> LDK2|LDK2-ENY26|unlimited|123509 | 0.4
Thousand Knives [LDK2-ENY27] Common | LP+ Fredericton Unlimited | LDK2-ENY27-EN-UL-4 | refused: aliasing detected ~ Thousand Knives|LDK2|LDK2-ENY27|unlimite -> LDK2|LDK2-ENY27|unlimited|123510 | 0.4
Dark Magic Attack [LDK2-ENY28] Common | LP+ Fredericton Unlimited | LDK2-ENY28-EN-UL-4 | refused: aliasing detected ~ Dark Magic Attack|LDK2|LDK2-ENY28|unlimi -> LDK2|LDK2-ENY28|unlimited|123511 | 0.6
Contract with Exodia [LDK2-ENY29] Common | LP+ Fredericton Unlimited | LDK2-ENY29-EN-UL-4 | refused: aliasing detected ~ Contract with Exodia|LDK2|LDK2-ENY29|unl -> LDK2|LDK2-ENY29|unlimited|123512 | 0.6
Dark Factory of Mass Production [LDK2-ENY31] Common | LP+ Fredericton Unlimited | LDK2-ENY31-EN-UL-4 | refused: aliasing detected ~ Dark Factory of Mass Production|LDK2|LDK -> LDK2|LDK2-ENY31|unlimited|123514 | 0.5
Secret Village of the Spellcasters [LDK2-ENY33] Common | LP+ Fredericton Unlimited | LDK2-ENY33-EN-UL-4 | refused: aliasing detected ~ Secret Village of the Spellcasters|LDK2| -> LDK2|LDK2-ENY33|unlimited|123516 | 0.7
Magician's Circle [LDK2-ENY38] Common | LP+ Fredericton Unlimited | LDK2-ENY38-EN-UL-4 | refused: aliasing detected ~ Magician's Circle|LDK2|LDK2-ENY38|unlimi -> LDK2|LDK2-ENY38|unlimited|123521 | 0.4
Backup Soldier [LDK2-ENY39] Common | LP+ Fredericton Unlimited | LDK2-ENY39-EN-UL-4 | refused: aliasing detected ~ Backup Soldier|LDK2|LDK2-ENY39|unlimited -> LDK2|LDK2-ENY39|unlimited|123522 | 0.4
Gravity Bind [LDK2-ENY40] Common | LP+ Fredericton Unlimited | LDK2-ENY40-EN-UL-4 | refused: aliasing detected ~ Gravity Bind|LDK2|LDK2-ENY40|unlimited|E -> LDK2|LDK2-ENY40|unlimited|123523 | 0.6
Dragon Spirit of White [LDK2-ENK02] Common | LP+ Fredericton Unlimited | LDK2-ENK02-EN-UL-4 | refused: aliasing detected ~ Dragon Spirit of White|LDK2|LDK2-ENK02|u -> LDK2|LDK2-ENK02|unlimited|123526 | 0.4
The White Stone of Legend [LDK2-ENK04] Common | LP+ Fredericton Unlimited | LDK2-ENK04-EN-UL-4 | refused: aliasing detected ~ The White Stone of Legend|LDK2|LDK2-ENK0 -> LDK2|LDK2-ENK04|unlimited|123528 | 0.4
Kaibaman [LDK2-ENK03] Common | LP+ Fredericton Unlimited | LDK2-ENK03-EN-UL-4 | refused: aliasing detected ~ Kaibaman|LDK2|LDK2-ENK03|unlimited|Engli -> LDK2|LDK2-ENK03|unlimited|123527 | 0.4
Protector with Eyes of Blue [LDK2-ENK07] Common | LP+ Fredericton Unlimited | LDK2-ENK07-EN-UL-4 | refused: aliasing detected ~ Protector with Eyes of Blue|LDK2|LDK2-EN -> LDK2|LDK2-ENK07|unlimited|123531 | 0.4
Master with Eyes of Blue [LDK2-ENK08] Common | LP+ Fredericton Unlimited | LDK2-ENK08-EN-UL-4 | refused: aliasing detected ~ Master with Eyes of Blue|LDK2|LDK2-ENK08 -> LDK2|LDK2-ENK08|unlimited|123532 | 0.4
Battle Ox [LDK2-ENK09] Common | LP+ Fredericton Unlimited | LDK2-ENK09-EN-UL-4 | refused: aliasing detected ~ Battle Ox|LDK2|LDK2-ENK09|unlimited|Engl -> LDK2|LDK2-ENK09|unlimited|123533 | 0.4
Vorse Raider [LDK2-ENK11] Common | LP+ Fredericton Unlimited | LDK2-ENK11-EN-UL-4 | refused: aliasing detected ~ Vorse Raider|LDK2|LDK2-ENK11|unlimited|E -> LDK2|LDK2-ENK11|unlimited|123535 | 0.4
Alexandrite Dragon [LDK2-ENK12] Common | LP+ Fredericton Unlimited | LDK2-ENK12-EN-UL-4 | refused: aliasing detected ~ Alexandrite Dragon|LDK2|LDK2-ENK12|unlim -> LDK2|LDK2-ENK12|unlimited|123536 | 0.4
Blade Knight [LDK2-ENK13] Common | LP+ Fredericton Unlimited | LDK2-ENK13-EN-UL-4 | refused: aliasing detected ~ Blade Knight|LDK2|LDK2-ENK13|unlimited|E -> LDK2|LDK2-ENK13|unlimited|123537 | 1.5
Ancient Lamp [LDK2-ENK14] Common | LP+ Fredericton Unlimited | LDK2-ENK14-EN-UL-4 | refused: aliasing detected ~ Ancient Lamp|LDK2|LDK2-ENK14|unlimited|E -> LDK2|LDK2-ENK14|unlimited|123538 | 0.3
Kidmodo Dragon [LDK2-ENK16] Common | LP+ Fredericton Unlimited | LDK2-ENK16-EN-UL-4 | refused: aliasing detected ~ Kidmodo Dragon|LDK2|LDK2-ENK16|unlimited -> LDK2|LDK2-ENK16|unlimited|123540 | 0.4
Rider of the Storm Winds [LDK2-ENK18] Common | LP+ Fredericton Unlimited | LDK2-ENK18-EN-UL-4 | refused: aliasing detected ~ Rider of the Storm Winds|LDK2|LDK2-ENK18 -> LDK2|LDK2-ENK18|unlimited|123542 | 0.4
Burst Stream of Destruction [LDK2-ENK19] Common | LP+ Fredericton Unlimited | LDK2-ENK19-EN-UL-4 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2|LDK2-ENK19|unlimited|123543 | 0.4
Beacon of White [LDK2-ENK20] Common | LP+ Fredericton Unlimited | LDK2-ENK20-EN-UL-4 | refused: aliasing detected ~ Beacon of White|LDK2|LDK2-ENK20|unlimite -> LDK2|LDK2-ENK20|unlimited|123544 | 0.3
Mausoleum of White [LDK2-ENK21] Common | LP+ Fredericton Unlimited | LDK2-ENK21-EN-UL-4 | refused: aliasing detected ~ Mausoleum of White|LDK2|LDK2-ENK21|unlim -> LDK2|LDK2-ENK21|unlimited|123545 | 0.4
Enemy Controller [LDK2-ENK23] Common | LP+ Fredericton Unlimited | LDK2-ENK23-EN-UL-4 | refused: aliasing detected ~ Enemy Controller|LDK2|LDK2-ENK23|unlimit -> LDK2|LDK2-ENK23|unlimited|123547 | 0.4
Shrink [LDK2-ENK24] Common | LP+ Fredericton Unlimited | LDK2-ENK24-EN-UL-4 | refused: aliasing detected ~ Shrink|LDK2|LDK2-ENK24|unlimited|English -> LDK2|LDK2-ENK24|unlimited|123548 | 0.4
The Melody of Awakening Dragon [LDK2-ENK26] Ultra Rare | LP+ Fredericton Unlimited | LDK2-ENK26-EN-UL-4 | refused: aliasing detected ~ The Melody of Awakening Dragon|LDK2|LDK2 -> LDK2|LDK2-ENK26|unlimited|123550 | 0.7
Ancient Rules [LDK2-ENK27] Common | LP+ Fredericton Unlimited | LDK2-ENK27-EN-UL-4 | refused: aliasing detected ~ Ancient Rules|LDK2|LDK2-ENK27|unlimited| -> LDK2|LDK2-ENK27|unlimited|123551 | 0.4
Where Arf Thou? [LDK2-ENK29] Common | LP+ Fredericton Unlimited | LDK2-ENK29-EN-UL-4 | refused: aliasing detected ~ Where Arf Thou?|LDK2|LDK2-ENK29|unlimite -> LDK2|LDK2-ENK29|unlimited|123553 | 0.4
Pot of Dichotomy [LDK2-ENK30] Common | LP+ Fredericton Unlimited | LDK2-ENK30-EN-UL-4 | refused: aliasing detected ~ Pot of Dichotomy|LDK2|LDK2-ENK30|unlimit -> LDK2|LDK2-ENK30|unlimited|123554 | 0.5
Final Attack Orders [LDK2-ENK34] Common | LP+ Fredericton Unlimited | LDK2-ENK34-EN-UL-4 | refused: aliasing detected ~ Final Attack Orders|LDK2|LDK2-ENK34|unli -> LDK2|LDK2-ENK34|unlimited|123558 | 0.4
Shadow Spell [LDK2-ENK35] Common | LP+ Fredericton Unlimited | LDK2-ENK35-EN-UL-4 | refused: aliasing detected ~ Shadow Spell|LDK2|LDK2-ENK35|unlimited|E -> LDK2|LDK2-ENK35|unlimited|123559 | 0.4
Cloning [LDK2-ENK36] Common | LP+ Fredericton Unlimited | LDK2-ENK36-EN-UL-4 | refused: aliasing detected ~ Cloning|LDK2|LDK2-ENK36|unlimited|Englis -> LDK2|LDK2-ENK36|unlimited|123560 | 0.4
Fusion Reserve [LDK2-ENK37] Common | LP+ Fredericton Unlimited | LDK2-ENK37-EN-UL-4 | refused: aliasing detected ~ Fusion Reserve|LDK2|LDK2-ENK37|unlimited -> LDK2|LDK2-ENK37|unlimited|123561 | 0.4
First of the Dragons [LDK2-ENK41] Common | LP+ Fredericton Unlimited | LDK2-ENK41-EN-UL-4 | refused: aliasing detected ~ First of the Dragons|LDK2|LDK2-ENK41|unl -> LDK2|LDK2-ENK41|unlimited|123565 | 0.7
Jar of Avarice [LDK2-ENK38] Common | LP+ Fredericton Unlimited | LDK2-ENK38-EN-UL-4 | refused: aliasing detected ~ Jar of Avarice|LDK2|LDK2-ENK38|unlimited -> LDK2|LDK2-ENK38|unlimited|123562 | 0.5
Axe Raider [LDK2-ENJ07] Common | LP+ Fredericton Unlimited | LDK2-ENJ07-EN-UL-4 | refused: aliasing detected ~ Axe Raider|LDK2|LDK2-ENJ07|unlimited|Eng -> LDK2|LDK2-ENJ07|unlimited|123573 | 0.4
Alligator's Sword [LDK2-ENJ08] Common | LP+ Fredericton Unlimited | LDK2-ENJ08-EN-UL-4 | refused: aliasing detected ~ Alligator's Sword|LDK2|LDK2-ENJ08|unlimi -> LDK2|LDK2-ENJ08|unlimited|123574 | 0.4
Black Luster Soldier - Envoy of the Beginning [YGLD-ENA02] Common | LP+ Fredericton Unlimited | YGLD-ENA02-1ST-EN-UL-4 | refused: aliasing detected ~ Black Luster Soldier - Envoy of the Begi -> YGLD|YGLD-ENA02|unlimited|108204 | 1.2
Gaia The Fierce Knight [YGLD-ENA05] Common | LP+ Fredericton Unlimited | YGLD-ENA05-1ST-EN-UL-4 | refused: aliasing detected ~ Gaia The Fierce Knight|YGLD|YGLD-ENA05|u -> YGLD|YGLD-ENA05|unlimited|108207 | 0.6
Celtic Guardian [YGLD-ENA09] Common | LP+ Fredericton Unlimited | YGLD-ENA09-1ST-EN-UL-4 | refused: aliasing detected ~ Celtic Guardian|YGLD|YGLD-ENA09|unlimite -> YGLD|YGLD-ENA09|unlimited|108211 | 0.5
Winged Dragon, Guardian of the Fortress #1 [YGLD-ENA10] Common | LP+ Fredericton Unlimited | YGLD-ENA10-1ST-EN-UL-4 | refused: aliasing detected ~ Winged Dragon, Guardian of the Fortress  -> YGLD|YGLD-ENA10|unlimited|108212 | 0.4
Feral Imp [YGLD-ENA11] Common | LP+ Fredericton Unlimited | YGLD-ENA11-E1ST-N-EN-UL-4 | refused: aliasing detected ~ Feral Imp|YGLD|YGLD-ENA11|unlimited|Engl -> YGLD|YGLD-ENA11|unlimited|108213 | 0.4
Beaver Warrior [YGLD-ENA12] Common | LP+ Fredericton Unlimited | YGLD-ENA12-1ST-EN-UL-4 | refused: aliasing detected ~ Beaver Warrior|YGLD|YGLD-ENA12|unlimited -> YGLD|YGLD-ENA12|unlimited|108214 | 0.5
Griffore [YGLD-ENA13] Common | LP+ Fredericton Unlimited | YGLD-ENA13-1ST-EN-UL-4 | refused: aliasing detected ~ Griffore|YGLD|YGLD-ENA13|unlimited|Engli -> YGLD|YGLD-ENA13|unlimited|108215 | 0.5
Mystical Elf [YGLD-ENA14] Common | LP+ Fredericton Unlimited | YGLD-ENA14-1ST-EN-UL-4 | refused: aliasing detected ~ Mystical Elf|YGLD|YGLD-ENA14|unlimited|E -> YGLD|YGLD-ENA14|unlimited|108216 | 0.6
Giant Soldier of Stone [YGLD-ENA15] Common | LP+ Fredericton Unlimited | YGLD-ENA15-1ST-EN-UL-4 | refused: aliasing detected ~ Giant Soldier of Stone|YGLD|YGLD-ENA15|u -> YGLD|YGLD-ENA15|unlimited|108217 | 0.5
Mammoth Graveyard [YGLD-ENA16] Common | LP+ Fredericton Unlimited | YGLD-ENA16-1ST-EN-UL-4 | refused: aliasing detected ~ Mammoth Graveyard|YGLD|YGLD-ENA16|unlimi -> YGLD|YGLD-ENA16|unlimited|108218 | 0.4
Brain Control [YGLD-ENA26] Common | LP+ Fredericton Unlimited | YGLD-ENA26-1ST-EN-UL-4 | refused: aliasing detected ~ Brain Control|YGLD|YGLD-ENA26|unlimited| -> YGLD|YGLD-ENA26|unlimited|108228 | 1.2
Mystic Box [YGLD-ENA25] Common | LP+ Fredericton Unlimited | YGLD-ENA25-1ST-EN-UL-4 | refused: aliasing detected ~ Mystic Box|YGLD|YGLD-ENA25|unlimited|Eng -> YGLD|YGLD-ENA25|unlimited|108227 | 0.7
Spell Shattering Arrow [YGLD-ENA28] Common | LP+ Fredericton Unlimited | YGLD-ENA28-1ST-EN-UL-4 | refused: aliasing detected ~ Spell Shattering Arrow|YGLD|YGLD-ENA28|u -> YGLD|YGLD-ENA28|unlimited|108230 | 0.6
Horn of the Unicorn [YGLD-ENA29] Common | LP+ Fredericton Unlimited | YGLD-ENA29-1ST-EN-UL-4 | refused: aliasing detected ~ Horn of the Unicorn|YGLD|YGLD-ENA29|unli -> YGLD|YGLD-ENA29|unlimited|108231 | 0.6
Mystical Moon [YGLD-ENA30] Common | LP+ Fredericton Unlimited | YGLD-ENA30-1ST-EN-UL-4 | refused: aliasing detected ~ Mystical Moon|YGLD|YGLD-ENA30|unlimited| -> YGLD|YGLD-ENA30|unlimited|108232 | 0.4
Burning Land [YGLD-ENA31] Common | LP+ Fredericton Unlimited | YGLD-ENA31-1ST-EN-UL-4 | refused: aliasing detected ~ Burning Land|YGLD|YGLD-ENA31|unlimited|E -> YGLD|YGLD-ENA31|unlimited|108233 | 0.5
Detonate [YGLD-ENA33] Common | LP+ Fredericton Unlimited | YGLD-ENA33-1ST-EN-UL-4 | refused: aliasing detected ~ Detonate|YGLD|YGLD-ENA33|unlimited|Engli -> YGLD|YGLD-ENA33|unlimited|108235 | 0.4
Makiu, the Magical Mist [YGLD-ENA34] Common | LP+ Fredericton Unlimited | YGLD-ENA34-1ST-EN-UL-4 | refused: aliasing detected ~ Makiu, the Magical Mist|YGLD|YGLD-ENA34| -> YGLD|YGLD-ENA34|unlimited|108236 | 0.4
Shift [YGLD-ENA40] Common | LP+ Fredericton Unlimited | YGLD-ENA40-1ST-EN-UL-4 | refused: aliasing detected ~ Shift|YGLD|YGLD-ENA40|unlimited|English| -> YGLD|YGLD-ENA40|unlimited|108241 | 0.4
The Eye of Truth [YGLD-ENA39] Common | LP+ Fredericton Unlimited | YGLD-ENA39-1ST-EN-UL-4 | refused: aliasing detected ~ The Eye of Truth|YGLD|YGLD-ENA39|unlimit -> YGLD|YGLD-ENA39|unlimited|108242 | 0.9
Buster Blader [YGLD-ENB04] Common | LP+ Fredericton Unlimited | YGLD-ENB04-1ST-EN-UL-4 | refused: aliasing detected ~ Buster Blader|YGLD|YGLD-ENB04|unlimited| -> YGLD|YGLD-ENB04|unlimited|108247 | 0.5
Archfiend of Gilfer [YGLD-ENB05] Common | LP+ Fredericton Unlimited | YGLD-ENB05-1ST-EN-UL-4 | refused: aliasing detected ~ Archfiend of Gilfer|YGLD|YGLD-ENB05|unli -> YGLD|YGLD-ENB05|unlimited|108248 | 0.4
Jack's Knight [YGLD-ENB06] Common | LP+ Fredericton Unlimited | YGLD-ENB06-1ST-EN-UL-4 | refused: aliasing detected ~ Jack's Knight|YGLD|YGLD-ENB06|unlimited| -> YGLD|YGLD-ENB06|unlimited|108249 | 0.4
Queen's Knight [YGLD-ENB07] Common | LP+ Fredericton Unlimited | YGLD-ENB07-1ST-EN-UL-4 | refused: aliasing detected ~ Queen's Knight|YGLD|YGLD-ENB07|unlimited -> YGLD|YGLD-ENB07|unlimited|108250 | 0.4
King's Knight [YGLD-ENB08] Common | LP+ Fredericton Unlimited | YGLD-ENB08-1ST-EN-UL-4 | refused: aliasing detected ~ King's Knight|YGLD|YGLD-ENB08|unlimited| -> YGLD|YGLD-ENB08|unlimited|108251 | 0.4
Lightforce Sword [YGLD-ENB37] Common | LP+ Fredericton Unlimited | YGLD-ENB37-1ST-EN-UL-4 | refused: aliasing detected ~ Lightforce Sword|YGLD|YGLD-ENB37|unlimit -> YGLD|YGLD-ENB37|unlimited|108280 | 0.4
Chain Destruction [YGLD-ENB38] Common | LP+ Fredericton Unlimited | YGLD-ENB38-1ST-EN-UL-4 | refused: aliasing detected ~ Chain Destruction|YGLD|YGLD-ENB38|unlimi -> YGLD|YGLD-ENB38|unlimited|108281 | 0.5
Soul Rope [YGLD-ENB39] Common | LP+ Fredericton Unlimited | YGLD-ENB39-1ST-EN-UL-4 | refused: aliasing detected ~ Soul Rope|YGLD|YGLD-ENB39|unlimited|Engl -> YGLD|YGLD-ENB39|unlimited|108282 | 0.4
Tragedy [YGLD-ENB40] Common | LP+ Fredericton Unlimited | YGLD-ENB40-1ST-EN-UL-4 | refused: aliasing detected ~ Tragedy|YGLD|YGLD-ENB40|unlimited|Englis -> YGLD|YGLD-ENB40|unlimited|108283 | 0.4
Berfomet [YGLD-ENB09] Common | LP+ Fredericton Unlimited | YGLD-ENB09-1ST-EN-UL-4 | refused: aliasing detected ~ Berfomet|YGLD|YGLD-ENB09|unlimited|Engli -> YGLD|YGLD-ENB09|unlimited|108252 | 0.4
Gazelle the King of Mythical Beasts [YGLD-ENB10] Common | LP+ Fredericton Unlimited | YGLD-ENB10-1ST-EN-UL-4 | refused: aliasing detected ~ Gazelle the King of Mythical Beasts|YGLD -> YGLD|YGLD-ENB10|unlimited|108253 | 0.4
Alpha The Magnet Warrior [YGLD-ENB11] Common | LP+ Fredericton Unlimited | YGLD-ENB11-1ST-EN-UL-4 | refused: aliasing detected ~ Alpha The Magnet Warrior|YGLD|YGLD-ENB11 -> YGLD|YGLD-ENB11|unlimited|108254 | 0.8
Beta The Magnet Warrior [YGLD-ENB12] Common | LP+ Fredericton Unlimited | YGLD-ENB12-1ST-EN-UL-4 | refused: aliasing detected ~ Beta The Magnet Warrior|YGLD|YGLD-ENB12| -> YGLD|YGLD-ENB12|unlimited|108255 | 0.9
Gamma The Magnet Warrior [YGLD-ENB13] Common | LP+ Fredericton Unlimited | YGLD-ENB13-1ST-EN-UL-4 | refused: aliasing detected ~ Gamma The Magnet Warrior|YGLD|YGLD-ENB13 -> YGLD|YGLD-ENB13|unlimited|108256 | 0.9
Big Shield Gardna [YGLD-ENB14] Common | LP+ Fredericton Unlimited | YGLD-ENB14-1ST-EN-UL-4 | refused: aliasing detected ~ Big Shield Gardna|YGLD|YGLD-ENB14|unlimi -> YGLD|YGLD-ENB14|unlimited|108257 | 0.5
Kuriboh [YGLD-ENB15] Common | LP+ Fredericton Unlimited | YGLD-ENB15-1ST-EN-UL-4 | refused: aliasing detected ~ Kuriboh|YGLD|YGLD-ENB15|unlimited|Englis -> YGLD|YGLD-ENB15|unlimited|108258 | 0.5
Thousand Knives [YGLD-ENB19] Common | LP+ Fredericton Unlimited | YGLD-ENB19-1ST-EN-UL-4 | refused: aliasing detected ~ Thousand Knives|YGLD|YGLD-ENB19|unlimite -> YGLD|YGLD-ENB19|unlimited|108262 | 0.5
Magic Formula [YGLD-ENB20] Common | LP+ Fredericton Unlimited | YGLD-ENB20-1ST-EN-UL-4 | refused: aliasing detected ~ Magic Formula|YGLD|YGLD-ENB20|unlimited| -> YGLD|YGLD-ENB20|unlimited|108263 | 0.5
Magical Dimension [YGLD-ENB21] Common | LP+ Fredericton Unlimited | YGLD-ENB21-1ST-EN-UL-4 | refused: aliasing detected ~ Magical Dimension|YGLD|YGLD-ENB21|unlimi -> YGLD|YGLD-ENB21|unlimited|108264 | 0.5
Diffusion Wave-Motion [YGLD-ENB22] Common | LP+ Fredericton Unlimited | YGLD-ENB22-1ST-EN-UL-4 | refused: aliasing detected ~ Diffusion Wave-Motion|YGLD|YGLD-ENB22|un -> YGLD|YGLD-ENB22|unlimited|108265 | 0.4
Double Spell [YGLD-ENB23] Common | LP+ Fredericton Unlimited | YGLD-ENB23-1ST-EN-UL-4 | refused: aliasing detected ~ Double Spell|YGLD|YGLD-ENB23|unlimited|E -> YGLD|YGLD-ENB23|unlimited|108266 | 0.4
Ectoplasmer [YGLD-ENB24] Common | LP+ Fredericton Unlimited | YGLD-ENB24-1ST-EN-UL-4 | refused: aliasing detected ~ Ectoplasmer|YGLD|YGLD-ENB24|unlimited|En -> YGLD|YGLD-ENB24|unlimited|108267 | 0.4
Soul Taker [YGLD-ENB25] Common | LP+ Fredericton Unlimited | YGLD-ENB25-1ST-EN-UL-4 | refused: aliasing detected ~ Soul Taker|YGLD|YGLD-ENB25|unlimited|Eng -> YGLD|YGLD-ENB25|unlimited|108268 | 0.8
Pot of Greed [YGLD-ENB26] Common | LP+ Fredericton Unlimited | YGLD-ENB26-1ST-EN-UL-4 | refused: aliasing detected ~ Pot of Greed|YGLD|YGLD-ENB26|unlimited|E -> YGLD|YGLD-ENB26|unlimited|108269 | 7.6
Card Destruction [YGLD-ENB27] Common | LP+ Fredericton Unlimited | YGLD-ENB27-1ST-EN-UL-4 | refused: aliasing detected ~ Card Destruction|YGLD|YGLD-ENB27|unlimit -> YGLD|YGLD-ENB27|unlimited|108270 | 0.9
Monster Recovery [YGLD-ENB29] Common | LP+ Fredericton Unlimited | YGLD-ENB29-1ST-EN-UL-4 | refused: aliasing detected ~ Monster Recovery|YGLD|YGLD-ENB29|unlimit -> YGLD|YGLD-ENB29|unlimited|108272 | 0.4
De-Fusion [YGLD-ENB31] Common | LP+ Fredericton Unlimited | YGLD-ENB31-1ST-EN-UL-4 | refused: aliasing detected ~ De-Fusion|YGLD|YGLD-ENB31|unlimited|Engl -> YGLD|YGLD-ENB31|unlimited|108274 | 0.8
Spellbinding Circle [YGLD-ENB36] Common | LP+ Fredericton Unlimited | YGLD-ENB36-1ST-EN-UL-4 | refused: aliasing detected ~ Spellbinding Circle|YGLD|YGLD-ENB36|unli -> YGLD|YGLD-ENB36|unlimited|108279 | 0.5
Chimera the Flying Mythical Beast [YGLD-ENB41] Common | LP+ Fredericton Unlimited | YGLD-ENB41-1ST-EN-UL-4 | refused: aliasing detected ~ Chimera the Flying Mythical Beast|YGLD|Y -> YGLD|YGLD-ENB41|unlimited|108284 | 0.4
Gandora the Dragon of Destruction [YGLD-ENC03] Common | LP+ Fredericton Unlimited | YGLD-ENC03-1ST-EN-UL-4 | refused: aliasing detected ~ Gandora the Dragon of Destruction|YGLD|Y -> YGLD|YGLD-ENC03|unlimited|108287 | 0.4
Silent Swordsman LV7 [YGLD-ENC06] Common | LP+ Fredericton Unlimited | YGLD-ENC06-1ST-EN-UL-4 | refused: aliasing detected ~ Silent Swordsman LV7|YGLD|YGLD-ENC06|unl -> YGLD|YGLD-ENC06|unlimited|108290 | 0.6
Silent Swordsman LV5 [YGLD-ENC07] Common | LP+ Fredericton Unlimited | YGLD-ENC07-1ST-EN-UL-4 | refused: aliasing detected ~ Silent Swordsman LV5|YGLD|YGLD-ENC07|unl -> YGLD|YGLD-ENC07|unlimited|108291 | 0.6
Silent Swordsman LV3 [YGLD-ENC08] Common | LP+ Fredericton Unlimited | YGLD-ENC08-1ST-EN-UL-4 | refused: aliasing detected ~ Silent Swordsman LV3|YGLD|YGLD-ENC08|unl -> YGLD|YGLD-ENC08|unlimited|108292 | 0.5
Buster Blader [YGLD-ENC11] Common | LP+ Fredericton Unlimited | YGLD-ENC11-1ST-EN-UL-4 | refused: aliasing detected ~ Buster Blader|YGLD|YGLD-ENC11|unlimited| -> YGLD|YGLD-ENC11|unlimited|108295 | 0.4
The Tricky [YGLD-ENC12] Common | LP+ Fredericton Unlimited | YGLD-ENC12-1ST-EN-UL-4 | refused: aliasing detected ~ The Tricky|YGLD|YGLD-ENC12|unlimited|Eng -> YGLD|YGLD-ENC12|unlimited|108296 | 0.5
Jack's Knight [YGLD-ENC13] Common | LP+ Fredericton Unlimited | YGLD-ENC13-1ST-EN-UL-4 | refused: aliasing detected ~ Jack's Knight|YGLD|YGLD-ENC13|unlimited| -> YGLD|YGLD-ENC13|unlimited|108297 | 0.4
Queen's Knight [YGLD-ENC14] Common | LP+ Fredericton Unlimited | YGLD-ENC14-1ST-EN-UL-4 | refused: aliasing detected ~ Queen's Knight|YGLD|YGLD-ENC14|unlimited -> YGLD|YGLD-ENC14|unlimited|108298 | 0.4
King's Knight [YGLD-ENC15] Common | LP+ Fredericton Unlimited | YGLD-ENC15-1ST-EN-UL-4 | refused: aliasing detected ~ King's Knight|YGLD|YGLD-ENC15|unlimited| -> YGLD|YGLD-ENC15|unlimited|108299 | 0.4
Green Gadget [YGLD-ENC16] Common | LP+ Fredericton Unlimited | YGLD-ENC16-1ST-EN-UL-4 | refused: aliasing detected ~ Green Gadget|YGLD|YGLD-ENC16|unlimited|E -> YGLD|YGLD-ENC16|unlimited|108300 | 0.4
Red Gadget [YGLD-ENC17] Common | LP+ Fredericton Unlimited | YGLD-ENC17-1ST-EN-UL-4 | refused: aliasing detected ~ Red Gadget|YGLD|YGLD-ENC17|unlimited|Eng -> YGLD|YGLD-ENC17|unlimited|108301 | 0.4
Yellow Gadget [YGLD-ENC18] Common | LP+ Fredericton Unlimited | YGLD-ENC18-1ST-EN-UL-4 | refused: aliasing detected ~ Yellow Gadget|YGLD|YGLD-ENC18|unlimited| -> YGLD|YGLD-ENC18|unlimited|108302 | 0.4
Rabidragon [SDBE-EN002] Common | LP+ Fredericton Unlimited | SDBE-EN002-1ST-EN-UL-4 | refused: aliasing detected ~ Rabidragon|SDBE|SDBE-EN002|unlimited|Eng -> SDBE|SDBE-EN002|unlimited|71227 | 0.3
Luster Dragon [SDBE-EN004] Common | LP+ Fredericton Unlimited | SDBE-EN004-1ST-EN-UL-4 | refused: aliasing detected ~ Luster Dragon|SDBE|SDBE-EN004|unlimited| -> SDBE|SDBE-EN004|unlimited|71229 | 0.4
Maiden with Eyes of Blue [SDBE-EN006] Super Rare | LP+ Fredericton Unlimited | SDBE-EN006-1ST-EN-UL-4 | refused: aliasing detected ~ Maiden with Eyes of Blue|SDBE|SDBE-EN006 -> SDBE|SDBE-EN006|unlimited|71231 | 0.5
Rider of the Storm Winds [SDBE-EN007] Common | LP+ Fredericton Unlimited | SDBE-EN007-1ST-EN-UL-4 | refused: aliasing detected ~ Rider of the Storm Winds|SDBE|SDBE-EN007 -> SDBE|SDBE-EN007|unlimited|71232 | 0.3
Darkstorm Dragon [SDBE-EN008] Common | LP+ Fredericton Unlimited | SDBE-EN008-1ST-EN-UL-4 | refused: aliasing detected ~ Darkstorm Dragon|SDBE|SDBE-EN008|unlimit -> SDBE|SDBE-EN008|unlimited|71233 | 0.3
Kaiser Glider [SDBE-EN009] Common | LP+ Fredericton Unlimited | SDBE-EN009-1ST-EN-UL-4 | refused: aliasing detected ~ Kaiser Glider|SDBE|SDBE-EN009|unlimited| -> SDBE|SDBE-EN009|unlimited|71234 | 0.3
Hieratic Dragon of Tefnuit [SDBE-EN010] Common | LP+ Fredericton Unlimited | SDBE-EN010-1ST-EN-UL-4 | refused: aliasing detected ~ Hieratic Dragon of Tefnuit|SDBE|SDBE-EN0 -> SDBE|SDBE-EN010|unlimited|71235 | 0.3
Mirage Dragon [SDBE-EN011] Common | LP+ Fredericton Unlimited | SDBE-EN011-1ST-EN-UL-4 | refused: aliasing detected ~ Mirage Dragon|SDBE|SDBE-EN011|unlimited| -> SDBE|SDBE-EN011|unlimited|71236 | 0.4
Divine Dragon Apocralyph [SDBE-EN012] Common | LP+ Fredericton Unlimited | SDBE-EN012-1ST-EN-UL-4 | refused: aliasing detected ~ Divine Dragon Apocralyph|SDBE|SDBE-EN012 -> SDBE|SDBE-EN012|unlimited|71237 | 0.3
The White Stone of Legend [SDBE-EN013] Common | LP+ Fredericton Unlimited | SDBE-EN013-1ST-EN-UL-4 | refused: aliasing detected ~ The White Stone of Legend|SDBE|SDBE-EN01 -> SDBE|SDBE-EN013|unlimited|71238 | 0.4
Kaibaman [SDBE-EN014] Common | LP+ Fredericton Unlimited | SDBE-EN014-1ST-EN-UL-4 | refused: aliasing detected ~ Kaibaman|SDBE|SDBE-EN014|unlimited|Engli -> SDBE|SDBE-EN014|unlimited|71239 | 0.4
Herald of Creation [SDBE-EN015] Common | LP+ Fredericton Unlimited | SDBE-EN015-1ST-EN-UL-4 | refused: aliasing detected ~ Herald of Creation|SDBE|SDBE-EN015|unlim -> SDBE|SDBE-EN015|unlimited|71240 | 0.4
Kaiser Sea Horse [SDBE-EN016] Common | LP+ Fredericton Unlimited | SDBE-EN016-1ST-EN-UL-4 | refused: aliasing detected ~ Kaiser Sea Horse|SDBE|SDBE-EN016|unlimit -> SDBE|SDBE-EN016|unlimited|71241 | 0.4
Shining Angel [SDBE-EN018] Common | LP+ Fredericton Unlimited | SDBE-EN018-1ST-EN-UL-4 | refused: aliasing detected ~ Shining Angel|SDBE|SDBE-EN018|unlimited| -> SDBE|SDBE-EN018|unlimited|71243 | 0.4
Dragon Shrine [SDBE-EN019] Super Rare | LP+ Fredericton Unlimited | SDBE-EN019-1ST-EN-UL-4 | refused: aliasing detected ~ Dragon Shrine|SDBE|SDBE-EN019|unlimited| -> SDBE|SDBE-EN019|unlimited|71244 | 0.7
Burst Stream of Destruction [SDBE-EN021] Common | LP+ Fredericton Unlimited | SDBE-EN021-1ST-EN-UL-4 | refused: aliasing detected ~ Burst Stream of Destruction|SDBE|SDBE-EN -> SDBE|SDBE-EN021|unlimited|71246 | 0.3
Stamping Destruction [SDBE-EN022] Common | LP+ Fredericton Unlimited | SDBE-EN022-1ST-EN-UL-4 | refused: aliasing detected ~ Stamping Destruction|SDBE|SDBE-EN022|unl -> SDBE|SDBE-EN022|unlimited|71247 | 0.4
A Wingbeat of Giant Dragon [SDBE-EN023] Common | LP+ Fredericton Unlimited | SDBE-EN023-1ST-EN-UL-4 | refused: aliasing detected ~ A Wingbeat of Giant Dragon|SDBE|SDBE-EN0 -> SDBE|SDBE-EN023|unlimited|71248 | 0.4
Trade-In [SDBE-EN024] Common | LP+ Fredericton Unlimited | SDBE-EN024-1ST-EN-UL-4 | refused: aliasing detected ~ Trade-In|SDBE|SDBE-EN024|unlimited|Engli -> SDBE|SDBE-EN024|unlimited|71249 | 0.4
Cards of Consonance [SDBE-EN025] Common | LP+ Fredericton Unlimited | SDBE-EN025-1ST-EN-UL-4 | refused: aliasing detected ~ Cards of Consonance|SDBE|SDBE-EN025|unli -> SDBE|SDBE-EN025|unlimited|71250 | 1.1
White Elephant's Gift [SDBE-EN026] Common | LP+ Fredericton Unlimited | SDBE-EN026-1ST-EN-UL-4 | refused: aliasing detected ~ White Elephant's Gift|SDBE|SDBE-EN026|un -> SDBE|SDBE-EN026|unlimited|71251 | 0.3
Dragonic Tactics [SDBE-EN029] Common | LP+ Fredericton Unlimited | SDBE-EN029-1ST-EN-UL-4 | refused: aliasing detected ~ Dragonic Tactics|SDBE|SDBE-EN029|unlimit -> SDBE|SDBE-EN029|unlimited|71254 | 0.3
Soul Exchange [SDBE-EN030] Common | LP+ Fredericton Unlimited | SDBE-EN030-1ST-EN-UL-4 | refused: aliasing detected ~ Soul Exchange|SDBE|SDBE-EN030|unlimited| -> SDBE|SDBE-EN030|unlimited|71255 | 0.4
Swords of Revealing Light [SDBE-EN031] Common | LP+ Fredericton Unlimited | SDBE-EN031-1ST-EN-UL-4 | refused: aliasing detected ~ Swords of Revealing Light|SDBE|SDBE-EN03 -> SDBE|SDBE-EN031|unlimited|71256 | 0.4
Enemy Controller [SDBE-EN032] Common | LP+ Fredericton Unlimited | SDBE-EN032-1ST-EN-UL-4 | refused: aliasing detected ~ Enemy Controller|SDBE|SDBE-EN032|unlimit -> SDBE|SDBE-EN032|unlimited|71257 | 0.4
Castle of Dragon Souls [SDBE-EN033] Common | LP+ Fredericton Unlimited | SDBE-EN033-1ST-EN-UL-4 | refused: aliasing detected ~ Castle of Dragon Souls|SDBE|SDBE-EN033|u -> SDBE|SDBE-EN033|unlimited|71258 | 0.3
Fiendish Chain [SDBE-EN034] Common | LP+ Fredericton Unlimited | SDBE-EN034-1ST-EN-UL-4 | refused: aliasing detected ~ Fiendish Chain|SDBE|SDBE-EN034|unlimited -> SDBE|SDBE-EN034|unlimited|71259 | 0.5
Kunai with Chain [SDBE-EN035] Common | LP+ Fredericton Unlimited | SDBE-EN035-1ST-EN-UL-4 | refused: aliasing detected ~ Kunai with Chain|SDBE|SDBE-EN035|unlimit -> SDBE|SDBE-EN035|unlimited|71260 | 0.4
Damage Condenser [SDBE-EN036] Common | LP+ Fredericton Unlimited | SDBE-EN036-1ST-EN-UL-4 | refused: aliasing detected ~ Damage Condenser|SDBE|SDBE-EN036|unlimit -> SDBE|SDBE-EN036|unlimited|71261 | 0.4
Call of the Haunted [SDBE-EN037] Common | LP+ Fredericton Unlimited | SDBE-EN037-1ST-EN-UL-4 | refused: aliasing detected ~ Call of the Haunted|SDBE|SDBE-EN037|unli -> SDBE|SDBE-EN037|unlimited|71262 | 0.4
Compulsory Evacuation Device [SDBE-EN038] Common | LP+ Fredericton Unlimited | SDBE-EN038-1ST-EN-UL-4 | refused: aliasing detected ~ Compulsory Evacuation Device|SDBE|SDBE-E -> SDBE|SDBE-EN038|unlimited|71263 | 0.4
Champion's Vigilance [SDBE-EN039] Common | LP+ Fredericton Unlimited | SDBE-EN039-1ST-EN-UL-4 | refused: aliasing detected ~ Champion's Vigilance|SDBE|SDBE-EN039|unl -> SDBE|SDBE-EN039|unlimited|71264 | 0.3
Azure-Eyes Silver Dragon [SDBE-EN040] Ultra Rare | LP+ Fredericton Unlimited | SDBE-EN040-1ST-EN-UL-4 | refused: aliasing detected ~ Azure-Eyes Silver Dragon|SDBE|SDBE-EN040 -> SDBE|SDBE-EN040|unlimited|71265 | 0.5
Seiyaryu (Dark Duel Stories) [DDS-004] Secret Rare | LP+ Fredericton Limited | ygo-9846-LI-3 | refused: unknown finish: Seiyaryu|VDP|DDS-004|unlimited in Limited -> VDP|DDS-004|unlimited|videogame|22943 | 14.5
Buster Blader [BPT-008] Secret Rare | LP+ Fredericton Limited | ygo-9872-LI-3 | refused: unknown finish: Buster Blader|BPT|BPT-008|unlimited in Limit -> BPT|BPT-008|unlimited|22801 | 29.6
Lord of the Lamp [HL1-EN001] Common | LP+ Fredericton Limited | ygo-14700-LI-3 | refused: unknown finish: Lord of the Lamp|HL1|HL1-EN001|unlimited in  -> HL1|HL1-EN001|unlimited|25383 | 1.5
Cross Porter [LODT-EN002] Common | LP+ Fredericton Unlimited | LODT-EN002-1ST-EN-UL-4 | refused: aliasing detected ~ Cross Porter|LODT|LODT-EN002|unlimited|E -> LODT|LODT-EN002|unlimited|26696 | 0.6
Destiny Hero - Dread Servant [LODT-EN004] Common | LP+ Fredericton Unlimited | LODT-EN004-1ST-EN-UL-4 | refused: aliasing detected ~ Destiny Hero - Dread Servant|LODT|LODT-E -> LODT|LODT-EN004|unlimited|26698 | 0.4
Volcanic Queen [LODT-EN005] Common | LP+ Fredericton Unlimited | LODT-EN005-1ST-EN-UL-4 | refused: aliasing detected ~ Volcanic Queen|LODT|LODT-EN005|unlimited -> LODT|LODT-EN005|unlimited|26699 | 0.5
Jinzo - Returner [LODT-EN006] Rare | LP+ Fredericton Unlimited | LODT-EN006-1ST-EN-UL-4 | refused: aliasing detected ~ Jinzo - Returner|LODT|LODT-EN006|unlimit -> LODT|LODT-EN006|unlimited|26700 | 27.8
Miracle Flipper [LODT-EN003] Common | LP+ Fredericton Unlimited | LODT-EN003-1ST-EN-UL-4 | refused: aliasing detected ~ Miracle Flipper|LODT|LODT-EN003|unlimite -> LODT|LODT-EN003|unlimited|26697 | 0.5
Jinzo - Lord [LODT-EN007] Super Rare | LP+ Fredericton Unlimited | LODT-EN007-1ST-EN-UL-4 | refused: aliasing detected ~ Jinzo - Lord|LODT|LODT-EN007|unlimited|E -> LODT|LODT-EN007|unlimited|26701 | 3.3
Arcana Force 0 - The Fool [LODT-EN008] Common | LP+ Fredericton Unlimited | LODT-EN008-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force 0 - The Fool|LODT|LODT-EN00 -> LODT|LODT-EN008|unlimited|26702 | 0.6
Arcana Force I - The Magician [LODT-EN009] Common | LP+ Fredericton Unlimited | LODT-EN009-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force I - The Magician|LODT|LODT- -> LODT|LODT-EN009|unlimited|26703 | 0.4
Arcana Force III - The Empress [LODT-EN010] Common | LP+ Fredericton Unlimited | LODT-EN010-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force III - The Empress|LODT|LODT -> LODT|LODT-EN010|unlimited|26704 | 0.5
Arcana Force IV - The Emperor [LODT-EN011] Common | LP+ Fredericton Unlimited | LODT-EN011-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force IV - The Emperor|LODT|LODT- -> LODT|LODT-EN011|unlimited|26705 | 0.4
Arcana Force VI - The Lovers [LODT-EN012] Common | LP+ Fredericton Unlimited | LODT-EN012-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force VI - The Lovers|LODT|LODT-E -> LODT|LODT-EN012|unlimited|26706 | 0.5
Arcana Force XIV - Temperance [LODT-EN014] Rare | LP+ Fredericton Unlimited | LODT-EN014-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force XIV - Temperance|LODT|LODT- -> LODT|LODT-EN014|unlimited|26708 | 0.8
Arcana Force VII - The Chariot [LODT-EN013] Common | LP+ Fredericton Unlimited | LODT-EN013-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force VII - The Chariot|LODT|LODT -> LODT|LODT-EN013|unlimited|26707 | 0.4
Arcana Force XVIII - The Moon [LODT-EN015] Common | LP+ Fredericton Unlimited | LODT-EN015-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Force XVIII - The Moon|LODT|LODT- -> LODT|LODT-EN015|unlimited|26709 | 0.4
Jain, Lightsworn Paladin [LODT-EN018] Common | LP+ Fredericton Unlimited | LODT-EN018-1ST-EN-UL-4 | refused: aliasing detected ~ Jain, Lightsworn Paladin|LODT|LODT-EN018 -> LODT|LODT-EN018|unlimited|26712 | 0.5
Garoth, Lightsworn Warrior [LODT-EN020] Common | LP+ Fredericton Unlimited | LODT-EN020-1ST-EN-UL-4 | refused: aliasing detected ~ Garoth, Lightsworn Warrior|LODT|LODT-EN0 -> LODT|LODT-EN020|unlimited|26714 | 0.5
Lumina, Lightsworn Summoner [LODT-EN021] Rare | LP+ Fredericton Unlimited | LODT-EN021-1ST-EN-UL-4 | refused: aliasing detected ~ Lumina, Lightsworn Summoner|LODT|LODT-EN -> LODT|LODT-EN021|unlimited|26715 | 1
Wulf, Lightsworn Beast [LODT-EN023] Super Rare | LP+ Fredericton Unlimited | LODT-EN023-1ST-EN-UL-4 | refused: aliasing detected ~ Wulf, Lightsworn Beast|LODT|LODT-EN023|u -> LODT|LODT-EN023|unlimited|26717 | 86.4
Celestia, Lightsworn Angel [LODT-EN024] Ultra Rare | LP+ Fredericton Unlimited | LODT-EN024-UR-EN-UL-4 | refused: aliasing detected ~ Celestia, Lightsworn Angel|LODT|LODT-EN0 -> LODT|LODT-EN024|unlimited|26718 | 50
Gragonith, Lightsworn Dragon [LODT-EN025] Common | LP+ Fredericton Unlimited | LODT-EN025-1ST-EN-UL-4 | refused: aliasing detected ~ Gragonith, Lightsworn Dragon|LODT|LODT-E -> LODT|LODT-EN025|unlimited|26719 | 0.5
Dark Valkyria [LODT-EN027] Rare | LP+ Fredericton Unlimited | LODT-EN027-1ST-EN-UL-4 | refused: aliasing detected ~ Dark Valkyria|LODT|LODT-EN027|unlimited| -> LODT|LODT-EN027|unlimited|26721 | 1.4
Batteryman Industrial Strength [LODT-EN031] Rare | LP+ Fredericton Unlimited | LODT-EN031-1ST-EN-UL-4 | refused: aliasing detected ~ Batteryman Industrial Strength|LODT|LODT -> LODT|LODT-EN031|unlimited|26725 | 2.2
Batteryman Charger [LODT-EN030] Common | LP+ Fredericton Unlimited | LODT-EN030-1ST-EN-UL-4 | refused: aliasing detected ~ Batteryman Charger|LODT|LODT-EN030|unlim -> LODT|LODT-EN030|unlimited|26724 | 0.4
Batteryman Micro-Cell [LODT-EN032] Common | LP+ Fredericton Unlimited | LODT-EN032-1ST-EN-UL-4 | refused: aliasing detected ~ Batteryman Micro-Cell|LODT|LODT-EN032|un -> LODT|LODT-EN032|unlimited|26726 | 0.5
Goblin Recon Squad [LODT-EN033] Common | LP+ Fredericton Unlimited | LODT-EN033-1ST-EN-UL-4 | refused: aliasing detected ~ Goblin Recon Squad|LODT|LODT-EN033|unlim -> LODT|LODT-EN033|unlimited|26727 | 0.4
Interplanetary Invader 'A' [LODT-EN034] Common | LP+ Fredericton Unlimited | LODT-EN034-1ST-EN-UL-4 | refused: aliasing detected ~ Interplanetary Invader 'A'|LODT|LODT-EN0 -> LODT|LODT-EN034|unlimited|26728 | 0.4
Ducker Mobile Cannon [LODT-EN037] Super Rare | LP+ Fredericton Unlimited | LODT-EN037-1ST-EN-UL-4 | refused: aliasing detected ~ DUCKER Mobile Cannon|LODT|LODT-EN037|unl -> LODT|LODT-EN037|unlimited|26731 | 0.7
Simorgh, Bird of Ancestry [LODT-EN039] Rare | LP+ Fredericton Unlimited | LODT-EN039-1ST-EN-UL-4 | refused: aliasing detected ~ Simorgh, Bird of Ancestry|LODT|LODT-EN03 -> LODT|LODT-EN039|unlimited|26733 | 1.1
Cloudian - Storm Dragon [LODT-EN040] Common | LP+ Fredericton Unlimited | LODT-EN040-1ST-EN-UL-4 | refused: aliasing detected ~ Cloudian - Storm Dragon|LODT|LODT-EN040| -> LODT|LODT-EN040|unlimited|26734 | 0.4
Phantom Dragon [LODT-EN041] Ultra Rare | LP+ Fredericton Unlimited | LODT-EN041-UR-EN-UL-4 | refused: aliasing detected ~ Phantom Dragon|LODT|LODT-EN041|unlimited -> LODT|LODT-EN041|unlimited|26735 | 2
Hero Mask [LODT-EN045] Common | LP+ Fredericton Unlimited | LODT-EN045-1ST-EN-UL-4 | refused: aliasing detected ~ Hero Mask|LODT|LODT-EN045|unlimited|Engl -> LODT|LODT-EN045|unlimited|26739 | 0.4
Space Gift [LODT-EN046] Common | LP+ Fredericton Unlimited | LODT-EN046-1ST-EN-UL-4 | refused: aliasing detected ~ Space Gift|LODT|LODT-EN046|unlimited|Eng -> LODT|LODT-EN046|unlimited|26740 | 0.4
Demise of the Land [LODT-EN047] Common | LP+ Fredericton Unlimited | LODT-EN047-1ST-EN-UL-4 | refused: aliasing detected ~ Demise of the Land|LODT|LODT-EN047|unlim -> LODT|LODT-EN047|unlimited|26741 | 0.8
D - Formation [LODT-EN048] Common | LP+ Fredericton Unlimited | LODT-EN048-1ST-EN-UL-4 | refused: aliasing detected ~ D - Formation|LODT|LODT-EN048|unlimited| -> LODT|LODT-EN048|unlimited|26742 | 0.4
Spell Gear [LODT-EN049] Common | LP+ Fredericton Unlimited | LODT-EN049-1ST-EN-UL-4 | refused: aliasing detected ~ Spell Gear|LODT|LODT-EN049|unlimited|Eng -> LODT|LODT-EN049|unlimited|26743 | 0.5
Quick Charger [LODT-EN055] Common | LP+ Fredericton Unlimited | LODT-EN055-1ST-EN-UL-4 | refused: aliasing detected ~ Quick Charger|LODT|LODT-EN055|unlimited| -> LODT|LODT-EN055|unlimited|26749 | 0.4
Short Circuit [LODT-EN056] Common | LP+ Fredericton Unlimited | LODT-EN056-1ST-EN-UL-4 | refused: aliasing detected ~ Short Circuit|LODT|LODT-EN056|unlimited| -> LODT|LODT-EN056|unlimited|26750 | 0.4
Mystical Cards of Light [LODT-EN058] Common | LP+ Fredericton Unlimited | LODT-EN058-1ST-EN-UL-4 | refused: aliasing detected ~ Mystical Cards of Light|LODT|LODT-EN058| -> LODT|LODT-EN058|unlimited|26752 | 0.4
Ribbon of Rebirth [LODT-EN061] Rare | LP+ Fredericton Unlimited | LODT-EN061-1ST-EN-UL-4 | refused: aliasing detected ~ Ribbon of Rebirth|LODT|LODT-EN061|unlimi -> LODT|LODT-EN061|unlimited|26755 | 0.4
Limit Reverse [LODT-EN063] Common | LP+ Fredericton Unlimited | LODT-EN063-1ST-EN-UL-4 | refused: aliasing detected ~ Limit Reverse|LODT|LODT-EN063|unlimited| -> LODT|LODT-EN063|unlimited|26757 | 0.8
Rainbow Gravity [LODT-EN065] Common | LP+ Fredericton Unlimited | LODT-EN065-1ST-EN-UL-4 | refused: aliasing detected ~ Rainbow Gravity|LODT|LODT-EN065|unlimite -> LODT|LODT-EN065|unlimited|26759 | 0.4
D - Fortune [LODT-EN066] Common | LP+ Fredericton Unlimited | LODT-EN066-1ST-EN-UL-4 | refused: aliasing detected ~ D - Fortune|LODT|LODT-EN066|unlimited|En -> LODT|LODT-EN066|unlimited|26760 | 0.4
Reversal of Fate [LODT-EN067] Common | LP+ Fredericton Unlimited | LODT-EN067-1ST-EN-UL-4 | refused: aliasing detected ~ Reversal of Fate|LODT|LODT-EN067|unlimit -> LODT|LODT-EN067|unlimited|26761 | 0.4
Arcana Call [LODT-EN069] Common | LP+ Fredericton Unlimited | LODT-EN069-1ST-EN-UL-4 | refused: aliasing detected ~ Arcana Call|LODT|LODT-EN069|unlimited|En -> LODT|LODT-EN069|unlimited|26763 | 0.4
Light Spiral [LODT-EN070] Common | LP+ Fredericton Unlimited | LODT-EN070-1ST-EN-UL-4 | refused: aliasing detected ~ Light Spiral|LODT|LODT-EN070|unlimited|E -> LODT|LODT-EN070|unlimited|26764 | 0.4
Froggy Forcefield [LODT-EN073] Rare | LP+ Fredericton Unlimited | LODT-EN073-1ST-EN-UL-4 | refused: aliasing detected ~ Froggy Forcefield|LODT|LODT-EN073|unlimi -> LODT|LODT-EN073|unlimited|26767 | 1.4
Portable Battery Pack [LODT-EN074] Common | LP+ Fredericton Unlimited | LODT-EN074-1ST-EN-UL-4 | refused: aliasing detected ~ Portable Battery Pack|LODT|LODT-EN074|un -> LODT|LODT-EN074|unlimited|26768 | 0.4
Gladiator Lash [LODT-EN075] Common | LP+ Fredericton Unlimited | LODT-EN075-1ST-EN-UL-4 | refused: aliasing detected ~ Gladiator Lash|LODT|LODT-EN075|unlimited -> LODT|LODT-EN075|unlimited|26769 | 0.4
Raging Cloudian [LODT-EN076] Common | LP+ Fredericton Unlimited | LODT-EN076-1ST-EN-UL-4 | refused: aliasing detected ~ Raging Cloudian|LODT|LODT-EN076|unlimite -> LODT|LODT-EN076|unlimited|26770 | 0.4
Sanguine Swamp [LODT-EN077] Common | LP+ Fredericton Unlimited | LODT-EN077-1ST-EN-UL-4 | refused: aliasing detected ~ Sanguine Swamp|LODT|LODT-EN077|unlimited -> LODT|LODT-EN077|unlimited|26771 | 0.4
Lucky Chance [LODT-EN078] Common | LP+ Fredericton Unlimited | LODT-EN078-1ST-EN-UL-4 | refused: aliasing detected ~ Lucky Chance|LODT|LODT-EN078|unlimited|E -> LODT|LODT-EN078|unlimited|26772 | 0.4
Dice Try! [LODT-EN080] Common | LP+ Fredericton Unlimited | LODT-EN080-1ST-EN-UL-4 | refused: aliasing detected ~ Dice Try!|LODT|LODT-EN080|unlimited|Engl -> LODT|LODT-EN080|unlimited|26774 | 0.4
Aurkus, Lightsworn Druid [LODT-EN081] Super Rare | LP+ Fredericton Unlimited | LODT-EN081-1ST-EN-UL-4 | refused: aliasing detected ~ Aurkus, Lightsworn Druid|LODT|LODT-EN081 -> LODT|LODT-EN081|unlimited|26775 | 132.5
Maniacal Servant [LODT-EN085] Rare | LP+ Fredericton Unlimited | LODT-EN085-1ST-EN-UL-4 | refused: aliasing detected ~ Maniacal Servant|LODT|LODT-EN085|unlimit -> LODT|LODT-EN085|unlimited|26779 | 0.4
Nimble Musasabi [LODT-EN086] Rare | LP+ Fredericton Unlimited | LODT-EN086-1ST-EN-UL-4 | refused: aliasing detected ~ Nimble Musasabi|LODT|LODT-EN086|unlimite -> LODT|LODT-EN086|unlimited|26780 | 0.7
Vanquishing Light [LODT-EN089] Super Rare | LP+ Fredericton Unlimited | LODT-EN089-1ST-EN-UL-4 | refused: aliasing detected ~ Vanquishing Light|LODT|LODT-EN089|unlimi -> LODT|LODT-EN089|unlimited|26783 | 0.7
Owner's Seal [LODT-EN094] Rare | LP+ Fredericton Unlimited | LODT-EN094-1ST-EN-UL-4 | refused: aliasing detected ~ Owner's Seal|LODT|LODT-EN094|unlimited|E -> LODT|LODT-EN094|unlimited|26788 | 1.3
Fog King [LODT-EN098] Secret Rare | LP+ Fredericton Unlimited | LODT-EN098-1ST-EN-UL-4 | refused: aliasing detected ~ Fog King|LODT|LODT-EN098|unlimited|Engli -> LODT|LODT-EN098|unlimited|26792 | 21.5
Hane-Hane [RP01-EN015] Common | LP+ Fredericton Unlimited | RP01-EN015-EN-UL-4 | refused: aliasing detected ~ Hane-Hane|RP01|RP01-EN015|unlimited|Engl -> RP01|RP01-EN015|unlimited|78085 | 0.7
Monster Reborn [RP01-EN016] Super Rare | LP+ Fredericton Unlimited | RP01-EN016-EN-UL-4 | refused: aliasing detected ~ Monster Reborn|RP01|RP01-EN016|unlimited -> RP01|RP01-EN016|unlimited|78086 | 43.6
Giant Trunade [RP01-EN058] Common | LP+ Fredericton Unlimited | RP01-EN058-EN-UL-4 | refused: aliasing detected ~ Giant Trunade|RP01|RP01-EN058|unlimited| -> RP01|RP01-EN058|unlimited|78128 | 3
Parasite Paracide [RP02-EN002] Common | LP+ Fredericton Unlimited | ygo-16419-UL-3 | refused: aliasing detected ~ Parasite Paracide|RP02|RP02-EN002|unlimi -> RP02|RP02-EN002|unlimited|78173 | 0.7
Dust Tornado [RP02-EN005] Common | LP+ Fredericton Unlimited | ygo-16422-UL-3 | refused: aliasing detected ~ Dust Tornado|RP02|RP02-EN005|unlimited|E -> RP02|RP02-EN005|unlimited|78176 | 0.9
Skull Invitation [RP02-EN014] Common | LP+ Fredericton Unlimited | ygo-16431-UL-3 | refused: aliasing detected ~ Skull Invitation|RP02|RP02-EN014|unlimit -> RP02|RP02-EN014|unlimited|78185 | 0.6
4-Starred Ladybug of Doom [RP02-EN022] Common | LP+ Fredericton Unlimited | ygo-16439-UL-3 | refused: aliasing detected ~ 4-Starred Ladybug of Doom|RP02|RP02-EN02 -> RP02|RP02-EN022|unlimited|78193 | 0.4
Goblin Attack Force [RP02-EN024] Common | LP+ Fredericton Unlimited | ygo-16441-UL-3 | refused: aliasing detected ~ Goblin Attack Force|RP02|RP02-EN024|unli -> RP02|RP02-EN024|unlimited|78195 | 0.7
Curse of the Masked Beast [RP02-EN030] Common | LP+ Fredericton Unlimited | ygo-16447-UL-3 | refused: aliasing detected ~ Curse of the Masked Beast|RP02|RP02-EN03 -> RP02|RP02-EN030|unlimited|78201 | 0.5
Mask of Restrict [RP02-EN031] Common | LP+ Fredericton Unlimited | ygo-16448-UL-3 | refused: aliasing detected ~ Mask of Restrict|RP02|RP02-EN031|unlimit -> RP02|RP02-EN031|unlimited|78202 | 5.8
Lightning Blade [RP02-EN032] Common | LP+ Fredericton Unlimited | ygo-16449-UL-3 | refused: aliasing detected ~ Lightning Blade|RP02|RP02-EN032|unlimite -> RP02|RP02-EN032|unlimited|78203 | 0.6
Torrential Tribute [RP02-EN034] Common | LP+ Fredericton Unlimited | ygo-16451-UL-3 | refused: aliasing detected ~ Torrential Tribute|RP02|RP02-EN034|unlim -> RP02|RP02-EN034|unlimited|78205 | 0.8
Asura Priest [RP02-EN061] Common | LP+ Moncton Unlimited | ygo-16478-UL-5 | refused: aliasing detected ~ Asura Priest|RP02|RP02-EN061|unlimited|E -> RP02|RP02-EN061|unlimited|78232 | 1.1
Rocket Warrior [LDK2-ENJ13] Common | LP+ Fredericton Unlimited | LDK2-ENJ13-EN-UL-4 | refused: aliasing detected ~ Rocket Warrior|LDK2|LDK2-ENJ13|unlimited -> LDK2|LDK2-ENJ13|unlimited|123581 | 0.4
Phoenix Gearfried [LDK2-ENJ16] Common | LP+ Fredericton Unlimited | LDK2-ENJ16-EN-UL-4 | refused: aliasing detected ~ Phoenix Gearfried|LDK2|LDK2-ENJ16|unlimi -> LDK2|LDK2-ENJ16|unlimited|123582 | 0.4
Gemini Summoner [LDK2-ENJ17] Common | LP+ Fredericton Unlimited | LDK2-ENJ17-EN-UL-4 | refused: aliasing detected ~ Gemini Summoner|LDK2|LDK2-ENJ17|unlimite -> LDK2|LDK2-ENJ17|unlimited|123583 | 0.4
Blazewing Butterfly [LDK2-ENJ18] Common | LP+ Fredericton Unlimited | LDK2-ENJ18-EN-UL-4 | refused: aliasing detected ~ Blazewing Butterfly|LDK2|LDK2-ENJ18|unli -> LDK2|LDK2-ENJ18|unlimited|123584 | 0.4
Dark Valkyria [LDK2-ENJ19] Common | LP+ Fredericton Unlimited | LDK2-ENJ19-EN-UL-4 | refused: aliasing detected ~ Dark Valkyria|LDK2|LDK2-ENJ19|unlimited| -> LDK2|LDK2-ENJ19|unlimited|123585 | 0.4
Command Knight [LDK2-ENJ20] Common | LP+ Fredericton Unlimited | LDK2-ENJ20-EN-UL-4 | refused: aliasing detected ~ Command Knight|LDK2|LDK2-ENJ20|unlimited -> LDK2|LDK2-ENJ20|unlimited|123586 | 0.4
Valkyrian Knight [LDK2-ENJ21] Common | LP+ Fredericton Unlimited | LDK2-ENJ21-EN-UL-4 | refused: aliasing detected ~ Valkyrian Knight|LDK2|LDK2-ENJ21|unlimit -> LDK2|LDK2-ENJ21|unlimited|123587 | 0.4
Keeper of the Shrine [LDK2-ENJ22] Common | LP+ Fredericton Unlimited | LDK2-ENJ22-EN-UL-4 | refused: aliasing detected ~ Keeper of the Shrine|LDK2|LDK2-ENJ22|unl -> LDK2|LDK2-ENJ22|unlimited|123588 | 0.4
Inferno Fire Blast [LDK2-ENJ23] Common | LP+ Fredericton Unlimited | LDK2-ENJ23-EN-UL-4 | refused: aliasing detected ~ Inferno Fire Blast|LDK2|LDK2-ENJ23|unlim -> LDK2|LDK2-ENJ23|unlimited|123589 | 0.4
Supervise [LDK2-ENJ31] Common | LP+ Fredericton Unlimited | LDK2-ENJ31-EN-UL-4 | refused: aliasing detected ~ Supervise|LDK2|LDK2-ENJ31|unlimited|Engl -> LDK2|LDK2-ENJ31|unlimited|123590 | 0.4
Scapegoat [LDK2-ENJ28] Common | LP+ Fredericton Unlimited | LDK2-ENJ28-EN-UL-4 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2|LDK2-ENJ28|unlimited|123595 | 0.5
Salamandra [LDK2-ENJ27] Common | LP+ Fredericton Unlimited | LDK2-ENJ27-EN-UL-4 | refused: aliasing detected ~ Salamandra|LDK2|LDK2-ENJ27|unlimited|Eng -> LDK2|LDK2-ENJ27|unlimited|123594 | 0.4
Foolish Burial [LDK2-ENJ29] Common | LP+ Fredericton Unlimited | LDK2-ENJ29-EN-UL-4 | refused: aliasing detected ~ Foolish Burial|LDK2|LDK2-ENJ29|unlimited -> LDK2|LDK2-ENJ29|unlimited|123596 | 0.5
Roulette Spider [LDK2-ENJ30] Common | LP+ Fredericton Unlimited | LDK2-ENJ30-EN-UL-4 | refused: aliasing detected ~ Roulette Spider|LDK2|LDK2-ENJ30|unlimite -> LDK2|LDK2-ENJ30|unlimited|123597 | 0.4
Mystical Space Typhoon [LDK2-ENJ32] Common | LP+ Fredericton Unlimited | LDK2-ENJ32-EN-UL-4 | refused: aliasing detected ~ Mystical Space Typhoon|LDK2|LDK2-ENJ32|u -> LDK2|LDK2-ENJ32|unlimited|123598 | 1.3
Symbols of Duty [LDK2-ENJ33] Common | LP+ Fredericton Unlimited | LDK2-ENJ33-EN-UL-4 | refused: aliasing detected ~ Symbols of Duty|LDK2|LDK2-ENJ33|unlimite -> LDK2|LDK2-ENJ33|unlimited|123599 | 0.4
Red-Eyes Spirit [LDK2-ENJ35] Common | LP+ Fredericton Unlimited | LDK2-ENJ35-EN-UL-4 | refused: aliasing detected ~ Red-Eyes Spirit|LDK2|LDK2-ENJ35|unlimite -> LDK2|LDK2-ENJ35|unlimited|123601 | 0.5
Kunai with Chain [LDK2-ENJ36] Common | LP+ Fredericton Unlimited | LDK2-ENJ36-EN-UL-4 | refused: aliasing detected ~ Kunai with Chain|LDK2|LDK2-ENJ36|unlimit -> LDK2|LDK2-ENJ36|unlimited|123602 | 0.4
Call of the Haunted [LDK2-ENJ37] Common | LP+ Fredericton Unlimited | LDK2-ENJ37-EN-UL-4 | refused: aliasing detected ~ Call of the Haunted|LDK2|LDK2-ENJ37|unli -> LDK2|LDK2-ENJ37|unlimited|123603 | 0.4
Curse of Anubis [LDK2-ENJ40] Common | LP+ Fredericton Unlimited | LDK2-ENJ40-EN-UL-4 | refused: aliasing detected ~ Curse of Anubis|LDK2|LDK2-ENJ40|unlimite -> LDK2|LDK2-ENJ40|unlimited|123606 | 0.4
Alligator's Sword Dragon [LDK2-ENJ43] Common | LP+ Fredericton Unlimited | LDK2-ENJ43-EN-UL-4 | refused: aliasing detected ~ Alligator's Sword Dragon|LDK2|LDK2-ENJ43 -> LDK2|LDK2-ENJ43|unlimited|123609 | 0.4
Skilled Dark Magician [YGLD-ENC19] Common | LP+ Fredericton Unlimited | YGLD-ENC19-1ST-EN-UL-4 | refused: aliasing detected ~ Skilled Dark Magician|YGLD|YGLD-ENC19|un -> YGLD|YGLD-ENC19|unlimited|108303 | 0.6
Skilled White Magician [YGLD-ENC20] Common | LP+ Fredericton Unlimited | YGLD-ENC20-1ST-EN-UL-4 | refused: aliasing detected ~ Skilled White Magician|YGLD|YGLD-ENC20|u -> YGLD|YGLD-ENC20|unlimited|108304 | 0.6
Blockman [YGLD-ENC21] Common | LP+ Fredericton Unlimited | YGLD-ENC21-1ST-EN-UL-4 | refused: aliasing detected ~ Blockman|YGLD|YGLD-ENC21|unlimited|Engli -> YGLD|YGLD-ENC21|unlimited|108305 | 0.4
Marshmallon [YGLD-ENC22] Common | LP+ Fredericton Unlimited | YGLD-ENC22-1ST-EN-UL-4 | refused: aliasing detected ~ Marshmallon|YGLD|YGLD-ENC22|unlimited|En -> YGLD|YGLD-ENC22|unlimited|108306 | 0.5
Card of Sanctity [YGLD-ENC27] Common | LP+ Fredericton Unlimited | YGLD-ENC27-1ST-EN-UL-4 | refused: aliasing detected ~ Card of Sanctity|YGLD|YGLD-ENC27|unlimit -> YGLD|YGLD-ENC27|unlimited|108311 | 0.5
Swords of Revealing Light [YGLD-ENC25] Common | LP+ Fredericton Unlimited | YGLD-ENC25-1ST-EN-UL-4 | refused: aliasing detected ~ Swords of Revealing Light|YGLD|YGLD-ENC2 -> YGLD|YGLD-ENC25|unlimited|108309 | 0.4
Dark Magic Attack [YGLD-ENC29] Common | LP+ Fredericton Unlimited | YGLD-ENC29-1ST-EN-UL-4 | refused: aliasing detected ~ Dark Magic Attack|YGLD|YGLD-ENC29|unlimi -> YGLD|YGLD-ENC29|unlimited|108313 | 0.5
Magicians Unite [YGLD-ENC30] Common | LP+ Fredericton Unlimited | YGLD-ENC30-1ST-EN-UL-4 | refused: aliasing detected ~ Magicians Unite|YGLD|YGLD-ENC30|unlimite -> YGLD|YGLD-ENC30|unlimited|108314 | 0.4
Tricky Spell 4 [YGLD-ENC33] Common | LP+ Fredericton Unlimited | YGLD-ENC33-1ST-EN-UL-4 | refused: aliasing detected ~ Tricky Spell 4|YGLD|YGLD-ENC33|unlimited -> YGLD|YGLD-ENC33|unlimited|108317 | 0.4
Emblem of Dragon Destroyer [YGLD-ENC34] Common | LP+ Fredericton Unlimited | YGLD-ENC34-1ST-EN-UL-4 | refused: aliasing detected ~ Emblem of Dragon Destroyer|YGLD|YGLD-ENC -> YGLD|YGLD-ENC34|unlimited|108318 | 0.6
Marshmallon Glasses [YGLD-ENC35] Common | LP+ Fredericton Unlimited | YGLD-ENC35-1ST-EN-UL-4 | refused: aliasing detected ~ Marshmallon Glasses|YGLD|YGLD-ENC35|unli -> YGLD|YGLD-ENC35|unlimited|108319 | 0.5
Magician's Circle [YGLD-ENC37] Common | LP+ Fredericton Unlimited | YGLD-ENC37-1ST-EN-UL-4 | refused: aliasing detected ~ Magician's Circle|YGLD|YGLD-ENC37|unlimi -> YGLD|YGLD-ENC37|unlimited|108321 | 0.4
Shattered Axe [YGLD-ENC38] Common | LP+ Fredericton Unlimited | YGLD-ENC38-1ST-EN-UL-4 | refused: aliasing detected ~ Shattered Axe|YGLD|YGLD-ENC38|unlimited| -> YGLD|YGLD-ENC38|unlimited|108322 | 0.4
Stronghold the Moving Fortress [YGLD-ENC39] Common | LP+ Fredericton Unlimited | YGLD-ENC39-1ST-EN-UL-4 | refused: aliasing detected ~ Stronghold the Moving Fortress|YGLD|YGLD -> YGLD|YGLD-ENC39|unlimited|108323 | 0.4
Miracle Restoring [YGLD-ENC40] Common | LP+ Fredericton Unlimited | YGLD-ENC40-1ST-EN-UL-4 | refused: aliasing detected ~ Miracle Restoring|YGLD|YGLD-ENC40|unlimi -> YGLD|YGLD-ENC40|unlimited|108324 | 0.4
Dangerous Machine Type-6 [LODT-EN096] Ultimate Rare | LP+ Fredericton Unlimited | LODT-EN096-UTR-EN-UL-4 | refused: aliasing detected ~ Dangerous Machine Type-6|LODT|LODT-EN096 -> LODT|LODT-EN096|unlimited|27461 | 8.8
Ojama Yellow [IOC-EN001] Common | LP+ Fredericton Unlimited | IOC-EN001-EN-UL-4 | refused: aliasing detected ~ Ojama Yellow|IOC-EN|IOC-EN001|unlimited| -> IOC-EN|IOC-EN001|unlimited|476918 | 0.7
Reload [IOC-EN045] Super Rare | LP+ Fredericton Unlimited | IOC-EN045-EN-UL-4 | refused: aliasing detected ~ Reload|IOC-EN|IOC-EN045|unlimited|Englis -> IOC-EN|IOC-EN045|unlimited|476969 | 73.2
Mushroom Man #2 [MRD-EN114] Common | LP+ Fredericton Unlimited | MRD-EN114-EN-UL-4 | refused: aliasing detected ~ Mushroom Man #2|MRD-EN|MRD-EN114|unlimit -> MRD-EN|MRD-EN114|unlimited|476739 | 1.1
Bickuribox [MRD-EN093] Common | LP+ Fredericton Unlimited | MRD-EN093-EN-UL-4 | refused: aliasing detected ~ Bickuribox|MRD-EN|MRD-EN093|unlimited|En -> MRD-EN|MRD-EN093|unlimited|476706 | 1.4
Electro-Whip [LOB-EN093] Common | LP+ Fredericton Unlimited | LOB-EN093-EN-UL-4 | refused: aliasing detected ~ Electro-Whip|LOB-EN|LOB-EN093|unlimited| -> LOB-EN|LOB-EN093|unlimited|476418 | 0.8
Violet Crystal [LOB-EN042] Common | LP+ Fredericton Unlimited | LOB-EN042-EN-UL-4 | refused: aliasing detected ~ Violet Crystal|LOB-EN|LOB-EN042|unlimite -> LOB-EN|LOB-EN042|unlimited|476218 | 0.7
Valkyrian Knight [LDK2-ENJ21] Common | LP+ Fredericton Unlimited | LDK2-ENJ21-REPRINT-EN-UL-4 | refused: aliasing detected ~ Valkyrian Knight|LDK2|LDK2-ENJ21|unlimit -> LDK2-23469|LDK2-ENJ21|unlimited|543054 | 0.3
Torrential Tribute [LDK2-ENJ38] Common | LP+ Fredericton Unlimited | LDK2-ENJ38-REPRINT-EN-UL-4 | refused: aliasing detected ~ Torrential Tribute|LDK2|LDK2-ENJ38|unlim -> LDK2-23469|LDK2-ENJ38|unlimited|543071 | 0.4
The White Stone of Ancients [LDK2-ENK05] Common | LP+ Fredericton Unlimited | LDK2-ENK05-REPRINT-EN-UL-4 | refused: aliasing detected ~ The White Stone of Ancients|LDK2|LDK2-EN -> LDK2-23469|LDK2-ENK05|unlimited|543083 | 0.4
Silent Magician LV8 [LDK2-ENY13] Common | LP+ Fredericton Unlimited | LDK2-ENY13-REPRINT-EN-UL-4 | refused: aliasing detected ~ Silent Magician LV8|LDK2|LDK2-ENY13|unli -> LDK2-23469|LDK2-ENY13|unlimited|543141 | 0.3
Silent Magician LV4 [LDK2-ENY14] Common | LP+ Fredericton Unlimited | LDK2-ENY14-REPRINT-EN-UL-4 | refused: aliasing detected ~ Silent Magician LV4|LDK2|LDK2-ENY14|unli -> LDK2-23469|LDK2-ENY14|unlimited|543142 | 0.3
Silent Doom [LDK2-ENK25] Common | LP+ Fredericton Unlimited | LDK2-ENK25-REPRINT-EN-UL-4 | refused: aliasing detected ~ Silent Doom|LDK2|LDK2-ENK25|unlimited|En -> LDK2-23469|LDK2-ENK25|unlimited|543103 | 0.3
Secret Village of the Spellcasters [LDK2-ENY33] Common | LP+ Fredericton Unlimited | LDK2-ENY33-REPRINT-EN-UL-4 | refused: aliasing detected ~ Secret Village of the Spellcasters|LDK2| -> LDK2-23469|LDK2-ENY33|unlimited|543161 | 0.7
Scapegoat [LDK2-ENJ28] Common | LP+ Fredericton Unlimited | LDK2-ENJ28-REPRINT-EN-UL-4 | refused: aliasing detected ~ Scapegoat|LDK2|LDK2-ENJ28|unlimited|Engl -> LDK2-23469|LDK2-ENJ28|unlimited|543061 | 0.4
Salamandra [LDK2-ENJ27] Common | LP+ Fredericton Unlimited | LDK2-ENJ27-REPRINT-EN-UL-4 | refused: aliasing detected ~ Salamandra|LDK2|LDK2-ENJ27|unlimited|Eng -> LDK2-23469|LDK2-ENJ27|unlimited|543060 | 0.3
Rocket Warrior [LDK2-ENJ13] Common | LP+ Fredericton Unlimited | LDK2-ENJ13-REPRINT-EN-UL-4 | refused: aliasing detected ~ Rocket Warrior|LDK2|LDK2-ENJ13|unlimited -> LDK2-23469|LDK2-ENJ13|unlimited|543046 | 0.3
Rider of the Storm Winds [LDK2-ENK18] Common | LP+ Fredericton Unlimited | LDK2-ENK18-REPRINT-EN-UL-4 | refused: aliasing detected ~ Rider of the Storm Winds|LDK2|LDK2-ENK18 -> LDK2-23469|LDK2-ENK18|unlimited|543096 | 0.3
Protector with Eyes of Blue [LDK2-ENK07] Common | LP+ Fredericton Unlimited | LDK2-ENK07-REPRINT-EN-UL-4 | refused: aliasing detected ~ Protector with Eyes of Blue|LDK2|LDK2-EN -> LDK2-23469|LDK2-ENK07|unlimited|543085 | 0.3
Phoenix Gearfried [LDK2-ENJ16] Common | LP+ Fredericton Unlimited | LDK2-ENJ16-REPRINT-EN-UL-4 | refused: aliasing detected ~ Phoenix Gearfried|LDK2|LDK2-ENJ16|unlimi -> LDK2-23469|LDK2-ENJ16|unlimited|543049 | 0.3
Obelisk the Tormentor [LDK2-ENS02] Ultra Rare | LP+ Fredericton Limited | LDK2-ENS02-REPRINT-EN-LI-4 | refused: aliasing detected ~ Obelisk the Tormentor|LDK2|LDK2-ENS02|li -> LDK2-23469|LDK2-ENS02|limited|543121 | 0.9
Negate Attack [LDK2-ENK33] Common | LP+ Fredericton Unlimited | LDK2-ENK33-REPRINT-EN-UL-4 | refused: aliasing detected ~ Negate Attack|LDK2|LDK2-ENK33|unlimited| -> LDK2-23469|LDK2-ENK33|unlimited|543111 | 0.4
Mystical Space Typhoon [LDK2-ENJ32] Common | LP+ Fredericton Unlimited | LDK2-ENJ32-REPRINT-EN-UL-4 | refused: aliasing detected ~ Mystical Space Typhoon|LDK2|LDK2-ENJ32|u -> LDK2-23469|LDK2-ENJ32|unlimited|543065 | 0.6
Mirror Force [LDK2-ENY35] Common | LP+ Fredericton Unlimited | LDK2-ENY35-REPRINT-EN-UL-4 | refused: aliasing detected ~ Mirror Force|LDK2|LDK2-ENY35|unlimited|E -> LDK2-23469|LDK2-ENY35|unlimited|543163 | 2.5
Marshmallon [LDK2-ENY20] Common | LP+ Fredericton Unlimited | LDK2-ENY20-REPRINT-EN-UL-4 | refused: aliasing detected ~ Marshmallon|LDK2|LDK2-ENY20|unlimited|En -> LDK2-23469|LDK2-ENY20|unlimited|543148 | 0.3
Maiden with Eyes of Blue [LDK2-ENK06] Ultra Rare | LP+ Fredericton Unlimited | LDK2-ENK06-REPRINT-EN-UL-4 | refused: aliasing detected ~ Maiden with Eyes of Blue|LDK2|LDK2-ENK06 -> LDK2-23469|LDK2-ENK06|unlimited|543084 | 0.4
Magicians Unite [LDK2-ENY25] Common | LP+ Fredericton Unlimited | LDK2-ENY25-REPRINT-EN-UL-4 | refused: aliasing detected ~ Magicians Unite|LDK2|LDK2-ENY25|unlimite -> LDK2-23469|LDK2-ENY25|unlimited|543153 | 0.3
Magician's Valkyria [LDK2-ENY17] Common | LP+ Fredericton Unlimited | LDK2-ENY17-REPRINT-EN-UL-4 | refused: aliasing detected ~ Magician's Valkyria|LDK2|LDK2-ENY17|unli -> LDK2-23469|LDK2-ENY17|unlimited|543145 | 0.3
Magician's Circle [LDK2-ENY38] Common | LP+ Fredericton Unlimited | LDK2-ENY38-REPRINT-EN-UL-4 | refused: aliasing detected ~ Magician's Circle|LDK2|LDK2-ENY38|unlimi -> LDK2-23469|LDK2-ENY38|unlimited|543166 | 0.3
Magical Hats [LDK2-ENY36] Common | LP+ Fredericton Unlimited | LDK2-ENY36-REPRINT-EN-UL-4 | refused: aliasing detected ~ Magical Hats|LDK2|LDK2-ENY36|unlimited|E -> LDK2-23469|LDK2-ENY36|unlimited|543164 | 0.3
Magic Cylinder [LDK2-ENY37] Common | LP+ Fredericton Unlimited | LDK2-ENY37-REPRINT-EN-UL-4 | refused: aliasing detected ~ Magic Cylinder|LDK2|LDK2-ENY37|unlimited -> LDK2-23469|LDK2-ENY37|unlimited|543165 | 0.7
Kunai with Chain [LDK2-ENJ36] Common | LP+ Fredericton Unlimited | LDK2-ENJ36-REPRINT-EN-UL-4 | refused: aliasing detected ~ Kunai with Chain|LDK2|LDK2-ENJ36|unlimit -> LDK2-23469|LDK2-ENJ36|unlimited|543069 | 0.3
King of the Swamp [LDK2-ENK17] Common | LP+ Fredericton Unlimited | LDK2-ENK17-REPRINT-EN-UL-4 | refused: aliasing detected ~ King of the Swamp|LDK2|LDK2-ENK17|unlimi -> LDK2-23469|LDK2-ENK17|unlimited|543095 | 0.6
Jinzo [LDK2-ENJ10] Common | LP+ Fredericton Unlimited | LDK2-ENJ10-REPRINT-EN-UL-4 | refused: aliasing detected ~ Jinzo|LDK2|LDK2-ENJ10|unlimited|English| -> LDK2-23469|LDK2-ENJ10|unlimited|543043 | 0.6
Gold Sarcophagus [LDK2-ENY22] Common | LP+ Fredericton Unlimited | LDK2-ENY22-REPRINT-EN-UL-4 | refused: aliasing detected ~ Gold Sarcophagus|LDK2|LDK2-ENY22|unlimit -> LDK2-23469|LDK2-ENY22|unlimited|543150 | 0.4
Goblin Attack Force [LDK2-ENJ11] Common | LP+ Fredericton Unlimited | LDK2-ENJ11-REPRINT-EN-UL-4 | refused: aliasing detected ~ Goblin Attack Force|LDK2|LDK2-ENJ11|unli -> LDK2-23469|LDK2-ENJ11|unlimited|543044 | 0.3
Gemini Summoner [LDK2-ENJ17] Common | LP+ Fredericton Unlimited | LDK2-ENJ17-REPRINT-EN-UL-4 | refused: aliasing detected ~ Gemini Summoner|LDK2|LDK2-ENJ17|unlimite -> LDK2-23469|LDK2-ENJ17|unlimited|543050 | 0.3
Gearfried the Iron Knight [LDK2-ENJ12] Common | LP+ Fredericton Unlimited | LDK2-ENJ12-REPRINT-EN-UL-4 | refused: aliasing detected ~ Gearfried the Iron Knight|LDK2|LDK2-ENJ1 -> LDK2-23469|LDK2-ENJ12|unlimited|543045 | 0.3
Fusion Substitute [LDK2-ENK31] Common | LP+ Fredericton Unlimited | LDK2-ENK31-REPRINT-EN-UL-4 | refused: aliasing detected ~ Fusion Substitute|LDK2|LDK2-ENK31|unlimi -> LDK2-23469|LDK2-ENK31|unlimited|543109 | 0.3
Fusion Reserve [LDK2-ENK37] Common | LP+ Fredericton Unlimited | LDK2-ENK37-REPRINT-EN-UL-4 | refused: aliasing detected ~ Fusion Reserve|LDK2|LDK2-ENK37|unlimited -> LDK2-23469|LDK2-ENK37|unlimited|543115 | 0.3
Dark Magician Girl [LDK2-ENY11] Common | LP+ Fredericton Unlimited | LDK2-ENY11-REPRINT-EN-UL-4 | refused: aliasing detected ~ Dark Magician Girl|LDK2|LDK2-ENY11|unlim -> LDK2-23469|LDK2-ENY11|unlimited|543139 | 0.9
Dark Magic Attack [LDK2-ENY28] Common | LP+ Fredericton Unlimited | LDK2-ENY28-REPRINT-EN-UL-4 | refused: aliasing detected ~ Dark Magic Attack|LDK2|LDK2-ENY28|unlimi -> LDK2-23469|LDK2-ENY28|unlimited|543156 | 0.5
Dark Burning Magic [LDK2-ENS05] Secret Rare | LP+ Fredericton Limited | LDK2-ENS05-REPRINT-EN-LI-4 | refused: aliasing detected ~ Dark Burning Magic|LDK2|LDK2-ENS05|limit -> LDK2-23469|LDK2-ENS05|limited|543124 | 0.9
Dark Burning Attack [LDK2-ENS04] Secret Rare | LP+ Fredericton Limited | LDK2-ENS04-REPRINT-EN-LI-4 | refused: aliasing detected ~ Dark Burning Attack|LDK2|LDK2-ENS04|limi -> LDK2-23469|LDK2-ENS04|limited|543123 | 0.6
Curse of Anubis [LDK2-ENJ40] Common | LP+ Fredericton Unlimited | LDK2-ENJ40-REPRINT-EN-UL-4 | refused: aliasing detected ~ Curse of Anubis|LDK2|LDK2-ENJ40|unlimite -> LDK2-23469|LDK2-ENJ40|unlimited|543073 | 0.3
Command Knight [LDK2-ENJ20] Common | LP+ Fredericton Unlimited | LDK2-ENJ20-REPRINT-EN-UL-4 | refused: aliasing detected ~ Command Knight|LDK2|LDK2-ENJ20|unlimited -> LDK2-23469|LDK2-ENJ20|unlimited|543053 | 0.3
Buster Blader [LDK2-ENY12] Common | LP+ Fredericton Unlimited | LDK2-ENY12-REPRINT-EN-UL-4 | refused: aliasing detected ~ Buster Blader|LDK2|LDK2-ENY12|unlimited| -> LDK2-23469|LDK2-ENY12|unlimited|543140 | 0.4
Burst Stream of Destruction [LDK2-ENK19] Common | LP+ Fredericton Unlimited | LDK2-ENK19-REPRINT-EN-UL-4 | refused: aliasing detected ~ Burst Stream of Destruction|LDK2|LDK2-EN -> LDK2-23469|LDK2-ENK19|unlimited|543097 | 0.3
Blue Flame Swordsman [LDK2-ENJ14] Common | LP+ Fredericton Unlimited | LDK2-ENJ14-REPRINT-EN-UL-4 | refused: aliasing detected ~ Blue Flame Swordsman|LDK2|LDK2-ENJ14|unl -> LDK2-23469|LDK2-ENJ14|unlimited|543047 | 0.4
Blazewing Butterfly [LDK2-ENJ18] Common | LP+ Fredericton Unlimited | LDK2-ENJ18-REPRINT-EN-UL-4 | refused: aliasing detected ~ Blazewing Butterfly|LDK2|LDK2-ENJ18|unli -> LDK2-23469|LDK2-ENJ18|unlimited|543051 | 0.3
Blast Magician [LDK2-ENY18] Common | LP+ Fredericton Unlimited | LDK2-ENY18-REPRINT-EN-UL-4 | refused: aliasing detected ~ Blast Magician|LDK2|LDK2-ENY18|unlimited -> LDK2-23469|LDK2-ENY18|unlimited|543146 | 0.3
Baby Dragon [LDK2-ENJ09] Common | LP+ Fredericton Unlimited | LDK2-ENJ09-REPRINT-EN-UL-4 | refused: aliasing detected ~ Baby Dragon|LDK2|LDK2-ENJ09|unlimited|En -> LDK2-23469|LDK2-ENJ09|unlimited|543042 | 0.3
Ancient Rules [LDK2-ENK27] Common | LP+ Fredericton Unlimited | LDK2-ENK27-REPRINT-EN-UL-4 | refused: aliasing detected ~ Ancient Rules|LDK2|LDK2-ENK27|unlimited| -> LDK2-23469|LDK2-ENK27|unlimited|543105 | 0.4
Alligator's Sword Dragon [LDK2-ENJ43] Common | LP+ Fredericton Unlimited | LDK2-ENJ43-REPRINT-EN-UL-4 | refused: aliasing detected ~ Alligator's Sword Dragon|LDK2|LDK2-ENJ43 -> LDK2-23469|LDK2-ENJ43|unlimited|543076 | 0.3
Alligator's Sword [LDK2-ENJ08] Common | LP+ Fredericton Unlimited | LDK2-ENJ08-REPRINT-EN-UL-4 | refused: aliasing detected ~ Alligator's Sword|LDK2|LDK2-ENJ08|unlimi -> LDK2-23469|LDK2-ENJ08|unlimited|543041 | 0.3
Lord of D. [RP01-EN086] Rare | LP+ Fredericton Unlimited | RP01-EN086-REPRINT-EN-UL-4 | refused: aliasing detected ~ Lord of D.|RP01|RP01-EN086|unlimited|Eng -> RP01-23592|RP01-EN086|unlimited|564233 | 0.8
Mystical Space Typhoon [RP01-EN057] Common | LP+ Fredericton Unlimited | RP01-EN057-REPRINT-EN-UL-4 | refused: aliasing detected ~ Mystical Space Typhoon|RP01|RP01-EN057|u -> RP01-23592|RP01-EN057|unlimited|564204 | 0.6
Jirai Gumo [RP01-EN039] Common | LP+ Fredericton Unlimited | RP01-EN039-REPRINT-EN-UL-4 | refused: aliasing detected ~ Jirai Gumo|RP01|RP01-EN039|unlimited|Eng -> RP01-23592|RP01-EN039|unlimited|564186 | 0.4
Elegant Egotist [RP01-EN029] Common | LP+ Fredericton Unlimited | RP01-EN029-REPRINT-EN-UL-4 | refused: aliasing detected ~ Elegant Egotist|RP01|RP01-EN029|unlimite -> RP01-23592|RP01-EN029|unlimited|564176 | 0.4
Harpie Lady [RP01-EN025] Common | LP+ Fredericton Unlimited | RP01-EN025-REPRINT-EN-UL-4 | refused: aliasing detected ~ Harpie Lady|RP01|RP01-EN025|unlimited|En -> RP01-23592|RP01-EN025|unlimited|564172 | 0.4
Gaia The Fierce Knight [RP01-EN004] Common | LP+ Fredericton Unlimited | RP01-EN004-REPRINT-EN-UL-4 | refused: aliasing detected ~ Gaia The Fierce Knight|RP01|RP01-EN004|u -> RP01-23592|RP01-EN004|unlimited|564151 | 0.4
```

totalcards

```
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Red-Eyes Flare Metal Dragon (Ultra Rare) LDS1-EN015-Green | Default Title | YGOSCLDS1-EN015-Green | refused: aliasing detected ~ Red-Eyes Flare Metal Dragon|LDS1|LDS1-EN -> LDS1|LDS1-EN015|1stedition|217373 | 1.45
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Red-Eyes Black Dragon (Ultra Rare) LDS1-EN001-Green | Default Title | YGOSCLDS1-EN001-Green | refused: aliasing detected ~ Red-Eyes Black Dragon|LDS1|LDS1-EN001|1s -> LDS1|LDS1-EN001|1stedition|217370 | 1.45
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Red-Eyes Flare Metal Dragon (Ultra Rare) LDS1-EN015-Purple | Default Title | YGOSCLDS1-EN015-Purple | refused: aliasing detected ~ Red-Eyes Flare Metal Dragon|LDS1|LDS1-EN -> LDS1|LDS1-EN015|1stedition|217374 | 1.45
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Citadel Whale (Ultra Rare) LDS1-EN027-Green | Default Title | YGOSCLDS1-EN027-Green | refused: aliasing detected ~ Citadel Whale|LDS1|LDS1-EN027|1stedition -> LDS1|LDS1-EN027|1stedition|217382 | 1.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Amazoness Baby Tiger (Ultra Rare) LDS1-EN023-Blue | Default Title | YGOSCLDS1-EN023-Blue | refused: aliasing detected ~ Amazoness Baby Tiger|LDS1|LDS1-EN023|1st -> LDS1|LDS1-EN023|1stedition|217375 | 1.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Citadel Whale (Ultra Rare) LDS1-EN027-Purple | Default Title | YGOSCLDS1-EN027-Purple | refused: aliasing detected ~ Citadel Whale|LDS1|LDS1-EN027|1stedition -> LDS1|LDS1-EN027|1stedition|217383 | 3.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Toon World (alternate art) (Ultra Rare) LDS1-EN068-Green | Default Title | YGOSCLDS1-EN068-Green | refused: aliasing detected ~ Toon World|LDS1|LDS1-EN068|1stedition|En -> LDS1|LDS1-EN068|1stedition|217391 | 3.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Crystal Bond (Ultra Rare) LDS1-EN112-Blue | Default Title | YGOSCLDS1-EN112-Blue | refused: aliasing detected ~ Crystal Bond|LDS1|LDS1-EN112|1stedition| -> LDS1|LDS1-EN112|1stedition|217411 | 2.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Crystal Bond (Ultra Rare) LDS1-EN112-Green | Default Title | YGOSCLDS1-EN112-Green | refused: aliasing detected ~ Crystal Bond|LDS1|LDS1-EN112|1stedition| -> LDS1|LDS1-EN112|1stedition|217412 | 1.95
Yu-Gi-Oh! - Legendary Duelists - Season 1 - Ultimate Crystal Magic (Ultra Rare) LDS1-EN117-Green | Default Title | YGOSCLDS1-EN117-Green | refused: aliasing detected ~ Ultimate Crystal Magic|LDS1|LDS1-EN117|1 -> LDS1|LDS1-EN117|1stedition|217415 | 1.45
Yu-Gi-Oh! - Collectible Tins 2010 Wave 1 - Black-Winged Dragon (Secret Rare) CT07-EN002 | Unlimited / NM | YGOSC-CT07-EN002-ScR-UNL-NM | refused: unknown finish: Black-Winged Dragon|CT07|CT07-EN002|limited  -> CT07|CT07-EN002|limited|38510 | 6.95
Yu-Gi-Oh! - Collectible Tins 2010 Wave 1 - Black-Winged Dragon (Secret Rare) CT07-EN002 | Unlimited / EX | YGOSC-CT07-EN002-ScR-UNL-EX | refused: unknown finish: Black-Winged Dragon|CT07|CT07-EN002|limited  -> CT07|CT07-EN002|limited|38510 | 6.75
Yu-Gi-Oh! - Collectible Tins 2010 Wave 1 - Black-Winged Dragon (Secret Rare) CT07-EN002 | Unlimited / PL | YGOSC-CT07-EN002-ScR-UNL-PL | refused: unknown finish: Black-Winged Dragon|CT07|CT07-EN002|limited  -> CT07|CT07-EN002|limited|38510 | 7.95
Yu-Gi-Oh! - Collectible Tins 2009 Wave 1 - Power Tool Dragon (Secret Rare) CT06-EN001 | Unlimited / EX | YGOSC-CT06-EN001-ScR-UNL-EX | refused: unknown finish: Power Tool Dragon|CT06|CT06-EN001|limited in -> CT06|CT06-EN001|limited|33118 | 3.75
Yu-Gi-Oh! - Legendary Collection 5D's - Shooting Quasar Dragon (Ultra Rare) LC05-EN005 | Unlimited / EX | YGOSC-LC05-EN005-UR-UNL-EX | refused: unknown finish: Shooting Quasar Dragon|LC05|LC05-EN005|limit -> LC05|LC05-EN005|limited|93833 | 2.75
Yu-Gi-Oh! - GX Ultimate Beginner's Pack - Right Leg of the Forbidden One (Secret Rare) UBP1-EN001 | Unlimited / GD | YGOSC-UBP1-EN001-ScR-UNL-GD | refused: unknown finish: Right Leg of the Forbidden One|UBP1|UBP1-EN0 -> UBP1|UBP1-EN001|limited|26537 | 159.95
Yu-Gi-Oh! - GX Ultimate Beginner's Pack - Left Arm of the Forbidden One (Secret Rare) UBP1-EN004 | Unlimited / LP | YGOSC-UBP1-EN004-ScR-UNL-LP | refused: unknown finish: Left Arm of the Forbidden One|UBP1|UBP1-EN00 -> UBP1|UBP1-EN004|limited|26540 | 149.95
Yu-Gi-Oh! - The Dark Side of Dimensions Movie Pack - Duza the Meteor Cubic Vessel (Gold Secret Rare) - MVP1-ENGV01 | Unlimited / NM | YGOSC-MVP1-GV01-294993-UNL-NM | refused: unknown finish: Duza the Meteor Cubic Vessel|MVP1-ENG|MVP1-E -> MVP1-ENG|MVP1-ENGV1|limited|126637 | 0.95
Yu-Gi-Oh! - The Dark Side of Dimensions Movie Pack - Duza the Meteor Cubic Vessel (Gold Secret Rare) - MVP1-ENGV01 | Unlimited / EX | YGOSC-MVP1-GV01-294993-UNL-EX | refused: unknown finish: Duza the Meteor Cubic Vessel|MVP1-ENG|MVP1-E -> MVP1-ENG|MVP1-ENGV1|limited|126637 | 0.9
Yu-Gi-Oh! - Duel Terminal 4 - Naturia Landoise (Ultra Rare) - DT04-EN042 | Unlimited / EX | YGOSC-DT04-042-255921-UNL-EX | refused: unknown finish: Naturia Landoise|DT04|DT04-EN042|limited in  -> DT04|DT04-EN042|limited|81244 | 9.75
```

unioncounty

```
Harmonic Synchro Fusion (CR) (MZMI-EN035) | 1st Edition / Near Mint | cc-mzmi-harmonicsynchrofusioncr-035-nm-1st | refused: aliasing detected ~ Harmonic Synchro Fusion|MZMI|MZMI-EN035| -> MZMI|MZMI-EN035|1stedition|532854 | 11.23
K9-00 Lupis (CR) (JUSH-EN034) | 1st Edition / Near Mint | cc-jush-k900lupiscr-034-nm-1st | refused: aliasing detected ~ K9-00 Lupis|JUSH|JUSH-EN034|1stedition|E -> JUSH|JUSH-EN034|1stedition|646716 | 7.4
Rahu Dracotail (CR) (JUSH-EN009) | 1st Edition / Near Mint | cc-jush-rahudracotailcr-009-nm-1st | refused: aliasing detected ~ Rahu Dracotail|JUSH|JUSH-EN009|1steditio -> JUSH|JUSH-EN009|1stedition|646712 | 13.23
Rivalry of Warlords (CR) (KICO-EN058) | 1st Edition / Near Mint | cc-kico-rivalryofwarlordscr-058-nm-1st | refused: aliasing detected ~ Rivalry of Warlords|KICO|KICO-EN058|1ste -> KICO|KICO-EN058|1stedition|243470 | 4.61
K9-17 Izuna (CR) (JUSH-EN031) | 1st Edition / Near Mint | cc-jush-k917izunacr-031-nm-1st | refused: aliasing detected ~ K9-17 Izuna|JUSH|JUSH-EN031|1stedition|E -> JUSH|JUSH-EN031|1stedition|646706 | 13.08
Stake your Soul! (CR) (WISU-EN023) | 1st Edition / Near Mint | cc-wisu-stakeyoursoulcr-023-nm-1st | refused: aliasing detected ~ Stake your Soul!|WISU|WISU-EN023|1stedit -> WISU|WISU-EN023|1stedition|497886 | 12.22
Dracotail Mululu (CR) (JUSH-EN005) | 1st Edition / Near Mint | cc-jush-dracotailmululucr-005-nm-1st | refused: aliasing detected ~ Dracotail Mululu|JUSH|JUSH-EN005|1stedit -> JUSH|JUSH-EN005|1stedition|646697 | 11.73
Chaos Space (CR) (TOCH-EN009) | 1st Edition / Near Mint | cc-toch-chaosspacecr-009-nm-1st | refused: aliasing detected ~ Chaos Space|TOCH|TOCH-EN009|1stedition|E -> TOCH|TOCH-EN009|1stedition|215644 | 8.85
Sky Striker Mecha - Hornet Drones (CR) (JUSH-EN053) | 1st Edition / Near Mint | cc-jush-skystrikermechahornetdronescr-053-nm-1st | refused: aliasing detected ~ Sky Striker Mecha - Hornet Drones|JUSH|J -> JUSH|JUSH-EN053|1stedition|645274 | 5.52
```

### Unread to landed (5)

totalcards

```
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Starliege Photon Blast Dragon (Ultra Rare) LDS2-EN054 - Blue | Default Title | YGOSCLDS2-EN054-Blue | unread -> LDS2|LDS2-EN054|1stedition|230805 | 1.45
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Galaxy Knight (Ultra Rare) LDS2-EN049 - Gold | Default Title | YGOSCLDS2-EN049-Gold | unread -> LDS2|LDS2-EN049|1stedition|230292 | 0.95
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Starliege Photon Blast Dragon (Ultra Rare) LDS2-EN054 - Gold | Default Title | YGOSCLDS2-EN054-Gold | unread -> LDS2|LDS2-EN054|1stedition|230298 | 2.95
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Black Rose Moonlight Dragon (Ultra Rare) LDS2-EN112 - Blue | Default Title | YGOSCLDS2-EN112-Blue | unread -> LDS2|LDS2-EN112|1stedition|230832 | 9.95
Yu-Gi-Oh! - Legendary Duelists: Season 2 - Black Rose Moonlight Dragon (Ultra Rare) LDS2-EN112 - Gold | Default Title | YGOSCLDS2-EN112-Gold | unread -> LDS2|LDS2-EN112|1stedition|230357 | 9.95
```

## One Piece

### Moved to another printing (2)

totalcards

```
One Piece - Premium Booster 02 - Mary Geoise (Common) - OP05-097a | Default Title | OPSC-PRB02-OP05-097a | PRB02|OP05-097|foil|alternateart|656105 -> PRB02|OP05-097|foil|piratefoil|656103 | 0.45
One Piece - Premium Booster 02 - Jinbe (Promo) - P-063a | Default Title | OPSC-PRB02-P-063a | PRB02|P-063|foil|alternateart|654101 -> PRB02|P-063|foil|piratefoil|656172 | 0.45
```

### Refused to landed (51)

hairyt

```
Who's.Who (Tournament Pack Vol. 3) [Participant] [One Piece Promotion Cards] | Near Mint | OP-PR-ST04-010-PARTICIPANT-EN-NF-1 | refused: aliasing detected ~ Who's.Who|OP-RP|ST04-010|nonfoil|English -> OP-PR|ST04-010|nonfoil|tournamentpack+participant+vol3|497005 | 0.3
Who's.Who (Tournament Pack Vol. 3) [Participant] [One Piece Promotion Cards] | Heavily Played | OP-PR-ST04-010-PARTICIPANT-EN-NF-4 | refused: aliasing detected ~ Who's.Who|OP-RP|ST04-010|nonfoil|English -> OP-PR|ST04-010|nonfoil|tournamentpack+participant+vol3|497005 | 0.2
```

totalcards

```
One Piece - Premium Booster 02 - Just Shut Up and Come with Us!!!! (Common) - EB01-009 | Default Title | OPSC-PRB02-EB01-009 | refused: aliasing detected ~ Just Shut Up and Come with Us!!!!|PRB02| -> PRB02|EB01-009|nonfoil|reprint|655979 | 0.25
One Piece - Premium Booster 02 - Mountain God (Common) - EB01-018 | Default Title | OPSC-PRB02-EB01-018 | refused: aliasing detected ~ Mountain God|PRB02|EB01-018|nonfoil|Engl -> PRB02|EB01-018|nonfoil|reprint|655983 | 0.25
One Piece - Premium Booster 02 - Oh Come My Way (Common) - EB01-038a | Default Title | OPSC-PRB02-EB01-038a | refused: aliasing detected ~ Oh Come My Way|PRB02|EB01-038|nonfoil|En -> PRB02|EB01-038|foil|piratefoil|655987 | 0.45
One Piece - Premium Booster 02 - Oh Come My Way (Common) - EB01-038 | Default Title | OPSC-PRB02-EB01-038 | refused: aliasing detected ~ Oh Come My Way|PRB02|EB01-038|nonfoil|En -> PRB02|EB01-038|nonfoil|reprint|655986 | 0.25
One Piece - Premium Booster 02 - Did Someone Say...Kami? (Common) - EB01-060 | Default Title | OPSC-PRB02-EB01-060 | refused: aliasing detected ~ Did Someone Say...Kami?|PRB02|EB01-060|n -> PRB02|EB01-060|nonfoil|reprint|655994 | 0.25
One Piece - Premium Booster 02 - Curly.Dadan (Uncommon) - OP02-005a | Default Title | OPSC-PRB02-OP02-005a | refused: aliasing detected ~ Curly.Dadan|PRB02|OP02-005|nonfoil|Engli -> PRB02|OP02-005|foil|piratefoil|656004 | 0.45
One Piece - Premium Booster 02 - Curly.Dadan (Uncommon) - OP02-005 | Default Title | OPSC-PRB02-OP02-005 | refused: aliasing detected ~ Curly.Dadan|PRB02|OP02-005|nonfoil|Engli -> PRB02|OP02-005|nonfoil|reprint|656003 | 0.25
One Piece - Premium Booster 02 - Ideo (Common) - OP04-077a | Default Title | OPSC-PRB02-OP04-077a | refused: aliasing detected ~ Ideo|PRB02|OP04-077|nonfoil|English|repr -> PRB02|OP04-077|foil|piratefoil|656034 | 0.45
One Piece - Premium Booster 02 - Emporio.Ivankov (Uncommon) - OP05-004 | Default Title | OPSC-PRB02-OP05-004 | refused: aliasing detected ~ Emporio.Ivankov|PRB02|OP05-004|nonfoil|E -> PRB02|OP05-004|nonfoil|reprint|656055 | 0.25
One Piece - Premium Booster 02 - Revolutionary Army HQ (Uncommon) - OP05-021a | Default Title | OPSC-PRB02-OP05-021a | refused: aliasing detected ~ Revolutionary Army HQ|PRB02|OP05-021|non -> PRB02|OP05-021|foil|piratefoil|656059 | 0.45
One Piece - Premium Booster 02 - Revolutionary Army HQ (Uncommon) - OP05-021 | Default Title | OPSC-PRB02-OP05-021 | refused: aliasing detected ~ Revolutionary Army HQ|PRB02|OP05-021|non -> PRB02|OP05-021|nonfoil|reprint|656058 | 0.25
One Piece - Premium Booster 02 - Monet (Uncommon) - OP05-036 | Default Title | OPSC-PRB02-OP05-036 | refused: aliasing detected ~ Monet|PRB02|OP05-036|nonfoil|English|rep -> PRB02|OP05-036|nonfoil|reprint|656063 | 0.25
One Piece - Premium Booster 02 - Maynard (Common) - OP05-052a | Default Title | OPSC-PRB02-OP05-052a | refused: aliasing detected ~ Maynard|PRB02|OP05-052|nonfoil|English|r -> PRB02|OP05-052|foil|piratefoil|656071 | 0.45
One Piece - Premium Booster 02 - Maynard (Common) - OP05-052 | Default Title | OPSC-PRB02-OP05-052 | refused: aliasing detected ~ Maynard|PRB02|OP05-052|nonfoil|English|r -> PRB02|OP05-052|nonfoil|reprint|656069 | 0.25
One Piece - Premium Booster 02 - Gion (Uncommon) - OP06-044 | Default Title | OPSC-PRB02-OP06-044 | refused: aliasing detected ~ Gion|PRB02|OP06-044|nonfoil|English|repr -> PRB02|OP06-044|nonfoil|reprint|656113 | 0.25
One Piece - Premium Booster 02 - Sengoku (Common) - OP06-049a | Default Title | OPSC-PRB02-OP06-049a | refused: aliasing detected ~ Sengoku|PRB02|OP06-049|nonfoil|English|r -> PRB02|OP06-049|foil|piratefoil|656124 | 0.45
One Piece - Premium Booster 02 - Sengoku (Common) - OP06-049 | Default Title | OPSC-PRB02-OP06-049 | refused: aliasing detected ~ Sengoku|PRB02|OP06-049|nonfoil|English|r -> PRB02|OP06-049|nonfoil|reprint|656122 | 0.25
One Piece - Premium Booster 02 - Ama no Murakumo Sword (Uncommon) - OP06-056 | Default Title | OPSC-PRB02-OP06-056 | refused: aliasing detected ~ Ama no Murakumo Sword|PRB02|OP06-056|non -> PRB02|OP06-056|nonfoil|reprint|656125 | 0.25
One Piece - Premium Booster 02 - White Snake (Uncommon) - OP06-059a | Default Title | OPSC-PRB02-OP06-059a | refused: aliasing detected ~ White Snake|PRB02|OP06-059|nonfoil|Engli -> PRB02|OP06-059|foil|piratefoil|656135 | 0.45
One Piece - Premium Booster 02 - White Snake (Uncommon) - OP06-059 | Default Title | OPSC-PRB02-OP06-059 | refused: aliasing detected ~ White Snake|PRB02|OP06-059|nonfoil|Engli -> PRB02|OP06-059|nonfoil|reprint|656134 | 0.25
One Piece - Premium Booster 02 - Vinsmoke Sora (Uncommon) - OP06-063 | Default Title | OPSC-PRB02-OP06-063 | refused: aliasing detected ~ Vinsmoke Sora|PRB02|OP06-063|nonfoil|Eng -> PRB02|OP06-063|nonfoil|reprint|656136 | 0.25
One Piece - Premium Booster 02 - Shiki (Uncommon) - OP06-073 | Default Title | OPSC-PRB02-OP06-073 | refused: aliasing detected ~ Shiki|PRB02|OP06-073|nonfoil|English|rep -> PRB02|OP06-073|nonfoil|reprint|656141 | 0.25
One Piece - Premium Booster 02 - Hitokiri Kamazo (Uncommon) - OP06-076 | Default Title | OPSC-PRB02-OP06-076 | refused: aliasing detected ~ Hitokiri Kamazo|PRB02|OP06-076|nonfoil|E -> PRB02|OP06-076|nonfoil|reprint|656143 | 0.25
One Piece - Premium Booster 02 - GERMA 66 (Uncommon) - OP06-078 | Default Title | OPSC-PRB02-OP06-078 | refused: aliasing detected ~ GERMA 66|PRB02|OP06-078|nonfoil|English| -> PRB02|OP06-078|nonfoil|reprint|656149 | 0.25
One Piece - Premium Booster 02 - Moda (Uncommon) - OP07-014 | Default Title | OPSC-PRB02-OP07-014 | refused: aliasing detected ~ Moda|PRB02|OP07-014|nonfoil|English|repr -> PRB02|OP07-014|nonfoil|reprint|656168 | 0.25
One Piece - Premium Booster 02 - Dragon Breath (Uncommon) - OP07-017a | Default Title | OPSC-PRB02-OP07-017a | refused: aliasing detected ~ Dragon Breath|PRB02|OP07-017|nonfoil|Eng -> PRB02|OP07-017|foil|piratefoil|656175 | 0.45
One Piece - Premium Booster 02 - Dragon Breath (Uncommon) - OP07-017 | Default Title | OPSC-PRB02-OP07-017 | refused: aliasing detected ~ Dragon Breath|PRB02|OP07-017|nonfoil|Eng -> PRB02|OP07-017|nonfoil|reprint|656174 | 0.25
One Piece - Premium Booster 02 - Bartolomeo (Uncommon) - OP07-031 | Default Title | OPSC-PRB02-OP07-031 | refused: aliasing detected ~ Bartolomeo|PRB02|OP07-031|nonfoil|Englis -> PRB02|OP07-031|nonfoil|reprint|656191 | 0.25
One Piece - Premium Booster 02 - Crocodile (Uncommon) - OP07-040 | Default Title | OPSC-PRB02-OP07-040 | refused: aliasing detected ~ Crocodile|PRB02|OP07-040|nonfoil|English -> PRB02|OP07-040|nonfoil|reprint|656197 | 0.25
One Piece - Premium Booster 02 - Slow-Slow Beam Sword (Common) - OP07-076a | Default Title | OPSC-PRB02-OP07-076a | refused: aliasing detected ~ Slow-Slow Beam Sword|PRB02|OP07-076|nonf -> PRB02|OP07-076|foil|piratefoil|656213 | 0.45
One Piece - Premium Booster 02 - He Possesses the World's Most Brilliant Mind (Uncommon) - OP07-114a | Default Title | OPSC-PRB02-OP07-114a | refused: aliasing detected ~ He Possesses the World's Most Brilliant  -> PRB02|OP07-114|foil|piratefoil|656219 | 0.45
One Piece - Premium Booster 02 - He Possesses the World's Most Brilliant Mind (Uncommon) - OP07-114 | Default Title | OPSC-PRB02-OP07-114 | refused: aliasing detected ~ He Possesses the World's Most Brilliant  -> PRB02|OP07-114|nonfoil|reprint|656218 | 0.25
One Piece - Premium Booster 02 - It's to Die For... (Uncommon) - OP08-076 | Default Title | OPSC-PRB02-OP08-076 | refused: aliasing detected ~ It's to Die For|PRB02|OP08-076|nonfoil|E -> PRB02|OP08-076|nonfoil|reprint|656240 | 0.25
One Piece - Premium Booster 02 - Scratchmen Apoo (Uncommon) - OP08-087 | Default Title | OPSC-PRB02-OP08-087 | refused: aliasing detected ~ Scratchmen Apoo|PRB02|OP08-087|nonfoil|E -> PRB02|OP08-087|nonfoil|reprint|656243 | 0.25
One Piece - Premium Booster 02 - Kalgara (Common) - OP08-099 | Default Title | OPSC-PRB02-OP08-099 | refused: aliasing detected ~ Kalgara|PRB02|OP08-099|nonfoil|English|r -> PRB02|OP08-099|nonfoil|reprint|656247 | 0.25
One Piece - Premium Booster 02 - Limejuice (Uncommon) - OP09-014 | Default Title | OPSC-PRB02-OP09-014 | refused: aliasing detected ~ Limejuice|PRB02|OP09-014|foil|English|pi -> PRB02|OP09-014|nonfoil|reprint|656037 | 0.25
One Piece - Premium Booster 02 - Gum-Gum Jump Rope (Common) - OP09-079a | Default Title | OPSC-PRB02-OP09-079a | refused: aliasing detected ~ Gum-Gum Jump Rope|PRB02|OP09-079|foil|En -> PRB02|OP09-079|foil|piratefoil|656084 | 0.45
One Piece - Premium Booster 02 - Catarina Devon (Uncommon) - OP09-084 | Default Title | OPSC-PRB02-OP09-084 | refused: aliasing detected ~ Catarina Devon|PRB02|OP09-084|foil|Engli -> PRB02|OP09-084|nonfoil|reprint|656087 | 0.25
One Piece - Premium Booster 02 - Jesus Burgess (Rare) - OP09-086 | Default Title | OPSC-PRB02-OP09-086 | refused: aliasing detected ~ Jesus Burgess|PRB02|OP09-086|foil|Englis -> PRB02|OP09-086|foil|reprint|656088 | 0.25
One Piece - Premium Booster 02 - Black Hole (Uncommon) - OP09-098 | Default Title | OPSC-PRB02-OP09-098 | refused: aliasing detected ~ Black Hole|PRB02|OP09-098|foil|English|p -> PRB02|OP09-098|nonfoil|reprint|656094 | 0.25
One Piece - Premium Booster 02 - God Thread (Uncommon) - OP10-079 | Default Title | OPSC-PRB02-OP10-079 | refused: aliasing detected ~ God Thread|PRB02|OP10-079|foil|English|p -> PRB02|OP10-079|nonfoil|reprint|656112 | 0.25
One Piece - Premium Booster 02 - Cavendish (Common) - OP10-105a | Default Title | OPSC-PRB02-OP10-105a | refused: aliasing detected ~ Cavendish|PRB02|OP10-105|foil|English|pi -> PRB02|OP10-105|foil|piratefoil|656121 | 0.25
One Piece - Premium Booster 02 - Cavendish (Common) - OP10-105 | Default Title | OPSC-PRB02-OP10-105 | refused: aliasing detected ~ Cavendish|PRB02|OP10-105|foil|English|pi -> PRB02|OP10-105|nonfoil|reprint|656123 | 0.25
One Piece - Premium Booster 02 - Scratchmen Apoo (Common) - OP10-108a | Default Title | OPSC-PRB02-OP10-108a | refused: aliasing detected ~ Scratchmen Apoo|PRB02|OP10-108|foil|Engl -> PRB02|OP10-108|foil|piratefoil|656127 | 0.4
One Piece - Premium Booster 02 - Scratchmen Apoo (Common) - OP10-108 | Default Title | OPSC-PRB02-OP10-108 | refused: aliasing detected ~ Scratchmen Apoo|PRB02|OP10-108|foil|Engl -> PRB02|OP10-108|nonfoil|reprint|656128 | 0.25
One Piece - Premium Booster 02 - X.Drake (Uncommon) - OP10-114 | Default Title | OPSC-PRB02-OP10-114 | refused: aliasing detected ~ X.Drake|PRB02|OP10-114|foil|English|pira -> PRB02|OP10-114|nonfoil|reprint|656147 | 0.25
One Piece - Premium Booster 02 - Plastic Surgery Shot (Common) - ST12-017 | Default Title | OPSC-PRB02-ST12-017 | refused: aliasing detected ~ Plastic Surgery Shot|PRB02|ST12-017|nonf -> PRB02|ST12-017|nonfoil|reprint|656159 | 0.25
One Piece - Premium Booster 02 - Buggy (Common) - ST17-003 | Default Title | OPSC-PRB02-ST17-003 | refused: aliasing detected ~ Buggy|PRB02|ST17-003|nonfoil|English|rep -> PRB02|ST17-003|nonfoil|reprint|656041 | 0.25
One Piece - Premium Booster 02 - Charlotte Brulee (Common) - ST20-003 | Default Title | OPSC-PRB02-ST20-003 | refused: aliasing detected ~ Charlotte Brulee|PRB02|ST20-003|nonfoil| -> PRB02|ST20-003|nonfoil|reprint|656007 | 0.25
```

### Skipped to refused aloud (DON!! cards naming no number) (59)

gamezilla

```
DON!! Card (Luffy) [Adventure on Kami's Island] | NM Saint John Foil | OP15-EB04-LUFFY-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Boa Hancock) [Extra Booster: One Piece Heroines Edition] | NM Saint John Foil | EB03-BOA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4.6
DON!! Card (Dracule Mihawk) [The Azure Sea's Seven] | NM Saint John Foil | OP14-MIHAWK-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.8
DON!! Card (Chopper) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-CHOP-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4
DON!! Card (Chopper) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-CHOP-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 14.9
DON!! Card (Usopp) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-USOPP-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.5
DON!! Card (Kyros) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-KYROS-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Shirahoshi) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-SHIRA-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.8
DON!! Card (Caesar Clown) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-CAESAR-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.6
DON!! Card (Lim) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-LIM-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.8
DON!! Card (Vegapunk) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-VEGAPUNK-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.9
DON!! Card (Yamato) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-YAMA-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4
DON!! Card (Smoker) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-SMOKER-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 5
DON!! Card (Buggy) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-BUGGY-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 7.5
DON!! Card (Teach) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-TEACH-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2
DON!! Card (Rob Lucci) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-LUCCI-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.9
DON!! Card (GEAR5 Luffy) (Gold) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-GEAR5-GOLD-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 195.2
DON!! Card (Bonney) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-BONNEY-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2.1
DON!! Card (Marco) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-MARCO-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1
DON!! Card (Marco) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-MARCO-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4.4
DON!! Card (Alternate Art) [Royal Blood] | NM Saint John Foil | OP10-NULL-AA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.9
DON!! Card (Buggy) (Double Pack Set Vol. 6) [Emperors in the New World] | NM Saint John Foil | OP09-BUGGY-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 9.2
DON!! Card (Alternate Art) [Emperors in the New World] | NM Saint John Foil | OP09-NULL-AA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.8
DON!! Card (Zoro) [Premium Booster -The Best-] | NM Saint John | PRB-01-ZORO-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 7.3
DON!! Card (Zoro) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-ZORO-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 27.1
DON!! Card (Trafalgar Law) [Premium Booster -The Best-] | NM Saint John | PRB-01-LAW-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 8.7
DON!! Card (Trafalgar Law) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-LAW-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 25.6
DON!! Card (Sabo) [Premium Booster -The Best-] | NM Saint John | PRB-01-SABO-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4.8
DON!! Card (Reiju) [Premium Booster -The Best-] | NM Saint John | PRB-01-REIJU-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2
DON!! Card (Magellan) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-MAGELLAN-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 5.2
DON!! Card (Gecko Moria) [Premium Booster -The Best-] | NM Saint John | PRB-01-MORIA-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2.2
DON!! Card (Donquixote Doflamingo) [Premium Booster -The Best-] | NM Saint John | PRB-01-DOFLAMINGO-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2.3
DON!! Card (Ace) [Premium Booster -The Best-] | NM Saint John | PRB-01-ACE-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 6.6
DON!! Card (Alternate Art) [Two Legends] | NM Saint John Foil | OP08-NULL-AA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.8
DON!! Card (Silhouette) (Double Pack Set Vol. 5) [Two Legends] | NM Saint John Foil | OP08-DON-SILHOUETTE-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 5.9
DON!! Card (Alternate Art) [Wings of the Captain] | NM Saint John Foil | OP06-NULL-AA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.1
DON!! Card (Special DON!! Card Pack) (Black & White) [Kingdoms of Intrigue] | NM Saint John Foil | OP04-NULL-BLACKWHITE-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 11.8
DON!! Card (Alternate Art) [Romance Dawn] | NM Saint John Foil | OP01-DON-AA-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 11.1
DON!! Card (Alternate Art) [The Time of Battle] | NM Saint John | OP16-NULL-AA-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Alternate Art) (Gold) [The Time of Battle] | NM Saint John Foil | OP16-NULL-AA-GOLD-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 5.9
DON!! Card (Double Pack Set Vol. 11) (Impel Down) [The Time of Battle] | NM Saint John Foil | OP16-IMPEL-EN-FO-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.3
DON!! Card (Alternate Art) (Luffy and Loki) [The World's Strongest Warriors] | NM Saint John | OP17-LOKIANDLUFFY-AA-EN-NF-3 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.5
```

hairyt

```
DON!! Card [Romance Dawn] | Near Mint | OP01-DON-EN-NF-1 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.25
DON!! Card // Green Compass [Starter Deck: Straw Hat Crew] | Near Mint | ST01-GREEN-COMPASS-EN-NF-1 | skipped: unsupported -> refused: no number in the title of "DON!! Card // Green Compass" | 0.25
DON!! Card // Green Compass [Starter Deck: Straw Hat Crew] | Lightly Played | ST01-GREEN-COMPASS-EN-NF-2 | skipped: unsupported -> refused: no number in the title of "DON!! Card // Green Compass" | 0.22
DON!! Card (Dragon) [Premium Booster -The Best- Vol. 2] | Near Mint Foil | PRB-02-DRAGON-EN-FO-1 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2.1
```

smokeandmirrors

```
DON!! Card (Gol.D.Roger) (Gold) (OP13) | Near Mint - Foil | 8981532 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 5.3
DON!! Card (Alternate Art) (OP12) | Near Mint - Foil | 8867127 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Nami) (EB-03) | Near Mint | 9135094 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 2
DON!! Card (Luffy) (Gold) (OP15-EB04) | Near Mint - Foil | 9209362 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 3.4
DON!! Card (Whitebeard) (PRB-01) | Near Mint | 8357916 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 1.2
DON!! Card (Alternate Art) (OP08) | Near Mint - Foil | 8189634 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Alternate Art) (Rocks) (OP17) | Near Mint | 9464479 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.7
DON!! Card (Alternate Art) (OP17) | Near Mint | 9464469 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 0.5
DON!! Card (Alternate Art) (Gold) (OP18) | Near Mint - Foil | 9679221 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 3.9
DON!! Card (Double Pack Set Vol. 13) (Saint Gunko) (OP18) | Near Mint - Foil | 9679211 | skipped: unsupported -> refused: no number in the title of "DON!! Card" | 4.6
```

totalcards

```
One Piece - OP-02: Paramount War - DON!! - OP-02 | Default Title | OPSC-OP-02-696348 | skipped: unsupported -> refused: aliasing detected ~ DON!! Card|OP02||foil|English|manga|don! | 1.95
One Piece - OP-08 - Two Legends - DON!! - OP-08 | Default Title | OPSC-OP-08-788072 | skipped: unsupported -> refused: landed on another printing: "OP-08 - Two Legends" OP-08 "" o | 1.95
One Piece - OP-16: The Time of Battle - DON!! - OP-16 | Default Title | OPSC-OP-16-DON-891008 | skipped: unsupported -> refused: landed on another printing: "OP-16: The Time of Battle" OP-1 | 0.95
```

## Gundam

### Refused to landed (17)

totalcards

```
Gundam Card Game - Dual Impact - Daughtress (Common) - T-012 | Default Title | GDSC-T-012 | refused: unknown variant -> GD02|T-012|nonfoil|659360 | 0.15
Gundam Card Game - GD-04: Phantom Aria - Zeong (Head) (C) - T-023 | Default Title | GDSC-GD04-T-023-C | refused: unknown variant -> GD04|T-023|nonfoil|689775 | 0.25
Gundam Card Game - Freedom Ascension - Demi Barding (Link Uncommon +) - GD05-025_p1 | Default Title | GDSC-GD05-025_p1 | refused: landed on another printing: "Freedom Ascension" GD05-025 "Li -> GD05|GD05-025|holofoil|linkrare|707561 | 5.95
Gundam Card Game - Freedom Ascension - Haow Gundam (Link Rare +) - GD05-036_p1 | Default Title | GDSC-GD05-036_p1 | refused: landed on another printing: "Freedom Ascension" GD05-036 "Li -> GD05|GD05-036|holofoil|linkrare|707565 | 9.95
Gundam Card Game - Freedom Ascension - Quess's Jagd Doga (Link Rare +) - GD05-053_p1 | Default Title | GDSC-GD05-053_p1 | refused: landed on another printing: "Freedom Ascension" GD05-053 "Li -> GD05|GD05-053|holofoil|linkrare|707568 | 7.95
Gundam Card Game - Freedom Ascension - Gundam Sandrock Custom (EW) (Link Rare +) - GD05-071_p1 | Default Title | GDSC-GD05-071_p1 | refused: landed on another printing: "Freedom Ascension" GD05-071 "Li -> GD05|GD05-071|holofoil|linkrare|707563 | 7.95
Gundam Card Game - Stardust Trails - GM Custom (LKUncommon +) - GD06-009_p1 | Default Title | GDSC-GD06-009_p1 | refused: landed on another printing: "Stardust Trails" GD06-009 "LKU+ -> GD06|GD06-009|holofoil|linkrare|727910 | 1.65
Gundam Card Game - Stardust Trails - Elpeo Ple's Qubeley Mk-Ⅱ (LKCommon +) - GD06-029_p1 | Default Title | GDSC-GD06-029_p1 | refused: landed on another printing: "Stardust Trails" GD06-029 "LKC+ -> GD06|GD06-029|holofoil|linkrare|727916 | 3.95
Gundam Card Game - Stardust Trails - Gundam GP02A (LKUncommon +) - GD06-055_p1 | Default Title | GDSC-GD06-055_p1 | refused: landed on another printing: "Stardust Trails" GD06-055 "LKU+ -> GD06|GD06-055|holofoil|linkrare|727931 | 1.25
Gundam Card Game - Stardust Trails - Eagail (LKRare +) - GD06-070_p1 | Default Title | GDSC-GD06-070_p1 | refused: landed on another printing: "Stardust Trails" GD06-070 "LKR+ -> GD06|GD06-070|holofoil|linkrare|727937 | 1.95
Gundam Card Game - Stardust Trails - Turn X (Arms) (Common) - T-031 | Default Title | GDSC-T-031 | refused: unknown variant -> GD06|T-031|nonfoil|724455 | 0.18
Gundam Card Game - Stardust Trails - Turn X (Legs) (Common) - T-032 | Default Title | GDSC-T-032 | refused: unknown variant -> GD06|T-032|nonfoil|724456 | 0.18
Gundam Card Game - Stardust Trails - Sazabi (Common) - T-033 | Default Title | GDSC-T-033 | refused: unknown variant -> GD06|T-033|nonfoil|724457 | 0.18
Gundam Card Game - Stardust Trails - Nu Gundam (Common) - T-034 | Default Title | GDSC-T-034 | refused: unknown variant -> GD06|T-034|nonfoil|724458 | 0.18
Gundam Card Game - Stardust Trails - Gundam Calibarn (Common) - T-035 | Default Title | GDSC-T-035 | refused: unknown variant -> GD06|T-035|nonfoil|724459 | 0.18
Gundam Card Game - Stardust Trails - Gundam Aerial Rebuild (Common) - T-036 | Default Title | GDSC-T-036 | refused: unknown variant -> GD06|T-036|nonfoil|724460 | 0.18
Gundam Card Game - Stardust Trails - Axis (Common) - T-037 | Default Title | GDSC-T-037 | refused: unknown variant -> GD06|T-037|nonfoil|724461 | 0.18
```

## Riftbound

### Refused to landed (5)

fusiongaming

```
Flash [Organized Play Promos] | Near Mint | RB692-0Flash [Organized Play Promos] | refused: no number in the title of "Flash" -> OPP|11|nonfoil|692371 | 2
Final Spark [Organized Play Promos] | Near Mint Foil | RB680-F5Final Spark [Organized Play Promos] | refused: no number in the title of "Final Spark" -> OPP|22|foil|680263 | 6.03
Stellacorn Herder [Organized Play Promos] | Near Mint Foil | RB680-F5Stellacorn Herder [Organized Play Promos] | refused: no number in the title of "Stellacorn Herder" -> OPP|48|foil|680319 | 2
Eye of the Herald [Organized Play Promos] | Lightly Played Foil | RB680-F6Eye of the Herald [Organized Play Promos] | refused: no number in the title of "Eye of the Herald" -> OPP|153|foil|680443 | 1.9
Stacked Deck [Organized Play Promos] | Near Mint Foil | RB662-F5Stacked Deck [Organized Play Promos] | refused: no number in the title of "Stacked Deck" -> OPP|183|foil|662906 | 2
```

## Lorcana

### Refused to landed (1)

axionnow

```
Daisy Duck - Paranormal Investigator (24) | Non-Foil / Near Mint | cc-p3-daisyduck-24-nm-nf | refused: several printings fit: Daisy Duck - Paranormal Investigator| -> DLPC|24|holofoil|organizedplay+storechampionship+magma|662883 | 15.97
```
