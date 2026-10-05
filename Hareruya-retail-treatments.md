# Hareruya retail finish, stamp and prerelease readings

_Evidence for [mtgban/go-mtgban#1122](https://github.com/mtgban/go-mtgban/pull/1122), measured in the 2026-10-05 sweep._


Replay of the storefront's own catalog (122,504 listings, retail and buylist)
through `Preprocess` and `preprocess`, then `Match`, on the Magic datastore of
2026-10-05, before and after the change. Nothing was lost and nothing
else moved: every listing below is a correction, as (side, product id, title,
before, after).

Retail now reads the finish group of the Japanese title the way the buylist
does (`announcedTreatment`), treats a `Promo Stamped` square as the promo
pack's, and reads the Japanese prerelease square where the English one is
misspelled ("Prereleace"). The retail Pool Party special case read the English
title only in the generic branch and never fired for Secret Lair, so the four
dazzle foils sat on the plain foil; the shared reading replaces it.


## surge (240)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 119098 | 【サージ・Foil】(046)《墳墓からの脱出/Out of the Tombs》[40K-SF] 黒R | 40K 46 nonfoil | 40K 46★ foil |
| retail | 119192 | 【サージ・Foil】(140)《歪みを侵食する影/Shadow in the Warp》[40K-SF] 金R | 40K 140 nonfoil | 40K 140★ foil |
| retail | 119129 | 【サージ・Foil】(077)《ヘラルド・オヴ・スラーネッシュ/Herald of Slaanesh》[40K-SF] 赤U | 40K 77 nonfoil | 40K 77★ foil |
| retail | 119135 | 【サージ・Foil】(083)《レッドテラー/The Red Terror》[40K-SF] 赤R | 40K 83 nonfoil | 40K 83★ foil |
| retail | 119102 | 【サージ・Foil】(050)《プライマリス・エリミネイター/Primaris Eliminator》[40K-SF] 黒R | 40K 50 nonfoil | 40K 50★ foil |
| retail | 119217 | 【サージ・Foil】(165)《リザレクション・オーブ/Resurrection Orb》[40K-SF] 茶R | 40K 165 nonfoil | 40K 165★ foil |
| retail | 119104 | 【サージ・Foil】(052)《ロイヤルワーデン/Royal Warden》[40K-SF] 黒R | 40K 52 nonfoil | 40K 52★ foil |
| retail | 119284 | 【サージ・Foil】(244)《精神石/Mind Stone》[40K-SF] 茶U | 40K 244 nonfoil | 40K 244★ foil |
| retail | 119171 | 【サージ・Foil】(119)《ティーンチの高貴なるフレイマー/Exalted Flamer of Tzeentch》[40K-SF] 金R | 40K 119 nonfoil | 40K 119★ foil |
| retail | 119211 | 【サージ・Foil】(159)《異端審問官の勲章/Inquisitorial Rosette》[40K-SF] 茶R | 40K 159 nonfoil | 40K 159★ foil |
| retail | 119204 | 【サージ・Foil】(152)《カノプテック・トゥーム・センチネル/Canoptek Tomb Sentinel》[40K-SF] 茶R | 40K 152 nonfoil | 40K 152★ foil |
| retail | 119220 | 【サージ・Foil】(168)《墳墓の要塞/Tomb Fortress》[40K-SF] 土地R | 40K 168 nonfoil | 40K 168★ foil |
| retail | 119331 | 【サージ・Foil】(291)《聖遺の塔/Reliquary Tower》[40K-SF] 土地U | 40K 291 nonfoil | 40K 291★ foil |
| retail | 119139 | 【サージ・Foil】(087)《バイオファガス/Biophagus》[40K-SF] 緑R | 40K 87 nonfoil | 40K 87★ foil |
| retail | 119087 | 【サージ・Foil】(035)《グレイト・アンクリーン・ワン/Great Unclean One》[40K-SF] 黒R | 40K 35 nonfoil | 40K 35★ foil |
| retail | 119202 | 【サージ・Foil】(150)《カノプテック・スカラベ・スウォーム/Canoptek Scarab Swarm》[40K-SF] 茶R | 40K 150 nonfoil | 40K 150★ foil |
| retail | 119105 | 【サージ・Foil】(053)《サングィナリー・プリースト/Sanguinary Priest》[40K-SF] 黒U | 40K 53 nonfoil | 40K 53★ foil |
| retail | 119145 | 【サージ・Foil】(093)《ホーマゴーントの大群/Hormagaunt Horde》[40K-SF] 緑R | 40K 93 nonfoil | 40K 93★ foil |
| retail | 119200 | 【サージ・Foil】(148)《有翼ハイヴタイラント/Winged Hive Tyrant》[40K-SF] 金R | 40K 148 nonfoil | 40K 148★ foil |
| retail | 119101 | 【サージ・Foil】(049)《ポクスウォーカー/Poxwalkers》[40K-SF] 黒R | 40K 49 nonfoil | 40K 49★ foil |
| retail | 119193 | 【サージ・Foil】(141)《シスター・ホスピタラー/Sister Hospitaller》[40K-SF] 金R | 40K 141 nonfoil | 40K 141★ foil |
| retail | 119125 | 【サージ・Foil】(073)《ブラッドサースター/Bloodthirster》[40K-SF] 赤R | 40K 73 nonfoil | 40K 73★ foil |
| retail | 119116 | 【サージ・Foil】(064)《トゥームブレイド/Tomb Blade》[40K-SF] 黒R | 40K 64 nonfoil | 40K 64★ foil |
| retail | 119077 | 【サージ・Foil】(025)《シカリアン・インフィルトレイター/Sicarian Infiltrator》[40K-SF] 青U | 40K 25 nonfoil | 40K 25★ foil |
| retail | 119218 | 【サージ・Foil】(166)《久遠なる栄光の笏/Sceptre of Eternal Glory》[40K-SF] 茶R | 40K 166 nonfoil | 40K 166★ foil |
| retail | 119083 | 【サージ・Foil】(031)《ブライトグレネード/Blight Grenade》[40K-SF] 黒R | 40K 31 nonfoil | 40K 31★ foil |
| retail | 119174 | 【サージ・Foil】(122)《肉体は脆い/The Flesh Is Weak》[40K-SF] 金R | 40K 122 nonfoil | 40K 122★ foil |
| retail | 119161 | 【サージ・Foil】(109)《キャリダス・アサシン/Callidus Assassin》[40K-SF] 金R | 40K 109 nonfoil | 40K 109★ foil |
| retail | 119071 | 【サージ・Foil】(019)《ヴェクシルス・プラエトール/Vexilus Praetor》[40K-SF] 白R | 40K 19 nonfoil | 40K 19★ foil |
| retail | 119189 | 【サージ・Foil】(137)《プライマリス・チャプレイン/Primaris Chaplain》[40K-SF] 金U | 40K 137 nonfoil | 40K 137★ foil |
| retail | 119084 | 【サージ・Foil】(032)《クロノマンサー/Chronomancer》[40K-SF] 黒R | 40K 32 nonfoil | 40K 32★ foil |
| retail | 119126 | 【サージ・Foil】(074)《ケイオス・ターミネイター・ロード/Chaos Terminator Lord》[40K-SF] 赤U | 40K 74 nonfoil | 40K 74★ foil |
| retail | 119108 | 【サージ・Foil】(056)《虚ろの竜のシャード/Shard of the Void Dragon》[40K-SF] 黒R | 40K 56 nonfoil | 40K 56★ foil |
| retail | 119194 | 【サージ・Foil】(142)《シスター・リペンティア/Sister Repentia》[40K-SF] 金R | 40K 142 nonfoil | 40K 142★ foil |
| retail | 119124 | 【サージ・Foil】(072)《ブラッドクラッシャー・オヴ・コーン/Bloodcrusher of Khorne》[40K-SF] 赤U | 40K 72 nonfoil | 40K 72★ foil |
| retail | 119177 | 【サージ・Foil】(125)《ヘルブルート/Helbrute》[40K-SF] 金R | 40K 125 nonfoil | 40K 125★ foil |
| retail | 119172 | 【サージ・Foil】(120)《究極浄化/Exterminatus》[40K-SF] 金R | 40K 120 nonfoil | 40K 120★ foil |
| retail | 119212 | 【サージ・Foil】(160)《ナイト・パラディン/Knight Paladin》[40K-SF] 茶R | 40K 160 nonfoil | 40K 160★ foil |
| retail | 119146 | 【サージ・Foil】(094)《リクター/Lictor》[40K-SF] 緑R | 40K 94 nonfoil | 40K 94★ foil |
| retail | 119089 | 【サージ・Foil】(037)《イルミノール・スゼラス/Illuminor Szeras》[40K-SF] 黒R | 40K 37 nonfoil | 40K 37★ foil |
| retail | 119122 | 【サージ・Foil】(070)《アコライト・ハイブリッド/Acolyte Hybrid》[40K-SF] 赤U | 40K 70 nonfoil | 40K 70★ foil |
| retail | 119208 | 【サージ・Foil】(156)《ゴーストアーク/Ghost Ark》[40K-SF] 茶R | 40K 156 nonfoil | 40K 156★ foil |
| retail | 119323 | 【サージ・Foil】(283)《名誉の記念像/Memorial to Glory》[40K-SF] 土地U | 40K 283 nonfoil | 40K 283★ foil |
| retail | 119155 | 【サージ・Foil】(103)《タイラント・ガード/Tyrant Guard》[40K-SF] 緑R | 40K 103 nonfoil | 40K 103★ foil |
| retail | 119183 | 【サージ・Foil】(131)《赤きマグヌス/Magnus the Red》[40K-SF] 金R | 40K 131 nonfoil | 40K 131★ foil |
| retail | 119162 | 【サージ・Foil】(110)《ケイオス・ディファイラー/Chaos Defiler》[40K-SF] 金R | 40K 110 nonfoil | 40K 110★ foil |
| retail | 119184 | 【サージ・Foil】(132)《マランスロープ/Malanthrope》[40K-SF] 金R | 40K 132 nonfoil | 40K 132★ foil |
| retail | 119123 | 【サージ・Foil】(071)《アスパイアリング・チャンピオン/Aspiring Champion》[40K-SF] 赤R | 40K 71 nonfoil | 40K 71★ foil |
| retail | 119151 | 【サージ・Foil】(099)《ターマガント・スウォーム/Termagant Swarm》[40K-SF] 緑R | 40K 99 nonfoil | 40K 99★ foil |
| retail | 119144 | 【サージ・Foil】(092)《バイオタイタンの司祭/Hierophant Bio-Titan》[40K-SF] 緑R | 40K 92 nonfoil | 40K 92★ foil |
| retail | 119235 | 【サージ・Foil】(195)《胆汁病/Bile Blight》[40K-SF] 黒U | 40K 195 nonfoil | 40K 195★ foil |
| retail | 119061 | 【サージ・Foil】(009)《恐怖を知らざる者に/And They Shall Know No Fear》[40K-SF] 白U | 40K 9 nonfoil | 40K 9★ foil |
| retail | 119150 | 【サージ・Foil】(098)《スポロシスト/Sporocyst》[40K-SF] 緑R | 40K 98 nonfoil | 40K 98★ foil |
| retail | 118751 | 【サージ・Foil】(004)《スウォームロード/The Swarmlord》[40K-SF] 金R | 40K 176 foil | 40K 4 foil |
| retail | 119109 | 【サージ・Foil】(057)《スコーペク・デストロイヤー/Skorpekh Destroyer》[40K-SF] 黒U | 40K 57 nonfoil | 40K 57★ foil |
| retail | 119075 | 【サージ・Foil】(023)《ヘラルド・オヴ・ティーンチ/Heralds of Tzeentch》[40K-SF] 青U | 40K 23 nonfoil | 40K 23★ foil |
| retail | 119062 | 【サージ・Foil】(010)《生ける聖人、セレスティン/Celestine, the Living Saint》[40K-SF] 白R | 40K 10 nonfoil | 40K 10★ foil |
| retail | 119278 | 【サージ・Foil】(238)《永遠溢れの杯/Everflowing Chalice》[40K-SF] 茶R | 40K 238 nonfoil | 40K 238★ foil |
| retail | 119249 | 【サージ・Foil】(209)《戦嵐のうねり/Warstorm Surge》[40K-SF] 赤R | 40K 209 nonfoil | 40K 209★ foil |
| retail | 119064 | 【サージ・Foil】(012)《皇帝の為に！/For the Emperor!》[40K-SF] 白R | 40K 12 nonfoil | 40K 12★ foil |
| retail | 119093 | 【サージ・Foil】(041)《総魔長、モータリオン/Mortarion, Daemon Primarch》[40K-SF] 黒R | 40K 41 nonfoil | 40K 41★ foil |
| retail | 119169 | 【サージ・Foil】(117)《ドラクニィエン/Drach'Nyen》[40K-SF] 金R | 40K 117 nonfoil | 40K 117★ foil |
| retail | 119195 | 【サージ・Foil】(143)《トライゴン・プライム/Trygon Prime》[40K-SF] 金U | 40K 143 nonfoil | 40K 143★ foil |
| retail | 119201 | 【サージ・Foil】(149)《ゾアンスロープ/Zoanthrope》[40K-SF] 金R | 40K 149 nonfoil | 40K 149★ foil |
| retail | 119252 | 【サージ・Foil】(212)《死の存在/Death's Presence》[40K-SF] 緑R | 40K 212 nonfoil | 40K 212★ foil |
| retail | 119133 | 【サージ・Foil】(081)《銀河を焔羅のままに/Let the Galaxy Burn》[40K-SF] 赤R | 40K 81 nonfoil | 40K 81★ foil |
| retail | 119216 | 【サージ・Foil】(164)《リデンプター・ドレッドノート/Redemptor Dreadnought》[40K-SF] 茶R | 40K 164 nonfoil | 40K 164★ foil |
| retail | 119152 | 【サージ・Foil】(100)《ターヴィゴン/Tervigon》[40K-SF] 緑R | 40K 100 nonfoil | 40K 100★ foil |
| retail | 119076 | 【サージ・Foil】(024)《ロード・オヴ・チェンジ/Lord of Change》[40K-SF] 青R | 40K 24 nonfoil | 40K 24★ foil |
| retail | 119246 | 【サージ・Foil】(206)《炎の中の過去/Past in Flames》[40K-SF] 赤R | 40K 206 nonfoil | 40K 206★ foil |
| retail | 119215 | 【サージ・Foil】(163)《リーヴァー・タイタン/Reaver Titan》[40K-SF] 茶R | 40K 163 nonfoil | 40K 163★ foil |
| retail | 119207 | 【サージ・Foil】(155)《クリプトスロール/Cryptothrall》[40K-SF] 茶R | 40K 155 nonfoil | 40K 155★ foil |
| retail | 119138 | 【サージ・Foil】(086)《アベラント/Aberrant》[40K-SF] 緑U | 40K 86 nonfoil | 40K 86★ foil |
| retail | 119259 | 【サージ・Foil】(219)《はびこり/Overgrowth》[40K-SF] 緑C | 40K 219 nonfoil | 40K 219★ foil |
| retail | 119118 | 【サージ・Foil】(066)《トライアーク・プラエトリアン/Triarch Praetorian》[40K-SF] 黒U | 40K 66 nonfoil | 40K 66★ foil |
| retail | 119164 | 【サージ・Foil】(112)《コミッサー・セヴェリナ・レイン/Commissar Severina Raine》[40K-SF] 金R | 40K 112 nonfoil | 40K 112★ foil |
| retail | 119134 | 【サージ・Foil】(082)《ノイズマリーン/Noise Marine》[40K-SF] 赤U | 40K 82 nonfoil | 40K 82★ foil |
| retail | 119073 | 【サージ・Foil】(021)《ジーンスティーラー・ローカス/Genestealer Locus》[40K-SF] 青U | 40K 21 nonfoil | 40K 21★ foil |
| retail | 119187 | 【サージ・Foil】(135)《ネイヤム・シャイ・ムラド/Neyam Shai Murad》[40K-SF] 金R | 40K 135 nonfoil | 40K 135★ foil |
| retail | 119092 | 【サージ・Foil】(040)《アバドンの執行/Mandate of Abaddon》[40K-SF] 黒R | 40K 40 nonfoil | 40K 40★ foil |
| retail | 119167 | 【サージ・Foil】(115)《恐怖の武器、デスリーパー/Deathleaper, Terror Weapon》[40K-SF] 金R | 40K 115 nonfoil | 40K 115★ foil |
| retail | 119157 | 【サージ・Foil】(105)《アタラン・ジャッカル/Atalan Jackal》[40K-SF] 金R | 40K 105 nonfoil | 40K 105★ foil |
| retail | 119181 | 【サージ・Foil】(129)《ロスト・アンド・ダムド/The Lost and the Damned》[40K-SF] 金U | 40K 129 nonfoil | 40K 129★ foil |
| retail | 119115 | 【サージ・Foil】(063)《彼らの数は兵団に値する/Their Number Is Legion》[40K-SF] 黒R | 40K 63 nonfoil | 40K 63★ foil |
| retail | 119074 | 【サージ・Foil】(022)《ジーンスティーラー・パトリアーク/Genestealer Patriarch》[40K-SF] 青R | 40K 22 nonfoil | 40K 22★ foil |
| retail | 119153 | 【サージ・Foil】(101)《トキシクレイン/Toxicrene》[40K-SF] 緑R | 40K 101 nonfoil | 40K 101★ foil |
| retail | 119209 | 【サージ・Foil】(157)《黄金の玉座/The Golden Throne》[40K-SF] 茶R | 40K 157 nonfoil | 40K 157★ foil |
| retail | 119251 | 【サージ・Foil】(211)《耕作/Cultivate》[40K-SF] 緑C | 40K 211 nonfoil | 40K 211★ foil |
| retail | 119147 | 【サージ・Foil】(095)《ネクソス/Nexos》[40K-SF] 緑R | 40K 95 nonfoil | 40K 95★ foil |
| retail | 119099 | 【サージ・Foil】(047)《プレーグ・ドローン/Plague Drone》[40K-SF] 黒R | 40K 47 nonfoil | 40K 47★ foil |
| retail | 119219 | 【サージ・Foil】(167)《サンダーホーク・ガンシップ/Thunderhawk Gunship》[40K-SF] 茶R | 40K 167 nonfoil | 40K 167★ foil |
| retail | 119182 | 【サージ・Foil】(130)《永劫なるルシウス/Lucius the Eternal》[40K-SF] 金R | 40K 130 nonfoil | 40K 130★ foil |
| retail | 119191 | 【サージ・Foil】(139)《禍つ神々/The Ruinous Powers》[40K-SF] 金R | 40K 139 nonfoil | 40K 139★ foil |
| retail | 119072 | 【サージ・Foil】(020)《ゼフィリム/Zephyrim》[40K-SF] 白R | 40K 20 nonfoil | 40K 20★ foil |
| retail | 119173 | 【サージ・Foil】(121)《第一次ティラン戦役/The First Tyrannic War》[40K-SF] 金R | 40K 121 nonfoil | 40K 121★ foil |
| retail | 119107 | 【サージ・Foil】(055)《夜をもたらすもののシャード/Shard of the Nightbringer》[40K-SF] 黒R | 40K 55 nonfoil | 40K 55★ foil |
| retail | 119247 | 【サージ・Foil】(207)《余韻/Reverberate》[40K-SF] 赤R | 40K 207 nonfoil | 40K 207★ foil |
| retail | 119175 | 【サージ・Foil】(123)《ガーゴイルの戦群/Gargoyle Flock》[40K-SF] 金R | 40K 123 nonfoil | 40K 123★ foil |
| retail | 119214 | 【サージ・Foil】(162)《ナイトサイズ/Night Scythe》[40K-SF] 茶U | 40K 162 nonfoil | 40K 162★ foil |
| retail | 119067 | 【サージ・Foil】(015)《スペースマリーン・スカウト/Space Marine Scout》[40K-SF] 白U | 40K 15 nonfoil | 40K 15★ foil |
| retail | 119347 | 【サージ・Foil】(307)《島/Island》[40K-SF] 土地 | 40K 307 nonfoil | 40K 307★ foil |
| retail | 119178 | 【サージ・Foil】(126)《ホルスの大逆/The Horus Heresy》[40K-SF] 金R | 40K 126 nonfoil | 40K 126★ foil |
| retail | 119237 | 【サージ・Foil】(197)《暗黒/Darkness》[40K-SF] 黒C | 40K 197 nonfoil | 40K 197★ foil |
| retail | 119166 | 【サージ・Foil】(114)《サイバネティカ・データスミス/Cybernetica Datasmith》[40K-SF] 金R | 40K 114 nonfoil | 40K 114★ foil |
| retail | 119300 | 【サージ・Foil】(260)《不安定なオベリスク/Unstable Obelisk》[40K-SF] 茶C | 40K 260 nonfoil | 40K 260★ foil |
| retail | 119276 | 【サージ・Foil】(236)《頭蓋囲い/Cranial Plating》[40K-SF] 茶U | 40K 236 nonfoil | 40K 236★ foil |
| retail | 119096 | 【サージ・Foil】(044)《ナーグルの徴兵/Nurgle's Conscription》[40K-SF] 黒R | 40K 44 nonfoil | 40K 44★ foil |
| retail | 119336 | 【サージ・Foil】(296)《急流の崖/Swiftwater Cliffs》[40K-SF] 土地C | 40K 296 nonfoil | 40K 296★ foil |
| retail | 119113 | 【サージ・Foil】(061)《テクノマンサー/Technomancer》[40K-SF] 黒R | 40K 61 nonfoil | 40K 61★ foil |
| retail | 119351 | 【サージ・Foil】(311)《沼/Swamp》[40K-SF] 土地 | 40K 311 nonfoil | 40K 311★ foil |
| retail | 119128 | 【サージ・Foil】(076)《エグゾクライン/Exocrine》[40K-SF] 赤R | 40K 76 nonfoil | 40K 76★ foil |
| retail | 119131 | 【サージ・Foil】(079)《裏切者、カーン/Khârn the Betrayer》[40K-SF] 赤R | 40K 79 nonfoil | 40K 79★ foil |
| retail | 119154 | 【サージ・Foil】(102)《ティラニッドの侵略/Tyranid Invasion》[40K-SF] 緑U | 40K 102 nonfoil | 40K 102★ foil |
| retail | 119141 | 【サージ・Foil】(089)《ブルードロード/Broodlord》[40K-SF] 緑R | 40K 89 nonfoil | 40K 89★ foil |
| retail | 119302 | 【サージ・Foil】(262)《旅人のガラクタ/Wayfarer's Bauble》[40K-SF] 茶C | 40K 262 nonfoil | 40K 262★ foil |
| retail | 119333 | 【サージ・Foil】(293)《磨かれたやせ地/Scoured Barrens》[40K-SF] 土地C | 40K 293 nonfoil | 40K 293★ foil |
| retail | 119203 | 【サージ・Foil】(151)《カノプテック・スパイダー/Canoptek Spyder》[40K-SF] 茶R | 40K 151 nonfoil | 40K 151★ foil |
| retail | 119130 | 【サージ・Foil】(078)《キーパー・オヴ・シークレット/Keeper of Secrets》[40K-SF] 赤R | 40K 78 nonfoil | 40K 78★ foil |
| retail | 119097 | 【サージ・Foil】(045)《ナーグルの腐蝕/Nurgle's Rot》[40K-SF] 黒U | 40K 45 nonfoil | 40K 45★ foil |
| retail | 119140 | 【サージ・Foil】(088)《ボーン・サーベル/Bone Sabres》[40K-SF] 緑R | 40K 88 nonfoil | 40K 88★ foil |
| retail | 119103 | 【サージ・Foil】(051)《サイコマンサー/Psychomancer》[40K-SF] 黒U | 40K 51 nonfoil | 40K 51★ foil |
| retail | 119110 | 【サージ・Foil】(058)《スコーペク・ロード/Skorpekh Lord》[40K-SF] 黒R | 40K 58 nonfoil | 40K 58★ foil |
| retail | 119242 | 【サージ・Foil】(202)《生ける屍/Living Death》[40K-SF] 黒R | 40K 202 nonfoil | 40K 202★ foil |
| retail | 119185 | 【サージ・Foil】(133)《モウロック/Mawloc》[40K-SF] 金R | 40K 133 nonfoil | 40K 133★ foil |
| retail | 119296 | 【サージ・Foil】(256)《聖列のタリスマン/Talisman of Hierarchy》[40K-SF] 茶U | 40K 256 nonfoil | 40K 256★ foil |
| retail | 119255 | 【サージ・Foil】(215)《硬化した鱗/Hardened Scales》[40K-SF] 緑R | 40K 215 nonfoil | 40K 215★ foil |
| retail | 119080 | 【サージ・Foil】(028)《放浪者、アンラキール/Anrakyr the Traveller》[40K-SF] 黒R | 40K 28 nonfoil | 40K 28★ foil |
| retail | 119277 | 【サージ・Foil】(237)《終わりなき地図帳/Endless Atlas》[40K-SF] 茶R | 40K 237 nonfoil | 40K 237★ foil |
| retail | 119159 | 【サージ・Foil】(107)《帝国の誕生/Birth of the Imperium》[40K-SF] 金R | 40K 107 nonfoil | 40K 107★ foil |
| retail | 119283 | 【サージ・Foil】(243)《記憶の仮面/Mask of Memory》[40K-SF] 茶U | 40K 243 nonfoil | 40K 243★ foil |
| retail | 119306 | 【サージ・Foil】(266)《やせた原野/Barren Moor》[40K-SF] 土地U | 40K 266 nonfoil | 40K 266★ foil |
| retail | 119334 | 【サージ・Foil】(294)《広漠なるスカイクラウド/Skycloud Expanse》[40K-SF] 土地R | 40K 294 nonfoil | 40K 294★ foil |
| retail | 119236 | 【サージ・Foil】(196)《暗黒の儀式/Dark Ritual》[40K-SF] 黒C | 40K 196 nonfoil | 40K 196★ foil |
| retail | 119294 | 【サージ・Foil】(254)《威圧のタリスマン/Talisman of Dominance》[40K-SF] 茶U | 40K 254 nonfoil | 40K 254★ foil |
| retail | 119269 | 【サージ・Foil】(229)《秘儀の印鑑/Arcane Signet》[40K-SF] 茶C | 40K 229 nonfoil | 40K 229★ foil |
| retail | 119291 | 【サージ・Foil】(251)《太陽の指輪/Sol Ring》[40K-SF] 茶U | 40K 251 nonfoil | 40K 251★ foil |
| retail | 119320 | 【サージ・Foil】(280)《忘れられた洞窟/Forgotten Cave》[40K-SF] 土地C | 40K 280 nonfoil | 40K 280★ foil |
| retail | 119303 | 【サージ・Foil】(263)《摩滅したパワーストーン/Worn Powerstone》[40K-SF] 茶U | 40K 263 nonfoil | 40K 263★ foil |
| retail | 119243 | 【サージ・Foil】(203)《もぎとり/Mutilate》[40K-SF] 黒R | 40K 203 nonfoil | 40K 203★ foil |
| retail | 119213 | 【サージ・Foil】(161)《ネクロン・モノリス/Necron Monolith》[40K-SF] 茶R | 40K 161 nonfoil | 40K 161★ foil |
| retail | 119230 | 【サージ・Foil】(190)《剣を鍬に/Swords to Plowshares》[40K-SF] 白U | 40K 190 nonfoil | 40K 190★ foil |
| retail | 119297 | 【サージ・Foil】(257)《耽溺のタリスマン/Talisman of Indulgence》[40K-SF] 茶U | 40K 257 nonfoil | 40K 257★ foil |
| retail | 119165 | 【サージ・Foil】(113)《中隊の司令/Company Commander》[40K-SF] 金R | 40K 113 nonfoil | 40K 113★ foil |
| retail | 119305 | 【サージ・Foil】(265)《灰のやせ地/Ash Barrens》[40K-SF] 土地U | 40K 265 nonfoil | 40K 265★ foil |
| retail | 119312 | 【サージ・Foil】(272)《統率の塔/Command Tower》[40K-SF] 土地C | 40K 272 nonfoil | 40K 272★ foil |
| retail | 119244 | 【サージ・Foil】(204)《冒涜の行動/Blasphemous Act》[40K-SF] 赤R | 40K 204 nonfoil | 40K 204★ foil |
| retail | 119289 | 【サージ・Foil】(249)《太陽の指輪/Sol Ring》[40K-SF] 茶U | 40K 249 nonfoil | 40K 249★ foil |
| retail | 119298 | 【サージ・Foil】(258)《発展のタリスマン/Talisman of Progress》[40K-SF] 茶U | 40K 258 nonfoil | 40K 258★ foil |
| retail | 119245 | 【サージ・Foil】(205)《混沌のねじれ/Chaos Warp》[40K-SF] 赤R | 40K 205 nonfoil | 40K 205★ foil |
| retail | 119241 | 【サージ・Foil】(201)《喉首狙い/Go for the Throat》[40K-SF] 黒C | 40K 201 nonfoil | 40K 201★ foil |
| retail | 119274 | 【サージ・Foil】(234)《統率者の宝球/Commander's Sphere》[40K-SF] 茶C | 40K 234 nonfoil | 40K 234★ foil |
| retail | 119281 | 【サージ・Foil】(241)《通報の角笛/Herald's Horn》[40K-SF] 茶U | 40K 241 nonfoil | 40K 241★ foil |
| retail | 119285 | 【サージ・Foil】(245)《精神石/Mind Stone》[40K-SF] 茶U | 40K 245 nonfoil | 40K 245★ foil |
| retail | 119348 | 【サージ・Foil】(308)《島/Island》[40K-SF] 土地 | 40K 308 nonfoil | 40K 308★ foil |
| retail | 119272 | 【サージ・Foil】(232)《彩色の灯籠/Chromatic Lantern》[40K-SF] 茶R | 40K 232 nonfoil | 40K 232★ foil |
| retail | 119355 | 【サージ・Foil】(315)《山/Mountain》[40K-SF] 土地 | 40K 315 nonfoil | 40K 315★ foil |
| retail | 119088 | 【サージ・Foil】(036)《ヘックスマーク・デストロイヤー/Hexmark Destroyer》[40K-SF] 黒U | 40K 36 nonfoil | 40K 36★ foil |
| retail | 119257 | 【サージ・Foil】(217)《鼓舞する呼び声/Inspiring Call》[40K-SF] 緑U | 40K 217 nonfoil | 40K 217★ foil |
| retail | 119091 | 【サージ・Foil】(039)《リッチーガード/Lychguard》[40K-SF] 黒R | 40K 39 nonfoil | 40K 39★ foil |
| retail | 119357 | 【サージ・Foil】(317)《森/Forest》[40K-SF] 土地 | 40K 317 nonfoil | 40K 317★ foil |
| retail | 119349 | 【サージ・Foil】(309)《島/Island》[40K-SF] 土地 | 40K 309 nonfoil | 40K 309★ foil |
| retail | 119066 | 【サージ・Foil】(014)《スペースマリーン・デヴァステイター/Space Marine Devastator》[40K-SF] 白R | 40K 14 nonfoil | 40K 14★ foil |
| retail | 119137 | 【サージ・Foil】(085)《シーカー・オヴ・スラーネッシュ/Seeker of Slaanesh》[40K-SF] 赤U | 40K 85 nonfoil | 40K 85★ foil |
| retail | 119206 | 【サージ・Foil】(154)《結集せし支配碑/Convergence of Dominion》[40K-SF] 茶R | 40K 154 nonfoil | 40K 154★ foil |
| retail | 119314 | 【サージ・Foil】(274)《ダークウォーターの地下墓地/Darkwater Catacombs》[40K-SF] 土地R | 40K 274 nonfoil | 40K 274★ foil |
| retail | 119253 | 【サージ・Foil】(213)《探検/Explore》[40K-SF] 緑C | 40K 213 nonfoil | 40K 213★ foil |
| retail | 119234 | 【サージ・Foil】(194)《不穏の標/Beacon of Unrest》[40K-SF] 黒R | 40K 194 nonfoil | 40K 194★ foil |
| retail | 119293 | 【サージ・Foil】(253)《独創のタリスマン/Talisman of Creativity》[40K-SF] 茶U | 40K 253 nonfoil | 40K 253★ foil |
| retail | 119196 | 【サージ・Foil】(144)《ティラニッド・ハリダン/Tyranid Harridan》[40K-SF] 金R | 40K 144 nonfoil | 40K 144★ foil |
| retail | 119340 | 【サージ・Foil】(300)《邪神の寺院/Temple of the False God》[40K-SF] 土地U | 40K 300 nonfoil | 40K 300★ foil |
| retail | 119329 | 【サージ・Foil】(289)《港町/Port Town》[40K-SF] 土地R | 40K 289 nonfoil | 40K 289★ foil |
| retail | 119307 | 【サージ・Foil】(267)《誘惑の洞窟/Cave of Temptation》[40K-SF] 土地C | 40K 267 nonfoil | 40K 267★ foil |
| retail | 119225 | 【サージ・Foil】(185)《偽計/Entrapment Maneuver》[40K-SF] 白R | 40K 185 nonfoil | 40K 185★ foil |
| retail | 119188 | 【サージ・Foil】(136)《ピンクのホラー/Pink Horror》[40K-SF] 金R | 40K 136 nonfoil | 40K 136★ foil |
| retail | 119354 | 【サージ・Foil】(314)《沼/Swamp》[40K-SF] 土地 | 40K 314 nonfoil | 40K 314★ foil |
| retail | 119085 | 【サージ・Foil】(033)《クリプテック/Cryptek》[40K-SF] 黒R | 40K 33 nonfoil | 40K 33★ foil |
| retail | 119327 | 【サージ・Foil】(287)《祖先の道/Path of Ancestry》[40K-SF] 土地C | 40K 287 nonfoil | 40K 287★ foil |
| retail | 119322 | 【サージ・Foil】(282)《獲物道/Game Trail》[40K-SF] 土地R | 40K 282 nonfoil | 40K 282★ foil |
| retail | 119079 | 【サージ・Foil】(027)《ヴァンガード・サプレッサー/Vanguard Suppressor》[40K-SF] 青R | 40K 27 nonfoil | 40K 27★ foil |
| retail | 119265 | 【サージ・Foil】(225)《屈辱/Mortify》[40K-SF] 金U | 40K 225 nonfoil | 40K 225★ foil |
| retail | 119316 | 【サージ・Foil】(276)《陰鬱な僻地/Dismal Backwater》[40K-SF] 土地C | 40K 276 nonfoil | 40K 276★ foil |
| retail | 119261 | 【サージ・Foil】(221)《瀝青破/Bituminous Blast》[40K-SF] 金U | 40K 221 nonfoil | 40K 221★ foil |
| retail | 119301 | 【サージ・Foil】(261)《旅人のガラクタ/Wayfarer's Bauble》[40K-SF] 茶C | 40K 261 nonfoil | 40K 261★ foil |
| retail | 119136 | 【サージ・Foil】(084)《スクリーマーキラー/Screamer-Killer》[40K-SF] 赤R | 40K 84 nonfoil | 40K 84★ foil |
| retail | 119346 | 【サージ・Foil】(306)《平地/Plains》[40K-SF] 土地 | 40K 306 nonfoil | 40K 306★ foil |
| retail | 119328 | 【サージ・Foil】(288)《汚染されたぬかるみ/Polluted Mire》[40K-SF] 土地C | 40K 288 nonfoil | 40K 288★ foil |
| retail | 119223 | 【サージ・Foil】(183)《集団的努力/Collective Effort》[40K-SF] 白R | 40K 183 nonfoil | 40K 183★ foil |
| retail | 119344 | 【サージ・Foil】(304)《手付かずの領土/Unclaimed Territory》[40K-SF] 土地U | 40K 304 nonfoil | 40K 304★ foil |
| retail | 119186 | 【サージ・Foil】(134)《ミュータリス・ヴォーテックスビースト/Mutalith Vortex Beast》[40K-SF] 金R | 40K 134 nonfoil | 40K 134★ foil |
| retail | 119264 | 【サージ・Foil】(224)《外殻貫通/Hull Breach》[40K-SF] 金U | 40K 224 nonfoil | 40K 224★ foil |
| retail | 119222 | 【サージ・Foil】(182)《拠点の守備兵/Bastion Protector》[40K-SF] 白R | 40K 182 nonfoil | 40K 182★ foil |
| retail | 119142 | 【サージ・Foil】(090)《クラマヴァス/Clamavus》[40K-SF] 緑R | 40K 90 nonfoil | 40K 90★ foil |
| retail | 119227 | 【サージ・Foil】(187)《報いの時/Hour of Reckoning》[40K-SF] 白R | 40K 187 nonfoil | 40K 187★ foil |
| retail | 119315 | 【サージ・Foil】(275)《栄光の砂漠/Desert of the Glorified》[40K-SF] 土地C | 40K 275 nonfoil | 40K 275★ foil |
| retail | 119233 | 【サージ・Foil】(193)《偵察任務/Reconnaissance Mission》[40K-SF] 青U | 40K 193 nonfoil | 40K 193★ foil |
| retail | 119353 | 【サージ・Foil】(313)《沼/Swamp》[40K-SF] 土地 | 40K 313 nonfoil | 40K 313★ foil |
| retail | 119262 | 【サージ・Foil】(222)《狩りの仕込み/Bred for the Hunt》[40K-SF] 金U | 40K 222 nonfoil | 40K 222★ foil |
| retail | 119326 | 【サージ・Foil】(286)《オパールの宮殿/Opal Palace》[40K-SF] 土地C | 40K 286 nonfoil | 40K 286★ foil |
| retail | 119319 | 【サージ・Foil】(279)《凶兆の廃墟/Foreboding Ruins》[40K-SF] 土地R | 40K 279 nonfoil | 40K 279★ foil |
| retail | 119120 | 【サージ・Foil】(068)《ヴェノムクローラー/Venomcrawler》[40K-SF] 黒R | 40K 68 nonfoil | 40K 68★ foil |
| retail | 119127 | 【サージ・Foil】(075)《ダークアポスル/Dark Apostle》[40K-SF] 赤R | 40K 75 nonfoil | 40K 75★ foil |
| retail | 119321 | 【サージ・Foil】(281)《開拓地の野営地/Frontier Bivouac》[40K-SF] 土地U | 40K 281 nonfoil | 40K 281★ foil |
| retail | 119263 | 【サージ・Foil】(223)《現実の否定/Deny Reality》[40K-SF] 金C | 40K 223 nonfoil | 40K 223★ foil |
| retail | 119132 | 【サージ・Foil】(080)《ナイト・ランペイジャー/Knight Rampager》[40K-SF] 赤R | 40K 80 nonfoil | 40K 80★ foil |
| retail | 119068 | 【サージ・Foil】(016)《サンダーウルフ・キャバルリー/Thunderwolf Cavalry》[40K-SF] 白U | 40K 16 nonfoil | 40K 16★ foil |
| retail | 119250 | 【サージ・Foil】(210)《豊穣/Abundance》[40K-SF] 緑R | 40K 210 nonfoil | 40K 210★ foil |
| retail | 119339 | 【サージ・Foil】(299)《神秘の神殿/Temple of Mystery》[40K-SF] 土地R | 40K 299 nonfoil | 40K 299★ foil |
| retail | 119338 | 【サージ・Foil】(298)《天啓の神殿/Temple of Epiphany》[40K-SF] 土地R | 40K 298 nonfoil | 40K 298★ foil |
| retail | 119337 | 【サージ・Foil】(297)《奔放の神殿/Temple of Abandon》[40K-SF] 土地R | 40K 297 nonfoil | 40K 297★ foil |
| retail | 119332 | 【サージ・Foil】(292)《岩だらけの高地/Rugged Highlands》[40K-SF] 土地C | 40K 292 nonfoil | 40K 292★ foil |
| retail | 119119 | 【サージ・Foil】(067)《トライアーク・ストーカー/Triarch Stalker》[40K-SF] 黒R | 40K 67 nonfoil | 40K 67★ foil |
| retail | 119335 | 【サージ・Foil】(295)《窪み渓谷/Sunken Hollow》[40K-SF] 土地R | 40K 295 nonfoil | 40K 295★ foil |
| retail | 119238 | 【サージ・Foil】(198)《苦痛の命令/Decree of Pain》[40K-SF] 黒R | 40K 198 nonfoil | 40K 198★ foil |
| retail | 119198 | 【サージ・Foil】(146)《ツァーンゴール・シャーマン/Tzaangor Shaman》[40K-SF] 金R | 40K 146 nonfoil | 40K 146★ foil |
| retail | 119180 | 【サージ・Foil】(128)《殺せ！潰せ！燃やせ！/Kill! Maim! Burn!》[40K-SF] 金R | 40K 128 nonfoil | 40K 128★ foil |
| retail | 119356 | 【サージ・Foil】(316)《山/Mountain》[40K-SF] 土地 | 40K 316 nonfoil | 40K 316★ foil |
| retail | 119352 | 【サージ・Foil】(312)《沼/Swamp》[40K-SF] 土地 | 40K 312 nonfoil | 40K 312★ foil |
| retail | 119350 | 【サージ・Foil】(310)《沼/Swamp》[40K-SF] 土地 | 40K 310 nonfoil | 40K 310★ foil |
| retail | 119343 | 【サージ・Foil】(303)《平穏な入り江/Tranquil Cove》[40K-SF] 土地C | 40K 303 nonfoil | 40K 303★ foil |
| retail | 119342 | 【サージ・Foil】(302)《茨森の滝/Thornwood Falls》[40K-SF] 土地C | 40K 302 nonfoil | 40K 302★ foil |
| retail | 119341 | 【サージ・Foil】(301)《広漠なる変幻地/Terramorphic Expanse》[40K-SF] 土地C | 40K 301 nonfoil | 40K 301★ foil |
| retail | 119330 | 【サージ・Foil】(290)《大草原の川/Prairie Stream》[40K-SF] 土地R | 40K 290 nonfoil | 40K 290★ foil |
| retail | 119324 | 【サージ・Foil】(284)《溶鉄の金屑場/Molten Slagheap》[40K-SF] 土地U | 40K 284 nonfoil | 40K 284★ foil |
| retail | 119317 | 【サージ・Foil】(277)《進化する未開地/Evolving Wilds》[40K-SF] 土地C | 40K 277 nonfoil | 40K 277★ foil |
| retail | 119311 | 【サージ・Foil】(271)《統率の塔/Command Tower》[40K-SF] 土地C | 40K 271 nonfoil | 40K 271★ foil |
| retail | 119309 | 【サージ・Foil】(269)《燃えがらの林間地/Cinder Glade》[40K-SF] 土地R | 40K 269 nonfoil | 40K 269★ foil |
| retail | 119308 | 【サージ・Foil】(268)《詰まった河口/Choked Estuary》[40K-SF] 土地R | 40K 268 nonfoil | 40K 268★ foil |
| retail | 119290 | 【サージ・Foil】(250)《太陽の指輪/Sol Ring》[40K-SF] 茶U | 40K 250 nonfoil | 40K 250★ foil |
| retail | 119266 | 【サージ・Foil】(226)《完全なる終わり/Utter End》[40K-SF] 金R | 40K 226 nonfoil | 40K 226★ foil |
| retail | 119258 | 【サージ・Foil】(218)《新たな地平/New Horizons》[40K-SF] 緑C | 40K 218 nonfoil | 40K 218★ foil |
| retail | 119229 | 【サージ・Foil】(189)《軍部政変/Martial Coup》[40K-SF] 白R | 40K 189 nonfoil | 40K 189★ foil |
| retail | 119226 | 【サージ・Foil】(186)《強者破り/Fell the Mighty》[40K-SF] 白R | 40K 186 nonfoil | 40K 186★ foil |
| retail | 119224 | 【サージ・Foil】(184)《前線への配備/Deploy to the Front》[40K-SF] 白R | 40K 184 nonfoil | 40K 184★ foil |
| retail | 119210 | 【サージ・Foil】(158)《ゴライアス・トラック/Goliath Truck》[40K-SF] 茶U | 40K 158 nonfoil | 40K 158★ foil |
| retail | 119190 | 【サージ・Foil】(138)《ラヴェナー/Ravener》[40K-SF] 金R | 40K 138 nonfoil | 40K 138★ foil |
| retail | 119170 | 【サージ・Foil】(118)《書記官位階のライブラリアン/Epistolary Librarian》[40K-SF] 金R | 40K 118 nonfoil | 40K 118★ foil |
| retail | 119143 | 【サージ・Foil】(091)《ハルスペックス/Haruspex》[40K-SF] 緑R | 40K 91 nonfoil | 40K 91★ foil |
| retail | 119100 | 【サージ・Foil】(048)《プラズマンサー/Plasmancer》[40K-SF] 黒U | 40K 48 nonfoil | 40K 48★ foil |
| retail | 119081 | 【サージ・Foil】(029)《特級贖罪者/Arco-Flagellant》[40K-SF] 黒R | 40K 29 nonfoil | 40K 29★ foil |
| retail | 119063 | 【サージ・Foil】(011)《人類の防衛者/Defenders of Humanity》[40K-SF] 白R | 40K 11 nonfoil | 40K 11★ foil |

## etched (129)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 127635 | 【エッチング・Foil】(1116)■ボーダーレス■《疫病造り師/Plaguecrafter》[SLD] 黒R | SLD 1116 nonfoil | SLD 1116 etched |
| retail | 101780 | 【エッチング・Foil】(289)■旧枠■《ラクドスの印鑑/Rakdos Signet》[SLD] 茶R | SLD 289 nonfoil | SLD 289 etched |
| retail | 125295 | 【エッチング・Foil】(1054)■旧枠■《耽溺のタリスマン/Talisman of Indulgence》[SLD] 茶R | SLD 1054 nonfoil | SLD 1054 etched |
| retail | 101783 | 【エッチング・Foil】(292)■旧枠■《ゴルガリの印鑑/Golgari Signet》[SLD] 茶R | SLD 292 nonfoil | SLD 292 etched |
| retail | 127631 | 【エッチング・Foil】(1114)■ボーダーレス■《屍肉喰らい/Carrion Feeder》[SLD] 黒R | SLD 1114 nonfoil | SLD 1114 etched |
| retail | 110213 | 【エッチング・Foil】(160)《グリセルブランド/Griselbrand》[SLD] 黒R | SLD 160 foil | SLD 160★ etched |
| retail | 101777 | 【エッチング・Foil】(286)■旧枠■《アゾリウスの印鑑/Azorius Signet》[SLD] 茶R | SLD 286 nonfoil | SLD 286 etched |
| retail | 101786 | 【エッチング・Foil】(295)■旧枠■《シミックの印鑑/Simic Signet》[SLD] 茶R | SLD 295 nonfoil | SLD 295 etched |
| retail | 110242 | 【エッチング・Foil】(320)■ボーダーレス■《太陽の化身、ギシャス/Gishath, Sun's Avatar》[SLD] 金R | SLD 320 nonfoil | SLD 320 etched |
| retail | 110240 | 【エッチング・Foil】(318)■ボーダーレス■《猪の祟神、イルハグ/Ilharg, the Raze-Boar》[SLD] 赤R | SLD 318 nonfoil | SLD 318 etched |
| retail | 127633 | 【エッチング・Foil】(1115)■ボーダーレス■《最後の審判/Doomsday》[SLD] 黒R | SLD 1115 nonfoil | SLD 1115 etched |
| retail | 101779 | 【エッチング・Foil】(288)■旧枠■《グルールの印鑑/Gruul Signet》[SLD] 茶R | SLD 288 nonfoil | SLD 288 etched |
| retail | 110237 | 【エッチング・Foil】(309)■ボーダーレス■《巻きつき蛇/Winding Constrictor》[SLD] 金R | SLD 309 nonfoil | SLD 309 etched |
| retail | 125297 | 【エッチング・Foil】(1056)■旧枠■《団結のタリスマン/Talisman of Unity》[SLD] 茶R | SLD 1056 nonfoil | SLD 1056 etched |
| retail | 101781 | 【エッチング・Foil】(290)■旧枠■《セレズニアの印鑑/Selesnya Signet》[SLD] 茶R | SLD 290 nonfoil | SLD 290 etched |
| retail | 101784 | 【エッチング・Foil】(293)■旧枠■《イゼットの印鑑/Izzet Signet》[SLD] 茶R | SLD 293 nonfoil | SLD 293 etched |
| retail | 101785 | 【エッチング・Foil】(294)■旧枠■《オルゾフの印鑑/Orzhov Signet》[SLD] 茶R | SLD 294 nonfoil | SLD 294 etched |
| retail | 125294 | 【エッチング・Foil】(1053)■旧枠■《威圧のタリスマン/Talisman of Dominance》[SLD] 茶R | SLD 1053 nonfoil | SLD 1053 etched |
| retail | 125300 | 【エッチング・Foil】(1059)■旧枠■《反発のタリスマン/Talisman of Resilience》[SLD] 茶R | SLD 1059 nonfoil | SLD 1059 etched |
| retail | 110238 | 【エッチング・Foil】(316)■ボーダーレス■《船団呑み/Fleet Swallower》[SLD] 青R | SLD 316 nonfoil | SLD 316 etched |
| retail | 101778 | 【エッチング・Foil】(287)■旧枠■《ディミーアの印鑑/Dimir Signet》[SLD] 茶R | SLD 287 nonfoil | SLD 287 etched |
| retail | 101782 | 【エッチング・Foil】(291)■旧枠■《ボロスの印鑑/Boros Signet》[SLD] 茶R | SLD 291 nonfoil | SLD 291 etched |
| retail | 110239 | 【エッチング・Foil】(317)■ボーダーレス■《ゴブリンの損壊名手/Goblin Trashmaster》[SLD] 赤R | SLD 317 nonfoil | SLD 317 etched |
| retail | 125298 | 【エッチング・Foil】(1057)■旧枠■《聖列のタリスマン/Talisman of Hierarchy》[SLD] 茶R | SLD 1057 nonfoil | SLD 1057 etched |
| retail | 127637 | 【エッチング・Foil】(1117)■ボーダーレス■《思考囲い/Thoughtseize》[SLD] 黒R | SLD 1117 nonfoil | SLD 1117 etched |
| retail | 125296 | 【エッチング・Foil】(1055)■旧枠■《衝動のタリスマン/Talisman of Impulse》[SLD] 茶R | SLD 1055 nonfoil | SLD 1055 etched |
| retail | 110315 | 【エッチング・Foil】(325)■フルアート■《冠雪の平地/Snow-Covered Plains》[SLD] 土地L | SLD 325 foil | SLD 325 etched |
| retail | 125301 | 【エッチング・Foil】(1060)■旧枠■《確信のタリスマン/Talisman of Conviction》[SLD] 茶R | SLD 1060 nonfoil | SLD 1060 etched |
| retail | 125292 | 【エッチング・Foil】(708)■旧枠■《友なる石/Fellwar Stone》[SLD] 茶R | SLD 708 nonfoil | SLD 708 etched |
| retail | 110236 | 【エッチング・Foil】(308)■ボーダーレス■《ティムールの剣歯虎/Temur Sabertooth》[SLD] 緑R | SLD 308 nonfoil | SLD 308 etched |
| retail | 110216 | 【エッチング・Foil】(163)《穢れた血、ラザケシュ/Razaketh, the Foulblooded》[SLD] 黒R | SLD 163 foil | SLD 163★ etched |
| retail | 110235 | 【エッチング・Foil】(307)■ボーダーレス■《草分けるアイベックス/Pathbreaker Ibex》[SLD] 緑R | SLD 307 nonfoil | SLD 307 etched |
| retail | 102002 | 【エッチング・Foil】(589)■旧枠■《秘儀の印鑑/Arcane Signet》[SLD] 茶R | SLD 589 nonfoil | SLD 589 etched |
| retail | 125302 | 【エッチング・Foil】(1061)■旧枠■《好奇のタリスマン/Talisman of Curiosity》[SLD] 茶R | SLD 1061 nonfoil | SLD 1061 etched |
| retail | 125299 | 【エッチング・Foil】(1058)■旧枠■《独創のタリスマン/Talisman of Creativity》[SLD] 茶R | SLD 1058 nonfoil | SLD 1058 etched |
| retail | 110233 | 【エッチング・Foil】(305)■ボーダーレス■《貪欲なチュパカブラ/Ravenous Chupacabra》[SLD] 黒R | SLD 305 nonfoil | SLD 305 etched |
| retail | 112548 | 【エッチング・Foil】(590)■ボーダーレス■《隠れ潜む鰐/Lurking Crocodile》[SLD] 緑R | SLD 590 nonfoil | SLD 590 etched |
| retail | 96817 | 【エッチング・Foil】(061)《成長のらせん/Growth Spiral》[STA-BF] 金R | STA 61 foil | STA 61 etched |
| retail | 96794 | 【エッチング・Foil】(038)《信仰無き物あさり/Faithless Looting》[STA-BF] 赤R | STA 38 foil | STA 38 etched |
| retail | 96796 | 【エッチング・Foil】(040)《高まる復讐心/Increasing Vengeance》[STA-BF] 赤R | STA 40 foil | STA 40 etched |
| retail | 96786 | 【エッチング・Foil】(030)《取り除き/Eliminate》[STA-BF] 黒U | STA 30 foil | STA 30 etched |
| retail | 96776 | 【エッチング・Foil】(020)《巧みな軍略/Strategic Planning》[STA-BF] 青U | STA 20 foil | STA 20 etched |
| retail | 96783 | 【エッチング・Foil】(027)《悪魔の教示者/Demonic Tutor》[STA-BF] 黒R | STA 27 foil | STA 27 etched |
| retail | 96774 | 【エッチング・Foil】(018)《否認/Negate》[STA-BF] 青U | STA 18 foil | STA 18 etched |
| retail | 96813 | 【エッチング・Foil】(057)《蛇皮のヴェール/Snakeskin Veil》[STA-BF] 緑U | STA 57 foil | STA 57 etched |
| retail | 96778 | 【エッチング・Foil】(022)《時間のねじれ/Time Warp》[STA-BF] 青R | STA 22 foil | STA 22 etched |
| retail | 96772 | 【エッチング・Foil】(016)《記憶の欠落/Memory Lapse》[STA-BF] 青R | STA 16 foil | STA 16 etched |
| retail | 96798 | 【エッチング・Foil】(042)《稲妻/Lightning Bolt》[STA-BF] 赤R | STA 42 foil | STA 42 etched |
| retail | 96788 | 【エッチング・Foil】(032)《血の署名/Sign in Blood》[STA-BF] 黒R | STA 32 foil | STA 32 etched |
| retail | 96811 | 【エッチング・Foil】(055)《原初の命令/Primal Command》[STA-BF] 緑R | STA 55 foil | STA 55 etched |
| retail | 96812 | 【エッチング・Foil】(056)《新たな芽吹き/Regrowth》[STA-BF] 緑R | STA 56 foil | STA 56 etched |
| retail | 96808 | 【エッチング・Foil】(052)《調和/Harmonize》[STA-BF] 緑R | STA 52 foil | STA 52 etched |
| retail | 96809 | 【エッチング・Foil】(053)《クローサの掌握/Krosan Grip》[STA-BF] 緑R | STA 53 foil | STA 53 etched |
| retail | 96767 | 【エッチング・Foil】(011)《テフェリーの防御/Teferi's Protection》[STA-BF] 白R | STA 11 foil | STA 11 etched |
| retail | 96805 | 【エッチング・Foil】(049)《冒険の衝動/Adventurous Impulse》[STA-BF] 緑U | STA 49 foil | STA 49 etched |
| retail | 96785 | 【エッチング・Foil】(029)《強迫/Duress》[STA-BF] 黒U | STA 29 foil | STA 29 etched |
| retail | 96762 | 【エッチング・Foil】(006)《土地の寄進/Gift of Estates》[STA-BF] 白R | STA 6 foil | STA 6 etched |
| retail | 96792 | 【エッチング・Foil】(036)《混沌のねじれ/Chaos Warp》[STA-BF] 赤R | STA 36 foil | STA 36 etched |
| retail | 96807 | 【エッチング・Foil】(051)《耕作/Cultivate》[STA-BF] 緑U | STA 51 foil | STA 51 etched |
| retail | 96795 | 【エッチング・Foil】(039)《ぶどう弾/Grapeshot》[STA-BF] 赤R | STA 39 foil | STA 39 etched |
| retail | 96768 | 【エッチング・Foil】(012)《青の太陽の頂点/Blue Sun's Zenith》[STA-BF] 青R | STA 12 foil | STA 12 etched |
| retail | 96771 | 【エッチング・Foil】(015)《対抗呪文/Counterspell》[STA-BF] 青R | STA 15 foil | STA 15 etched |
| retail | 96777 | 【エッチング・Foil】(021)《テゼレットの計略/Tezzeret's Gambit》[STA-BF] 青R | STA 21 foil | STA 21 etched |
| retail | 96775 | 【エッチング・Foil】(019)《選択/Opt》[STA-BF] 青U | STA 19 foil | STA 19 etched |
| retail | 96818 | 【エッチング・Foil】(062)《稲妻のらせん/Lightning Helix》[STA-BF] 金R | STA 62 foil | STA 62 etched |
| retail | 96766 | 【エッチング・Foil】(010)《剣を鍬に/Swords to Plowshares》[STA-BF] 白R | STA 10 foil | STA 10 etched |
| retail | 96761 | 【エッチング・Foil】(005)《儚い存在/Ephemerate》[STA-BF] 白R | STA 5 foil | STA 5 etched |
| retail | 96769 | 【エッチング・Foil】(013)《渦まく知識/Brainstorm》[STA-BF] 青R | STA 13 foil | STA 13 etched |
| retail | 96758 | 【エッチング・Foil】(002)《審判の日/Day of Judgment》[STA-BF] 白R | STA 2 foil | STA 2 etched |
| retail | 96800 | 【エッチング・Foil】(044)《ショック/Shock》[STA-BF] 赤U | STA 44 foil | STA 44 etched |
| retail | 96765 | 【エッチング・Foil】(009)《活力回復/Revitalize》[STA-BF] 白U | STA 9 foil | STA 9 etched |
| retail | 96803 | 【エッチング・Foil】(047)《ウルザの激怒/Urza's Rage》[STA-BF] 赤R | STA 47 foil | STA 47 etched |
| retail | 96760 | 【エッチング・Foil】(004)《神聖なる計略/Divine Gambit》[STA-BF] 白U | STA 4 foil | STA 4 etched |
| retail | 96763 | 【エッチング・Foil】(007)《神々の思し召し/Gods Willing》[STA-BF] 白R | STA 7 foil | STA 7 etched |
| retail | 96816 | 【エッチング・Foil】(060)《電解/Electrolyze》[STA-BF] 金R | STA 60 foil | STA 60 etched |
| retail | 96804 | 【エッチング・Foil】(048)《豊穣な収穫/Abundant Harvest》[STA-BF] 緑R | STA 48 foil | STA 48 etched |
| retail | 96780 | 【エッチング・Foil】(024)《苦悶の悔恨/Agonizing Remorse》[STA-BF] 黒U | STA 24 foil | STA 24 etched |
| retail | 99614 | 【エッチング・Foil】(301)《陰謀団の貴重品室/Cabal Coffers》[MH2-BF] 土地R | MH2 301 foil | MH2 301 etched |
| retail | 99606 | 【エッチング・Foil】(293)《真の木立ち/Sterling Grove》[MH2-BF] 金R | MH2 293 foil | MH2 293 etched |
| retail | 99602 | 【エッチング・Foil】(289)《悪夢の達人、チェイナー/Chainer, Nightmare Adept》[MH2-BF] 金R | MH2 289 foil | MH2 289 etched |
| retail | 99576 | 【エッチング・Foil】(263)《霊体の先達/Karmic Guide》[MH2-BF] 白R | MH2 263 foil | MH2 263 etched |
| retail | 99583 | 【エッチング・Foil】(270)《激動/Upheaval》[MH2-BF] 青R | MH2 270 foil | MH2 270 etched |
| retail | 99581 | 【エッチング・Foil】(268)《海のドレイク/Sea Drake》[MH2-BF] 青U | MH2 268 foil | MH2 268 etched |
| retail | 99600 | 【エッチング・Foil】(287)《アルゴスの庇護者、ティタニア/Titania, Protector of Argoth》[MH2-BF] 緑R | MH2 287 foil | MH2 287 etched |
| retail | 99584 | 【エッチング・Foil】(271)《不可思議/Wonder》[MH2-BF] 青R | MH2 271 foil | MH2 271 etched |
| retail | 99616 | 【エッチング・Foil】(303)《激浪の研究室/Riptide Laboratory》[MH2-BF] 土地R | MH2 303 foil | MH2 303 etched |
| retail | 99607 | 【エッチング・Foil】(294)《名誉回復/Vindicate》[MH2-BF] 金R | MH2 294 foil | MH2 294 etched |
| retail | 99605 | 【エッチング・Foil】(292)《断片無き工作員/Shardless Agent》[MH2-BF] 金R | MH2 292 foil | MH2 292 etched |
| retail | 99599 | 【エッチング・Foil】(286)《リスの群れ/Squirrel Mob》[MH2-BF] 緑R | MH2 286 foil | MH2 286 etched |
| retail | 99603 | 【エッチング・Foil】(290)《火+氷/Fire+Ice》[MH2-BF] 分R | MH2 290 foil | MH2 290 etched |
| retail | 99611 | 【エッチング・Foil】(298)《ネビニラルの円盤/Nevinyrral's Disk》[MH2-BF] 茶R | MH2 298 foil | MH2 298 etched |
| retail | 98999 | 【エッチング・Foil】(391)■旧枠■《リシャーダの荷運び/Rishadan Dockhand》[MH2-BF] 青R | MH2 391 foil | MH2 391 etched |
| retail | 99001 | 【エッチング・Foil】(393)■旧枠■《海と空のシヴィエルン/Svyelun of Sea and Sky》[MH2-BF] 青R | MH2 393 foil | MH2 393 etched |
| retail | 99009 | 【エッチング・Foil】(401)■旧枠■《不敬な教示者/Profane Tutor》[MH2-BF] 黒R | MH2 401 foil | MH2 401 etched |
| retail | 99020 | 【エッチング・Foil】(412)■旧枠■《ガイアの意志/Gaea's Will》[MH2-BF] 緑R | MH2 412 foil | MH2 412 etched |
| retail | 99014 | 【エッチング・Foil】(406)■旧枠■《電位式リレー/Galvanic Relay》[MH2-BF] 赤C | MH2 406 foil | MH2 406 etched |
| retail | 99033 | 【エッチング・Foil】(425)■旧枠■《縄張り持ちのカヴー/Territorial Kavu》[MH2-BF] 金R | MH2 425 foil | MH2 425 etched |
| retail | 99575 | 【エッチング・Foil】(262)《天使の学芸員/Angelic Curator》[MH2-BF] 白U | MH2 262 foil | MH2 262 etched |
| retail | 99021 | 【エッチング・Foil】(413)■旧枠■《薄光の子/Glimmer Bairn》[MH2-BF] 緑C | MH2 413 foil | MH2 413 etched |
| retail | 98994 | 【エッチング・Foil】(386)■旧枠■《ヴェクの聖別者/Sanctifier en-Vec》[MH2-BF] 白R | MH2 386 foil | MH2 386 etched |
| retail | 99032 | 【エッチング・Foil】(424)■旧枠■《終末の苦悶/Terminal Agony》[MH2-BF] 金C | MH2 424 foil | MH2 424 etched |
| retail | 99013 | 【エッチング・Foil】(405)■旧枠■《計算された爆発/Calibrated Blast》[MH2-BF] 赤R | MH2 405 foil | MH2 405 etched |
| retail | 99031 | 【エッチング・Foil】(423)■旧枠■《断片無き工作員/Shardless Agent》[MH2-BF] 金R | MH2 423 foil | MH2 423 etched |
| retail | 99612 | 【エッチング・Foil】(299)《パッチワーク・ノーム/Patchwork Gnomes》[MH2-BF] 茶U | MH2 299 foil | MH2 299 etched |
| retail | 99601 | 【エッチング・Foil】(288)《ヤヴィマヤの古老/Yavimaya Elder》[MH2-BF] 緑U | MH2 288 foil | MH2 288 etched |
| retail | 99024 | 【エッチング・Foil】(416)■旧枠■《アルゴスの庇護者、ティタニア/Titania, Protector of Argoth》[MH2-BF] 緑R | MH2 416 foil | MH2 416 etched |
| retail | 99025 | 【エッチング・Foil】(417)■旧枠■《アスモラノマルディカダイスティナカルダカール/Asmoranomardicadaistinaculdacar》[MH2-BF] 金R | MH2 417 foil | MH2 417 etched |
| retail | 99006 | 【エッチング・Foil】(398)■旧枠■《ネクロゴイフ/Necrogoyf》[MH2-BF] 黒R | MH2 398 foil | MH2 398 etched |
| retail | 99041 | 【エッチング・Foil】(433)■旧枠■《家庭と故郷の剣/Sword of Hearth and Home》[MH2-BF] 茶R | MH2 433 foil | MH2 433 etched |
| retail | 98992 | 【エッチング・Foil】(384)■旧枠■《虹色の終焉/Prismatic Ending》[MH2-BF] 白U | MH2 384 foil | MH2 384 etched |
| retail | 99017 | 【エッチング・Foil】(409)■旧枠■《前駆軟泥、エーヴ/Aeve, Progenitor Ooze》[MH2-BF] 緑R | MH2 409 foil | MH2 409 etched |
| retail | 99015 | 【エッチング・Foil】(407)■旧枠■《明日の瞥見/Glimpse of Tomorrow》[MH2-BF] 赤R | MH2 407 foil | MH2 407 etched |
| retail | 99037 | 【エッチング・Foil】(429)■旧枠■《モノスケリオン/Monoskelion》[MH2-BF] 茶U | MH2 429 foil | MH2 429 etched |
| retail | 98995 | 【エッチング・Foil】(387)■旧枠■《魂の捕獲/Soul Snare》[MH2-BF] 白U | MH2 387 foil | MH2 387 etched |
| retail | 98997 | 【エッチング・Foil】(389)■旧枠■《エアロミーバ/Aeromoeba》[MH2-BF] 青C | MH2 389 foil | MH2 389 etched |
| retail | 98990 | 【エッチング・Foil】(382)■旧枠■《大理石のガーゴイル/Marble Gargoyle》[MH2-BF] 白C | MH2 382 foil | MH2 382 etched |
| retail | 99503 | 【エッチング・Foil】(021)■旧枠■《活性の力/Force of Vigor》[MH1-RT] 緑R | H1R 21 foil | H1R 21 etched |
| retail | 99514 | 【エッチング・Foil】(032)■旧枠■《真理と正義の剣/Sword of Truth and Justice》[MH1-RT] 茶R | H1R 32 foil | H1R 32 etched |
| retail | 99489 | 【エッチング・Foil】(007)■旧枠■《大魔導師の魔除け/Archmage's Charm》[MH1-RT] 青R | H1R 7 foil | H1R 7 etched |
| retail | 99496 | 【エッチング・Foil】(014)■旧枠■《疫病を仕組むもの/Plague Engineer》[MH1-RT] 黒R | H1R 14 foil | H1R 14 etched |
| retail | 99505 | 【エッチング・Foil】(023)■旧枠■《厚鱗化/Scale Up》[MH1-RT] 緑U | H1R 23 foil | H1R 23 etched |
| retail | 99501 | 【エッチング・Foil】(019)■旧枠■《熊の女王、アイユーラ/Ayula, Queen Among Bears》[MH1-RT] 緑R | H1R 19 foil | H1R 19 etched |
| retail | 99513 | 【エッチング・Foil】(031)■旧枠■《筋腱と鋼鉄の剣/Sword of Sinew and Steel》[MH1-RT] 茶R | H1R 31 foil | H1R 31 etched |
| retail | 99498 | 【エッチング・Foil】(016)■旧枠■《ゴブリンの技師/Goblin Engineer》[MH1-RT] 赤R | H1R 16 foil | H1R 16 etched |
| retail | 99485 | 【エッチング・Foil】(003)■旧枠■《ルーンの与え手/Giver of Runes》[MH1-RT] 白R | H1R 3 foil | H1R 3 etched |
| retail | 99519 | 【エッチング・Foil】(037)■旧枠■《反発のタリスマン/Talisman of Resilience》[MH1-RT] 茶U | H1R 37 foil | H1R 37 etched |
| retail | 99515 | 【エッチング・Foil】(033)■旧枠■《確信のタリスマン/Talisman of Conviction》[MH1-RT] 茶U | H1R 33 foil | H1R 33 etched |
| retail | 99502 | 【エッチング・Foil】(020)■旧枠■《深き森の隠遁者/Deep Forest Hermit》[MH1-RT] 緑R | H1R 20 foil | H1R 20 etched |
| retail | 99499 | 【エッチング・Foil】(017)■旧枠■《マグマの陥没孔/Magmatic Sinkhole》[MH1-RT] 赤U | H1R 17 foil | H1R 17 etched |

## stamped (144)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 174993 | (070)■プロモスタンプ付■《二重屍/Necroduality》[VOW] 青R | VOW 70 nonfoil | PVOW 70p nonfoil |
| retail | 158849 | 【Foil】(023)■プロモスタンプ付■《道を開けよ/Open the Way》[MAT] 緑R | MAT 23 foil | PMAT 23p foil |
| retail | 182537 | (009)■プロモスタンプ付■《苦難の収穫者/Harvester of Misery》[BIG] 黒R | BIG 9 nonfoil | PBIG 9p nonfoil |
| retail | 182542 | (014)■プロモスタンプ付■《溶鉄の複製/Molten Duplication》[BIG] 赤R | BIG 14 nonfoil | PBIG 14p nonfoil |
| retail | 182555 | (027)■プロモスタンプ付■《倦怠の宝珠/Torpor Orb》[BIG] 茶R | BIG 27 nonfoil | PBIG 27p nonfoil |
| retail | 182547 | (019)■プロモスタンプ付■《砂嵐の回収者/Sandstorm Salvager》[BIG] 緑R | BIG 19 nonfoil | PBIG 19p nonfoil |
| retail | 188381 | (152)■プロモスタンプ付■《ロナスの狂信者/Fanatic of Rhonas》[MH3] 緑R | MH3 152 nonfoil | PMH3 152p nonfoil |
| retail | 164202 | (204)■プロモスタンプ付■《分岐する嵐、アラニア/Alania, Divergent Storm》[BLB] 金R | BLB 204 nonfoil | PBLB 204p nonfoil |
| retail | 164144 | (002)■プロモスタンプ付■《跳ねる春、ベーザ/Beza, the Bounding Spring》[BLB] 白R | BLB 2 nonfoil | PBLB 2p nonfoil |
| retail | 164160 | (061)■プロモスタンプ付■《マネドリ/Mockingbird》[BLB] 青R | BLB 61 nonfoil | PBLB 61p nonfoil |
| retail | 164178 | (124)■プロモスタンプ付■《美術家の才能/Artist's Talent》[BLB] 赤R | BLB 124 nonfoil | PBLB 124p nonfoil |
| retail | 164218 | (239)■プロモスタンプ付■《情け知らずのヴレン/Vren, the Relentless》[BLB] 金R | BLB 239 nonfoil | PBLB 239p nonfoil |
| retail | 164216 | (227)■プロモスタンプ付■《ゴミの策略家、ムエラ/Muerra, Trash Tactician》[BLB] 金R | BLB 227 nonfoil | PBLB 227p nonfoil |
| retail | 164168 | (088)■プロモスタンプ付■《残虐爪の強奪/Cruelclaw's Heist》[BLB] 黒R | BLB 88 nonfoil | PBLB 88p nonfoil |
| retail | 164182 | (134)■プロモスタンプ付■《熾火祭/Festival of Embers》[BLB] 赤R | BLB 134 nonfoil | PBLB 134p nonfoil |
| retail | 168213 | 【Foil】(042)■プロモスタンプ付■《忌まわしき眼魔/Abhorrent Oculus》[DSK] 青R | DSK 42 foil | PDSK 42p foil |
| retail | 168260 | 【Foil】(220)■プロモスタンプ付■《悪夢滅ぼし、魁渡/Kaito, Bane of Nightmares》[DSK] 金R | DSK 220 foil | PDSK 220p foil |
| retail | 168160 | (136)■プロモスタンプ付■《逸失への恐怖/Fear of Missing Out》[DSK] 赤R | DSK 136 nonfoil | PDSK 136p nonfoil |
| retail | 168180 | (220)■プロモスタンプ付■《悪夢滅ぼし、魁渡/Kaito, Bane of Nightmares》[DSK] 金R | DSK 220 nonfoil | PDSK 220p nonfoil |
| retail | 168133 | (042)■プロモスタンプ付■《忌まわしき眼魔/Abhorrent Oculus》[DSK] 青R | DSK 42 nonfoil | PDSK 42p nonfoil |
| retail | 168245 | 【Foil】(157)■プロモスタンプ付■《叫ぶ宿敵/Screaming Nemesis》[DSK] 赤R | DSK 157 foil | PDSK 157p foil |
| retail | 168170 | (183)■プロモスタンプ付■《生垣裁断機/Hedge Shredder》[DSK] 緑R | DSK 183 nonfoil | PDSK 183p nonfoil |
| retail | 168132 | (041)■プロモスタンプ付■《放浪する救い手/The Wandering Rescuer》[DSK] 白R | DSK 41 nonfoil | PDSK 41p nonfoil |
| retail | 168195 | (253)■プロモスタンプ付■《殺人人形、マーヴィン/Marvin, Murderous Mimic》[DSK] 茶R | DSK 253 nonfoil | PDSK 253p nonfoil |
| retail | 168175 | (201)■プロモスタンプ付■《ひきつる人形/Twitching Doll》[DSK] 緑R | DSK 201 nonfoil | PDSK 201p nonfoil |
| retail | 168200 | (270)■プロモスタンプ付■《ソーンスパイアの境界/Thornspire Verge》[DSK] 土地R | DSK 270 nonfoil | PDSK 270p nonfoil |
| retail | 168184 | (226)■プロモスタンプ付■《覆い越しの凝視/Peer Past the Veil》[DSK] 金R | DSK 226 nonfoil | PDSK 226p nonfoil |
| retail | 168189 | (237)■プロモスタンプ付■《不死の疾走者/Undead Sprinter》[DSK] 金R | DSK 237 nonfoil | PDSK 237p nonfoil |
| retail | 168136 | (053)■プロモスタンプ付■《精体の追跡者/Entity Tracker》[DSK] 青R | DSK 53 nonfoil | PDSK 53p nonfoil |
| retail | 175084 | (058)■プロモスタンプ付■《血に飢えた征服者/Bloodthirsty Conqueror》[FDN] 黒R | FDN 58 nonfoil | PFDN 58p nonfoil |
| retail | 175161 | 【Foil】(133)■プロモスタンプ付■《魂石の聖域/Soulstone Sanctuary》[FDN] 土地R | FDN 133 foil | PFDN 133p foil |
| retail | 174776 | 【Foil】(151)■プロモスタンプ付■《アゴナサウルス・レックス/Agonasaur Rex》[DFT] 緑R | DFT 151 foil | PDFT 151p foil |
| retail | 174709 | (199)■プロモスタンプ付■《屑転がし/Debris Beetle》[DFT] 金R | DFT 199 nonfoil | PDFT 199p nonfoil |
| retail | 174666 | (036)■プロモスタンプ付■《ボヤージャーの滑空車/Voyager Glidecar》[DFT] 白R | DFT 36 nonfoil | PDFT 36p nonfoil |
| retail | 174722 | (221)■プロモスタンプ付■《ルクサの体現、サブ＝スネン/Sab-Sunen, Luxa Embodied》[DFT] 金R | DFT 221 nonfoil | PDFT 221p nonfoil |
| retail | 174735 | (264)■プロモスタンプ付■《サンビロウの境界/Sunbillow Verge》[DFT] 土地R | DFT 264 nonfoil | PDFT 264p nonfoil |
| retail | 174793 | 【Foil】(209)■プロモスタンプ付■《新たな夜明け、ケトラモーズ/Ketramose, the New Dawn》[DFT] 金R | DFT 209 foil | PDFT 209p foil |
| retail | 174705 | (191)■プロモスタンプ付■《輝晶の機械巨人/Brightglass Gearhulk》[DFT] 金R | DFT 191 nonfoil | PDFT 191p nonfoil |
| retail | 174811 | 【Foil】(240)■プロモスタンプ付■《光輝の睡蓮/Radiant Lotus》[DFT] 茶R | DFT 240 foil | PDFT 240p foil |
| retail | 174731 | (240)■プロモスタンプ付■《光輝の睡蓮/Radiant Lotus》[DFT] 茶R | DFT 240 nonfoil | PDFT 240p nonfoil |
| retail | 174718 | (215)■プロモスタンプ付■《油浸の機械巨人/Oildeep Gearhulk》[DFT] 金R | DFT 215 nonfoil | PDFT 215p nonfoil |
| retail | 174687 | (116)■プロモスタンプ付■《灯を追う者、チャンドラ/Chandra, Spark Hunter》[DFT] 赤R | DFT 116 nonfoil | PDFT 116p nonfoil |
| retail | 174817 | 【Foil】(270)■プロモスタンプ付■《ウィローラッシュの境界/Willowrush Verge》[DFT] 土地R | DFT 270 foil | PDFT 270p foil |
| retail | 174667 | (051)■プロモスタンプ付■《思考の泉のマーフォーク/Mindspring Merfolk》[DFT] 青R | DFT 51 nonfoil | PDFT 51p nonfoil |
| retail | 176882 | (051)■プロモスタンプ付■《マラング川の執政/Marang River Regent》[TDM] 青R | TDM 51 nonfoil | PTDM 51p nonfoil |
| retail | 176962 | 【Foil】(051)■プロモスタンプ付■《マラング川の執政/Marang River Regent》[TDM] 青R | TDM 51 foil | PTDM 51p foil |
| retail | 176901 | (136)■プロモスタンプ付■《咲蔦森の執政/Bloomvine Regent》[TDM] 緑R | TDM 136 nonfoil | PTDM 136p nonfoil |
| retail | 176899 | (123)■プロモスタンプ付■《嵐鱗の末裔/Stormscale Scion》[TDM] 赤R | TDM 123 nonfoil | PTDM 123p nonfoil |
| retail | 176979 | 【Foil】(123)■プロモスタンプ付■《嵐鱗の末裔/Stormscale Scion》[TDM] 赤R | TDM 123 foil | PTDM 123p foil |
| retail | 176985 | 【Foil】(150)■プロモスタンプ付■《自然の律動/Nature's Rhythm》[TDM] 緑R | TDM 150 foil | PTDM 150p foil |
| retail | 176935 | (223)■プロモスタンプ付■《道の体現者、シィコ/Shiko, Paragon of the Way》[TDM] 金R | TDM 223 nonfoil | PTDM 223p nonfoil |
| retail | 177011 | 【Foil】(215)■プロモスタンプ付■《道の再発見/Rediscover the Way》[TDM] 金R | TDM 215 foil | PTDM 215p foil |
| retail | 176921 | (192)■プロモスタンプ付■《漆黒洞穴の包囲/Hollowmurk Siege》[TDM] 金R | TDM 192 nonfoil | PTDM 192p nonfoil |
| retail | 176946 | (252)■プロモスタンプ付■《コーリ山の僧院/Cori Mountain Monastery》[TDM] 土地R | TDM 252 nonfoil | PTDM 252p nonfoil |
| retail | 176927 | (209)■プロモスタンプ付■《ジェスカイの道師、ナーセット/Narset, Jeskai Waymaster》[TDM] 金R | TDM 209 nonfoil | PTDM 209p nonfoil |
| retail | 177003 | 【Foil】(196)■プロモスタンプ付■《ジェスカイの啓示/Jeskai Revelation》[TDM] 金R | TDM 196 foil | PTDM 196p foil |
| retail | 176900 | (127)■プロモスタンプ付■《光砕く者、テルサ/Tersa Lightshatter》[TDM] 赤R | TDM 127 nonfoil | PTDM 127p nonfoil |
| retail | 176981 | 【Foil】(136)■プロモスタンプ付■《咲蔦森の執政/Bloomvine Regent》[TDM] 緑R | TDM 136 foil | PTDM 136p foil |
| retail | 176904 | (149)■プロモスタンプ付■《ラシィドのうろつくもの/Lasyd Prowler》[TDM] 緑R | TDM 149 nonfoil | PTDM 149p nonfoil |
| retail | 177001 | 【Foil】(192)■プロモスタンプ付■《漆黒洞穴の包囲/Hollowmurk Siege》[TDM] 金R | TDM 192 foil | PTDM 192p foil |
| retail | 176936 | (225)■プロモスタンプ付■《歌作りの魔道士/Songcrafter Mage》[TDM] 金R | TDM 225 nonfoil | PTDM 225p nonfoil |
| retail | 182160 | (027)■プロモスタンプ付■《ピナクルの星檻/Pinnacle Starcage》[EOE] 白R | EOE 27 nonfoil | PEOE 27p nonfoil |
| retail | 182191 | (168)■プロモスタンプ付■《武器製造/Weapons Manufacturing》[EOE] 赤R | EOE 168 nonfoil | PEOE 168p nonfoil |
| retail | 182207 | (223)■プロモスタンプ付■《ピナクルの特使/Pinnacle Emissary》[EOE] 金R | EOE 223 nonfoil | PEOE 223p nonfoil |
| retail | 182150 | (001)■プロモスタンプ付■《反因果の残留/Anticausal Vestige》[EOE] 無R | EOE 1 nonfoil | PEOE 1p nonfoil |
| retail | 182184 | (148)■プロモスタンプ付■《新星のヘルカイト/Nova Hellkite》[EOE] 赤R | EOE 148 nonfoil | PEOE 148p nonfoil |
| retail | 182238 | 【Foil】(024)■プロモスタンプ付■《光逸らしの審問官/Lightstall Inquisitor》[EOE] 白R | EOE 24 foil | PEOE 24p foil |
| retail | 182210 | (228)■プロモスタンプ付■《特異点の断裂/Singularity Rupture》[EOE] 金R | EOE 228 nonfoil | PEOE 228p nonfoil |
| retail | 182221 | (253)■プロモスタンプ付■《目覚めの安息地、エヴェンド/Evendo, Waking Haven》[EOE] 土地R | EOE 253 nonfoil | PEOE 253p nonfoil |
| retail | 182172 | (087)■プロモスタンプ付■《石に選ばれし者、アルファラエル/Alpharael, Stonechosen》[EOE] 黒R | EOE 87 nonfoil | PEOE 87p nonfoil |
| retail | 182215 | (240)■プロモスタンプ付■《終焉の石/The Endstone》[EOE] 茶R | EOE 240 nonfoil | PEOE 240p nonfoil |
| retail | 182223 | (255)■プロモスタンプ付■《記念の星、カヴァーロン/Kavaron, Memorial World》[EOE] 土地R | EOE 255 nonfoil | PEOE 255p nonfoil |
| retail | 182158 | (024)■プロモスタンプ付■《光逸らしの審問官/Lightstall Inquisitor》[EOE] 白R | EOE 24 nonfoil | PEOE 24p nonfoil |
| retail | 182230 | 【Foil】(001)■プロモスタンプ付■《反因果の残留/Anticausal Vestige》[EOE] 無R | EOE 1 foil | PEOE 1p foil |
| retail | 182183 | (145)■プロモスタンプ付■《記念軍の保管庫/Memorial Vault》[EOE] 赤R | EOE 145 nonfoil | PEOE 145p nonfoil |
| retail | 182282 | 【Foil】(215)■プロモスタンプ付■《コスモゴイフ/Cosmogoyf》[EOE] 金R | EOE 215 foil | PEOE 215p foil |
| retail | 182163 | (051)■プロモスタンプ付■《星間航路の助言/Consult the Star Charts》[EOE] 青R | EOE 51 nonfoil | PEOE 51p nonfoil |
| retail | 182240 | 【Foil】(027)■プロモスタンプ付■《ピナクルの星檻/Pinnacle Starcage》[EOE] 白R | EOE 27 foil | PEOE 27p foil |
| retail | 182185 | (151)■プロモスタンプ付■《無差別の痛めつけ/Pain for All》[EOE] 赤R | EOE 151 nonfoil | PEOE 151p nonfoil |
| retail | 182288 | 【Foil】(224)■プロモスタンプ付■《手際の良い宇宙調理士、ラゴスト/Ragost, Deft Gastronaut》[EOE] 金R | EOE 224 foil | PEOE 224p foil |
| retail | 182222 | (254)■プロモスタンプ付■《神無き祭殿/Godless Shrine》[EOE] 土地R | EOE 254 nonfoil | PEOE 254p nonfoil |
| retail | 182180 | (127)■プロモスタンプ付■《人骨調和奏者、ズー・イフィット/Xu-Ifit, Osteoharmonist》[EOE] 黒R | EOE 127 nonfoil | PEOE 127p nonfoil |
| retail | 182196 | (196)■プロモスタンプ付■《荷役区域/Loading Zone》[EOE] 緑R | EOE 196 nonfoil | PEOE 196p nonfoil |
| retail | 182243 | 【Foil】(051)■プロモスタンプ付■《星間航路の助言/Consult the Star Charts》[EOE] 青R | EOE 51 foil | PEOE 51p foil |
| retail | 182253 | 【Foil】(088)■プロモスタンプ付■《大反目者の魔除け/Archenemy's Charm》[EOE] 黒R | EOE 88 foil | PEOE 88p foil |
| retail | 182286 | 【Foil】(222)■プロモスタンプ付■《反乱の大虐殺/Mutinous Massacre》[EOE] 金R | EOE 222 foil | PEOE 222p foil |
| retail | 182204 | (217)■プロモスタンプ付■《遺伝子変異の成虫/Genemorph Imago》[EOE] 金R | EOE 217 nonfoil | PEOE 217p nonfoil |
| retail | 182153 | (007)■プロモスタンプ付■《静寂のその先へ/Beyond the Quiet》[EOE] 白R | EOE 7 nonfoil | PEOE 7p nonfoil |
| retail | 182284 | 【Foil】(217)■プロモスタンプ付■《遺伝子変異の成虫/Genemorph Imago》[EOE] 金R | EOE 217 foil | PEOE 217p foil |
| retail | 182256 | 【Foil】(099)■プロモスタンプ付■《高エントロピー巡洋戦艦/Entropic Battlecruiser》[EOE] 黒R | EOE 99 foil | PEOE 99p foil |
| retail | 188023 | (222)■プロモスタンプ付■《空虚/Emptiness》[ECL] 金R | ECL 222 nonfoil | PECL 222p nonfoil |
| retail | 188037 | (252)■プロモスタンプ付■《幽愁/Wistfulness》[ECL] 金R | ECL 252 nonfoil | PECL 252p nonfoil |
| retail | 188006 | (170)■プロモスタンプ付■《神々しき再会/Celestial Reunion》[ECL] 緑R | ECL 170 nonfoil | PECL 170p nonfoil |
| retail | 188019 | (212)■プロモスタンプ付■《欺瞞/Deceit》[ECL] 金R | ECL 212 nonfoil | PECL 212p nonfoil |
| retail | 188106 | 【Foil】(212)■プロモスタンプ付■《欺瞞/Deceit》[ECL] 金R | ECL 212 foil | PECL 212p foil |
| retail | 188018 | (209)■プロモスタンプ付■《快心/Catharsis》[ECL] 金R | ECL 209 nonfoil | PECL 209p nonfoil |
| retail | 187961 | (009)■プロモスタンプ付■《小村の闘士/Champion of the Clachan》[ECL] 白R | ECL 9 nonfoil | PECL 9p nonfoil |
| retail | 188025 | (228)■プロモスタンプ付■《グラブの命令/Grub's Command》[ECL] 金R | ECL 228 nonfoil | PECL 228p nonfoil |
| retail | 188124 | 【Foil】(252)■プロモスタンプ付■《幽愁/Wistfulness》[ECL] 金R | ECL 252 foil | PECL 252p foil |
| retail | 188036 | (249)■プロモスタンプ付■《鮮麗/Vibrance》[ECL] 金R | ECL 249 nonfoil | PECL 249p nonfoil |
| retail | 188097 | 【Foil】(192)■プロモスタンプ付■《若木の生育場/Sapling Nursery》[ECL] 緑R | ECL 192 foil | PECL 192p foil |
| retail | 188123 | 【Foil】(249)■プロモスタンプ付■《鮮麗/Vibrance》[ECL] 金R | ECL 249 foil | PECL 249p foil |
| retail | 188014 | (204)■プロモスタンプ付■《口達者な一年生、アビゲール/Abigale, Eloquent First-Year》[ECL] 金R | ECL 204 nonfoil | PECL 204p nonfoil |
| retail | 187999 | (151)■プロモスタンプ付■《怠け討ち/Meek Attack》[ECL] 赤R | ECL 151 nonfoil | PECL 151p nonfoil |
| retail | 188067 | 【Foil】(074)■プロモスタンプ付■《刻み群れ/Sunderflock》[ECL] 青R | ECL 74 foil | PECL 74p foil |
| retail | 188012 | (195)■プロモスタンプ付■《意気軒高/Spry and Mighty》[ECL] 緑R | ECL 195 nonfoil | PECL 195p nonfoil |
| retail | 188105 | 【Foil】(209)■プロモスタンプ付■《快心/Catharsis》[ECL] 金R | ECL 209 foil | PECL 209p foil |
| retail | 187990 | (121)■プロモスタンプ付■《売り物のつまみ食い/Taster of Wares》[ECL] 黒R | ECL 121 nonfoil | PECL 121p nonfoil |
| retail | 188061 | 【Foil】(052)■プロモスタンプ付■《エレンドラ谷の応答/Glen Elendra's Answer》[ECL] 青R | ECL 52 foil | PECL 52p foil |
| retail | 187984 | (095)■プロモスタンプ付■《怪異の闘士/Champion of the Weird》[ECL] 黒R | ECL 95 nonfoil | PECL 95p nonfoil |
| retail | 188089 | 【Foil】(159)■プロモスタンプ付■《背骨岩の暴君/Spinerock Tyrant》[ECL] 赤R | ECL 159 foil | PECL 159p foil |
| retail | 188015 | (205)■プロモスタンプ付■《アシュリングの命令/Ashling's Command》[ECL] 金R | ECL 205 nonfoil | PECL 205p nonfoil |
| retail | 187986 | (102)■プロモスタンプ付■《憂鬱の切り裂き魔/Gloom Ripper》[ECL] 黒R | ECL 102 nonfoil | PECL 102p nonfoil |
| retail | 188064 | 【Foil】(059)■プロモスタンプ付■《鏡変化/Mirrorform》[ECL] 青R | ECL 59 foil | PECL 59p foil |
| retail | 187973 | (051)■プロモスタンプ付■《エレンドラ谷の守護者/Glen Elendra Guardian》[ECL] 青R | ECL 51 nonfoil | PECL 51p nonfoil |
| retail | 188101 | 【Foil】(204)■プロモスタンプ付■《口達者な一年生、アビゲール/Abigale, Eloquent First-Year》[ECL] 金R | ECL 204 foil | PECL 204p foil |
| retail | 188031 | (241)■プロモスタンプ付■《創意に富んだ一年生、サナール/Sanar, Innovative First-Year》[ECL] 金R | ECL 241 nonfoil | PECL 241p nonfoil |
| retail | 188017 | (208)■プロモスタンプ付■《ブリジッドの命令/Brigid's Command》[ECL] 金R | ECL 208 nonfoil | PECL 208p nonfoil |
| retail | 188032 | (242)■プロモスタンプ付■《影小僧/Shadow Urchin》[ECL] 金R | ECL 242 nonfoil | PECL 242p nonfoil |
| retail | 188115 | 【Foil】(232)■プロモスタンプ付■《不完全な自然体、ルーウェン/Lluwen, Imperfect Naturalist》[ECL] 金R | ECL 232 foil | PECL 232p foil |
| retail | 188082 | 【Foil】(134)■プロモスタンプ付■《終炎の天啓/End-Blaze Epiphany》[ECL] 赤R | ECL 134 foil | PECL 134p foil |
| retail | 188066 | 【Foil】(065)■プロモスタンプ付■《凍炎の首飾り/Rimefire Torque》[ECL] 青R | ECL 65 foil | PECL 65p foil |
| retail | 187968 | (035)■プロモスタンプ付■《まどろむ散歩者/Slumbering Walker》[ECL] 白R | ECL 35 nonfoil | PECL 35p nonfoil |
| retail | 187965 | (022)■プロモスタンプ付■《キンザーの歩哨/Kinscaer Sentry》[ECL] 白R | ECL 22 nonfoil | PECL 22p nonfoil |
| retail | 187964 | (020)■プロモスタンプ付■《一族団結/Kinbinding》[ECL] 白R | ECL 20 nonfoil | PECL 20p nonfoil |
| retail | 191699 | (078)■プロモスタンプ付■《端正な論文/Decorum Dissertation》[SOS] 黒R | SOS 78 nonfoil | PSOS 78p nonfoil |
| retail | 191736 | (194)■プロモスタンプ付■《頑なな学徒/Hardened Academic》[SOS] 金R | SOS 194 nonfoil | PSOS 194p nonfoil |
| retail | 191705 | (097)■プロモスタンプ付■《客員講師、ラル・ザレック/Ral Zarek, Guest Lecturer》[SOS] 黒R | SOS 97 nonfoil | PSOS 97p nonfoil |
| retail | 191737 | (201)■プロモスタンプ付■《歴史学ぶもの、ロアホールド/Lorehold, the Historian》[SOS] 金R | SOS 201 nonfoil | PSOS 201p nonfoil |
| retail | 191745 | (226)■プロモスタンプ付■《討論するもの、シルバークイル/Silverquill, the Disputant》[SOS] 金R | SOS 226 nonfoil | PSOS 226p nonfoil |
| retail | 191712 | (120)■プロモスタンプ付■《即興の集大成/Improvisation Capstone》[SOS] 赤R | SOS 120 nonfoil | PSOS 120p nonfoil |
| retail | 191750 | (245)■プロモスタンプ付■《均衡を保つもの、ウィザーブルーム/Witherbloom, the Balancer》[SOS] 金R | SOS 245 nonfoil | PSOS 245p nonfoil |
| retail | 191743 | (218)■プロモスタンプ付■《証明するもの、クアンドリクス/Quandrix, the Proof》[SOS] 金R | SOS 218 nonfoil | PSOS 218p nonfoil |
| retail | 191690 | (045)■プロモスタンプ付■《観念の名誉教授/Emeritus of Ideation》[SOS] 青R | SOS 45 nonfoil | PSOS 45p nonfoil |
| retail | 191722 | (160)■プロモスタンプ付■《まどろみのトラッジ/Slumbering Trudge》[SOS] 緑R | SOS 160 nonfoil | PSOS 160p nonfoil |
| retail | 191741 | (212)■プロモスタンプ付■《創意溢れるもの、プリズマリ/Prismari, the Inspiration》[SOS] 金R | SOS 212 nonfoil | PSOS 212p nonfoil |
| retail | 191785 | 【Foil】(097)■プロモスタンプ付■《客員講師、ラル・ザレック/Ral Zarek, Guest Lecturer》[SOS] 黒R | SOS 97 foil | PSOS 97p foil |
| retail | 191680 | (004)■プロモスタンプ付■《力を一つに/Together as One》[SOS] 無R | SOS 4 nonfoil | PSOS 4p nonfoil |
| retail | 191835 | 【Foil】(259)■プロモスタンプ付■《石化した村落/Petrified Hamlet》[SOS] 土地R | SOS 259 foil | PSOS 259p foil |
| retail | 191715 | (125)■プロモスタンプ付■《融解コアの巨匠/Molten-Core Maestro》[SOS] 赤R | SOS 125 nonfoil | PSOS 125p nonfoil |
| retail | 191754 | (257)■プロモスタンプ付■《大図書棟の大ホール/Great Hall of the Biblioplex》[SOS] 土地R | SOS 257 nonfoil | PSOS 257p nonfoil |
| retail | 191711 | (115)■プロモスタンプ付■《フラッシュバック/Flashback》[SOS] 赤R | SOS 115 nonfoil | PSOS 115p nonfoil |
| retail | 191829 | 【Foil】(241)■プロモスタンプ付■《悪意ある競争心/Vicious Rivalry》[SOS] 金R | SOS 241 foil | PSOS 241p foil |
| retail | 191718 | (143)■プロモスタンプ付■《励みになる協議/Comforting Counsel》[SOS] 緑R | SOS 143 nonfoil | PSOS 143p nonfoil |

## prerelease (41)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 77501 | 【Foil】■プレリリース■《砂塵破/Duneblast》[KTK-PRE] 金R | KTK 174 foil | PKTK 174s foil |
| retail | 77428 | 【Foil】■プレリリース■《砂草原のマストドン/Sandsteppe Mastodon》[FRF-PRE] 緑R | FRF 137 foil | PFRF 137s foil |
| retail | 77427 | 【Foil】■プレリリース■《賢者眼の報復者/Sage-Eye Avengers》[FRF-PRE] 青R | FRF 50 foil | PFRF 50s foil |
| retail | 77369 | 【Foil】■プレリリース■《雷光翼の匪賊/Boltwing Marauder》[DTK-PRE] 金R | DTK 214 foil | PDTK 214s foil |
| retail | 77345 | 【Foil】■プレリリース■《放浪する森林/Woodland Wanderer》[BFZ-PRE] 緑R | BFZ 198 foil | PBFZ 198s foil |
| retail | 77335 | 【Foil】■プレリリース■《うねる撃ちこみ/Serpentine Spike》[BFZ-PRE] 赤R | BFZ 133 foil | PBFZ 133s foil |
| retail | 77318 | 【Foil】■プレリリース■《陰惨な殺戮/Gruesome Slaughter》[BFZ-PRE] 無R | BFZ 9 foil | PBFZ 9s foil |
| retail | 77138 | 【Foil】■プレリリース■《チャンドラの誓い/Oath of Chandra》[OGW-PRE] 赤R | OGW 113 foil | POGW 113s foil |
| retail | 77231 | 【Foil】■プレリリース■《無情な処罰/Remorseless Punishment》[OGW-PRE] 黒R | OGW 89 foil | POGW 89s foil |
| retail | 77179 | 【Foil】■プレリリース■《面晶体の連結/Hedron Alignment》[OGW-PRE] 青R | OGW 57 foil | POGW 57s foil |
| retail | 77085 | 【Foil】■プレリリース■《鋭い突端/Needle Spires》[OGW-PRE] 土地R | OGW 175 foil | POGW 175s foil |
| retail | 77073 | 【Foil】■プレリリース■《不屈の追跡者/Tireless Tracker》[SOI-PRE] 緑R | SOI 233 foil | PSOI 233s foil |
| retail | 77077 | 【Foil】■プレリリース■《ウルヴェンワルド横断/Traverse the Ulvenwald》[SOI-PRE] 緑R | SOI 234 foil | PSOI 234s foil |
| retail | 77076 | 【Foil】■プレリリース■《サリアの副官/Thalia's Lieutenant》[SOI-PRE] 白R | SOI 43 foil | PSOI 43s foil |
| retail | 77096 | 【Foil】■プレリリース■《高速警備車/Fleetwheel Cruiser》[KLD-PRE] 茶R | KLD 214 foil | PKLD 214s foil |
| retail | 77214 | 【Foil】■プレリリース■《生真面目な補充兵/Solemn Recruit》 [AER-PRE] 白R | AER 22 foil | PAER 22s foil |
| retail | 77204 | 【Foil】■プレリリース■《グレムリン解放/Release the Gremlins》[AER-PRE] 赤R | AER 96 foil | PAER 96s foil |
| retail | 77313 | 【Foil】■プレリリース■《驚天+動地/Heaven+Earth》[AKH-PRE] 分R | AKH 224 foil | PAKH 224s foil |
| retail | 77302 | 【Foil】■プレリリース■《名誉あるハイドラ/Honored Hydra》[AKH-PRE] 緑R | AKH 172 foil | PAKH 172s foil |
| retail | 77286 | 【Foil】■プレリリース■《ギデオンの介入/Gideon's Intervention》[AKH-PRE] 白R | AKH 15 foil | PAKH 15s foil |
| retail | 77437 | 【Foil】■プレリリース■《オケチラ最後の慈悲/Oketra's Last Mercy》[HOU-PRE] 白R | HOU 18 foil | PHOU 18s foil |
| retail | 77530 | 【Foil】■プレリリース■《反復の学部長、ナバン/Naban, Dean of Iteration》[DOM-PRE] 青R | DOM 58 foil | PDOM 58s foil |
| retail | 77545 | 【Foil】■プレリリース■《ウィンドグレイスの騎士、アルイェール/Aryel, Knight of Windgrace》[DOM-PRE] 金R | DOM 192 foil | PDOM 192s foil |
| retail | 77546 | 【Foil】■プレリリース■《総将軍ラーダ/Grand Warlord Radha》[DOM-PRE] 金R | DOM 195 foil | PDOM 195s foil |
| retail | 77540 | 【Foil】■プレリリース■《双頭巨人/Two-Headed Giant》[DOM-PRE] 赤R | DOM 147 foil | PDOM 147s foil |
| retail | 77537 | 【Foil】■プレリリース■《最初の噴火/The First Eruption》[DOM-PRE] 赤R | DOM 122 foil | PDOM 122s foil |
| retail | 77532 | 【Foil】■プレリリース■《ランプのジン、ザヒード/Zahid, Djinn of the Lamp》[DOM-PRE] 青R | DOM 76 foil | PDOM 76s foil |
| retail | 77359 | 【Foil】■プレリリース■《戦慄の影/Dread Shade》[DOM-PRE] 黒R | DOM 88 foil | PDOM 88s foil |
| retail | 77555 | 【Foil】■プレリリース■《弱者の師/Mentor of the Meek》[M19-PRE] 白R | M19 27 foil | PM19 27s foil |
| retail | 77553 | 【Foil】■プレリリース■《疎外/Isolate》[M19-PRE] 白R | M19 17 foil | PM19 17s foil |
| retail | 77556 | 【Foil】■プレリリース■《陽光浄化者/Suncleanser》[M19-PRE] 白R | M19 39 foil | PM19 39s foil |
| retail | 79637 | 【Foil】■プレリリース■《タッサの神託者/Thassa's Oracle》[THB-PRE] 青R | THB 73 foil | PTHB 73s foil |
| retail | 79667 | 【Foil】■プレリリース■《未知なるものの魅惑/Allure of the Unknown》[THB-PRE] 金R | THB 207 foil | PTHB 207s foil |
| retail | 79630 | 【Foil】■プレリリース■《アクロスの古参兵、タラニカ/Taranika, Akroan Veteran》[THB-PRE] 白R | THB 39 foil | PTHB 39s foil |
| retail | 79629 | 【Foil】■プレリリース■《空の粉砕/Shatter the Sky》[THB-PRE] 白R | THB 37 foil | PTHB 37s foil |
| retail | 79634 | 【Foil】■プレリリース■《変幻の秘術師/Protean Thaumaturge》[THB-PRE] 青R | THB 60 foil | PTHB 60s foil |
| retail | 79676 | 【Foil】■プレリリース■《無傷のハクトス/Haktos the Unscarred》[THB-PRE] 金R | THB 218 foil | PTHB 218s foil |
| retail | 79651 | 【Foil】■プレリリース■《灰のフェニックス/Phoenix of Ash》[THB-PRE] 赤R | THB 148 foil | PTHB 148s foil |
| retail | 79669 | 【Foil】■プレリリース■《半真実の神託者、アトリス/Atris, Oracle of Half-Truths》[THB-PRE] 金R | THB 209 foil | PTHB 209s foil |
| retail | 79662 | 【Foil】■プレリリース■《ネシアンの猪/Nessian Boar》[THB-PRE] 緑R | THB 181 foil | PTHB 181s foil |
| retail | 79647 | 【Foil】■プレリリース■《ティマレット、死者を呼び出す/Tymaret Calls the Dead》[THB-PRE] 黒R | THB 118 foil | PTHB 118s foil |

## pool party (4)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 189857 | 【Pool Party・Foil】(2XM-080)《命取りの論争/Deadly Dispute》[SLD] 黒R | SLD IFIYW-1 foil | SLD IFIYW-6 foil |
| retail | 189859 | 【Pool Party・Foil】(J22-615)《胸躍る可能性/Thrill of Possibility》[SLD] 赤R | SLD IFIYW-3 foil | SLD IFIYW-8 foil |
| retail | 189858 | 【Pool Party・Foil】(GN2-042)《稲妻/Lightning Bolt》[SLD] 赤R | SLD IFIYW-2 foil | SLD IFIYW-7 foil |
| retail | 189860 | 【Pool Party・Foil】(NCC-382)《稲妻のすね当て/Lightning Greaves》[SLD] 茶R | SLD IFIYW-4 foil | SLD IFIYW-9 foil |

## trailing space trimmed from the variant (2)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 67993 | 【Foil】《Secret Base》(S.N.E.A.K. )[UST] 土地C | UST 165a foil | UST 165b foil |
| retail | 45905 | 《Knight of the Kitchen Sink》(odd collector )[UST] 白U | UST 12a nonfoil | UST 12d nonfoil |
