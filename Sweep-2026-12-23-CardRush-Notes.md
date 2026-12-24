# Sweep 2026-12-23: Card Rush Magic, gained and moved listings

_Evidence for [mtgban/go-mtgban#1932](https://github.com/mtgban/go-mtgban/pull/1932), measured in the 2026-12-23 sweep._


Replay of one capture of the store's buylist and retail feeds through the scraper, master 332398477 against the pull request's tip d6fdf02a3. One line per listing whose answer changed; the listing is the store's product id, the pack is the set code the store files it under, and the last column is the TCGplayer id of the printing it lands on.

| feed | landed | refused | skipped |
|---|---|---|---|
| buylist | 23,288 to 23,359 | 168 to 107 | 17,575 to 17,565 |
| retail | 12,999 to 13,033 | 65 to 50 | 18,968 to 18,949 |

105 listings gained, 0 lost, 2 moved. No refusal changed its reason, and no newly landed id is shared with another title.

## Moved

| feed | listing | title | pack | before | after | tcgplayer |
|---|---|---|---|---|---|---|
| retail | 133415 | (FOIL)ボーラスの工作員、テゼレット/Tezzeret, Agent of Bolas《英語》【MED-GRN】 | MED-GRN | MBS 97 foil | MED GR7 foil | 175243 |
| retail | 133480 | [EX+](FOIL)ボーラスの工作員、テゼレット/Tezzeret, Agent of Bolas《英語》【MED-GRN】 | MED-GRN | MBS 97 foil | MED GR7 foil | 175243 |

## Newly landed

| feed | listing | title | pack | language | was | now | tcgplayer |
|---|---|---|---|---|---|---|---|
| buylist | 1497676719 | 沼/Swamp | APAC1 | 英語 | refused | PALP 5 nonfoil | 21678 |
| buylist | 1497676693 | 森/Forest | APAC1 | 英語 | refused | PALP 1 nonfoil | 21667 |
| buylist | 1497676526 | 平地/Plains | APAC1 | 英語 | refused | PALP 4 nonfoil | 21676 |
| buylist | 1497676615 | 島/Island | APAC1 | 英語 | refused | PALP 2 nonfoil | 21669 |
| buylist | 1497676669 | 山/Mountain | APAC1 | 英語 | refused | PALP 3 nonfoil | 18100 |
| retail | 54729 | [EX]沼/Swamp《英語》【APAC1】 | APAC1 | 英語 | refused | PALP 5 nonfoil | 21678 |
| buylist | 1497676544 | 沼/Swamp | APAC2 | 英語 | refused | PALP 10 nonfoil | 21679 |
| buylist | 1497676717 | 森/Forest | APAC2 | 英語 | refused | PALP 6 nonfoil | 21666 |
| buylist | 1497676617 | 平地/Plains | APAC2 | 英語 | refused | PALP 9 nonfoil | 21674 |
| buylist | 1497676575 | 島/Island | APAC2 | 英語 | refused | PALP 7 nonfoil | 21670 |
| buylist | 1497676670 | 山/Mountain | APAC2 | 英語 | refused | PALP 8 nonfoil | 21673 |
| buylist | 1497676674 | 沼/Swamp | APAC3 | 英語 | refused | PALP 15 nonfoil | 21677 |
| buylist | 1497676618 | 森/Forest | APAC3 | 英語 | refused | PALP 11 nonfoil | 21668 |
| buylist | 1497676604 | 平地/Plains | APAC3 | 英語 | refused | PALP 14 nonfoil | 21675 |
| buylist | 1497676616 | 島/Island | APAC3 | 英語 | refused | PALP 12 nonfoil | 21671 |
| buylist | 1497676522 | 山/Mountain | APAC3 | 英語 | refused | PALP 13 nonfoil | 21672 |
| retail | 54168 | [EX]森/Forest《英語》【APAC3】 | APAC3 | 英語 | refused | PALP 11 nonfoil | 21668 |
| buylist | 1497670507 | (ファイレクシア語)黙示録、シェオルドレッド/Sheoldred, the Apocalypse | DMU | 英語 | skipped | DMU 369 nonfoil | 282741 |
| retail | 201098 | [EX+](ファイレクシア語)黙示録、シェオルドレッド/Sheoldred, the Apocalypse《ファイレクシア語》【DMU】 | DMU | ファイレクシア語 | skipped | DMU 369 nonfoil | 282741 |
| buylist | 1497676675 | 沼/Swamp | EURO1 | 英語 | refused | PELP 5 nonfoil | 21652 |
| buylist | 1497676650 | 森/Forest | EURO1 | 英語 | refused | PELP 1 nonfoil | 21640 |
| buylist | 1497676649 | 平地/Plains | EURO1 | 英語 | refused | PELP 4 nonfoil | 21649 |
| buylist | 1497676648 | 島/Island | EURO1 | 英語 | refused | PELP 2 nonfoil | 21643 |
| buylist | 1497676691 | 山/Mountain | EURO1 | 英語 | refused | PELP 3 nonfoil | 21646 |
| buylist | 1497676605 | 沼/Swamp | EURO2 | 英語 | refused | PELP 10 nonfoil | 21653 |
| buylist | 1497676619 | 森/Forest | EURO2 | 英語 | refused | PELP 6 nonfoil | 21641 |
| buylist | 1497676532 | 平地/Plains | EURO2 | 英語 | refused | PELP 9 nonfoil | 21650 |
| buylist | 1497676519 | 島/Island | EURO2 | 英語 | refused | PELP 7 nonfoil | 21644 |
| buylist | 1497676585 | 山/Mountain | EURO2 | 英語 | refused | PELP 8 nonfoil | 21647 |
| buylist | 1497676565 | 沼/Swamp | EURO3 | 英語 | refused | PELP 15 nonfoil | 21654 |
| buylist | 1497676631 | 森/Forest | EURO3 | 英語 | refused | PELP 11 nonfoil | 21642 |
| buylist | 1497676673 | 平地/Plains | EURO3 | 英語 | refused | PELP 14 nonfoil | 21651 |
| buylist | 1497676623 | 島/Island | EURO3 | 英語 | refused | PELP 12 nonfoil | 21645 |
| buylist | 1497676614 | 山/Mountain | EURO3 | 英語 | refused | PELP 13 nonfoil | 21648 |
| buylist | 1358834592 | (FOIL)(フルアート)谷間の国の王、バルド/Bard, King of Dale | HOB | 英語 | refused | HOB 244 foil | 707037 |
| buylist | 1358832543 | (FOIL)(フルアート)エルフ王、スランドゥイル/Thranduil, the Elvenking | HOB | 英語 | refused | HOB 246 foil | 707069 |
| buylist | 1358833094 | (FOIL)(フルアート)ワシの王/The Lord of the Eagles | HOB | 英語 | refused | HOB 240 foil | 707279 |
| buylist | 1358834158 | (FOIL)(フルアート)煌びやかなる豪奢/Gleaming Splendor | HOB | 英語 | refused | HOB 239 foil | 709068 |
| buylist | 1358832653 | (FOIL)(フルアート)ゴブリンの災い、ガンダルフ/Gandalf, Goblins' Bane | HOB | 英語 | refused | HOB 242 foil | 707046 |
| buylist | 1358833774 | (FOIL)(フルアート)悪い長虫、スマウグ/Smaug, Wicked Worm | HOB | 英語 | refused | HOB 245 foil | 709008 |
| buylist | 1354162091 | (FOIL)(フルアート)山の王、ソーリン/Thorin, Mountain-king | HOB | 英語 | refused | HOB 243 foil | 693040 |
| buylist | 1358832415 | (FOIL)(フルアート)なぞなぞ名人、ゴラム/Gollum, Riddle Master | HOB | 英語 | refused | HOB 241 foil | 707049 |
| retail | 411260 | (FOIL)(フルアート)煌びやかなる豪奢/Gleaming Splendor《英語》【HOB】 | HOB | 英語 | refused | HOB 239 foil | 709068 |
| buylist | 1497667245 | (ファイレクシア語)巨怪な略奪者、ヴォリンクレックス/Vorinclex, Monstrous Raider | KHM | 英語 | skipped | KHM 333 nonfoil | 230137 |
| retail | 258585 | [EX](ファイレクシア語)巨怪な略奪者、ヴォリンクレックス/Vorinclex, Monstrous Raider《ファイレクシア語》【KHM】 | KHM | ファイレクシア語 | skipped | KHM 333 nonfoil | 230137 |
| retail | 133413 | (FOIL)最後の望み、リリアナ/Liliana, the Last Hope《英語》【MED-GRN】 | MED-GRN | 英語 | refused | MED GR2 foil | 175244 |
| retail | 133478 | [EX+](FOIL)最後の望み、リリアナ/Liliana, the Last Hope《英語》【MED-GRN】 | MED-GRN | 英語 | refused | MED GR2 foil | 175244 |
| retail | 133479 | [EX+](FOIL)ドミナリアの英雄、テフェリー/Teferi, Hero of Dominaria《英語》【MED-GRN】 | MED-GRN | 英語 | refused | MED GR6 foil | 175242 |
| retail | 387603 | [EX](FOIL)ヤヤ・バラード/Jaya Ballard《英語》【MED-RNA】 | MED-RNA | 英語 | refused | MED RA4 foil | 183446 |
| retail | 133397 | (FOIL)黒き剣のギデオン/Gideon Blackblade《英語》【MED-WAR】 | MED-WAR | 英語 | refused | MED WS2 foil | 188901 |
| retail | 133398 | (FOIL)精神を刻む者、ジェイス/Jace, the Mind Sculptor《英語》【MED-WAR】 | MED-WAR | 英語 | refused | MED WS3 foil | 188896 |
| retail | 133462 | [EX+](FOIL)黒き剣のギデオン/Gideon Blackblade《英語》【MED-WAR】 | MED-WAR | 英語 | refused | MED WS2 foil | 188901 |
| buylist | 1497666418 | (フルアート)冠雪の荒地/Snow-Covered Wastes | MH3 | 英語 | refused | MH3 309 nonfoil | 548380 |
| buylist | 1418060834 | (FOIL)(フルアート)知りたがりの学徒、タミヨウ/Tamiyo, Inquisitive Student | MH3 | 英語 | refused | MH3 443 foil | 552353 |
| retail | 307983 | (FOIL)(フルアート)知りたがりの学徒、タミヨウ/Tamiyo, Inquisitive Student《英語》【MH3】 | MH3 | 英語 | refused | MH3 443 foil | 552353 |
| buylist | 1497651012 | (ファイレクシア語)発展の暴君、ジン＝ギタクシアス/Jin-Gitaxias, Progress Tyrant | NEO | 英語 | skipped | NEO 307 nonfoil | 262042 |
| retail | 170108 | (エッチングFOIL)(ファイレクシア語)発展の暴君、ジン＝ギタクシアス/Jin-Gitaxias, Progress Tyrant《ファイレクシア語》【NEO】 | NEO | ファイレクシア語 | skipped | NEO 427 etched |  |
| buylist | 1497671991 | (ファイレクシア語)裏切りの棘、ヴラスカ/Vraska, Betrayal's Sting | ONE | 英語 | skipped | ONE 326 nonfoil | 478539 |
| buylist | 1497647409 | (ファイレクシア語)機械の母、エリシュ・ノーン/Elesh Norn, Mother of Machines | ONE | 英語 | skipped | ONE 414 nonfoil | 475520 |
| buylist | 1497651856 | (ファイレクシア語)完成化した精神、ジェイス/Jace, the Perfected Mind | ONE | 英語 | skipped | ONE 325 nonfoil | 478522 |
| buylist | 1497668635 | (ファイレクシア語)向上した精霊信者、ニッサ/Nissa, Ascended Animist | ONE | 英語 | skipped | ONE 327 nonfoil | 478558 |
| retail | 387578 | [EX](FOIL)(ファイレクシア語)向上した精霊信者、ニッサ/Nissa, Ascended Animist《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 327 foil | 478558 |
| retail | 225675 | (ステップアンドコンプリートFOIL)(ファイレクシア語)完成化した精神、ジェイス/Jace, the Perfected Mind《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 429 foil | 478529 |
| retail | 227873 | (FOIL)(ファイレクシア語)完成化した精神、ジェイス/Jace, the Perfected Mind《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 325 foil | 478522 |
| retail | 227916 | (FOIL)(ファイレクシア語)免れ得ぬ破滅、ルーカ/Lukka, Bound to Ruin《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 328 foil | 478584 |
| retail | 227917 | (FOIL)(ファイレクシア語)慈悲無き者、ナヒリ/Nahiri, the Unforgiving《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 329 foil | 478587 |
| retail | 227944 | (FOIL)(ファイレクシア語)向上した精霊信者、ニッサ/Nissa, Ascended Animist《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 327 foil | 478558 |
| retail | 228763 | [EX+](FOIL)(ファイレクシア語)免れ得ぬ破滅、ルーカ/Lukka, Bound to Ruin《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 328 foil | 478584 |
| retail | 225522 | (ファイレクシア語)完成化した精神、ジェイス/Jace, the Perfected Mind《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 325 nonfoil | 478522 |
| retail | 225565 | (ファイレクシア語)免れ得ぬ破滅、ルーカ/Lukka, Bound to Ruin《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 328 nonfoil | 478584 |
| retail | 225566 | (ファイレクシア語)慈悲無き者、ナヒリ/Nahiri, the Unforgiving《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 329 nonfoil | 478587 |
| retail | 225593 | (ファイレクシア語)向上した精霊信者、ニッサ/Nissa, Ascended Animist《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 327 nonfoil | 478558 |
| retail | 226796 | [EX+](ファイレクシア語)完成化した精神、ジェイス/Jace, the Perfected Mind《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 325 nonfoil | 478522 |
| retail | 226867 | [EX+](ファイレクシア語)向上した精霊信者、ニッサ/Nissa, Ascended Animist《ファイレクシア語》【ONE】 | ONE | ファイレクシア語 | skipped | ONE 327 nonfoil | 478558 |
| buylist | 1434697136 | (FOIL)(巳年)森/Forest | PRM | 英語 | refused | PL25 6 foil | 650231 |
| buylist | 1434590471 | (FOIL)(巳年)桜族の長老/Sakura-Tribe Elder | PRM | 英語 | refused | PL25 4 foil | 629885 |
| buylist | 1423919315 | (FOIL)(午年)腐食の荒馬/Caustic Bronco | PRM | 英語 | refused | PL26 1 foil | 684549 |
| buylist | 1423919313 | (FOIL)(午年)祝福されたエミエル/Emiel the Blessed | PRM | 英語 | refused | PL26 3 foil | 684551 |
| buylist | 1423919311 | (FOIL)(午年)早駆ける業火、カラミティ/Calamity, Galloping Inferno | PRM | 英語 | refused | PL26 4 foil | 684582 |
| buylist | 1423919309 | (FOIL)(午年)平地/Plains | PRM | 英語 | refused | PL26 5 foil | 684583 |
| buylist | 1497667897 | (ファイレクシア語)飢餓の声、ヴォリンクレックス/Vorinclex, Voice of Hunger | SLD | 英語 | skipped | SLD 213 nonfoil | 242372 |
| buylist | 1497647533 | (ファイレクシア語)大修道士、エリシュ・ノーン/Elesh Norn, Grand Cenobite | SLD | 英語 | skipped | SLD 209 nonfoil | 242368 |
| buylist | 1497655776 | (ファイレクシア語)異端の法務官、ウラブラスク/Urabrask, Heretic Praetor | SNC | 英語 | skipped | SNC 360 nonfoil | 268402 |
| retail | 179728 | (FOIL)(ファイレクシア語)異端の法務官、ウラブラスク/Urabrask, Heretic Praetor《ファイレクシア語》【SNC】 | SNC | ファイレクシア語 | skipped | SNC 360 foil | 268402 |
| retail | 180529 | [EX+](FOIL)(ファイレクシア語)異端の法務官、ウラブラスク/Urabrask, Heretic Praetor《ファイレクシア語》【SNC】 | SNC | ファイレクシア語 | skipped | SNC 360 foil | 268402 |
| retail | 178882 | [EX+](ファイレクシア語)異端の法務官、ウラブラスク/Urabrask, Heretic Praetor《ファイレクシア語》【SNC】 | SNC | ファイレクシア語 | skipped | SNC 360 nonfoil | 268402 |
| buylist | 1354167732 | (ショーケース枠)高徳の調停者、テヴァル/Teval, Arbiter of Virtue | TDM | 英語 | refused | TDM 319 nonfoil | 624028 |
| buylist | 1354166750 | (ショーケース枠)道の体現者、シィコ/Shiko, Paragon of the Way | TDM | 英語 | refused | TDM 317 nonfoil | 625567 |
| buylist | 1354166422 | (ショーケース枠)終わらぬ歌、ウレニ/Ureni, the Song Unending | TDM | 英語 | refused | TDM 321 nonfoil | 624029 |
| buylist | 1354166754 | (ショーケース枠)嵐の中心、ネリーヴ/Neriv, Heart of the Storm | TDM | 英語 | refused | TDM 314 nonfoil | 624026 |
| buylist | 1354166112 | (ショーケース枠)全族党に連なる者、ベトー/Betor, Kin to All | TDM | 英語 | refused | TDM 308 nonfoil | 624025 |
| retail | 353953 | (FOIL)(ショーケース枠)終わらぬ歌、ウレニ/Ureni, the Song Unending《英語》【TDM】 | TDM | 英語 | refused | TDM 321 foil | 624029 |
| retail | 353992 | (FOIL)(ショーケース枠)ジェスカイの道師、ナーセット/Narset, Jeskai Waymaster《英語》【TDM】 | TDM | 英語 | refused | TDM 407 foil | 625310 |
| buylist | 1474795025 | (FOIL)(フルアート)火の王ズーコ/Fire Lord Zuko | TLA | 英語 | refused | TLA 315 foil | 660616 |
| buylist | 1466853548 | (FOIL)(フルアート)破壊のニンジャ、ラファエロ/Raphael, Ninja Destroyer | TMT | 英語 | refused | TMT 218 foil | 679123 |
| buylist | 1354583009 | (FOIL)(フルアート)キャスリン・ジェインウェイ艦長/Captain Kathryn Janeway | TRK | 英語 | refused | TRK 340 foil | 706180 |
| buylist | 1354583451 | (FOIL)(フルアート)科学技官、ミスター・スポック/Mr. Spock, Science Officer | TRK | 英語 | refused | TRK 353 foil | 725113 |
| buylist | 1354583053 | (FOIL)(フルアート)データ少佐/Lieutenant Commander Data | TRK | 英語 | refused | TRK 359 foil | 725115 |
| retail | 424917 | (サージFOIL)(フルアート)平地/Plains《英語》【TRK】 | TRK | 英語 | refused | TRK 482 foil | 725195 |
| retail | 424975 | (FOIL)(フルアート)データ少佐/Lieutenant Commander Data《英語》【TRK】 | TRK | 英語 | refused | TRK 359 foil | 725115 |
| buylist | 1497676824 | (FOIL)沼/Swamp | UND | 英語 | refused | UND 92 foil | 208384 |
| buylist | 1497676823 | (FOIL)森/Forest | UND | 英語 | refused | UND 96 foil | 208379 |
| buylist | 1497676822 | (FOIL)平地/Plains | UND | 英語 | refused | UND 88 foil | 208386 |
| buylist | 1497676788 | (FOIL)島/Island | UND | 英語 | refused | UND 90 foil | 208383 |
| buylist | 1497676787 | (FOIL)山/Mountain | UND | 英語 | refused | UND 94 foil | 208382 |

## Land packs against the store's pictures

Each APAC and EURO land was checked by viewing the store's picture beside the reference picture of the printing it lands on.

| listing | pack | land | store picture | lands on | tcgplayer | reference picture |
|---|---|---|---|---|---|---|
| 45988 | EURO3 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/121moriE.jpg) | PELP 11 | 21642 | [scryfall](https://cards.scryfall.io/normal/front/d/a/da9112dd-ee4d-4554-87d4-3421fc6a9101.jpg) |
| 45989 | EURO3 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/122yamaE.jpg) | PELP 13 | 21648 | [scryfall](https://cards.scryfall.io/normal/front/3/f/3f5e8055-3ae8-4708-b430-e72cf988e702.jpg) |
| 45990 | EURO3 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/123heitiE.jpg) | PELP 14 | 21651 | [scryfall](https://cards.scryfall.io/normal/front/8/3/83995327-f921-4262-863b-f8ff49f44986.jpg) |
| 45991 | EURO3 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/124simaE.jpg) | PELP 12 | 21645 | [scryfall](https://cards.scryfall.io/normal/front/6/2/62e230bc-a6df-4934-9a35-b87790daacae.jpg) |
| 45992 | EURO3 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/125numaE.jpg) | PELP 15 | 21654 | [scryfall](https://cards.scryfall.io/normal/front/6/8/689eb54c-f99c-4f29-b2b9-4762c7a778cc.jpg) |
| 45993 | EURO2 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/126yamaE.jpg) | PELP 8 | 21647 | [scryfall](https://cards.scryfall.io/normal/front/b/3/b36c3a0c-554c-40e7-a443-951108c52487.jpg) |
| 45994 | EURO2 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/127numa.jpg) | PELP 10 | 21653 | [scryfall](https://cards.scryfall.io/normal/front/5/e/5e3264ab-2fe4-4708-97d6-36c51f83a414.jpg) |
| 45995 | EURO2 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/128moriE.jpg) | PELP 6 | 21641 | [scryfall](https://cards.scryfall.io/normal/front/a/6/a6e62fd9-c184-4763-ad6c-8d2d7560879b.jpg) |
| 45996 | EURO2 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/129heitiE.jpg) | PELP 9 | 21650 | [scryfall](https://cards.scryfall.io/normal/front/a/2/a2f3809e-e08e-45ff-8324-4046022fc6dd.jpg) |
| 45997 | EURO2 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/130simaE.jpg) | PELP 7 | 21644 | [scryfall](https://cards.scryfall.io/normal/front/9/0/9097b246-a7a6-4dad-ad5b-5703eac4b7f0.jpg) |
| 45998 | EURO1 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/131yamaE.jpg) | PELP 3 | 21646 | [scryfall](https://cards.scryfall.io/normal/front/8/8/88f58cf9-a4ca-4a91-a800-9658b2689581.jpg) |
| 45999 | EURO1 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/132moriE.jpg) | PELP 1 | 21640 | [scryfall](https://cards.scryfall.io/normal/front/3/5/356547d1-f97e-4ef6-ab32-43e4673393ff.jpg) |
| 46000 | EURO1 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/133numaE.jpg) | PELP 5 | 21652 | [scryfall](https://cards.scryfall.io/normal/front/1/2/12230b2f-06f6-4c9f-93e4-ed9755d88979.jpg) |
| 46001 | EURO1 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/134simaE.jpg) | PELP 2 | 21643 | [scryfall](https://cards.scryfall.io/normal/front/a/f/aff6f306-4e54-4535-aa35-f7ef058fec49.jpg) |
| 46002 | EURO1 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/135heitiE.jpg) | PELP 4 | 21649 | [scryfall](https://cards.scryfall.io/normal/front/b/1/b1b2f459-8878-4008-9c40-46f706d6872a.jpg) |
| 46008 | APAC3 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/141numaE.jpg) | PALP 15 | 21677 | [scryfall](https://cards.scryfall.io/normal/front/3/e/3e033e21-8003-4a19-a711-d23cd1d718cc.jpg) |
| 46009 | APAC3 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/142moriE.jpg) | PALP 11 | 21668 | [scryfall](https://cards.scryfall.io/normal/front/9/3/93dc440e-53f8-45d7-bc3b-c9b9a67767de.jpg) |
| 46010 | APAC3 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/143simaE.jpg) | PALP 12 | 21671 | [scryfall](https://cards.scryfall.io/normal/front/c/0/c0360544-7ec7-43a4-8c15-b2471ec0c125.jpg) |
| 46011 | APAC3 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/144heitiE.jpg) | PALP 14 | 21675 | [scryfall](https://cards.scryfall.io/normal/front/4/6/46ca9523-e126-467d-9d78-823d2e89837d.jpg) |
| 46012 | APAC3 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/145yamaE.jpg) | PALP 13 | 21672 | [scryfall](https://cards.scryfall.io/normal/front/f/a/fadd5e4b-9833-4564-a7d2-3ac1364f40d5.jpg) |
| 46013 | APAC2 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/146moriE.jpg) | PALP 6 | 21666 | [scryfall](https://cards.scryfall.io/normal/front/0/e/0ec326ea-771a-4cb4-8d4e-b3b189e8cd78.jpg) |
| 46014 | APAC2 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/147yamaE.jpg) | PALP 8 | 21673 | [scryfall](https://cards.scryfall.io/normal/front/e/1/e1af2d09-908e-442e-a9d0-9c618a71a327.jpg) |
| 46015 | APAC2 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/148heitiE.jpg) | PALP 9 | 21674 | [scryfall](https://cards.scryfall.io/normal/front/0/9/09c9e066-5bff-4e35-bc21-5054b9ff07a2.jpg) |
| 46016 | APAC2 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/149simaE.jpg) | PALP 7 | 21670 | [scryfall](https://cards.scryfall.io/normal/front/1/4/140d4a7b-95b6-4911-99b5-7e8586255fc7.jpg) |
| 46017 | APAC2 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/150numaE.jpg) | PALP 10 | 21679 | [scryfall](https://cards.scryfall.io/normal/front/2/b/2b42c421-da39-41e1-af2e-005aebb3a7c7.jpg) |
| 46018 | APAC1 | Swamp | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/151numaE.jpg) | PALP 5 | 21678 | [scryfall](https://cards.scryfall.io/normal/front/9/1/913f761f-dd7b-4c91-b4e9-5903f86079f0.jpg) |
| 46019 | APAC1 | Forest | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/152moriE.jpg) | PALP 1 | 21667 | [scryfall](https://cards.scryfall.io/normal/front/7/a/7aee0798-703a-40e1-9a01-dfbaceb255f4.jpg) |
| 46020 | APAC1 | Mountain | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/153yamaE.jpg) | PALP 3 | 18100 | [scryfall](https://cards.scryfall.io/normal/front/c/5/c5a93b1c-51aa-483c-b33b-76b5a74a067d.jpg) |
| 46021 | APAC1 | Island | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/154simaE.jpg) | PALP 2 | 21669 | [scryfall](https://cards.scryfall.io/normal/front/0/8/082f6551-2332-4a9b-9865-aae19156b3dd.jpg) |
| 46022 | APAC1 | Plains | [store](https://www.cardrush-mtg.jp/data/cardrushmtg/product/155heitiE.jpg) | PALP 4 | 21676 | [scryfall](https://cards.scryfall.io/normal/front/5/e/5e8b29d9-b20c-437f-96ec-1b0009719820.jpg) |
