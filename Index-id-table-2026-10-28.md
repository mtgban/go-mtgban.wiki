# Index id table: 76 products gained, 2026-10-28

_Evidence for [mtgban/go-mtgban#1326](https://github.com/mtgban/go-mtgban/pull/1326), measured in the 2026-10-28 sweep._


Magic `tcg_index` catalog replay on origin/master 66779a0a5 against the 2026-10-28 catalog and datastore: 167014 keys, 148214 -> 148290 of 148432 card keys landed (99.853% -> 99.904%). Per-key join: gained 76, lost 0, moved 0. The 76 gained ids equal the `missingProductIDs` table exactly. Each row was graded against catalog name, number, group, modifiedOn and skus and against the datastore: all targets are English nonfoil PLST or UNK printings with no `tcgplayerProductId`, none carried by any card, each unique for its uuid.

Rows left out: LMAR 5-8 (about a week old), Dragon Whelp 685517 (catalog number 120 vs PLST DMR-116), new LIST rows 725892+, id swaps 694988/692502, SCH, GAME, PRE, MSC 05xx, PW26, PPFRA.

| product id | catalog name | group | catalog number | lands on (name, set, number) | uuid |
|---|---|---|---|---|---|
| 485158 | Bringer of Green Zenith's | UNK |  | Bringer of Green Zenith's Twilight, UNK, RG02a | 0b81dfc8-5419-558b-a1d8-56001183c3b6 |
| 616942 | Second City | UNK |  | Second City, PF25, 4 | 4b94ed4a-20c1-5e72-ba73-10fb1dd54fc1 |
| 631720 | Chic (Split Card) | UNK |  | Chic // Ago, UNK, CU12 | 35739b26-c466-5548-b535-edd72a0c4cbc |
| 637821 | Arcane Teachings (Misprint) | LIST | 78/143 | Arcane Teachings, PLST, JUD-78† | ab8ec5f3-dd3c-5745-89c1-ac4a4a068ea5 |
| 638130 | Aerial Responder (KLD) | LIST | 002/264 | Aerial Responder, PLST, KLD-2 | 67762238-1162-5f97-91b4-518003ab329f |
| 713783 | Yeah Nah (split card) | UNK |  | Yeah Nah // Nah Yeah, UNK, RU03e | ac4c2971-b302-57d6-8c83-09e5edde2626 |
| 721368 | Approach of the Second Sun (Q06) | LIST | 1 | Approach of the Second Sun, PLST, Q06-1 | ad2e1d3b-0add-501d-a214-0dc4945b3f7c |
| 721370 | Marvo, Deep Operative | LIST | 7 | Marvo, Deep Operative, PLST, MKC-7 | 0feb6411-d6f6-5254-8bde-c98a7445a4eb |
| 721371 | Claim Jumper | LIST | 8 | Claim Jumper, PLST, OTJ-8 | 2161f1d6-72b8-5e08-a00c-9aa5becb5bfd |
| 721372 | Leadership Vacuum | LIST | 9 | Leadership Vacuum, PLST, C19-9 | b4fe732c-d483-5ad8-a1e5-409877b772d2 |
| 721374 | Swift Reconfiguration | LIST | 10 | Swift Reconfiguration, PLST, NEC-10 | 23a06d59-8b03-5a25-8ecb-a32a9469ad3f |
| 721385 | Vesuvan Drifter | LIST | 10 | Vesuvan Drifter, PLST, MAT-10 | 7e99246c-2ee6-5400-8d1c-8da08f5fc75f |
| 721386 | Aerial Extortionist | LIST | 11 | Aerial Extortionist, PLST, NCC-11 | 754f90a6-4476-51ba-8c9d-62bf61817bca |
| 721387 | Inniaz, the Gale Force | LIST | 12 | Inniaz, the Gale Force, PLST, JMP-12 | e5a96c36-c45b-53ae-b536-68c50eff14df |
| 721389 | Smuggler's Share | LIST | 21 | Smuggler's Share, PLST, NCC-21 | 837fc0e4-def4-59d1-8571-d16551e5bbf8 |
| 721390 | Planeswalker's Mischief | LIST | 29 | Planeswalker's Mischief, PLST, PLS-29 | 936c9cc4-4489-5139-94f2-b3aebafbcb77 |
| 721392 | Jeskai Infiltrator | LIST | 36 | Jeskai Infiltrator, PLST, FRF-36 | 597e1da9-886d-52d1-bb71-7080b17dd57d |
| 721393 | Fractured Identity | LIST | 37 | Fractured Identity, PLST, C17-37 | 7acba392-82bc-533e-b4eb-c86c7e636778 |
| 721394 | Exchange of Words | LIST | 45 | Exchange of Words, PLST, UNF-45 | 1f007c4f-1152-54b2-938e-a4f129295abc |
| 721395 | Aeon Engine | LIST | 52 | Aeon Engine, PLST, C19-52 | 52132750-00b4-5e6d-9c82-529078698e3e |
| 721397 | Master of Predicaments | LIST | 67 | Master of Predicaments, PLST, M15-67 | f8ac3874-98da-57af-a8cd-db627f28c2cc |
| 721398 | Psychic Battle | LIST | 68 | Psychic Battle, PLST, INV-68 | 189baf71-4725-5f26-bff1-c2eb3480484f |
| 721399 | Imprisoned in the Moon | LIST | 69 | Imprisoned in the Moon, PLST, INR-69 | b5f66d06-cef2-525b-b3d7-51b03acb1333 |
| 721401 | Ponder (DSC) | LIST | 73 | Ponder, PLST, DSC-73 | ba18c632-d0d1-5ee1-8538-bea8f485a0f6 |
| 721403 | Extinction Event | LIST | 88 | Extinction Event, PLST, IKO-88 | 36a5faf8-2556-5713-8be5-c17484103dd0 |
| 721404 | Dazzling Sphinx | LIST | 93 | Dazzling Sphinx, PLST, OTC-93 | e669979f-7741-5ac5-a22c-7c727998f49a |
| 721405 | Rapid Hybridization (CLU) | LIST | 93 | Rapid Hybridization, PLST, CLU-93 | 9abb1048-c69d-5a15-93a7-bcca7347b1ce |
| 721406 | Brainstorm (MKC) | LIST | 96 | Brainstorm, PLST, MKC-96 | e15678b9-5cd4-5fc2-974e-8f45db26f6a1 |
| 721407 | Nadir Kraken | LIST | 112 | Nadir Kraken, PLST, MKC-112 | 8b1d8b3f-521d-5263-b783-b3f7f358072f |
| 721408 | Arcane Signet (BLC) | LIST | 127 | Arcane Signet, PLST, BLC-127 | af42f1c6-5648-5c83-a3b6-84a5f60f13e4 |
| 721409 | Doom Whisperer | LIST | 128 | Doom Whisperer, PLST, MKC-128 | 4e5cd30a-636a-5c63-ac0c-8262edfd45d2 |
| 721415 | Command Tower (BLC) | LIST | 130 | Command Tower, PLST, BLC-130 | 63b03fab-b421-50d3-a095-12e71e3064af |
| 721416 | Exotic Orchard | LIST | 131 | Exotic Orchard, PLST, BLC-131 | 2f4545f8-45eb-5955-bc14-656d884e36c7 |
| 721417 | Toxrill, the Corrosive | LIST | 132 | Toxrill, the Corrosive, PLST, VOW-132 | f492c90c-8f1d-5033-963a-b63179a10b5d |
| 721418 | Loran of the Third Path | LIST | 143 | Loran of the Third Path, PLST, BLC-143 | f9ef2af6-2368-519b-b205-31dcc2471362 |
| 721420 | Profane Transfusion | LIST | 145 | Profane Transfusion, PLST, CMR-145 | 5ef7d9fb-2aae-53f0-a3ab-a80f886d00ed |
| 721421 | Promise of Loyalty | LIST | 148 | Promise of Loyalty, PLST, BLC-148 | 658a123e-0321-54db-bd2a-9bf2c3ce346b |
| 721422 | Skyclave Apparition | LIST | 154 | Skyclave Apparition, PLST, BLC-154 | b29607f7-1842-5384-ba8b-3bb88e0feddf |
| 721423 | Time Stop | LIST | 166 | Time Stop, PLST, FDN-166 | 8641c228-b43e-549f-a5cd-61b1fbf6b6a6 |
| 721424 | Enigma Sphinx | LIST | 178 | Enigma Sphinx, PLST, C18-178 | 2a63637e-30ba-5f12-894a-eee1c59f2229 |
| 721425 | Space Beleren | LIST | 178 | Space Beleren, PLST, UNF-178 | c9fb0a7d-70a1-5fc8-8008-d46f92c5d77c |
| 721426 | Ethersworn Sphinx | LIST | 195 | Ethersworn Sphinx, PLST, MH2-195 | 49b16a55-2fef-511d-9ca2-934713b7c813 |
| 721427 | Breena, the Demagogue | LIST | 217 | Breena, the Demagogue, PLST, OTC-217 | 2ef2219b-f70f-554b-aa50-e6c9c3a3f9c9 |
| 721428 | Contaminated Landscape | LIST | 218 | Contaminated Landscape, PLST, MH3-218 | de6f56cd-7451-5d61-b171-b270c224c387 |
| 721429 | Chaos Wand | LIST | 228 | Chaos Wand, PLST, M19-228 | c905980d-3531-57fa-8927-20ccdc947daf |
| 721430 | Adarkar Wastes (DMU) | LIST | 243 | Adarkar Wastes, PLST, DMU-243 | df026d7b-379a-558c-a1b8-d39ef37a8ace |
| 721431 | Thief of Sanity | LIST | 243 | Thief of Sanity, PLST, OTC-243 | 18e08eb6-8aa7-5400-b598-8e960d1731e6 |
| 721432 | Caves of Koilos | LIST | 244 | Caves of Koilos, PLST, DMU-244 | ded393d6-ce2d-56e0-ba53-361dafcc7e8b |
| 721433 | Commander's Sphere (DSC) | LIST | 244 | Commander's Sphere, PLST, DSC-244 | 2405b709-b470-5553-83fb-fcc8c4483bdb |
| 721434 | Silent Clearing | LIST | 246 | Silent Clearing, PLST, MH1-246 | 0c91c77c-1751-5d30-b7a0-9c3a93b60f40 |
| 721435 | Fabled Passage (BLB) | LIST | 252 | Fabled Passage, PLST, BLB-252 | fbf01fee-3eed-5189-8886-d81fc53b268e |
| 721436 | Arcane Sanctum (DSC) | LIST | 259 | Arcane Sanctum, PLST, DSC-259 | 7b714e38-185f-5717-b0fc-914895418d76 |
| 721450 | Underground River | LIST | 267 | Underground River, PLST, BRO-267 | 19ac52e9-2003-5c33-9be3-329cac241a40 |
| 721451 | Venser's Journal | LIST | 273 | Venser's Journal, PLST, C21-273 | d6072363-012b-546e-bcf0-4e7a4d5b6e2d |
| 721452 | Command Beacon (OTC) | LIST | 279 | Command Beacon, PLST, OTC-279 | 52e12993-194a-56e9-87ca-95bfb4086874 |
| 721453 | Prairie Stream | LIST | 281 | Prairie Stream, PLST, MKC-281 | 906af1de-95b2-5cc6-ada7-aaf9a23a8d0c |
| 721454 | Coalition Relic (M3C) | LIST | 286 | Coalition Relic, PLST, M3C-286 | 5c742312-e49a-535a-854a-d75460d758e0 |
| 721455 | Myriad Landscape (DSC) | LIST | 289 | Myriad Landscape, PLST, DSC-289 | a1727b83-a910-5f10-ba9d-204219cffbf7 |
| 721456 | Drowned Catacomb | LIST | 290 | Drowned Catacomb, PLST, OTC-290 | 9e98ff2f-7d61-5484-accd-d2ed1961e879 |
| 721457 | Reliquary Tower (DSC) | LIST | 295 | Reliquary Tower, PLST, DSC-295 | 0158c3f8-167c-5841-b7d7-deacf2113109 |
| 721458 | Mirage Mirror | LIST | 300 | Mirage Mirror, PLST, M3C-300 | bfc2fcc3-7ff2-55c0-abd0-58a10c220f45 |
| 721459 | Isolated Chapel | LIST | 301 | Isolated Chapel, PLST, OTC-301 | 99cf9dda-6a88-5882-9d92-d0ce18c99da5 |
| 721460 | Glacial Fortress | LIST | 307 | Glacial Fortress, PLST, BLC-307 | ccd3bea1-22e9-5647-9b60-969ce42decd5 |
| 721461 | Temple of Deceit | LIST | 307 | Temple of Deceit, PLST, DSC-307 | d19b454f-b134-5a79-a7ea-1e38249d1c6b |
| 721462 | Temple of Enlightenment | LIST | 308 | Temple of Enlightenment, PLST, DSC-308 | c9a6334b-2a74-5566-bfe4-b738896306dc |
| 721463 | Temple of Silence | LIST | 312 | Temple of Silence, PLST, DSC-312 | 5ce72954-6260-53c8-9bbc-ef035261d9db |
| 721464 | Talisman of Progress | LIST | 313 | Talisman of Progress, PLST, M3C-313 | a40f571c-d613-51fb-accb-a2569ba6968e |
| 721465 | Wayfarer's Bauble (M3C) | LIST | 315 | Wayfarer's Bauble, PLST, M3C-315 | f8970a7c-264d-522c-ba9e-dd8fe05e4ea5 |
| 721466 | Path of Ancestry (BLC) | LIST | 322 | Path of Ancestry, PLST, BLC-322 | 748a5092-b06e-59b9-9a03-564e04282c9a |
| 721477 | Sunken Hollow | LIST | 325 | Sunken Hollow, PLST, OTC-325 | b3e393c8-308d-5069-a737-605e8c3d5503 |
| 721478 | Evolving Wilds (LCC) | LIST | 328 | Evolving Wilds, PLST, LCC-328 | 9cc9ea1e-c1fd-5bc2-8205-119eed966954 |
| 721479 | Terramorphic Expanse (BLC) | LIST | 345 | Terramorphic Expanse, PLST, BLC-345 | 515c7530-07a3-5fc3-9c37-fe1b97e965ba |
| 721480 | Mystic Gate | LIST | 359 | Mystic Gate, PLST, M3C-359 | bbf0955e-60e5-59c3-ae42-32f1858c57d6 |
| 721481 | Skyclave Relic | LIST | 380 | Skyclave Relic, PLST, MOC-380 | ed184b24-7150-5e31-ae94-8a5d46c0ee05 |
| 721482 | Yavimaya, Cradle of Growth | LIST | 409 | Yavimaya, Cradle of Growth, PLST, M3C-409 | c3dea965-e5b5-5d37-ba5f-4ff33b0b7ba2 |
| 721483 | Aboleth Spawn | LIST | 662 | Aboleth Spawn, PLST, CLB-662 | 9a649be3-f1e3-5da5-9d7c-bd08520116b1 |
