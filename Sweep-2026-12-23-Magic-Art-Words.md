# Sweep 2026-12-23: Magic art words

_Evidence for [mtgban/go-mtgban#1925](https://github.com/mtgban/go-mtgban/pull/1925), measured in the 2026-12-23 sweep._


Old printings that share a name are told apart by what the art shows. The
shops on one shared catalog (Fusion Gaming, Hairy Tarantula, Gamezilla, Game
Theory, Astral Games) and Alternate Universes word that art in ways
`VariantsTable` did not hold. The fix adds 272 rows to the table. Each
scraper's production path was replayed on master and on the fix against the
same Magic datastore, 1,061,526 rows.

| vendor | rows | gained | lost | moved |
|---|---|---|---|---|
| shopify shops (12) | 655,619 | 1,116 | 0 | 0 |
| crystalcommerce shops | 52,250 | 32 | 0 | 0 |
| Card Kingdom | 155,470 | 0 | 0 | 0 |
| Star City Games | 157,106 | 0 | 0 | 0 |
| Strike Zone | 41,081 | 0 | 0 | 0 |

## Gained listings by shop

| shop | gained |
|---|---|
| shopify/fusiongaming | 392 |
| shopify/hairyt | 324 |
| shopify/gamezilla | 233 |
| shopify/gametheory | 163 |
| crystalcommerce shops | 32 |
| shopify/astralgames | 4 |

## Gained listings by set

| set | gained |
|---|---|
| ALL | 789 |
| ICE | 59 |
| MIR | 53 |
| TMP | 51 |
| POR | 39 |
| 3ED | 30 |
| HML | 26 |
| 4ED | 19 |
| P02 | 17 |
| CED | 16 |
| ATH | 10 |
| CHR | 10 |
| ATQ | 9 |
| FEM | 9 |
| 4EDALT | 3 |
| 5ED | 3 |
| DKM | 3 |
| CEI | 1 |
| PLST | 1 |

## Gained listings by printing

| set | card | number | listings |
|---|---|---|---|
| 3ED | Forest | 304 | 4 |
| 3ED | Forest | 305 | 4 |
| 3ED | Forest | 306 | 2 |
| 3ED | Island | 295 | 5 |
| 3ED | Island | 296 | 1 |
| 3ED | Island | 297 | 2 |
| 3ED | Mountain | 301 | 1 |
| 3ED | Mountain | 302 | 1 |
| 3ED | Mountain | 303 | 2 |
| 3ED | Plains | 292 | 3 |
| 3ED | Plains | 293 | 2 |
| 3ED | Plains | 294 | 3 |
| 4ED | Forest | 376 | 2 |
| 4ED | Forest | 377 | 3 |
| 4ED | Forest | 378 | 3 |
| 4ED | Island | 367 | 2 |
| 4ED | Mountain | 375 | 1 |
| 4ED | Plains | 364 | 3 |
| 4ED | Plains | 365 | 3 |
| 4ED | Plains | 366 | 2 |
| 4EDALT | Forest | 376 | 1 |
| 4EDALT | Forest | 377 | 1 |
| 4EDALT | Forest | 378 | 1 |
| 5ED | Forest | 447 | 1 |
| 5ED | Forest | 448 | 1 |
| 5ED | Forest | 449 | 1 |
| ALL | Aesthir Glider | 116a | 10 |
| ALL | Aesthir Glider | 116b | 10 |
| ALL | Astrolabe | 118a | 11 |
| ALL | Astrolabe | 118b | 11 |
| ALL | Awesome Presence | 23a | 5 |
| ALL | Awesome Presence | 23b | 2 |
| ALL | Balduvian War-Makers | 66a | 10 |
| ALL | Balduvian War-Makers | 66b | 8 |
| ALL | Benthic Explorers | 24a | 11 |
| ALL | Benthic Explorers | 24b | 11 |
| ALL | Bestial Fury | 67a | 7 |
| ALL | Bestial Fury | 67b | 9 |
| ALL | Carrier Pigeons | 1a | 10 |
| ALL | Carrier Pigeons | 1b | 9 |
| ALL | Casting of Bones | 44a | 12 |
| ALL | Casting of Bones | 44b | 9 |
| ALL | Deadly Insect | 86a | 11 |
| ALL | Deadly Insect | 86b | 12 |
| ALL | Elvish Ranger | 88a | 10 |
| ALL | Elvish Ranger | 88b | 11 |
| ALL | Enslaved Scout | 71a | 9 |
| ALL | Errand of Duty | 2a | 8 |
| ALL | False Demise | 27a | 1 |
| ALL | Feast or Famine | 49b | 10 |
| ALL | Fevered Strength | 50a | 11 |
| ALL | Foresight | 29a | 6 |
| ALL | Foresight | 29b | 7 |
| ALL | Fyndhorn Druid | 90a | 8 |
| ALL | Fyndhorn Druid | 90b | 9 |
| ALL | Gift of the Woods | 92a | 9 |
| ALL | Gift of the Woods | 92b | 11 |
| ALL | Gorilla Berserkers | 93a | 9 |
| ALL | Gorilla Berserkers | 93b | 9 |
| ALL | Gorilla Chieftain | 94a | 7 |
| ALL | Gorilla Chieftain | 94b | 10 |
| ALL | Gorilla Shaman | 72a | 4 |
| ALL | Gorilla Shaman | 72b | 4 |
| ALL | Gorilla War Cry | 73a | 8 |
| ALL | Gorilla War Cry | 73b | 8 |
| ALL | Guerrilla Tactics | 74b | 11 |
| ALL | Insidious Bookworms | 51a | 9 |
| ALL | Insidious Bookworms | 51b | 11 |
| ALL | Kjeldoran Escort | 7a | 9 |
| ALL | Kjeldoran Escort | 7b | 9 |
| ALL | Lat-Nam's Legacy | 30a | 5 |
| ALL | Lim-Dûl's High Guard | 55a | 9 |
| ALL | Lim-Dûl's High Guard | 55b | 11 |
| ALL | Martyrdom | 10a | 9 |
| ALL | Martyrdom | 10b | 10 |
| ALL | Noble Steeds | 11a | 11 |
| ALL | Noble Steeds | 11b | 10 |
| ALL | Phantasmal Fiend | 57a | 13 |
| ALL | Phantasmal Fiend | 57b | 12 |
| ALL | Phyrexian Boon | 58a | 10 |
| ALL | Phyrexian Boon | 58b | 11 |
| ALL | Phyrexian War Beast | 127a | 12 |
| ALL | Phyrexian War Beast | 127b | 12 |
| ALL | Reinforcements | 12a | 7 |
| ALL | Reinforcements | 12b | 11 |
| ALL | Soldevi Adnate | 60a | 7 |
| ALL | Soldevi Heretic | 33a | 9 |
| ALL | Soldevi Heretic | 33b | 10 |
| ALL | Soldevi Sage | 34a | 11 |
| ALL | Soldevi Sage | 34b | 11 |
| ALL | Soldevi Sentry | 132a | 9 |
| ALL | Soldevi Sentry | 132b | 11 |
| ALL | Soldevi Steam Beast | 133a | 11 |
| ALL | Soldevi Steam Beast | 133b | 13 |
| ALL | Stench of Decay | 61b | 12 |
| ALL | Storm Crow | 36a | 10 |
| ALL | Storm Crow | 36b | 10 |
| ALL | Swamp Mosquito | 63a | 7 |
| ALL | Taste of Paradise | 100b | 12 |
| ALL | Undergrowth | 102a | 7 |
| ALL | Undergrowth | 102b | 6 |
| ALL | Veteran's Voice | 84a | 10 |
| ALL | Veteran's Voice | 84b | 11 |
| ALL | Viscerid Armor | 41a | 11 |
| ALL | Viscerid Armor | 41b | 10 |
| ALL | Whip Vine | 103a | 10 |
| ALL | Whip Vine | 103b | 9 |
| ALL | Wild Aesthir | 21a | 11 |
| ALL | Wild Aesthir | 21b | 12 |
| ALL | Yavimaya Ancients | 104b | 10 |
| ATH | Mountain | 82 | 2 |
| ATH | Mountain | 83 | 2 |
| ATH | Plains | 78 | 4 |
| ATH | Plains | 79 | 2 |
| ATQ | Strip Mine | 82d | 1 |
| ATQ | Urza's Mine | 83c | 2 |
| ATQ | Urza's Mine | 83d | 1 |
| ATQ | Urza's Power Plant | 84a | 2 |
| ATQ | Urza's Power Plant | 84c | 1 |
| ATQ | Urza's Power Plant | 84d | 1 |
| ATQ | Urza's Tower | 85a | 1 |
| CED | Forest | 300 | 1 |
| CED | Forest | 302 | 1 |
| CED | Island | 291 | 1 |
| CED | Island | 292 | 1 |
| CED | Island | 293 | 1 |
| CED | Mountain | 297 | 1 |
| CED | Mountain | 298 | 2 |
| CED | Plains | 288 | 1 |
| CED | Plains | 289 | 1 |
| CED | Plains | 290 | 3 |
| CED | Swamp | 294 | 1 |
| CED | Swamp | 295 | 1 |
| CED | Swamp | 296 | 1 |
| CEI | Mountain | 297 | 1 |
| CHR | Urza's Mine | 114a | 1 |
| CHR | Urza's Mine | 114d | 2 |
| CHR | Urza's Power Plant | 115c | 3 |
| CHR | Urza's Power Plant | 115d | 3 |
| CHR | Urza's Tower | 116d | 1 |
| DKM | Guerrilla Tactics | 13b | 1 |
| DKM | Lim-Dûl's High Guard | 6b | 1 |
| DKM | Phyrexian War Beast | 37b | 1 |
| FEM | Brassclaw Orcs | 49a | 1 |
| FEM | Brassclaw Orcs | 49c | 2 |
| FEM | Order of Leitbur | 16a | 3 |
| FEM | Order of Leitbur | 16b | 1 |
| FEM | Tidal Flats | 27a | 2 |
| HML | Abbey Matron | 2a | 1 |
| HML | Abbey Matron | 2b | 2 |
| HML | Carapace | 84b | 1 |
| HML | Cemetery Gate | 44b | 1 |
| HML | Giant Albatross | 27a | 4 |
| HML | Giant Albatross | 27b | 8 |
| HML | Trade Caravan | 19a | 4 |
| HML | Trade Caravan | 19b | 5 |
| ICE | Forest | 380 | 7 |
| ICE | Forest | 381 | 5 |
| ICE | Forest | 382 | 4 |
| ICE | Island | 368 | 3 |
| ICE | Island | 369 | 6 |
| ICE | Island | 370 | 3 |
| ICE | Mountain | 376 | 5 |
| ICE | Mountain | 377 | 5 |
| ICE | Mountain | 378 | 3 |
| ICE | Plains | 364 | 6 |
| ICE | Plains | 366 | 4 |
| ICE | Swamp | 373 | 2 |
| ICE | Swamp | 374 | 4 |
| ICE | Swamp | 375 | 2 |
| MIR | Forest | 347 | 7 |
| MIR | Forest | 349 | 3 |
| MIR | Forest | 350 | 3 |
| MIR | Island | 336 | 2 |
| MIR | Island | 337 | 4 |
| MIR | Mountain | 343 | 2 |
| MIR | Mountain | 344 | 2 |
| MIR | Mountain | 346 | 4 |
| MIR | Plains | 331 | 6 |
| MIR | Plains | 332 | 6 |
| MIR | Plains | 333 | 4 |
| MIR | Plains | 334 | 4 |
| MIR | Swamp | 340 | 3 |
| MIR | Swamp | 341 | 3 |
| P02 | Forest | 163 | 2 |
| P02 | Forest | 164 | 5 |
| P02 | Forest | 165 | 4 |
| P02 | Mountain | 161 | 1 |
| P02 | Mountain | 162 | 1 |
| P02 | Plains | 151 | 1 |
| P02 | Plains | 152 | 1 |
| P02 | Plains | 153 | 2 |
| PLST | Imperious Perfect | PCMP-9 | 1 |
| POR | Forest | 212 | 7 |
| POR | Forest | 213 | 2 |
| POR | Forest | 214 | 5 |
| POR | Forest | 215 | 5 |
| POR | Island | 201 | 2 |
| POR | Island | 203 | 1 |
| POR | Plains | 196 | 4 |
| POR | Plains | 197 | 1 |
| POR | Plains | 198 | 3 |
| POR | Swamp | 204 | 5 |
| POR | Swamp | 205 | 1 |
| POR | Swamp | 206 | 3 |
| TMP | Forest | 347 | 6 |
| TMP | Forest | 348 | 4 |
| TMP | Forest | 349 | 5 |
| TMP | Forest | 350 | 5 |
| TMP | Island | 335 | 2 |
| TMP | Island | 336 | 2 |
| TMP | Island | 337 | 2 |
| TMP | Island | 338 | 2 |
| TMP | Mountain | 343 | 4 |
| TMP | Mountain | 344 | 1 |
| TMP | Mountain | 345 | 2 |
| TMP | Mountain | 346 | 4 |
| TMP | Plains | 331 | 4 |
| TMP | Plains | 332 | 2 |
| TMP | Plains | 333 | 1 |
| TMP | Plains | 334 | 2 |
| TMP | Swamp | 341 | 2 |
| TMP | Swamp | 342 | 1 |

## Refusals that changed reason

| shop | before | after |
|---|---|---|
| shopify/hairyt | refused: aliasing detected | refused: landed on another printing: CHR 116c on Urza's Mine/BCHR/114a/nonfoil |
| shopify/hairyt | refused: aliasing detected | refused: landed on another printing: CHR 116c on Urza's Mine/BCHR/114d/nonfoil |
| shopify/kingdomtitans | refused: aliasing detected | refused: landed on another printing: PLST C9 on Imperious Perfect/PLST/PCMP-9/nonfoil |

## Rows added

Picture evidence reads best score / runner-up score, then the shops whose
listing carried the wording. A score is the correlation of the listing's art
box with Scryfall's picture of each English printing of that name in the set.

| table | card | wording | number | evidence |
|---|---|---|---|---|
| allVariants | Aesthir Glider | solo rider | 116b | picture 0.995/0.134 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Aesthir Glider | two riders | 116a | picture 0.992/0.140 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Astrolabe | red signature | 118b | picture 0.988/0.065 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Astrolabe | yellow signature | 118a | picture 0.991/0.065 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Awesome Presence | creature facing | 23a | picture 0.995/0.398 gamezilla,hairyt |
| allVariants | Awesome Presence | creature side | 23b | picture 0.993/0.402 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Balduvian War-Makers | treeline background | 66a | picture 0.997/-0.146 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Balduvian War-Makers | yellow/green background | 66b | picture 0.995/-0.148 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Benthic Explorers | looking forward | 24a | picture 0.990/0.171 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Benthic Explorers | looking to the side | 24b | picture 0.993/0.160 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Bestial Fury | fists raised | 67b | picture 0.995/0.003 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Bestial Fury | looking left | 67a | picture 0.996/0.002 gametheory,gamezilla,hairyt |
| allVariants | Carrier Pigeons | flying art | 1a | picture 0.998/-0.054 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Carrier Pigeons | holding pigeon | 1b | picture 0.995/-0.055 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Casting of Bones | claw art | 44a | picture 0.996/0.193 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Casting of Bones | skull on ground | 44b | picture 0.994/0.195 fusiongaming,gamezilla,hairyt |
| allVariants | Deadly Insect | bird art | 86a | picture 0.995/0.130 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Deadly Insect | pond | 86b | picture 0.995/0.128 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Elvish Ranger | insect on back | 88b | picture 0.997/-0.095 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Elvish Ranger | moon background | 88a | picture 0.994/-0.096 astralgames,fusiongaming,gamezilla,hairyt |
| allVariants | Enslaved Scout | horse art | 71a | picture 0.997/0.473 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Errand of Duty | indoors | 2a | picture 0.995/0.068 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | False Demise | sleeveless | 27a | picture 0.995/-0.107 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Feast or Famine | face pressed | 49b | picture 0.995/-0.003 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Fevered Strength | lifting | 50a | picture 0.996/0.042 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Foresight | bubble swirl | 29a | picture 0.996/0.050 gametheory,gamezilla,hairyt |
| allVariants | Foresight | sea floor | 29b | picture 0.995/0.049 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Fyndhorn Druid | blue flames | 90b | picture 0.991/0.062 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Fyndhorn Druid | flame circle | 90a | picture 0.992/0.063 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gift of the Woods | cat | 92a | picture 0.996/0.043 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gift of the Woods | wolf | 92b | picture 0.995/0.044 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gorilla Berserkers | mouths closed | 93b | picture 0.997/0.209 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gorilla Berserkers | mouths open | 93a | picture 0.996/0.209 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gorilla Chieftain | four gorilla art | 94b | picture 0.993/0.012 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gorilla Chieftain | two gorilla art | 94a | picture 0.991/0.009 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Gorilla Shaman | holding child | 72b | picture 0.995/-0.239 gametheory,gamezilla,hairyt |
| allVariants | Gorilla Shaman | skulls in background | 72a | picture 0.992/-0.250 gametheory,gamezilla |
| allVariants | Gorilla War Cry | red rattle drum | 73a | picture 0.994/0.048 gametheory,gamezilla,hairyt |
| allVariants | Gorilla War Cry | sickle blade | 73b | picture 0.996/0.047 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Guerrilla Tactics | falling | 74b | picture 0.992/-0.079 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Insidious Bookworms | multiple worms | 51a | picture 0.994/0.415 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Insidious Bookworms | single worm | 51b | picture 0.994/0.410 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Kjeldoran Escort | mountain background | 7b | picture 0.995/0.043 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Kjeldoran Escort | wall background | 7a | picture 0.997/0.043 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Lat-Nam's Legacy | reading scroll | 30a | picture 0.994/0.117 gametheory,gamezilla,hairyt |
| allVariants | Lim-Dûl's High Guard | holding flag | 55a | picture 0.996/0.149 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Lim-Dûl's High Guard | holding sword | 55b | picture 0.994/0.156 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Martyrdom | dead man | 10b | picture 0.993/0.025 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Martyrdom | sword drawn | 10a | picture 0.992/0.020 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Noble Steeds | grazing | 11a | picture 0.994/0.035 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Noble Steeds | leg raised | 11b | picture 0.995/0.036 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phantasmal Fiend | dark green background | 57a | picture 0.994/-0.307 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phantasmal Fiend | standing | 57b | picture 0.994/-0.303 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phyrexian Boon | person on the left | 58a | picture 0.994/-0.017 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phyrexian Boon | person on the right | 58b | picture 0.988/-0.020 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phyrexian War Beast | signature on left | 127b | picture 0.995/-0.002 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Phyrexian War Beast | signature on right | 127a | picture 0.996/-0.000 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Reinforcements | no archer | 12b | picture 0.990/0.043 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Reinforcements | with archer | 12a | picture 0.991/0.044 fusiongaming,gamezilla,hairyt |
| allVariants | Soldevi Adnate | white eyes | 60a | picture 0.997/-0.046 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Heretic | hands raised | 33b | picture 0.996/0.021 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Heretic | pointing | 33a | picture 0.998/0.021 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Sage | sitting | 34b | picture 0.993/0.178 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Sage | standing | 34a | picture 0.994/0.175 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Sentry | hands raised | 132b | picture 0.994/-0.214 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Sentry | tower background | 132a | picture 0.997/-0.206 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Steam Beast | mountain background | 133a | picture 0.997/0.258 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Soldevi Steam Beast | purple light background | 133b | picture 0.995/0.267 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Stench of Decay | covering mouth | 61b | picture 0.991/-0.026 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Storm Crow | looking ahead | 36a | picture 0.999/0.213 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Storm Crow | looking back | 36b | picture 0.998/0.213 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Swamp Mosquito | facing side | 63a | picture 0.990/-0.047 fusiongaming,gamezilla,hairyt |
| allVariants | Taste of Paradise | red attire | 100b | picture 0.993/-0.082 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Undergrowth | fox art | 102b | picture 0.998/0.134 gametheory,gamezilla,hairyt |
| allVariants | Undergrowth | wiping brow | 102a | picture 0.996/0.137 gametheory,gamezilla,hairyt |
| allVariants | Veteran's Voice | double doors | 84b | picture 0.993/0.128 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Veteran's Voice | window background | 84a | picture 0.990/0.132 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Viscerid Armor | humans attacking | 41b | picture 0.994/0.148 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Viscerid Armor | standing in water | 41a | picture 0.994/0.148 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Whip Vine | holding bird | 103b | picture 0.994/-0.182 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Whip Vine | no birds | 103a | picture 0.994/-0.179 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Wild Aesthir | lightning background | 21a | picture 0.994/0.133 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Wild Aesthir | mountain background | 21b | picture 0.993/0.132 fusiongaming,gametheory,gamezilla,hairyt |
| allVariants | Yavimaya Ancients | horse art | 104b | picture 0.993/-0.187 fusiongaming,gametheory,gamezilla,hairyt |
| athVariants | Mountain | douglas shuler | 82 | picture 0.992/0.066 fusiongaming,hairyt |
| athVariants | Mountain | john avon | 83 | picture 0.999/0.060 hairyt |
| athVariants | Plains | douglas shuler | 79 | picture 0.995/0.214 fusiongaming,hairyt |
| athVariants | Plains | tom wanerstrand | 78 | picture 0.997/0.211 fusiongaming,hairyt |
| atqVariants | Strip Mine | level horizon | 82d | picture 0.992/0.519 fusiongaming |
| atqVariants | Urza's Mine | orange background | 83c | picture 0.993/0.004 fusiongaming |
| atqVariants | Urza's Mine | sky background | 83d | picture 0.998/0.024 fusiongaming |
| atqVariants | Urza's Power Plant | boiling rock | 84d | picture 0.994/-0.002 fusiongaming |
| atqVariants | Urza's Power Plant | heated sphere | 84a | picture 0.995/0.112 fusiongaming |
| atqVariants | Urza's Power Plant | insect | 84c | picture 0.995/-0.013 fusiongaming |
| atqVariants | Urza's Tower | autumn leaves | 85a | picture 0.995/0.241 fusiongaming |
| chrVariants | Urza's Mine | mine cart entering mouth | 114a | picture 0.993/0.005 fusiongaming |
| chrVariants | Urza's Mine | sky background | 114d | picture 0.998/-0.027 fusiongaming |
| chrVariants | Urza's Power Plant | heated sphere | 115d | picture 0.995/0.058 fusiongaming |
| chrVariants | Urza's Power Plant | insect | 115c | picture 0.996/-0.000 fusiongaming |
| chrVariants | Urza's Tower | sunset | 116d | picture 0.999/0.537 fusiongaming |
| oldLandVariants | Forest | eyes in tree | 302 | picture 0.995/0.005 gametheory |
| oldLandVariants | Forest | two stones | 300 | picture 0.996/0.110 gametheory |
| oldLandVariants | Island | blue sky | 292 | picture 0.998/0.418 gametheory |
| oldLandVariants | Island | sunset / signature on left | 293 | picture 0.998/0.478 gametheory |
| oldLandVariants | Island | sunset / signature on right | 291 | picture 0.998/0.478 gametheory |
| oldLandVariants | Mountain | snow top / highest point on left | 297 | picture 0.992/0.336 gametheory |
| oldLandVariants | Mountain | snow top / highest point on right | 298 | picture 0.997/0.327 fusiongaming,gametheory |
| oldLandVariants | Plains | no trees / signature on right | 288 | picture 0.999/0.832 gametheory |
| oldLandVariants | Plains | signature on left | 290 | picture 0.998/0.734 fusiongaming,gametheory |
| oldLandVariants | Plains | trees on plain / signature on right | 289 | picture 0.999/0.836 gametheory |
| oldLandVariants | Swamp | branches on left and right of frame | 296 | picture 0.995/0.298 gametheory |
| oldLandVariants | Swamp | orange sky | 295 | picture 0.993/0.285 gametheory |
| oldLandVariants | Swamp | white fog in trees | 294 | picture 0.996/0.294 gametheory |
| dkmVariants | Guerrilla Tactics | falling | 13b | picture 0.991/-0.091 fusiongaming |
| dkmVariants | Guerrilla Tactics | tripwire | 13a | picture 0.994/-0.087 fusiongaming |
| dkmVariants | Lim-Dûl's High Guard | holding flag | 6b | picture 0.996/0.226 fusiongaming |
| dkmVariants | Lim-Dûl's High Guard | holding sword | 6a | picture 0.994/0.230 fusiongaming |
| dkmVariants | Phantasmal Fiend | standing | 8a | picture 0.994/-0.300 fusiongaming |
| dkmVariants | Phyrexian War Beast | signature on left | 37a | picture 0.994/0.015 fusiongaming |
| dkmVariants | Phyrexian War Beast | signature on right | 37b | picture 0.995/0.016 fusiongaming |
| dkmVariants | Yavimaya Ancients | druid art | 31a | picture 0.993/-0.193 fusiongaming |
| femVariants | Brassclaw Orcs | glove | 49c | picture 0.899/0.080 capefeargames |
| femVariants | Brassclaw Orcs | rob alexander - orcish veteran flavor text | 49c | picture 0.997/0.120 fusiongaming |
| femVariants | Brassclaw Orcs | rob alexander - sarpadian empires flavor text | 49a | picture 0.998/0.119 fusiongaming |
| femVariants | Elven Fortress | tom wanerstrand | 65d | picture 0.988/-0.094 gametheory,gamezilla,hairyt |
| femVariants | Goblin War Drums | richard kane ferguson | 58b | picture 0.995/0.317 gamezilla |
| femVariants | Order of Leitbur | horse facing left | 16b | picture 0.992/0.085 fusiongaming |
| femVariants | Order of Leitbur | horse facing right | 16a | picture 0.991/0.164 fusiongaming |
| femVariants | Tidal Flats | no sun | 27a | picture 0.995/0.399 fusiongaming |
| ed5Variants | Forest | dark | 447 | picture 0.852/0.717 alternateuniverses |
| ed5Variants | Forest | fall colors | 448 | picture 0.880/0.678 alternateuniverses |
| ed5Variants | Forest | whitish | 449 | picture 0.878/0.729 alternateuniverses |
| ed4Variants | Forest | eyes | 378 | picture 0.635/-0.056 alternateuniverses |
| ed4Variants | Forest | eyes in tree | 378 | picture 0.994/-0.062 fusiongaming |
| ed4Variants | Forest | flower path | 377 | picture 0.994/0.049 fusiongaming,hairyt |
| ed4Variants | Forest | path | 377 | picture 0.800/0.025 alternateuniverses |
| ed4Variants | Forest | two rocks | 376 | picture 0.800/0.065 alternateuniverses |
| ed4Variants | Forest | two stones | 376 | picture 0.997/0.048 fusiongaming |
| ed4Variants | Island | sunset / signature on right | 367 | picture 0.998/0.586 fusiongaming,hairyt |
| ed4Variants | Mountain | no snow | 375 | picture 0.993/0.119 hairyt |
| ed4Variants | Plains | no trees / signature on right | 364 | picture 0.999/0.844 fusiongaming |
| ed4Variants | Plains | signature on left | 366 | picture 0.998/0.713 fusiongaming,hairyt |
| ed4Variants | Plains | trees on plain / signature on right | 365 | picture 0.999/0.846 fusiongaming |
| hmlVariants | Abbey Matron | necklace | 2a | picture 0.751/0.217 theendgames |
| hmlVariants | Abbey Matron | no necklace | 2b | picture 0.800/0.317 theendgames |
| hmlVariants | Anaba Bodyguard | halina flavor text | 66b | picture 0.996/0.270 gametheory,gamezilla,hairyt |
| hmlVariants | Folk of An-Havva | reyhan flavor text | 87b | picture 0.996/0.059 gametheory,gamezilla,hairyt |
| hmlVariants | Giant Albatross | empty ocean | 27b | picture 0.998/0.049 fusiongaming,gametheory,gamezilla,hairyt |
| hmlVariants | Giant Albatross | red flag | 27a | picture 0.995/0.051 fusiongaming,gametheory,gamezilla,hairyt |
| hmlVariants | Sengir Bats | version 2 | 57b | tcgplayer 18286 Sengir Bats [Version 2] |
| hmlVariants | Trade Caravan | moon in the sky | 19b | picture 0.992/0.223 fusiongaming,gametheory,gamezilla |
| hmlVariants | Trade Caravan | no moon in the sky | 19a | picture 0.994/0.219 fusiongaming,gametheory,gamezilla,hairyt |
| iceVariants | Forest | barren trees | 380 | picture 0.877/0.372 alternateuniverses |
| iceVariants | Forest | orange earth between two trees | 382 | picture 0.996/0.364 fusiongaming |
| iceVariants | Forest | pink sky | 381 | picture 0.996/0.255 fusiongaming,gametheory |
| iceVariants | Forest | sun visible | 380 | picture 0.997/0.364 fusiongaming,gametheory,hairyt |
| iceVariants | Forest | two trees | 382 | picture 0.892/0.334 alternateuniverses |
| iceVariants | Island | bird in top left / signature on left | 369 | picture 0.996/0.417 fusiongaming,gamezilla,hairyt |
| iceVariants | Island | no birds / signature on left | 368 | picture 0.995/0.418 fusiongaming,hairyt |
| iceVariants | Island | signature on right | 370 | picture 0.997/0.379 fusiongaming |
| iceVariants | Mountain | no trees / signature on right | 378 | picture 0.996/-0.019 fusiongaming,hairyt |
| iceVariants | Mountain | signature on left | 377 | picture 0.987/0.037 fusiongaming,hairyt |
| iceVariants | Mountain | trees visible / signature on right | 376 | picture 0.993/0.037 fusiongaming |
| iceVariants | Plains | eyes bottom left | 364 | picture 0.998/0.473 fusiongaming,gametheory |
| iceVariants | Plains | two flying birds | 366 | picture 0.998/0.473 fusiongaming,gametheory |
| iceVariants | Swamp | mossy trees | 373 | picture 0.995/0.042 fusiongaming |
| iceVariants | Swamp | stump | 375 | picture 0.995/0.051 fusiongaming |
| iceVariants | Swamp | tall grass / no moss on trees | 374 | picture 0.995/0.053 fusiongaming |
| mirVariants | Forest | closed flowers down right | 347 | picture 0.517/0.188 alternateuniverses |
| mirVariants | Forest | flowers down center | 350 | picture 0.429/0.152 alternateuniverses |
| mirVariants | Forest | flowers not opened bottom right | 347 | picture 0.991/0.199 fusiongaming,gametheory,gamezilla |
| mirVariants | Forest | open flowers bottom center | 350 | picture 0.990/0.196 gametheory,gamezilla |
| mirVariants | Forest | open flowers bottom right | 349 | picture 0.990/0.110 fusiongaming,hairyt |
| mirVariants | Forest | open flowers down right | 349 | picture 0.402/0.105 alternateuniverses |
| mirVariants | Island | no tree / blue sky / peak on left | 336 | picture 0.997/0.475 fusiongaming |
| mirVariants | Island | no tree / blue sky / peak on right | 337 | picture 0.997/0.476 fusiongaming,gametheory,gamezilla |
| mirVariants | Mountain | green signature | 343 | picture 0.999/0.815 fusiongaming,gamezilla |
| mirVariants | Mountain | red signature | 346 | picture 0.999/0.826 astralgames,fusiongaming,gamezilla,hairyt |
| mirVariants | Mountain | yellow signature | 344 | picture 0.999/0.830 fusiongaming,hairyt |
| mirVariants | Plains | no oxen / signature on right | 334 | picture 0.999/0.481 fusiongaming,gametheory,gamezilla |
| mirVariants | Plains | no zebras / signature on left | 331 | picture 0.994/0.531 fusiongaming,gametheory,gamezilla |
| mirVariants | Plains | oxen / signature on right | 332 | picture 0.995/0.529 fusiongaming,gametheory,gamezilla |
| mirVariants | Plains | zebras / signature on left | 333 | picture 0.998/0.484 fusiongaming,gamezilla,hairyt |
| mirVariants | Swamp | moon | 340 | picture 0.998/0.495 fusiongaming,gamezilla,hairyt |
| mirVariants | Swamp | two sets of eyes bottom right | 341 | picture 0.996/0.333 fusiongaming,hairyt |
| porVariants | Forest | big tree front left | 213 | picture 0.717/0.316 alternateuniverses |
| porVariants | Forest | big tree in middle | 212 | picture 0.536/-0.100 alternateuniverses |
| porVariants | Forest | brown signature | 213 | picture 0.994/0.305 gametheory |
| porVariants | Forest | green signature with white bark trees | 215 | picture 0.991/0.185 fusiongaming,gametheory |
| porVariants | Forest | lots of whitish trees | 215 | picture 0.456/0.226 alternateuniverses |
| porVariants | Forest | thickest tree in center | 212 | picture 0.990/-0.169 fusiongaming,gametheory,hairyt |
| porVariants | Forest | three dark trees at front with lush ground | 214 | picture 0.996/0.299 fusiongaming,gametheory |
| porVariants | Island | arches | 203 | picture 0.998/0.755 gametheory |
| porVariants | Island | circular bay in center / no waterfall | 201 | picture 0.998/0.816 fusiongaming,gametheory |
| porVariants | Plains | no flowers / closest tree on left | 198 | picture 0.996/0.232 fusiongaming |
| porVariants | Plains | yellow flowers in grass / long dark cloud in center | 197 | picture 0.996/0.095 fusiongaming |
| porVariants | Plains | yellow flowers in grass / no clouds at top center | 196 | picture 0.995/0.234 fusiongaming,hairyt |
| porVariants | Swamp | blue morning horizon | 205 | picture 0.996/0.025 gametheory |
| porVariants | Swamp | pink sky | 204 | picture 0.997/0.091 fusiongaming |
| porVariants | Swamp | white trees | 206 | picture 0.995/0.001 gametheory |
| po2Variants | Forest | signature on left | 165 | picture 0.992/0.127 fusiongaming,gametheory |
| po2Variants | Forest | straight trees / river | 164 | picture 0.551/0.171 alternateuniverses |
| po2Variants | Forest | treehouse on right / black signature | 164 | picture 0.990/0.203 fusiongaming,hairyt |
| po2Variants | Forest | treehouse on right / green signature | 163 | picture 0.992/0.197 gametheory |
| po2Variants | Mountain | signature on left / cave on left | 161 | picture 0.995/0.365 gametheory |
| po2Variants | Mountain | signature on left / cave on right | 162 | picture 0.995/0.231 gametheory |
| po2Variants | Plains | birds flying | 153 | picture 0.997/0.079 gametheory |
| po2Variants | Plains | castle on left | 152 | picture 0.997/0.393 gametheory |
| po2Variants | Plains | small houses in center | 151 | picture 0.998/0.389 gametheory |
| ed3Variants | Forest | eyes | 306 | picture 0.948/-0.048 alternateuniverses |
| ed3Variants | Forest | eyes in tree | 306 | picture 0.995/-0.066 fusiongaming |
| ed3Variants | Forest | flower path | 305 | picture 0.994/0.078 fusiongaming,hairyt |
| ed3Variants | Forest | path | 305 | picture 0.955/0.035 alternateuniverses |
| ed3Variants | Forest | rocks | 304 | picture 0.955/0.074 lesecretdeskorrigans |
| ed3Variants | Forest | two rocks | 304 | picture 0.955/0.074 alternateuniverses |
| ed3Variants | Forest | two stones | 304 | picture 0.997/0.077 fusiongaming,hairyt |
| ed3Variants | Island | blue sky | 296 | picture 0.998/0.483 hairyt |
| ed3Variants | Island | sunset / signature on left | 297 | picture 0.999/0.611 hairyt |
| ed3Variants | Island | sunset / signature on right | 295 | picture 0.998/0.614 fusiongaming,hairyt |
| ed3Variants | Mountain | no snow | 303 | picture 0.994/0.183 fusiongaming,hairyt |
| ed3Variants | Mountain | snow top / highest point on left | 301 | picture 0.993/0.399 hairyt |
| ed3Variants | Mountain | snow top / highest point on right | 302 | picture 0.997/0.384 fusiongaming |
| ed3Variants | Plains | no trees / signature on right | 292 | picture 0.999/0.836 fusiongaming,hairyt |
| ed3Variants | Plains | signature on left | 294 | picture 0.998/0.740 fusiongaming |
| ed3Variants | Plains | trees on plain / signature on right | 293 | picture 0.999/0.838 fusiongaming |
| tmpVariants | Forest | black signature | 350 | picture 0.997/0.333 fusiongaming,gametheory,hairyt |
| tmpVariants | Forest | large roots | 348 | picture 0.996/0.337 fusiongaming,hairyt |
| tmpVariants | Forest | looking from below | 347 | picture 0.996/0.191 fusiongaming,gametheory,hairyt |
| tmpVariants | Forest | looking up | 347 | picture 0.679/0.207 alternateuniverses |
| tmpVariants | Forest | lots of branches | 350 | picture 0.800/0.361 alternateuniverses |
| tmpVariants | Forest | one branch | 349 | picture 0.718/0.315 alternateuniverses |
| tmpVariants | Forest | roots | 348 | picture 0.818/0.311 alternateuniverses |
| tmpVariants | Forest | sky visible top right | 349 | picture 0.994/0.343 fusiongaming,gametheory,hairyt |
| tmpVariants | Island | purple sky and water | 337 | picture 0.998/0.207 fusiongaming,hairyt |
| tmpVariants | Island | signature on left | 336 | picture 0.998/0.261 hairyt |
| tmpVariants | Island | signature on right / blue sky | 338 | picture 0.994/0.134 fusiongaming,hairyt |
| tmpVariants | Island | signature on right / no sky | 335 | picture 0.995/0.267 hairyt |
| tmpVariants | Mountain | all peaks pointing left | 346 | picture 0.997/0.557 fusiongaming,hairyt |
| tmpVariants | Mountain | all peaks pointing right | 344 | picture 0.997/0.560 fusiongaming |
| tmpVariants | Mountain | arch | 345 | picture 0.996/0.563 fusiongaming,hairyt |
| tmpVariants | Mountain | no arch / peaks pointing left and right | 343 | picture 0.998/0.555 fusiongaming,hairyt |
| tmpVariants | Plains | black signature on white background | 331 | picture 0.997/0.210 fusiongaming,hairyt |
| tmpVariants | Plains | signature on center left | 333 | picture 0.998/0.155 fusiongaming |
| tmpVariants | Plains | single tree / circular sky swirls | 332 | picture 0.996/-0.087 fusiongaming,hairyt |
| tmpVariants | Plains | white signature | 334 | picture 0.996/0.212 fusiongaming |
| tmpVariants | Swamp | large jutting stone | 341 | picture 0.998/0.463 fusiongaming |
| tmpVariants | Swamp | lilypads bottom left | 342 | picture 0.999/0.610 fusiongaming |
| plstVariants | Imperious Perfect | champs | PCMP-9 | picture 0.992/0.049 fusiongaming |
| hmlVariants | Reef Pirates | version 2 | 36a | tcgplayer 4536 Reef Pirates [Version 2] |
| hmlVariants | Abbey Matron | version 2 | 2b | tcgplayer 18266 Abbey Matron [Version 2] |
| hmlVariants | Aliban's Tower | version 2 | 61b | tcgplayer 18267 Aliban's Tower [Version 2] |
| hmlVariants | Ambush Party | version 2 | 63b | tcgplayer 18268 Ambush Party [Version 2] |
| hmlVariants | Anaba Bodyguard | version 2 | 66b | tcgplayer 18269 Anaba Bodyguard [Version 2] |
| hmlVariants | Anaba Shaman | version 2 | 67b | tcgplayer 18270 Anaba Shaman [Version 2] |
| hmlVariants | Aysen Bureaucrats | version 2 | 3b | tcgplayer 18271 Aysen Bureaucrats [Version 2] |
| hmlVariants | Carapace | version 2 | 84b | tcgplayer 18272 Carapace [Version 2] |
| hmlVariants | Cemetery Gate | version 2 | 44b | tcgplayer 18273 Cemetery Gate [Version 2] |
| hmlVariants | Dark Maze | version 2 | 25b | tcgplayer 18274 Dark Maze [Version 2] |
| hmlVariants | Dry Spell | version 2 | 46b | tcgplayer 18275 Dry Spell [Version 2] |
| hmlVariants | Dwarven Trader | version 2 | 72b | tcgplayer 18276 Dwarven Trader [Version 2] |
| hmlVariants | Feast of the Unicorn | version 2 | 47b | tcgplayer 18277 Feast of the Unicorn [Version 2] |
| hmlVariants | Folk of An-Havva | version 2 | 87b | tcgplayer 18278 Folk of An-Havva [Version 2] |
| hmlVariants | Giant Albatross | version 2 | 27b | tcgplayer 18279 Giant Albatross [Version 2] |
| hmlVariants | Hungry Mist | version 2 | 88b | tcgplayer 18280 Hungry Mist [Version 2] |
| hmlVariants | Labyrinth Minotaur | version 2 | 30b | tcgplayer 18281 Labyrinth Minotaur [Version 2] |
| hmlVariants | Memory Lapse | version 2 | 32b | tcgplayer 18282 Memory Lapse [Version 2] |
| hmlVariants | Mesa Falcon | version 2 | 10b | tcgplayer 18283 Mesa Falcon [Version 2] |
| hmlVariants | Samite Alchemist | version 2 | 13b | tcgplayer 18285 Samite Alchemist [Version 2] |
| hmlVariants | Shrink | version 2 | 97b | tcgplayer 18287 Shrink [Version 2] |
| hmlVariants | Torture | version 2 | 59b | tcgplayer 18288 Torture [Version 2] |
| hmlVariants | Trade Caravan | version 2 | 19b | tcgplayer 18289 Trade Caravan [Version 2] |
| hmlVariants | Willow Faerie | version 2 | 99b | tcgplayer 18290 Willow Faerie [Version 2] |

## Left for the shops' own scrapers

- 44 listings carrying an added wording are still refused by shopify's own
  "several printings fit" guard (Homelands 18, Alliances 13, Deckmasters 8,
  Fallen Empires 5).
- A title shaped "Cemetery Gate [Version 2] [Homelands]" is read with the
  edition "Version 2] [Homelands" at one shopify shop, so the Homelands
  "version 2" rows do nothing there until the title is parsed.
- "Imperious Perfect (CHAMPS) [LIST - C9]" reaches PCMP-9 in the matcher and
  is refused by shopify's number check.
