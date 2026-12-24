# Sealed store ids in four small games, 2026-12-23

_Evidence for [mtgban/non-mtg-sealed#32](https://github.com/mtgban/non-mtg-sealed/pull/32), measured in the 2026-12-23 sweep._


Replay of Card Game Corner (Lorcana, Riftbound, Flesh and Blood) and Miniature Market (Gundam) sealed through their own matching on the 2026-12-23 datastores, before and after the ids of this change were patched into them. One capture of each feed served both runs.

| target | landed before | landed after |
|---|---|---|
| lorcana cardgamecorner_sealed | 4 of 28 | 12 of 28 |
| riftbound cardgamecorner_sealed | 7 of 12 | 12 of 12 |
| fleshandblood cardgamecorner_sealed | 0 of 2 | 2 of 2 |
| gundam miniaturemarket_sealed | 12 of 13 | 13 of 13 |

16 gained, 0 lost, 0 moved, 39 unchanged. The 16 Lorcana rows still refused are Italian copies.

## Listings that changed

| target | store id | store name | before | product after |
|---|---|---|---|---|
| fleshandblood cardgamecorner_sealed | 39319 | Flesh and Blood Mazzo - Blitz Deck - Boltyn English | refused: no product of that name | bol-237756 Monarch Blitz Deck - Boltyn |
| fleshandblood cardgamecorner_sealed | 39313 | Flesh and Blood - Blitz Deck - Briar English | refused: no product of that name | bri-248242 Tales of Aria Blitz Deck - Briar |
| lorcana cardgamecorner_sealed | 165119 | Archazia's Island English | refused: no product of that name | 7-607758 Disney Lorcana: Archazia's Island Booster Box |
| lorcana cardgamecorner_sealed | 154763 | Azurite Sea Stitch Collector's Gift Set English | refused: no product of that name | 6-578122 Disney Lorcana: Stitch Collector's Gift Set |
| lorcana cardgamecorner_sealed | 206261 | Lorcana - Sussurri nel Pozzo - Bundle Starter Deck English | refused: no product of that name | 10-655174 Disney Lorcana: Whispers in the Well Starter Deck [Set of 2] |
| lorcana cardgamecorner_sealed | 172543 | Reign of Jafar - Booster Pack Display English | refused: no product of that name | 8-623064 Disney Lorcana: Reign of Jafar Booster Box |
| lorcana cardgamecorner_sealed | 172539 | Lorcana - Reign of Jafar - Bundle Starter Deck English | refused: no product of that name | 8-630012 Disney Lorcana: Reign of Jafar Starter Deck [Set of 2] |
| lorcana cardgamecorner_sealed | 177524 | Lorcana - Il Regno di Jafar Booster Pack da 12 Carte English | refused: no product of that name | 8-623063 Disney Lorcana: Reign of Jafar Booster Pack |
| lorcana cardgamecorner_sealed | 212215 | WINTERSPELL - GIFT SET Lorcana English | refused: no product of that name | 11-668328 Disney Lorcana: Winterspell Gift Box - Scrooge McDuck |
| lorcana cardgamecorner_sealed | 237599 | Into the Inkdark English | refused: no product of that name | 15-723336 Disney Lorcana: Into the Inkdark Booster Box |
| riftbound cardgamecorner_sealed | 224294 | Riftbound: League of Legends TCG - Radiance Vault - ENG English | refused: no product of that name | rad-711372 Radiance - Vault Bundle |
| riftbound cardgamecorner_sealed | 233223 | Riftbound: League of Legends Box - Legacy (24 Bustine) ENG English | refused: no product of that name | lgc-712806 Legacy - Booster Display |
| riftbound cardgamecorner_sealed | 215206 | Spiritforged Bulk Runes - Riftbound: League of Legends TCG English | refused: no product of that name | sfd-678130 Riftbound: Bulk Runes |
| riftbound cardgamecorner_sealed | 224296 | Riftbound: League of Legends TCG - Radiance Evelynn & Seraphine Showdown Deck - EN English | refused: no product of that name | rad-711368 Radiance - Showdown Decks: Evelynn vs Seraphine |
| riftbound cardgamecorner_sealed | 233236 | Riftbound Legacy Champion Deck Tryndamare ENG English | refused: no product of that name | lgc-736053 Legacy - Champion Deck (Tryndamere) |
| gundam miniaturemarket_sealed | 019a0243767f700f9be01f5d4e0d3260 | GUNDAM Card Game: Destiny Ignition [ST09] - Ultimate Deck | refused: unknown card name | st09-680468 Starter Deck 09: Destiny Ignition |

## Evidence per id

| game | store | id | reason | evidence |
|---|---|---|---|---|
| lorcana | cardgamecornerId | 165119 | no store id; the name states too little for the resolver | booster box; the English page of a twin whose Italian page is SKU 7ARCBOX-IT, both with the Italian picture \| product picture https://tcgplayer-cdn.tcgplayer.com/product/607758_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/mini/lorcana_set_7_booster_850x850_it.png |
| lorcana | cardgamecornerId | 154763 | no store id; the name states too little for the resolver | Stitch Collector's Gift Set, same box \| product picture https://tcgplayer-cdn.tcgplayer.com/product/578122_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/lorcana-azurite-sea-stitch-gift-set-eng.jpg |
| lorcana | cardgamecornerId | 206261 | no store id; the name states too little for the resolver | bundle of both starter decks, SKU 10WTWDECK-EN, the picture shows the two \| product picture https://tcgplayer-cdn.tcgplayer.com/product/655174_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/lorc_4.jpg |
| lorcana | cardgamecornerId | 172543 | no store id; the name states too little for the resolver | 24-pack display, SKU 8JAFBOX-EN \| product picture https://tcgplayer-cdn.tcgplayer.com/product/623064_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/jafir.jpg |
| lorcana | cardgamecornerId | 172539 | no store id; the name states too little for the resolver | bundle of both starter decks, SKU 8JAFDECK-EN, the picture shows the two \| product picture https://tcgplayer-cdn.tcgplayer.com/product/630012_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/deck_jaf.png |
| lorcana | cardgamecornerId | 177524 | no store id; the name states too little for the resolver | one 12-card pack, SKU 8JAFB-EN; its Italian twin is 177529, both with the Italian picture \| product picture https://tcgplayer-cdn.tcgplayer.com/product/623063_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/lorcana-il-regno-di-jafar-booster-pack-da-12-carte-ita.jpg |
| lorcana | cardgamecornerId | 212215 | no store id; the name states too little for the resolver | Scrooge McDuck gift box, same box \| product picture https://tcgplayer-cdn.tcgplayer.com/product/668328_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/prodotti/gift_sett.jpg |
| lorcana | cardgamecornerId | 237599 | no store id; the name states too little for the resolver | booster box, SKU 15ITD-EN; its Italian twin is 237598 \| product picture https://tcgplayer-cdn.tcgplayer.com/product/723336_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/lorcana/lorcana.jpg |
| riftbound | cardgamecornerId | 224294 | no store id; the name states too little for the resolver | Radiance vault, same box \| product picture https://tcgplayer-cdn.tcgplayer.com/product/711372_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/Screenshot_2026-06-29_alle_11.03.56.png |
| riftbound | cardgamecornerId | 233223 | no store id; the name states too little for the resolver | box of 24, English flag on the picture \| product picture https://tcgplayer-cdn.tcgplayer.com/product/712806_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/Screenshot_2026-11-04_alle_11.09.29.png |
| riftbound | cardgamecornerId | 215206 | no store id; the name states too little for the resolver | Bulk Runes, same box \| product picture https://tcgplayer-cdn.tcgplayer.com/product/678130_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/50011_1.jpg |
| riftbound | cardgamecornerId | 224296 | no store id; the name states too little for the resolver | Evelynn vs Seraphine, same box \| product picture https://tcgplayer-cdn.tcgplayer.com/product/711368_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/Screenshot_2026-06-29_alle_11.10.57.png |
| riftbound | cardgamecornerId | 233236 | no store id; the name states too little for the resolver | the box reads "Tryndamere", the store spells "Tryndamare" \| product picture https://tcgplayer-cdn.tcgplayer.com/product/736053_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/Screenshot_2026-11-04_alle_11.38.58.png |
| fleshandblood | cardgamecornerId | 39319 | no store id; the name states too little for the resolver | Monarch box, Boltyn \| product picture https://tcgplayer-cdn.tcgplayer.com/product/237756_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/flesh_and_blood/mazzi/DECKFLESH04.jpg |
| fleshandblood | cardgamecornerId | 39313 | no store id; the name states too little for the resolver | Tales of Aria box, Briar \| product picture https://tcgplayer-cdn.tcgplayer.com/product/248242_400w.jpg \| store picture https://www.cardgamecorner.com/prodotti/flesh_and_blood/mazzi/DECKFLESH020102.png |
| gundam | miniaturemarketId | 019a0243767f700f9be01f5d4e0d3260 | the store calls ST09 an Ultimate Deck | [ST09] in the name; CardTrader 374970 "Destiny Ignition Ultimate Deck" is on this product and ST09 has no other single deck \| product picture https://tcgplayer-cdn.tcgplayer.com/product/680468_400w.jpg |
| gundam | cardtraderId | 424028 | not listed by TCGplayer, so not in the datastore | Judge Pack 01 and 02 are ignored the same way; TCGplayer lists the pack's cards, not the pack |

CardTrader 424028 "Judge Pack 03" (Gundam) is ignored: TCGplayer lists the cards of the pack, not the pack, as for Judge Pack 01 and 02.
