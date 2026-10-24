# Hareruya preprocess rows, per-listing moves

_Evidence for [mtgban/go-mtgban#1286](https://github.com/mtgban/go-mtgban/pull/1286), measured in the 2026-10-24 sweep._


Production-path replay of a 124,165-key Hareruya capture, origin/master 7644dbf33 against the PR tip, 2026-10-23 datastores. 25 keys change, 0 lost, 0 moved off a correct landing.

| side | key | before -> after | listing |
|---|---|---|---|
| buylist | 171036 | refused aliasing detected F12#8#f,PF25#1F#n -> landed PF25/1F/Avacyn's Pilgrim/false/false/374d8c52-bfc0-5e06-b832-7aa70367f | 【EN】■テキストレス■《アヴァシンの巡礼者/Avacyn's Pilgrim》(Festival) [その他プロモ] 緑 |
| buylist | 177395 | skipped unsupported -> landed SLD/1896/Morophon, the Boundless/true/false/af1e2d26-31c4-5b97-baec-f4 | 【EN】【ダブルレインボウ・Foil】(1896)■ボーダーレス■《限りないもの、モロフォン/Morophon, the Boundless》[SLD] 無 |
| buylist | 177396 | skipped unsupported -> landed SLD/1897/Raise the Palisade/true/false/fa791ea3-0efc-5f1f-a978-a662612 | 【EN】【ダブルレインボウ・Foil】(1897)■ボーダーレス■《矢来を上げよ/Raise the Palisade》[SLD] 青 |
| buylist | 177397 | skipped unsupported -> landed SLD/1898/Bitterblossom/true/false/f1b994e6-d2bf-5219-acc6-06efd08bf176 | 【EN】【ダブルレインボウ・Foil】(1898)■ボーダーレス■《苦花/Bitterblossom》[SLD] 黒 |
| buylist | 177398 | skipped unsupported -> landed SLD/1899/Taurean Mauler/true/false/ddb6429b-79d6-5b19-bb09-f618a2608b0 | 【EN】【ダブルレインボウ・Foil】(1899)■ボーダーレス■《雄牛のやっかいもの/Taurean Mauler》[SLD] 赤 |
| buylist | 177399 | skipped unsupported -> landed SLD/1900/Avenger of Zendikar/true/false/4a505c2a-a58b-511b-9528-826b83 | 【EN】【ダブルレインボウ・Foil】(1900)■ボーダーレス■《ゼンディカーの報復者/Avenger of Zendikar》[SLD] 緑 |
| buylist | 177400 | skipped unsupported -> landed SLD/1901/Kindred Summons/true/false/caae4055-b51c-5dfb-a1dd-01ba4cef36 | 【EN】【ダブルレインボウ・Foil】(1901)■ボーダーレス■《同族の召喚/Kindred Summons》[SLD] 緑 |
| buylist | 177401 | skipped unsupported -> landed SLD/1902/Tendershoot Dryad/true/false/7f5441d0-a6df-5ed8-9363-6f0ed2b8 | 【EN】【ダブルレインボウ・Foil】(1902)■ボーダーレス■《若葉のドライアド/Tendershoot Dryad》[SLD] 緑 |
| buylist | 177402 | skipped unsupported -> landed SLD/1903/Coat of Arms/true/false/bbe7e3ab-9bcd-5363-af5c-892d2ead10d4 | 【EN】【ダブルレインボウ・Foil】(1903)■ボーダーレス■《旗印/Coat of Arms》[SLD] 茶 |
| buylist | 177403 | skipped unsupported -> landed SLD/1904/Maskwood Nexus/true/false/6da4870d-1761-534a-b275-da4b5fdd0f3 | 【EN】【ダブルレインボウ・Foil】(1904)■ボーダーレス■《仮面林の結節点/Maskwood Nexus》[SLD] 茶 |
| buylist | 182356 | skipped unsupported -> landed SLD/894/Changeling Outcast/true/false/be21a6c0-594b-5e42-bac1-fee7a064 | 【EN】【ダブルレインボウ・Foil】(894)■ボーダーレス■《変わり身ののけ者/Changeling Outcast》[SLD] 黒 |
| buylist | 189836 | refused aliasing detected AFC#230#n,BLC#130#n,BRC#178#n,C13#281#n,C1 -> landed PMEI/2026-1/Command Tower/true/false/5048c684-b47e-5a8e-b572-4928b63c3 | 【EN】【Foil】■旧枠■《統率の塔/Command Tower》(メディア系プロモ)[流星マーク] 土地 |
| retail | 118724/766985 | landed M19/149/Lathliss, Dragon Queen/true/false/251fe70c-bd09-5a20 -> landed PM19/149★/Lathliss, Dragon Queen/true/false/d81d92c2-6954-5f8c-8ebb-8e | 【Foil】(149)《ドラゴンの女王、ラスリス/Lathliss, Dragon Queen》(リセールプロモ)[M19-P] 赤 |
| retail | 118735/767029 | landed AKH/49/Curator of Mysteries/true/false/9d0933d1-d7c8-5f69-8b -> landed PAKH/49★/Curator of Mysteries/true/false/05c90894-fe25-526b-b552-e09e4 | 【Foil】(049)《秘法の管理者/Curator of Mysteries》(リセールプロモ)[AKH-P] 青 |
| retail | 149567/969736 | landed KHM/52/Cyclone Summoner/true/false/0fba284f-2fd5-5bc6-9d97-5 -> landed PKHM/52★/Cyclone Summoner/true/false/6a344acc-489c-5ae6-8e90-7528e2211 | 【Foil】(052)《竜巻の召喚士/Cyclone Summoner》(リセールプロモ)[KHM-P] 青 |
| retail | 187707/1261273 | refused aliasing detected DSK#30#f,PJSC#2026-1#f,SOC#171#n -> landed PJSC/2026-1/Sheltered by Ghosts/true/false/4b687d90-93d5-52f3-bf44-2eb | 【Foil】《幽霊による庇護/Sheltered by Ghosts》(ジャパンスタンダードカッププロモ)[流星マーク] 白 |
| retail | 187708/1261277 | refused aliasing detected DSK#119#f,DSK#294#f,PJSC#2026-2#f -> landed PJSC/2026-2/Unstoppable Slasher/true/false/999153e0-013a-5d22-b2f8-0f9 | 【Foil】《止められぬ斬鬼/Unstoppable Slasher》(ジャパンスタンダードカッププロモ)[流星マーク] 黒 |
| retail | 31074/180273 | refused aliasing detected PS16#69#f,PS17#69#f -> landed PS17/69/Jace, Unraveler of Secrets/true/false/0e8d722c-943a-58e9-acd3- | 【Foil】《秘密の解明者、ジェイス/Jace, Unraveler of Secrets》(SDCC2017)[SOI-P] 青R |
| retail | 31076/180276 | refused aliasing detected PS17#110#f,PS18#110#f -> landed PS17/110/Chandra, Torch of Defiance/true/false/d2ca55f3-c997-5ea9-86d5 | 【Foil】《反逆の先導者、チャンドラ/Chandra, Torch of Defiance》(SDCC2017)[KLD-P] 赤R |
| retail | 31082/180284 | refused aliasing detected PS17#110#f,PS18#110#f -> landed PS18/110/Chandra, Torch of Defiance/true/false/64793505-00a2-5e24-8667 | 【Foil】《反逆の先導者、チャンドラ/Chandra, Torch of Defiance》(SDCC2018)[KLD-P] 赤R |
| retail | 74801/491907 | landed M20/95/Disfigure/false/false/4811381a-b1cf-5ed1-b8a4-15a1135 -> landed PM20/95/Disfigure/false/false/aa47bcf4-b177-52b5-8476-af7d3cdea2b1 | (095)《見栄え損ない/Disfigure》(プロモパック)[M20-P] 黒U |
| retail | 74802/491911 | landed M20/139/Flame Sweep/false/false/84ec16fb-3ce3-58c4-a1e1-95d2 -> landed PM20/139/Flame Sweep/false/false/570d8b11-0e44-5748-905b-121e15f70485 | (139)《炎の一掃/Flame Sweep》(プロモパック)[M20-P] 赤U |
| retail | 74803/491915 | landed M20/197/Thrashing Brontodon/false/false/80f7fefa-0254-59a0-8 -> landed PM20/197/Thrashing Brontodon/false/false/9a7cc11b-60ce-5b9e-a7fb-5577b | (197)《打ち壊すブロントドン/Thrashing Brontodon》(プロモパック)[M20-P] 緑U |
| retail | 74815/491903 | landed M20/131/Chandra's Regulator/true/false/f6e5982d-b907-56e3-84 -> landed PM20/131/Chandra's Regulator/true/false/d0d49b2e-886f-5bf3-9907-e044e0 | 【Foil】(131)《チャンドラの調圧器/Chandra's Regulator》(Bundleプロモ)[M20-P] 赤 |
| retail | 75931/503813 | landed M20/139/Flame Sweep/true/false/84ec16fb-3ce3-58c4-a1e1-95d29 -> landed PM20/139/Flame Sweep/true/false/570d8b11-0e44-5748-905b-121e15f70485_f | 【Foil】(139)《炎の一掃/Flame Sweep》(プロモパック)[M20-P] 赤U |
