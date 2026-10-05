# Hareruya promo shelf rows

_Evidence for [mtgban/go-mtgban#1122](https://github.com/mtgban/go-mtgban/pull/1122), measured in the 2026-10-05 sweep._


Replay of the storefront's own catalog (122,504 listings, retail and buylist)
on the Magic datastore of 2026-10-05, before and after the rows in
`hareruya/preprocess.go` that name a promo by the wording one side of the
storefront uses and the other leaves untranslated. Nothing is lost; every
listing that changes is listed, as (side, product id, title, before, after).

The shared words moved with them: `BOXプロモ` now reads as the Buy a Box
promo, which sends the one listing the number could not place to its own
printing, and `リリースプロモ` as the release promo, which is how the three
Year of the Ox cards (Moraug, Ox of Agonas, Angrath) are told from the
set's own.

Two landings rest on a reading rather than a number. Serra Angel (BOXプロモ,
retro frame) now lands on PWOS 1 on the buylist as the retail line already
did; P30A 1 and P30H 1 are the other candidates, and the storefront's
wording does not tell them apart. Counterspell's textless MagicCon promo
lands on PF24 1 for both finishes, the only textless printing (PF26 5 is
retro frame).

Left refused: Lightning Bolt MagicCon (PF19 1 or PF25 13), Serra Avatar
(Japan Junior Tournament), the misprints, the Urza's land variants, the March
of the Machine and Foundations promo pack stamps the datastore holds no
printing of, and the borderless Lord of the Rings pair.

## moved (7)

| side | id | title | before | after |
|---|---|---|---|---|
| retail | 26235 | 【Foil】《ロウクス/Rhox》(S00プロモ)[NEM-P] 緑R | NEM 112 foil | S00 43 foil |
| retail | 29554 | 【Foil】《黎明をもたらす者レイヤ/Reya Dawnbringer》(リリースプロモ)[10ED-P] 白 | 10E 35★ foil | P10E 35 foil |
| retail | 104361 | 【Foil】《精神石/Mind Stone》(2021年版プロモ)[流星マーク] 茶 | DCI 11 foil | PW21 5 foil |
| retail | 30816 | 【Foil】《審判の日/Day of Judgment》(BOXプロモ)[ZEN-P] 白 | P11 1 foil | PZEN 9★ foil |
| buylist | 183172 | 【EN】【Foil】■拡張アート■《シニスター・シックスにご用心！/Behold the Sinister Six!》(その他プロモ)[流星マーク] 黒R | PSPM 51s foil | PURL 2025-4 foil |
| retail | 135132 | 《ホビット庄の友、ガンダルフ/Gandalf, Friend of the Shire》(コマンドフェスト) [流星マーク]青 | PLTR 401s foil | PF23 1 nonfoil |
| buylist | 150865 | 【EN】【Foil】《ホビット庄の友、ガンダルフ/Gandalf, Friend of the Shire》(Play Promo) [流星マーク]青 | PLTR 401s foil | PF23 1 foil |

## gained (37)

| side | id | title | before | after |
|---|---|---|---|---|
| buylist | 101681 | 【EN】【Foil】《アクームの怒り、モラウグ/Moraug, Fury of Akoum》(リリースプロモ)[流星マーク] 赤 | refused | PL21 1 foil |
| retail | 188223 | ■旧枠■《逃げ場なし/Nowhere to Run》(スタンダード・ショーダウン)[流星マーク] 黒 | refused | PW26 1 nonfoil |
| retail | 189535 | ■テキストレス■《フィンドホーンのエルフ/Fyndhorn Elves》(コマンドフェスト)[その他プロモ] 緑 | refused | PF26 2 nonfoil |
| retail | 195150 | ■拡張アート■《思いがけない客たち/An Unexpected Party》(マジック・プレゼンツプロモ)[流星マーク] 白 | refused | PW26 14 nonfoil |
| retail | 189536 | 【Foil】■テキストレス■《フィンドホーンのエルフ/Fyndhorn Elves》(コマンドフェスト)[その他プロモ] 緑 | refused | PF26 2 foil |
| retail | 195155 | 【Foil】■拡張アート■《思いがけない客たち/An Unexpected Party》(マジック・プレゼンツプロモ)[流星マーク] 白 | refused | PW26 14 foil |
| retail | 30626 | 【Foil】《叫び大口/Shriekmaw》(プレリリース)[LRW-P] 黒U | skipped | PLRW 139★ foil |
| retail | 92580 | 【Foil】■テキストボックスレス■《包囲の塔、ドラン/Doran, the Siege Tower》 (ゲームデー)[その他プロモ] 金 | refused | PCMP 10 foil |
| retail | 156042 | ■テキストレス■《対抗呪文/Counterspell》(MagicConプロモ)[その他プロモ] 青 | refused | PF24 1 nonfoil |
| retail | 149563 | 【Foil】■テキストレス■《対抗呪文/Counterspell》(MagicConプロモ)[その他プロモ] 青 | refused | PF24 1 foil |
| retail | 129501 | 【Foil】《秘儀の印鑑/Arcane Signet》(30周年記念)[流星マーク] 茶 | refused | P30M 1F foil |
| retail | 30636 | 【Foil】《垣のトロール/Hedge Troll》(プレリリース)[PLC-P] 緑U | skipped | PPLC 151★ foil |
| retail | 30632 | 【Foil】《嵐の精体/Storm Entity》(プレリリース)[FUT-P] 赤U | skipped | PFUT 122★ foil |
| retail | 30662 | 【Foil】《武道家の学徒/Budoka Pupil》(プレリリース)[BOK-P] 緑U | skipped | PBOK 122★ foil |
| retail | 30656 | 【Foil】《大地の怒り/Force of Nature》(プレリリース)[9ED-P] 緑 | skipped | P9ED 242★ foil |
| buylist | 180049 | 【EN】【Foil】■ボーダーレス■《ティファ・ロックハート/Tifa Lockhart》(Premier Play)[流星マーク] 緑 | refused | PF25 9 foil |
| buylist | 180035 | 【EN】■ボーダーレス■《ティファ・ロックハート/Tifa Lockhart》(Premier Play)[流星マーク] 緑 | refused | PF25 9 nonfoil |
| buylist | 30822 | 【EN】【Foil】《セラの天使/Serra Angel》(BOXプロモ)[旧枠プロモ] 白 | refused | PWOS 1 foil |
| buylist | 189833 | 【EN】【Foil】■旧枠■《洪水の大口へ/Into the Flood Maw》(スタンダード・ショーダウン)[流星マーク] 青 | refused | PW26 8 foil |
| buylist | 120954 | 【EN】【エッチング・Foil】《秘儀の印鑑/Arcane Signet》(30周年記念)[流星マーク] 茶 | refused | P30M 1F★ etched |
| buylist | 178406 | 【EN】【Foil】■旧枠■《スリヴァーの巣/Sliver Hive》(その他プロモ)[流星マーク] 土地 | refused | PF25 7 foil |
| buylist | 178405 | 【EN】【Foil】■旧枠■《精霊龍、ウギン/Ugin, the Spirit Dragon》(その他プロモ)[流星マーク] 無 | refused | PF25 6 foil |
| buylist | 29551 | 【EN】【Foil】《コーの空漁師/Kor Skyfisher》(URL入りイベントプロモ)[新枠プロモ] 白 | refused | PURL 23 foil |
| buylist | 116415 | 【EN】【Foil】《儚い存在/Ephemerate》(夏休み)[流星マーク] 白 | refused | PSVC 1 foil |
| buylist | 172451 | 【EN】【Foil】《思案/Ponder》(その他プロモ)[流星マーク] 青 | refused | PF25 2 foil |
| buylist | 149563 | 【EN】【Foil】■テキストレス■《対抗呪文/Counterspell》(MagicConプロモ)[その他プロモ] 青 | refused | PF24 1 foil |
| buylist | 195158 | 【EN】【Foil】■拡張アート■《ウッド・エルフ/Wood Elves》(スタンダード・ショーダウン)[流星マーク] 緑 | refused | PW26 16 foil |
| buylist | 194747 | 【EN】【Foil】《悪戯の神、ロキ/Loki, God of Mischief》(その他イベント記念系)[流星マーク] 青 | refused | PMEI 2026-14 foil |
| buylist | 156042 | 【EN】■テキストレス■《対抗呪文/Counterspell》(MagicConプロモ)[その他プロモ] 青 | refused | PF24 1 nonfoil |
| buylist | 192019 | 【EN】【Foil】■旧枠■《対抗呪文/Counterspell》(MagicConプロモ)[流星マーク] 青 | refused | PF26 5 foil |
| buylist | 192721 | 【EN】【Foil】《邪悪なる行い/Dark Deed》(スタンダード・ショーダウン)[流星マーク] 黒R | refused | PW26 12 foil |
| buylist | 192719 | 【EN】【Foil】《卓越した観察眼、エコー/Echo, Perceptive Prodigy》(コマンダーイベントプロモ)[流星マーク] 青 | refused | PW26 11 foil |
| buylist | 101674 | 【EN】【Foil】《ボーラスの城塞/Bolas's Citadel》(旧枠プロモ)[流星マーク] 黒 | refused | PLG21 3 foil |
| buylist | 29871 | 【EN】【Foil】《ゴブリンの戦長/Goblin Warchief》(2006年度版FNM)[DCIマーク] 赤 | refused | F06 5 foil |
| buylist | 29652 | 【EN】■テキストボックスレス■《電解/Electrolyze》(ゲームデー)[その他プロモ] 金 | refused | PCMP 1 nonfoil |
| buylist | 129501 | 【EN】【Foil】《秘儀の印鑑/Arcane Signet》(30周年記念)[流星マーク] 茶 | refused | P30M 1F foil |
| buylist | 186280 | 【EN】【Foil】■フルアート■《統率の塔/Command Tower》(コマンダーイベントプロモ)[流星マーク] 土地 | refused | PW25 17 foil |

## lost (0)

| side | id | title | before | after |
|---|---|---|---|---|
