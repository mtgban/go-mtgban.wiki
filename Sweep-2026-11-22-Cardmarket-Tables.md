# Cardmarket tables 2026-11-22: per-product evidence

_Evidence for [mtgban/go-mtgban#1499](https://github.com/mtgban/go-mtgban/pull/1499), measured in the 2026-11-22 sweep._


Census walk of the Index resolution (every Cardmarket product of Magic, One Piece, Pokemon and Yu-Gi-Oh) on origin/master 512f9d829 against the branch, with the 2026-11-21 datastores and catalogs. Only the products below change.

| game | products changed | moves |
|---|---|---|
| Magic | 2 of 118,188 | 567757, 567767: H1R foil uuid -> the `_e` etched printing |
| One Piece | 4 of 7,793 | 2 refused -> landed, 2 twin -> landed |
| Pokemon | 27 of 75,774 | 22 twin -> landed, 873099/873102 refused -> landed, 728280 refused -> skipped, 861240/887449 refused -> twin |
| Yu-Gi-Oh | 1 of 70,223 | 265494 refused -> skipped |

**Magic, H1R.** MTGJSON gives H1R 21 and 31 the mcmId of the V.2 foil-etched
products (567757, 567767). The other 38 H1R cards carry their V.1. CardTrader's
"Etched Foil" blueprints 157763 and 157753 link those two products, so they
go in `etchedPrintings`. The V.1 products 566871 and 566792 keep the foil
printing. The two mcmIds are reported upstream to MTGJSON in a CSV kept
outside the repo.

**One Piece.** Each row's product ids run consecutively with its already
linked neighbours, and its TCGplayer ids sit inside theirs:
- 708380 Sasaki -> 509460 "Sasaki (Event Pack Vol. 2)"; neighbours 708379 -> 509459, 708384 -> 509461
- 762653 Trafalgar Law -> 539175 "Trafalgar Law (Event Pack Vol. 3)"; neighbours 762654 -> 539174, 762656 -> 539176
- 867186 Miss.Valentine(Mikita) -> 672377 "Miss.Valentine(Mikita) (Dash Pack)"; neighbours 867185 -> 672376, 867187 -> 672378
- 902492 Monkey.D.Luffy P-099 -> 714352 "Monkey.D.Luffy (4th Anniversary Treasure Campaign Pack)"; neighbours 902491 -> 714353, 902493 -> 714351

Mapping (landed over landed + refused + error + twin): 96.076% -> 96.127%.

bantool also merges `onePieceEventLinks` into Card Game Corner's One Piece
bridge. None of today's 3,956 captured Card Game Corner One Piece listings
names 708380, 762653, 867186 or 902492, so nothing moves there.

**Pokemon.** For each of the 22 linked rows, three sources agree: the
CardTrader version, exactly one free row the CardTrader version names, and the
TCGplayer product name. Every target printing is held by exactly one product.

| Cardmarket id | shelf | Cardmarket name, number | CardTrader version (blueprint) | TCGplayer product named |
|---|---|---|---|---|
| 280579 | EX Ruby & Sapphire | "Darkness Energy" 93 | "Winner Holo Promo 93/109" (117215) | 224355 "Darkness Energy (Special) - 93/109 (Cosmos Holo) [Winner]" |
| 547906 | Darkness Ablaze | "Tapu Koko" 61 | "Non-Holo \| B&B Kit 061" (145777) | 220092 "Tapu Koko - 061/189 (Non-Holo)" |
| 576708 | Wizards Black Star Promos | "Eevee" 11 | "Non-Holo JR Stamp Rally \| 11" (388476) | 618732 "Eevee (JR East Stamp Rally)" |
| 727118 | Obsidian Flames | "Palafin" 062 | "Non-Holo Prerelase Kit" (312389) | 515291 "Palafin - 062/197" |
| 727120 | Obsidian Flames | "Togekiss" 085 | "Non-Holo \| 085/197" (312387) | 515288 "Togekiss" |
| 766960 | Paldea Evolved | "Orthworm" 151 | "Non-Holo \| 151/193" (365943) | 547651 "Orthworm - 151/193" |
| 789025 | Stellar Crown | "Bouffalant" 119 | "Non-Holo Build & Battle Kit \| 119" (317103) | 576969 "Bouffalant - 119/142" |
| 794900 | 151 | "Ditto" 132 | "Non-Holo \| B&B Kit 132" (312086) | 591109 "Ditto - 132/165" |
| 799715 | Surging Sparks | "Rabsca" 014 | "Non-Holo \| 014/191" (332031) | 594469 "Rabsca" |
| 799716 | Surging Sparks | "Gouging Fire" 038 | "Non-Holo \| 038/191" (332033) | 594470 "Gouging Fire - 038/191" |
| 799718 | Surging Sparks | "Tapu Koko" 065 | "Non-Holo \| 065/191" (332035) | 594471 "Tapu Koko - 065/191 (Non-Holo)" |
| 800148 | Twilight Masquerade | "Teal Mask Ogerpon" 024 | "Cosmos Holo \| 024/167" (311022) | 599649 "Teal Mask Ogerpon - 024/167 (Cosmos Holo)" |
| 801568 | 151 | "Vileplume" 045 | "Non-Holo 045/165" (311720) | 604897 "Vileplume - 045/165" |
| 801569 | 151 | "Moltres" 146 | "Non-Holo \| 146/165" (311721) | 598050 "Moltres - 146/165" |
| 828100 | Destined Rivals: Additionals | "Ethan's Typhlosion" 034 | "Non-Holo \| 034/182" (335927) | 637651 "Ethan's Typhlosion - 034/182 (Non-holo)" |
| 828101 | Destined Rivals: Additionals | "Misty's Gyarados" 049 | "Non-Holo \| 049/182" (335926) | 635481 "Misty's Gyarados - 049/182 (Non-holo)" |
| 841266 | Stellar Crown | "Melmetal ex" 105 | "Prerelease Stamp \| 105/142" (357806) | 664145 "Melmetal ex (Stellar Crown Stamped)" |
| 841269 | Stellar Crown | "Greninja ex" 041 | "Prerelease Stamp \| 041/142" (357794) | 664056 "Greninja ex (Stellar Crown Stamped)" |
| 841271 | Surging Sparks | "Black Kyurem ex" 048 | "Prerelease Stamp \| 048/191" (357818) | 664141 "Black Kyurem ex (Surging Sparks Stamped)" |
| 841276 | Surging Sparks | "Archaludon ex" 130 | "Prerelease Stamp \| 130/191" (357842) | 664147 "Archaludon ex (Surging Sparks Stamped)" |
| 854291 | Mega Evolution: Additionals | "Yveltal" 088 | "Mega Evolution Stamped \| 088/132" (374263) | 659592 "Yveltal (Mega Evolution Stamped)" |
| 921294 | MEP Black Star Promos | "Kommo-o" 114 | "STAFF \| MEP 114" (422957) | 734563 "Kommo-o - 114 [Staff]" |

Ultra Ball 873099 and 873102 go to 704904 and 710279, TCGplayer's EUIC and
EUIC Staff rows. Cardmarket added them on 2026-02-16, the day after the Europe
International Championship, in a batch (873095-873106) of International
Championship merchandise: eight EUIC 2026 items, two LAIC 2026 playmats
(873103, 873104) and these two Ultra Balls. 873099 directly follows the four
EUIC competitor items (playmat, deck box, pin, sleeves) and 873102 directly
follows the EUIC staff playmat and pin. The LAIC copy is 861240, added
2025-11-27, four days after LAIC, and it trends at 127.43 EUR against 16.38
and 27.45 EUR here. CardTrader's blueprints 374072 and 374073 sit directly
before its EUIC 2026 and LAIC 2026 merchandise blueprints 374074-374085, though
it labels them "League Promo" with no TCGplayer id (reported upstream to
CardTrader in a CSV kept outside the repo).

728280 Vitality Band sits in the SVI 197 slot after 728279 Ultra Ball SVI 196
on the Prize Pack Series Three shelf (201 products). Neither TPCi's Series
Three card list, whose SVI trainers stop at Ultra Ball SVI 196, nor
TCGplayer's Prize Pack group has a Vitality Band, so it goes in
`pokemonUnmade`.

Mapping (twins counted against): 97.226% -> 97.312%.

Side effect: once 873099 and 873102 land by id, `twinsAmong`'s existing rule
counts the other two Ultra Ball MEG 131 products as twins:
- 861240, the LAIC 2025 copy (added 2025-11-27)
- 887449, avg7 EUR 900, likely the EUIC Top 8

Both were held back until another source confirms them. TCGMarket has no price for 710547, the
EUIC Top 8 row. The shelf line still counts them among its twins, but the
named "no printing for 861240 ... Promos+++" line goes away. Named refusal
lines go from 5 to 3.
TCGplayer has no Latin America Ultra Ball 131 product, so 861240 has nothing to
link to, and 887449 -> 710547 has no price to confirm it; neither is linked.

Heads-up for the next spread audit: 854291 Yveltal lands on 659592, where
TCGMarket says 38.30 USD against Cardmarket's 2.46 EUR trend. CardTrader
prices the same id at 3.40 USD, so the TCGplayer number is the outlier and
the link stands.

Heads-up: 280579 Darkness Energy is Cardmarket's only product for the RS 93
holo promo, while the datastore has two free rows there: the Winner row
224355 (TCGMarket 99.99 USD) and the plain Cosmos Holo row 562023 (49.94 USD).
CardTrader's linked blueprint 117215 says Winner, and its unlinked 117214 is
the plain holo, so the row follows CardTrader. Cardmarket trends at 32.53 EUR,
so the product may be selling both copies.

921294 Kommo-o MEP 114 [Staff] was added to Cardmarket on 2026-11-03. The row
is right today (CardTrader "STAFF | MEP 114", the datastore's staff row,
TCGplayer 734563 "Kommo-o - 114 [Staff]") and goes redundant once CardTrader
fills blueprint 422957's TCGplayer id.

**Yu-Gi-Oh.** 265494 Spellbinding Circle is filed on Starter Deck: Kaiba
Reloaded. None of that shelf's 48 datastore cards or 51 TCGplayer products is
Spellbinding Circle; the card is Yugi Reloaded YSYR-EN041.
