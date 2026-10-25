# Hareruya Search Cap

_Evidence for [mtgban/go-mtgban#1297](https://github.com/mtgban/go-mtgban/pull/1297), measured in the 2026-10-24 sweep._

_Corrected 2026-10-25: #1297 merged with a per-color split (`fq.color` 1-6) in place of the per-foil-flag split described here, plus a foil-flag pass only for listings no color holds. The live set-280 replay sends the same 4,136 listings; #1310 fixes the shortfall log's wording._


Set 280 (The List) has 4,055 in-stock listings and the search serves 4,000. The scraper now reads the set again per foil flag and sends the listings the first walk missed. Rows gained, from a live `processSet` replay (card id is set|number|name|uuid):

| key | card | price | qty | cond |
| --- | --- | --- | --- | --- |
| 80494/529505 | PLST / GS1-16 / Dragon's Presence / c6ab31e6-020f-5c46-bd23-74c4c492eeb8 | 0.00 | 8 | NM |
| 80492/529497 | PLST / IMA-17 / Dragon Bell Monk / 64758c26-37f3-5184-ac0d-80de18d73fe0 | 0.00 | 8 | NM |
| 80491/529493 | PLST / CN2-83 / Doomed Traveler / 330be6d6-9933-55d4-b408-8d95586e742a | 0.00 | 7 | NM |
| 80490/529489 | PLST / AKH-11 / Djeru's Resolve / 05fff945-ce1b-56f2-b612-fa9a5d91530b | 0.00 | 8 | NM |
| 80489/529485 | PLST / HOU-11 / Djeru's Renunciation / d23035a8-c962-592e-8dbc-72c61b6638f3 | 0.00 | 8 | NM |
| 80488/529481 | PLST / M15-10 / Divine Favor / 1fd3c540-1d38-5217-aba3-6097000969e3 | 0.00 | 8 | NM |
| 80487/529477 | PLST / HOU-9 / Disposal Mummy / eef53bfa-eb5d-5eca-8dcd-16d8c5111990 | 0.00 | 6 | NM |
| 80485/529469 | PLST / M20-14 / Disenchant / 45067c78-71f7-521d-aac0-d99a8b992cdb | 0.00 | 6 | NM |
| 80484/529465 | PLST / DDO-8 / Dictate of Heliod / eaea684c-b92f-5687-857d-beadb1832e10 | 0.00 | 12 | NM |
| 80482/529457 | PLST / EMN-21 / Desperate Sentry / c92a5ae3-988a-5966-b28d-73b8fc239418 | 0.00 | 8 | NM |
| 80479/529445 | PLST / AER-16 / Decommission / f1585d85-3f06-58ec-ae2f-021eee302416 | 0.00 | 8 | NM |
| 80478/529441 | PLST / C15-67 / Dawnglare Invoker / 328e35dd-fcc3-5611-bdbe-752b76724875 | 0.00 | 8 | NM |
| 80477/529437 | PLST / SOI-11 / Dauntless Cathar / c9dfed9e-a7d2-5051-90b8-f9968cc98edc | 0.00 | 9 | NM |
| 80475/529429 | PLST / GK1-79 / Daring Skyjek / db483b5d-d205-5c18-9e8c-90d62d9a3a65 | 0.00 | 10 | NM |
| 80474/529425 | PLST / DOM-12 / Danitha Capashen, Paragon / 1ff0a29c-a565-53bd-8027-ae033d5a498d | 0.00 | 10 | NM |
| 80473/529421 | PLST / C18-65 / Crib Swap / 088275e9-7ad6-5164-ab04-7a8a8ee3b900 | 0.00 | 4 | NM |
| 80470/529409 | PLST / AER-13 / Countless Gears Renegade / d5189e3e-2b38-5caa-bc13-b702201c54ab | 0.00 | 5 | NM |
| 80469/529405 | PLST / AER-12 / Conviction / 452d683f-4ce8-5ed1-a192-9105893f7a96 | 0.00 | 9 | NM |
| 80467/529397 | PLST / GRN-5 / Collar the Culprit / 11c4615a-3a54-5abc-a3f8-7ad468b2c18d | 0.00 | 8 | NM |
| 80464/529385 | PLST / BFZ-20 / Cliffside Lookout / 542338e2-5700-52ee-bdf8-3c5cfb55ae7b | 0.00 | 7 | NM |
| 80460/529369 | PLST / DTK-9 / Champion of Arashin / 3073a2c8-c5d2-51c3-b618-6fa13732fdd6 | 0.00 | 8 | NM |
| 80458/529361 | PLST / ORI-8 / Celestial Flare / 71f73d42-a507-5c12-b9cb-988b46e79e21 | 0.00 | 14 | NM |
| 80457/529357 | PLST / C14-68 / Celestial Crusader / 7089de86-05fe-5c21-9d28-3455c2b481cf | 0.00 | 8 | NM |
| 80456/529353 | PLST / AER-10 / Caught in the Brights / 3972b1f0-528d-5dd9-be7d-9a0bf3328c6b | 0.00 | 8 | NM |
| 80454/529345 | PLST / AKH-8 / Cast Out / 0d9763f7-cbe1-555f-b5bc-954902beccf0 | 0.00 | 32 | NM |
| 80453/529341 | PLST / AKH-7 / Cartouche of Solidarity / 644c9167-406c-5563-b905-c2d2e650f2f5 | 0.00 | 8 | NM |
| 80452/529337 | PLST / DDP-3 / Caravan Escort / ead34e8a-b384-5c67-bc50-b61871264df7 | 0.00 | 8 | NM |
| 80451/529333 | PLST / GRN-3 / Candlelight Vigil / a12d11a3-ef69-583b-b83a-6dbaf1c4b1d5 | 0.00 | 5 | NM |
| 80450/529329 | PLST / WAR-7 / Bulwark Giant / 0c2424d9-dbe3-5160-8d2b-cfc9a8ea3e30 | 0.00 | 5 | NM |
| 80449/529325 | PLST / KLD-7 / Built to Last / 138d787d-fff1-552c-b0b7-d6f72ffd725f | 0.00 | 7 | NM |
| 80448/529321 | PLST / EMN-14 / Borrowed Grace / 31effeae-d483-5a7a-87e3-606878f9aa76 | 0.00 | 6 | NM |
| 80447/529317 | PLST / DDQ-2 / Bonds of Faith / e0e76200-ead1-5ccd-8fa9-114a63387b65 | 0.00 | 8 | NM |
| 80446/529313 | PLST / ORI-7 / Blessed Spirits / 33cd20ca-6ba7-5c40-83b2-d70f968d1aa9 | 0.00 | 8 | NM |
| 80445/529309 | PLST / GRN-1 / Blade Instructor / 1dd84838-e6c9-5be4-9e35-114578828ec3 | 0.00 | 6 | NM |
| 80444/529305 | PLST / IMA-12 / Benevolent Ancestor / 04c9b48b-8944-52fe-b103-1ade3afda0d6 | 0.00 | 9 | NM |
| 80442/529297 | PLST / BBD-89 / Battle Mastery / 26c44741-5ed1-52b7-a9b7-abc73ec8ac00 | 0.00 | 7 | NM |
| 80439/529285 | PLST / DOM-3 / Aven Sentry / 90f2c4e4-45e2-59e4-a277-efc29be90140 | 0.00 | 8 | NM |
| 80436/529273 | PLST / DTK-4 / Artful Maneuver / 77121694-3c31-5172-b75c-e2c85f999877 | 0.00 | 5 | NM |
| 80435/529269 | PLST / RNA-4 / Arrester's Zeal / 0518c3bd-f6ab-5e23-8430-431b4987e30e | 0.00 | 7 | NM |
| 80434/529265 | PLST / MM2-9 / Arrest / 730ebc6f-f0f1-5107-9798-255ca406377f | 0.00 | 6 | NM |
| 80433/529261 | PLST / C13-5 / Archangel / 6d1f9fb1-8b2c-5e5c-b270-1c088f7746a8 | 0.00 | 4 | NM |
| 80427/529237 | PLST / IMA-6 / Angel of Mercy / 47025fce-acc1-5d10-9e95-c59b24abe0e9 | 0.00 | 5 | NM |
| 80426/529233 | PLST / SOI-3 / Angelic Purge / 196da1ac-06ee-532e-acfa-7b960a43f634 | 0.00 | 5 | NM |
| 80425/529229 | PLST / BBD-88 / Angelic Gift / d30b84d2-ba69-5c53-824b-f02aecdea12c | 0.00 | 6 | NM |
| 80423/529221 | PLST / AER-6 / Alley Evasion / 7207aa13-b4dd-5c60-a676-a299f56d2b24 | 0.00 | 6 | NM |
| 80422/529217 | PLST / WAR-4 / Ajani's Pridemate / 1f8612c6-9929-569a-bc53-428365429e77 | 0.00 | 10 | NM |
| 80421/529213 | PLST / KTK-3 / Ainok Bond-Kin / 4298bf47-d129-58d9-9382-96f1f36c93ba | 0.00 | 8 | NM |
| 80420/529209 | PLST / OGW-14 / Affa Protector / 0ccc4799-7e25-5149-b272-17f5b6e39035 | 0.00 | 8 | NM |
| 80416/529193 | PLST / FRF-3 / Abzan Runemark / 90f691ff-ea1b-5613-8778-b4c9692650d0 | 0.00 | 8 | NM |
| 80364/528914 | PLST / 10E-291 / Rhox / c886635c-26b6-59f9-b93b-f3a09c7e401e | 0.00 | 19 | NM |
| 80354/528874 | PLST / MOR-123 / Game-Trail Changeling / 04aa72e2-d24d-5877-b77d-c5b4f0aafb00 | 0.00 | 20 | NM |
| 80321/528742 | PLST / MRD-59 / Chimney Imp / 67d144d5-a8df-5715-bff1-dea13c1a5fa9 | 0.00 | 20 | NM |
| 80304/528674 | PLST / EVE-15 / Springjack Shepherd / 3c063380-ba8f-5d74-8923-64421344fe88_f | 0.00 | 19 | NM |
| 80292/528626 | PLST / CNS-15 / Council Guardian / 0a3f49ae-b625-5ca8-b0de-c8c958c8fe9a | 0.00 | 20 | NM |
| 80290/528618 | PLST / SOK-3 / Celestial Kirin / 0b8441af-f498-5d87-a689-6abea9f4c1b9 | 0.00 | 40 | NM |

Base phase 4083 rows, split phase 55 rows, 0 key overlap, 0 duplicate key/condition rows.
