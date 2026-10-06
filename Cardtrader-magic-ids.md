# Card Trader Magic: which id names the printing

_Evidence for [mtgban/go-mtgban#1144](https://github.com/mtgban/go-mtgban/pull/1144), measured in the 2026-10-05 sweep._


Measured 2026-10-05 on origin/master 4a59b4b42 against the Magic datastore of
that day, by replaying a capture of the Card Trader Magic feed (123,541
blueprints, one listing per blueprint x finish x language) through
`processProducts`, before and after `cardtrader: tell two printings of one card
by number`, `cardtrader: refuse an unresolved id on a Secret Lair deck shelf`
and `cardtrader: read the Media Inserts shelf as MTGJSON names it`. Per key
(blueprint x finish x language) the replay moved 62, lost 30, gained 3 and
turned 52 refusals or skips into silent drops, all listed below by class.

## Two ids naming one card in two printings

`namedID` returned the scryfall id whenever both ids named the same card.
On 49 blueprints that id names a printing the blueprint does not sell while
the TCGplayer id agrees with the blueprint's collector number or with English:
the Chinese alt art (`5ED 147s`, `POR 57s`), the dagger variant (`DRK 107†`),
the swapped borderless and etched twin (`2X2 345` and `2X2 427`, seven cards),
a neighbouring World Championship number (`WC97 js438` for `js440`) and a
neighbouring Secret Lair number (`SLD 7067` for `7064`, the foil on its `7064★`
twin).

The rule: of the two printings, the one whose collector number equals the
blueprint's (leading zeros trimmed, case folded); failing that the same
comparison with the printing's leading letters dropped (`js440`, `kb302sb`);
failing that the English one if only one is; else scryfall, as before.
85 blueprints have two such ids of which 49 are decided; the other 36 keep
scryfall (the scryfall printing carries the number, as on the PTC basics, or
nothing decides).

Result, 59 keys moved, every English one onto the printing the TCGplayer id
and the number name (57 keys, about 1,730 listings), none gained. One real
loss and one correction, both foreign listings on blueprints Card Trader
shares across languages. The TCGplayer id names the English printing and
`Match` resets a foreign listing carried on an id to that printing's number,
so the listing is dropped instead of landing on a printing it may not be:

| key | listings | before | after |
|---|---|---|---|
| Crop Rotation, Media Inserts, jp | 9 | PMEI 2020-7 (right) | dropped |
| Reality Ripple, Mirage, es | 3 | MIR 87† (wrong) | dropped |

MIR 87† is the Spanish Shaper Guildmage misprint (artist D. Alexander Gregory,
where MIR 87 is Alan Rabinowitz). Card Trader sells that misprint under its
own blueprint, 44026, which still lands on 87†, so the 3 Spanish listings of
the regular Mirage blueprint 34601 were priced as the misprint and dropping
them is a correction.

Crop Rotation jp is the only real loss. A later fix should go through
`mediaInsertOriginals` in `mtgmatcher/magic/rules.go`, which already tells the
Japanese original (2020-7) from the English reprint (2025-9), rather than a
scraper fallback to the scryfall printing: that would bring Reality Ripple's
wrong 87† landing back.

## Blueprints carrying a sibling's scryfall id

Two blueprints carry the scryfall id of a sibling blueprint with the same
name, so neither number nor language separates the printings: Bombardment
62502 (the "No PW Symbol" blueprint's id, CMB2 53 for CMB1 53) and Illuminate
History 155482 (the Prerelease blueprint's id, PSTX 108s for the promo pack
108p). `tcgplayerIDWins` names them; 3 keys moved onto CMB1 53 and PSTX 108p.

## Secret Lair Commander Deck: Odds and Ends

The deck released 2026-09-28 and the datastore holds only its SLD 2116-2132
cards, not the 70 reprints (TCGplayer 721364-721491). The blueprints carry a
TCGplayer id that resolves nowhere, and the shelf branch then guessed by
number: 42 keys refused and 28 landed on unrelated printings. An unresolved
id now refuses silently. Earlier decks' reprints became The List rows with
their own TCGplayer ids, so the id path will land these once the datastore
catches up. The 28 landings that go, each with the printing it was on:

| card | number | was |
|---|---|---|
| Adarkar Wastes | 243 | PLST M3C-316 |
| Aeon Engine | 052 | C19 52 |
| Approach of the Second Sun | 001 | PLST AKH-4 |
| Command Beacon | 279 | PLST C15-56 |
| Drowned Catacomb | 290 | SLD 457 |
| Ethersworn Sphinx | 195 | MH2 195 |
| Exchange of Words | 045 | UNF 45 |
| Fatespinner | 036 | PLST MRD-36 |
| Fractured Identity | 037 | SLD 272 |
| Glacial Fortress | 307 | SLD 456 |
| Imprisoned in the Moon | 069 | SLD 1102 |
| Inniaz, the Gale Force | 012 | JMP 12 |
| Isolated Chapel | 301 | SLD 739 |
| Leadership Vacuum | 009 | C19 9 |
| Marvo, Deep Operative | 007 | MKC 7 |
| Master of Predicaments | 067 | M15 67 |
| Planeswalker's Mischief | 029 | PLS 29 |
| Ponder | 073 | PLST C21-125 |
| Profane Transfusion | 145 | CMR 145 |
| Psychic Battle | 068 | INV 68 |
| Rapid Hybridization | 093 | PLST C21-126 |
| Shared Fate | 049 | PLST MRD-49 |
| Space Beleren | 178 | UNF 178 |
| Swift Reconfiguration | 010 | NEC 10 |
| Talisman of Progress | 313 | SLD 1052 |
| Vesuvan Drifter | 010 | MAT 10 |
| Wayfarer's Bauble | 315 | PLST 5DN-165 |
| Yavimaya, Cradle of Growth | 409 | SLD 2813 |

Ten Hatsune Miku token-pair keys move from skipped to silent, no change in
outcome. Hatsune Miku Congregate 004 (no ids) still lands on PLST DMR-4.

## Media Inserts

MTGJSON names the shelf `Media and Collaboration Promos`; the promo-set lookup
by Card Trader's wording found nothing. Three keys gained, all verified by
Cardmarket id against the datastore: Captain America, Living Legend 2026-16
(PMEI 2026-16), Turtle Lair 2026-12 (PMEI 2026-12) and Harald, King of
Skemfar jp (PMEI 2021-3). Nalathni Dragon jp now preprocesses and Match lands
it, but the listing is dropped for its language like the two losses above.

## Left refused

Zendikar Rising, Crimson Vow, March of the Machine, Lorwyn Eclipsed and
Marvel Super Heroes promo blueprints that carry only a Cardmarket id, or ids
the datastore has never held, copy placeholder products no printing backs;
refusing them is correct.
