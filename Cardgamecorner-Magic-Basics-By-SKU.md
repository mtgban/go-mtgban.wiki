# Card Game Corner Magic basics by SKU number

_Evidence for [mtgban/go-mtgban#1309](https://github.com/mtgban/go-mtgban/pull/1309), measured in the 2026-10-24 sweep._


Replay of the Magic capture through `processEntry`, origin/master af1222baf against the PR tip, rows compared one to one in capture order.

Gained 436, lost 0, moved 34 rows of 14 SKUs.

## Moved rows (SKU, rows, master landing -> PR landing)

| SKU | rows | master | PR |
|---|---|---|---|
| 9E342 | 1 | Swamp/9ED/339★/foil/ | Swamp/9ED/342★/foil/ |
| IV337 | 1 | Island/INV/335/foil/ | Island/INV/337/foil/ |
| IV344 | 3 | Mountain/INV/343/foil/ | Mountain/INV/344/foil/ |
| IV348 | 2 | Forest/INV/347/foil/ | Forest/INV/348/foil/ |
| IV348 | 1 | Forest/INV/347/nonfoil/ | Forest/INV/348/nonfoil/ |
| LO282 | 2 | Plains/LRW/283/nonfoil/ | Plains/LRW/282/nonfoil/ |
| LO282 | 2 | Plains/LRW/283/foil/ | Plains/LRW/282/foil/ |
| LO286 | 2 | Island/LRW/289/foil/ | Island/LRW/286/foil/ |
| LO286 | 1 | Island/LRW/289/nonfoil/ | Island/LRW/286/nonfoil/ |
| LO290 | 1 | Swamp/LRW/292/nonfoil/ | Swamp/LRW/290/nonfoil/ |
| LO294 | 3 | Mountain/LRW/297/foil/ | Mountain/LRW/294/foil/ |
| LO294 | 2 | Mountain/LRW/297/nonfoil/ | Mountain/LRW/294/nonfoil/ |
| LO298 | 2 | Forest/LRW/299/foil/ | Forest/LRW/298/foil/ |
| MR288 | 2 | Plains/MRD/287/foil/ | Plains/MRD/288/foil/ |
| MR288 | 2 | Plains/MRD/287/nonfoil/ | Plains/MRD/288/nonfoil/ |
| MR304 | 2 | Forest/MRD/303/foil/ | Forest/MRD/304/foil/ |
| SA234 | 1 | Island/ALA/237/nonfoil/ | Island/ALA/234/nonfoil/ |
| SA244 | 1 | Mountain/ALA/243/nonfoil/ | Mountain/ALA/244/nonfoil/ |
| SA244 | 1 | Mountain/ALA/243/foil/ | Mountain/ALA/244/foil/ |
| SA246 | 1 | Forest/ALA/247/nonfoil/ | Forest/ALA/246/nonfoil/ |
| SA246 | 1 | Forest/ALA/247/foil/ | Forest/ALA/246/foil/ |

## Gained rows by edition

| edition | rows |
|---|---|
| Ravnica: City of Guilds | 56 |
| Lorwyn | 42 |
| Aetherdrift | 38 |
| Eighth Edition | 37 |
| Champions of Kamigawa | 37 |
| Invasion | 31 |
| Shards of Alara | 28 |
| Duskmourn: House of Horror | 16 |
| Urza's Saga | 16 |
| Foundations Jumpstart | 15 |
| Ravnica: Cluedo Edition | 14 |
| Shadowmoor | 14 |
| Commander 2017 | 13 |
| Mercadian Masques | 11 |
| Magic 2010 | 10 |
| Ninth Edition | 10 |
| Odyssey | 10 |
| Mirrodin | 9 |
| Onslaught | 7 |
| Commander Anthology | 4 |
| Kamigawa: Neon Dynasty | 4 |
| Universes Beyond: Doctor Who | 4 |
| Tenth Edition | 3 |
| Seventh Edition | 2 |
| Secret Lair Drop Series | 2 |
| Commander Anthology 2018 | 1 |
| Duel Deck: Elfi Vs Goblin | 1 |
| Final Fantasy | 1 |

## Italian Secret Lair rows gained

| key | name | landing |
|---|---|---|
| SLD0640/Foil/Red/EN | Tramutante Puntatrice | Homing Sliver/SLD/640/foil/sldbonus+extendedart |
| SLD0652/Foil/Green/EN | Tramutante Possente | Might Sliver/SLD/652/foil/sldbonus+extendedart |

## Per-shelf census (SKU digits against the datastore's numbers for the land)

```
shelf, land, SKU digits vs datastore numbers (every shelf with a gained or moved basic, plus the two store-order shelves)
IN  Aetherdrift DFT Forest sku ['276', '289', '290', '291'] ds ['276', '289', '290', '291', '511', '516']
IN  Aetherdrift DFT Island sku ['273', '280', '281', '282'] ds ['273', '280', '281', '282', '508', '513']
IN  Aetherdrift DFT Mountain sku ['275', '286', '287', '288'] ds ['275', '286', '287', '288', '510', '515']
IN  Aetherdrift DFT Plains sku ['272', '277', '278', '279'] ds ['272', '277', '278', '279', '507', '512']
IN  Aetherdrift DFT Swamp sku ['274', '283', '284', '285'] ds ['274', '283', '284', '285', '509', '514']
IN  Champions of Kamigawa CHK Forest sku ['303', '304', '305', '306'] ds ['303', '304', '305', '306']
IN  Champions of Kamigawa CHK Island sku ['291', '292', '293', '294'] ds ['291', '292', '293', '294']
IN  Champions of Kamigawa CHK Mountain sku ['299', '300', '301', '302'] ds ['299', '300', '301', '302']
IN  Champions of Kamigawa CHK Plains sku ['287', '288', '289', '290'] ds ['287', '288', '289', '290']
IN  Champions of Kamigawa CHK Swamp sku ['295', '296', '297', '298'] ds ['295', '296', '297', '298']
OUT Collector's Edition CED Forest sku ['280', '281', '282'] ds ['300', '301', '302']
OUT Collector's Edition CED Island sku ['283', '284'] ds ['291', '292', '293']
OUT Collector's Edition CED Mountain sku ['286', '287', '288'] ds ['297', '298', '299']
OUT Collector's Edition CED Plains sku ['290', '291'] ds ['288', '289', '290']
OUT Collector's Edition CED Swamp sku ['295', '296', '297'] ds ['294', '295', '296']
IN  Commander 2017 C17 Forest sku ['17308', '17309'] ds ['307', '308', '309']
IN  Commander 2017 C17 Island sku ['17298', '17299', '17300'] ds ['298', '299', '300']
IN  Commander 2017 C17 Mountain sku ['17304', '17305', '17306'] ds ['304', '305', '306']
IN  Commander 2017 C17 Plains sku ['17295', '17296', '17297'] ds ['295', '296', '297']
IN  Commander 2017 C17 Swamp sku ['17302', '17303'] ds ['301', '302', '303']
IN  Commander Anthology CMA Forest sku ['310', '315', '316', '319'] ds ['309', '310', '311', '312', '313', '314', '315', '316', '317', '318', '319', '320']
IN  Commander Anthology 2018 CM2 Forest sku ['2307'] ds ['306', '307', '308', '309', '310', '311', '312']
IN  Duel Deck: Elfi Vs Goblin DD1 Mountain sku ['62'] ds ['59', '60', '61', '62']
IN  Duskmourn: House of Horror DSK Forest sku ['285', '286'] ds ['276', '285', '286']
IN  Duskmourn: House of Horror DSK Island sku ['273', '279', '280'] ds ['273', '279', '280']
IN  Duskmourn: House of Horror DSK Mountain sku ['275', '283', '284'] ds ['275', '283', '284']
IN  Duskmourn: House of Horror DSK Plains sku ['277', '278'] ds ['272', '277', '278']
IN  Duskmourn: House of Horror DSK Swamp sku ['274', '281', '282'] ds ['274', '281', '282']
IN  Eighth Edition 8ED Forest sku ['347', '348', '349', '350'] ds ['347', '348', '349', '350']
IN  Eighth Edition 8ED Island sku ['335', '336', '337', '338'] ds ['335', '336', '337', '338']
IN  Eighth Edition 8ED Mountain sku ['343', '344', '345', '346'] ds ['343', '344', '345', '346']
IN  Eighth Edition 8ED Plains sku ['331', '332', '333', '334'] ds ['331', '332', '333', '334']
IN  Eighth Edition 8ED Swamp sku ['339', '340', '341', '342'] ds ['339', '340', '341', '342']
IN  Final Fantasy FIN Plains sku ['294', '295', '296'] ds ['294', '295', '296', '572']
IN  Foundations Jumpstart J25 Forest sku ['250093', '250094', '250095'] ds ['93', '94', '95']
IN  Foundations Jumpstart J25 Island sku ['250084', '250085', '250086'] ds ['84', '85', '86']
IN  Foundations Jumpstart J25 Mountain sku ['250090', '250091', '250092'] ds ['90', '91', '92']
IN  Foundations Jumpstart J25 Plains sku ['250081', '250082', '250083'] ds ['81', '82', '83']
IN  Foundations Jumpstart J25 Swamp sku ['250087', '250088', '250089'] ds ['87', '88', '89']
IN  Invasion INV Forest sku ['347', '348', '349', '350'] ds ['347', '348', '349', '350']
IN  Invasion INV Island sku ['335', '336', '337', '338'] ds ['335', '336', '337', '338']
IN  Invasion INV Mountain sku ['343', '344', '345', '346'] ds ['343', '344', '345', '346']
IN  Invasion INV Plains sku ['331', '332', '333', '334'] ds ['331', '332', '333', '334']
IN  Kamigawa: Neon Dynasty NEO Island sku ['286', '295', '296'] ds ['285', '286', '295', '296']
IN  Lorwyn LRW Forest sku ['298', '299', '300', '301'] ds ['298', '299', '300', '301']
IN  Lorwyn LRW Island sku ['286', '288', '289'] ds ['286', '287', '288', '289']
IN  Lorwyn LRW Mountain sku ['294', '295', '296', '297'] ds ['294', '295', '296', '297']
IN  Lorwyn LRW Plains sku ['282', '283', '284', '285'] ds ['282', '283', '284', '285']
IN  Lorwyn LRW Swamp sku ['290', '291', '292', '293'] ds ['290', '291', '292', '293']
IN  Magic 2010 M10 Forest sku ['249'] ds ['246', '247', '248', '249']
IN  Magic 2010 M10 Mountain sku ['244', '245'] ds ['242', '243', '244', '245']
IN  Magic 2010 M10 Plains sku ['230', '231', '232', '233'] ds ['230', '231', '232', '233']
IN  Mercadian Masques MMQ Island sku ['338'] ds ['335', '336', '337', '338']
IN  Mercadian Masques MMQ Mountain sku ['345'] ds ['343', '344', '345', '346']
IN  Mercadian Masques MMQ Plains sku ['331', '332', '333', '334'] ds ['331', '332', '333', '334']
IN  Mercadian Masques MMQ Swamp sku ['340'] ds ['339', '340', '341', '342']
IN  Mirrodin MRD Forest sku ['304', '305', '306'] ds ['303', '304', '305', '306']
IN  Mirrodin MRD Island sku ['294'] ds ['291', '292', '293', '294']
IN  Mirrodin MRD Plains sku ['287', '288', '289', '290'] ds ['287', '288', '289', '290']
IN  Mirrodin MRD Swamp sku ['298'] ds ['295', '296', '297', '298']
IN  Ninth Edition 9ED Forest sku ['348'] ds ['347', '348', '349', '350']
IN  Ninth Edition 9ED Island sku ['336', '337', '338'] ds ['335', '336', '337', '338']
IN  Ninth Edition 9ED Mountain sku ['345'] ds ['343', '344', '345', '346']
IN  Ninth Edition 9ED Plains sku ['332', '333', '334'] ds ['331', '332', '333', '334']
IN  Ninth Edition 9ED Swamp sku ['342'] ds ['339', '340', '341', '342']
IN  Odyssey ODY Island sku ['336'] ds ['335', '336', '337', '338']
IN  Odyssey ODY Plains sku ['331', '332', '333', '334'] ds ['331', '332', '333', '334']
IN  Odyssey ODY Swamp sku ['341'] ds ['339', '340', '341', '342']
IN  Onslaught ONS Forest sku ['347', '348'] ds ['347', '348', '349', '350']
IN  Onslaught ONS Mountain sku ['344', '346'] ds ['343', '344', '345', '346']
IN  Onslaught ONS Plains sku ['331', '333'] ds ['331', '332', '333', '334']
IN  Ravnica: City of Guilds RAV Forest sku ['303', '304', '305', '306'] ds ['303', '304', '305', '306']
IN  Ravnica: City of Guilds RAV Island sku ['291', '292', '293', '294'] ds ['291', '292', '293', '294']
IN  Ravnica: City of Guilds RAV Mountain sku ['299', '300', '301', '302'] ds ['299', '300', '301', '302']
IN  Ravnica: City of Guilds RAV Plains sku ['287', '288', '289', '290'] ds ['287', '288', '289', '290']
IN  Ravnica: City of Guilds RAV Swamp sku ['295', '296', '297', '298'] ds ['295', '296', '297', '298']
IN  Ravnica: Cluedo Edition CLU Forest sku ['271', '272'] ds ['270', '271', '272', '273']
IN  Ravnica: Cluedo Edition CLU Island sku ['258', '259', '260', '261'] ds ['258', '259', '260', '261']
IN  Ravnica: Cluedo Edition CLU Mountain sku ['266', '268'] ds ['266', '267', '268', '269']
IN  Ravnica: Cluedo Edition CLU Plains sku ['254', '256'] ds ['254', '255', '256', '257']
IN  Ravnica: Cluedo Edition CLU Swamp sku ['262', '263', '264', '265'] ds ['262', '263', '264', '265']
OUT Revised EU FBB FBB Forest sku ['284', '285', '286'] ds ['304', '305', '306']
OUT Revised EU FBB FBB Island sku ['287', '288', '289'] ds ['295', '296', '297']
OUT Revised EU FBB FBB Mountain sku ['290', '291', '292'] ds ['301', '302', '303']
OUT Revised EU FBB FBB Plains sku ['293', '294', '295'] ds ['292', '293', '294']
OUT Revised EU FBB FBB Swamp sku ['299', '300', '301'] ds ['298', '299', '300']
IN  Seventh Edition 7ED Forest sku ['331'] ds ['328', '329', '330', '331']
IN  Seventh Edition 7ED Mountain sku ['339'] ds ['337', '338', '339', '340']
IN  Shadowmoor SHM Forest sku ['298', '301'] ds ['298', '299', '300', '301']
IN  Shadowmoor SHM Island sku ['287', '288', '289'] ds ['286', '287', '288', '289']
IN  Shadowmoor SHM Mountain sku ['294', '295', '296'] ds ['294', '295', '296', '297']
IN  Shadowmoor SHM Plains sku ['283', '284'] ds ['282', '283', '284', '285']
IN  Shards of Alara ALA Forest sku ['246', '247', '248', '249'] ds ['246', '247', '248', '249']
IN  Shards of Alara ALA Island sku ['234', '235', '236', '237'] ds ['234', '235', '236', '237']
IN  Shards of Alara ALA Mountain sku ['242', '243', '244', '245'] ds ['242', '243', '244', '245']
IN  Shards of Alara ALA Plains sku ['230', '231', '232', '233'] ds ['230', '231', '232', '233']
IN  Shards of Alara ALA Swamp sku ['238', '239', '240', '241'] ds ['238', '239', '240', '241']
IN  Tenth Edition 10E Swamp sku ['372', '373', '374', '375'] ds ['372', '373', '374', '375']
IN  Universes Beyond: Doctor Who WHO Forest sku ['204', '205'] ds ['204', '205', '1164', '1165']
IN  Universes Beyond: Doctor Who WHO Mountain sku ['202', '203'] ds ['202', '203', '1162', '1163']
IN  Universes Beyond: Doctor Who WHO Swamp sku ['201'] ds ['200', '201', '1160', '1161']
IN  Urza's Saga USG Forest sku ['347', '348', '349', '350'] ds ['347', '348', '349', '350']
IN  Urza's Saga USG Mountain sku ['344'] ds ['343', '344', '345', '346']
IN  Urza's Saga USG Plains sku ['331', '332', '333', '334'] ds ['331', '332', '333', '334']
IN  Urza's Saga USG Swamp sku ['339', '341', '342'] ds ['339', '340', '341', '342']
groups 105 outside 10
```
