# Cool Stuff Inc Pokemon shelf fixes: per-listing moves

_Evidence for [mtgban/go-mtgban#1206](https://github.com/mtgban/go-mtgban/pull/1206), measured in the 2026-10-09 sweep._


Production replay of the 2026-10-09 CSI Pokemon tape on origin/master and on the branch tip, same datastore. Retail 22,689 -> 22,693 landed of 22,697; buylist 19,975 -> 19,985 of 20,015. 14 gained, 0 lost, 34 moved to the catalog's own printing.

| side | change | product | listing | before -> after |
|---|---|---|---|---|
| retail | moved | 201404 | Chespin - 3/39 - NON HOLO | landed (clamped to other finish) -> landed Chespin/KSS/3/nonfoil/nonfoil+foil/common//3-39_84271 |
| retail | moved | 221031 | Zoroark (Rare) - 71/114 | landed (clamped to other finish) -> landed Zoroark/PR-1840/071/nonfoil/nonfoil/promo//071-114_235686 |
| retail | moved | 221032 | Zoroark - 90/113 (Rare) | landed (clamped to other finish) -> landed Zoroark/PR-1840/090/nonfoil/nonfoil/rare//090-113_213291 |
| retail | gained | 249429 | Darkness Energy - 2017 (Reverse Foil) | skipped  -> landed (clamped to other finish) |
| retail | gained | 249430 | Fairy Energy - 2017 (Reverse Foil) | skipped  -> landed (clamped to other finish) |
| retail | gained | 249434 | Lightning Energy - 2017 (Reverse Foil) | skipped  -> landed (clamped to other finish) |
| retail | gained | 290563 | Rayquaza-GX (Shiny) - 177a/168 | refused unknown variant <Rayquaza GX ('Shiny 177a/168') [SM Celestial Storm]> -> landed (clamped to other finish) |
| retail | moved | 336649 | Wooloo (Holo Promo) - 222/264 | landed Wooloo/SWSH08/222/nonfoil/nonfoil+foil/common//222-264_253323 -> landed (clamped to other finish) |
| retail | moved | 359264 | Klara (Cosmo Holo) - 145/198 | landed Klara/SWSH06/145/nonfoil/nonfoil+foil/uncommon//145-198_241844 -> landed (clamped to other finish) |
| buylist | verdict | 150813 | Victory Cup 3rd Place - BW29 | refused ace ('BW29 Can be Autumn Spring Autumn and Spring BW29') [BW Promos]"> -> skipped  |
| buylist | verdict | 150814 | Victory Cup 2nd Place - BW30 | refused ace ('BW30 Can be Autumn Spring Autumn and Spring BW30') [BW Promos]"> -> skipped  |
| buylist | verdict | 150815 | Victory Cup 1st Place - BW31 | refused ace ('BW31 Can be Autumn Spring Autumn and Spring BW31') [BW Promos]"> -> skipped  |
| buylist | gained | 155937 | Machamp - 8/102 | refused champ ('8 Unlimited Edition (1st Edition Stamp w/ Shadow) 8/102') []"> -> landed Machamp/PR-1840/008/foil/foil/holorare//008-102_42425_1steditionholofoil |
| buylist | gained | 191214 | Ancient Mew - Movie Promo | refused known card name <"Ancient Mew - Movie Promo [WOTC Black Star Promos]"> -> landed Ancient Mew/MCAP/1/foil/foil/promo//1_108589_holofoil |
| buylist | moved | 199325 | Charizard - 1/99 - Shattered Holo | landed Charizard/AR/1/foil/foil/holorare//1-99_84191_holofoil -> landed Charizard/MCAP/001/foil/foil/promo/crackediceholo/001-099_153234_holofoil |
| buylist | moved | 201358 | Dragonite - 5/20 - Cosmos Holo | landed Dragonite/DRV/5/foil/foil/holorare//5-20_84915_holofoil -> landed Dragonite/BLE/005/foil/foil/promo//005-020_233835_holofoil |
| buylist | moved | 201362 | Salamence - 8/20 - Cosmos Holo | landed Salamence/DRV/8/foil/foil/holorare//8-20_88900_holofoil -> landed Salamence/BLE/008/foil/foil/promo/cosmosholo/008-020_227090_holofoil |
| buylist | moved | 201404 | Chespin - 3/39 - NON HOLO | landed Chespin/KSS/3/foil/nonfoil+foil/common//3-39_84271_holofoil -> landed Chespin/KSS/3/nonfoil/nonfoil+foil/common//3-39_84271 |
| buylist | gained | 244622 | Eevee - 101/149 (Holo Promo) | refused  Promo Version from GX Premium Collection* Holo Promo 101/149') [SM Ba -> landed Eevee/MCAP/101/foil/foil/promo/cosmosholo/101-149_137527_holofoil |
| buylist | gained | 249433 | Grass Energy - 2017 (Reverse Foil) | refused se Foil 2017') [Shining Legends (foil)]"> {Grass Energy/BLW/105/foil ; -> landed Grass Energy/PR-1840//foil/foil/common/wavefoil/662712_reverseholofoil |
| buylist | gained | 249435 | Metal Energy - 2017 (Reverse Foil) | refused se Foil 2017') [Shining Legends (foil)]"> {Metal Energy/AQ/143/foil ;  -> landed Metal Energy/PR-1840//foil/foil/common/wavefoil/662713_reverseholofoil |
| buylist | moved | 249737 | Charmeleon - 19/147 (Holo Promo) | landed Charmeleon/SM03/19/nonfoil/nonfoil+foil/uncommon//19-147_138485 -> landed Charmeleon/MCAP/019/foil/foil/promo/premiumcollection/019-147_138484_holofoil |
| buylist | moved | 249738 | Charmander - 18/147 (Holo Promo) | landed Charmander/SM03/18/nonfoil/nonfoil+foil/common//18-147_138454 -> landed Charmander/MCAP/018/foil/foil/promo/premiumcollection/018-147_148153_holofoil |
| buylist | moved | 261192 | Oranguru (Rare) - 113/149 | landed Oranguru/SM01/113/foil/foil/holorare//113-149_126985_holofoil -> landed Oranguru/PR-1840/113/nonfoil/nonfoil/rare//113-149_131303 |
| buylist | moved | 280525 | Wartortle - 34/214 (Holo Promo) | landed Wartortle/SM10/34/nonfoil/nonfoil+foil/uncommon//34-214_189094 -> landed Wartortle/MCAP/034/foil/foil/promo/premiumcollection/034-214_193276_holofoil |
| buylist | moved | 280526 | Squirtle - 33/214 (Holo Promo) | landed Squirtle/SM10/33/nonfoil/nonfoil+foil/common//33-214_189088 -> landed Squirtle/BLE/033/foil/foil/promo/premiumcollection/033-214_193275_holofoil |
| buylist | moved | 286081 | Zoroark-GX (Shiny) - 77a/73 | landed Zoroark GX/SHL/77/foil/foil/secretrare//77-73_146716_holofoil -> landed Zoroark GX/PR-1938/077a/foil/foil/promo//077a-073_198529_holofoil |
| buylist | gained | 290563 | Rayquaza-GX (Shiny) - 177a/168 | refused riant <"Rayquaza GX ('177a/168 Shiny 177a/168') [SM Celestial Storm]"> -> landed Rayquaza GX/PR-1938/177a/foil/foil/promo//177a-168_202638_holofoil |
| buylist | moved | 309907 | Mew (Non-Holo) - 111/110 | landed Mew/HP/111/foil/foil/secretrare//111-110_87400_holofoil -> landed Mew/MCAP/111/nonfoil/nonfoil/promo/dvdpromo/111-110_162457 |
| buylist | moved | 334345 | Mimikyu (Holo) - 081/189 | landed Mimikyu/SWSH03/081/nonfoil/nonfoil+foil/rare//081-189_219467 -> landed Mimikyu/MCAP/081/foil/foil/promo/cosmosholo/081-189_247469_holofoil |
| buylist | moved | 342465 | Blissey (Cosmo Holo) - 052/078 | landed Blissey/PGO/052/foil/foil/holorare//052-078_276967_holofoil -> landed Blissey/MCAP/052/foil/foil/promo/cosmosholo/052-078_279928_holofoil |
| buylist | moved | 342466 | Snorlax (Cosmo Holo) - 055/078 | landed Snorlax/PGO/055/foil/foil/holorare//055-078_276974_holofoil -> landed Snorlax/MCAP/055/foil/foil/promo/cosmosholo/055-078_279929_holofoil |
| buylist | moved | 355774 | Regidrago (Cosmo Holo) - 124/203 | landed Regidrago/SWSH07/124/foil/foil/holorare//124-203_246923_holofoil -> landed Regidrago/MCAP/124/foil/foil/holorare/cosmosholo/124-203_478681_holofoil |
| buylist | moved | 355775 | Regieleki (Cosmo Holo) - 060/203 | landed Regieleki/SWSH07/060/foil/foil/holorare//060-203_246902_holofoil -> landed Regieleki/MCAP/060/foil/foil/holorare/cosmosholo/060-203_478679_holofoil |
| buylist | moved | 355819 | Darkness Energy - 2022 (Reverse Foil) | landed rgy/CRZ/158/foil/foil/ultrarare/texturefullart/158-159_478108_holofoil -> landed Darkness Energy/SWSH09//foil/nonfoil+foil/common//264253_reverseholofoil |
| buylist | moved | 355822 | Grass Energy - 2022 (Reverse Foil) | landed rgy/CRZ/152/foil/foil/ultrarare/texturefullart/152-159_478116_holofoil -> landed Grass Energy/SWSH09//foil/nonfoil+foil/common//264247_reverseholofoil |
| buylist | moved | 355825 | Psychic Energy - 2022 (Reverse Foil) | landed rgy/CRZ/156/foil/foil/ultrarare/texturefullart/156-159_478113_holofoil -> landed Psychic Energy/SWSH09//foil/nonfoil+foil/common//264251_reverseholofoil |
| buylist | moved | 355826 | Water Energy - 2022 (Reverse Foil) | landed rgy/CRZ/154/foil/foil/ultrarare/texturefullart/154-159_478112_holofoil -> landed Water Energy/SWSH09//foil/nonfoil+foil/common//264249_reverseholofoil |
| buylist | moved | 359265 | Boss's Orders (Cosmo Holo) - 132/172 | landed Boss's Orders/SWSH09/132/foil/foil/holorare//132-172_263855_holofoil -> landed Boss's Orders/MCAP/132/foil/foil/promo/cosmosholo/132-172_491201_holofoil |
| buylist | gained | 445091 | Machamp - 8/102 | refused 102 1st Edition Shadowless') [Base Set (Shadowless)]"> {Machamp/BS/008 -> landed Machamp/PR-1840/008/foil/foil/holorare//008-102_107004_1steditionholofoil |
| buylist | gained | 449302 | Mew (Red) - R/RGB | refused unknown card name <"Mew - R/RGB ('R/RGB Red') [30th Celebration]"> -> landed Mew/30C/R/foil/foil/rgbrare//r-rgb_717607_holofoil |
| buylist | gained | 449303 | Mew (Green) - G/RGB | refused unknown card name <"Mew - G/RGB ('G/RGB Green') [30th Celebration]"> -> landed Mew/30C/G/foil/foil/rgbrare//g-rgb_717608_holofoil |
| buylist | gained | 449304 | Mew (Blue) - B/RGB | refused unknown card name <"Mew - B/RGB ('B/RGB Blue') [30th Celebration]"> -> landed Mew/30C/B/foil/foil/rgbrare//b-rgb_717609_holofoil |
