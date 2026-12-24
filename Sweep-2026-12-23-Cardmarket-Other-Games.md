# Sweep 2026-12-23: Cardmarket non-Magic, gained and moved products

_Evidence for [mtgban/go-mtgban#1909](https://github.com/mtgban/go-mtgban/pull/1909), measured in the 2026-12-23 sweep._


Walk of each game's whole Cardmarket catalog through the Index scraper's own resolution, master 332398477 against the pull request's tip 53b6e0a20, on the 2026-12-23 datastores and the CardTrader bridge captured that day. One row per Cardmarket product whose verdict changed; a product that is not listed did not move. The independent reviewer re-ran the walk and got the same rows.

| game | landed before | landed after | other changes |
|---|---|---|---|
| Gundam | 2190 | 2192 | refused 4 to 2 |
| Flesh and Blood | 17347 | 17349 | twin 68 to 66, refused 10 to 8, 2 now foreign |
| Riftbound | 1715 | 1764 | skipped 116 to 67 |
| One Piece | 7572 | 7587 | twin 144 to 133, refused and error 48 to 43, skipped 5 to 6 |
| Lorcana | 3662 | 3662 | none |

"twin" is a product that gave way to another product landing on the same printing; "foreign" is a non-English product skipped quietly. No new printing is shared by two products in any game, and One Piece drops from 2 shared ids to 0.

cardgamecorner One Piece, which reads the same links: landed 3670 to 3672, refused 7 to 5. `STP0P001V1` lands on `p-001_544773_foil` and `UP0OP07047V1` on `op07-047_646725_foil`; nothing is lost or moved.

## Gundam

| product | shelf | name | before | after |
|---|---|---|---|---|
| 922940 | Unnumbered Promos | Mutual Attraction (GD05-106) | refused | `gd05-106_735348` |
| 922941 | Winner Cards | Mutual Attraction (GD05-106) | refused | `gd05-106_735349_holofoil` |

## Riftbound

| product | shelf | name | before | after |
|---|---|---|---|---|
| 922555 | Plated Legends - Metal Cards | Ahri, Nine-Tailed Fox (V.1 - Rare) | skipped | `opp-689170` |
| 922556 | Plated Legends - Metal Cards | Darius, Hand of Noxus (V.1 - Rare) | skipped | `opp-689169` |
| 922557 | Plated Legends - Metal Cards | Jinx, Loose Cannon (V.1 - Rare) | skipped | `opp-689168` |
| 922558 | Plated Legends - Metal Cards | Kai'Sa, Daughter of the Void (V.1 - Rare) | skipped | `opp-689166` |
| 922560 | Plated Legends - Metal Cards | Lee Sin, Blind Monk (V.1 - Rare) | skipped | `opp-689171` |
| 922564 | Plated Legends - Metal Cards | Leona, Radiant Dawn (V.1 - Rare) | skipped | `opp-689173` |
| 922572 | Plated Legends - Metal Cards | Miss Fortune, Bounty Hunter (V.1 - Rare) | skipped | `opp-689176` |
| 922576 | Plated Legends - Metal Cards | Sett, The Boss (V.1 - Rare) | skipped | `opp-689177` |
| 922580 | Plated Legends - Metal Cards | Teemo, Swift Scout (V.1 - Rare) | skipped | `opp-689174` |
| 922588 | Plated Legends - Metal Cards | Viktor, Herald of the Arcane (V.1 - Rare) | skipped | `opp-689175` |
| 922592 | Plated Legends - Metal Cards | Volibear, Relentless Storm (V.1 - Rare) | skipped | `opp-689167` |
| 922597 | Plated Legends - Metal Cards | Yasuo, Unforgiven (V.1 - Rare) | skipped | `opp-689172` |
| 922607 | Plated Legends - Metal Cards | Draven, Glorious Executioner (V.1 - Rare) | skipped | `opp-689184` |
| 922610 | Plated Legends - Metal Cards | Rumble, Mechanized Menace (V.1 - Rare) | skipped | `opp-689192` |
| 922611 | Plated Legends - Metal Cards | Lucian, Purifier (V.1 - Rare) | skipped | `opp-689189` |
| 922612 | Plated Legends - Metal Cards | Rek'Sai, Void Burrower (V.1 - Rare) | skipped | `opp-689191` |
| 922613 | Plated Legends - Metal Cards | Ornn, Fire Below the Mountain (V.1 - Rare) | skipped | `opp-689190` |
| 922615 | Plated Legends - Metal Cards | Jax, Grandmaster at Arms (V.1 - Rare) | skipped | `opp-689188` |
| 922616 | Plated Legends - Metal Cards | Irelia, Blade Dancer (V.1 - Rare) | skipped | `opp-689187` |
| 922617 | Plated Legends - Metal Cards | Azir, Emperor of the Sands (V.1 - Rare) | skipped | `opp-689183` |
| 922618 | Plated Legends - Metal Cards | Ezreal, Prodigal Explorer (V.1 - Rare) | skipped | `opp-689185` |
| 922619 | Plated Legends - Metal Cards | Renata Glasc, Chem-Baroness (V.1 - Rare) | skipped | `opp-689182` |
| 922620 | Plated Legends - Metal Cards | Sivir, Battle Mistress (V.1 - Rare) | skipped | `opp-689193` |
| 922621 | Plated Legends - Metal Cards | Fiora, Grand Duelist (V.1 - Rare) | skipped | `opp-689186` |
| 922622 | Plated Legends - Metal Cards | Jhin, Virtuoso (V.1 - Rare) | skipped | `opp-696691` |
| 922623 | Plated Legends - Metal Cards | Rengar, Pridestalker (V.1 - Rare) | skipped | `opp-696698` |
| 922624 | Plated Legends - Metal Cards | Pyke, Bloodharbor Ripper (V.1 - Rare) | skipped | `opp-696697` |
| 922625 | Plated Legends - Metal Cards | Vi, Piltover Enforcer (V.1 - Rare) | skipped | `opp-696701` |
| 922626 | Plated Legends - Metal Cards | Lillia, Bashful Bloom (V.1 - Rare) | skipped | `opp-696694` |
| 922627 | Plated Legends - Metal Cards | Master Yi, Wuju Master (V.1 - Rare) | skipped | `opp-696695` |
| 922628 | Plated Legends - Metal Cards | Vex, Gloomist (V.1 - Rare) | skipped | `opp-696700` |
| 922629 | Plated Legends - Metal Cards | Ivern, Green Father (V.1 - Rare) | skipped | `opp-696690` |
| 922630 | Plated Legends - Metal Cards | Diana, Scorn of the Moon (V.1 - Rare) | skipped | `opp-696689` |
| 922631 | Plated Legends - Metal Cards | Leblanc, Deceiver (V.1 - Rare) | skipped | `opp-696693` |
| 922632 | Plated Legends - Metal Cards | Kha'Zix, Voidreaver (V.1 - Rare) | skipped | `opp-696692` |
| 922633 | Plated Legends - Metal Cards | Poppy, Keeper of the Hammer (V.1 - Rare) | skipped | `opp-696696` |
| 922634 | Plated Legends - Metal Cards | Akali, Rogue Assassin (V.1 - Rare) | skipped | `opp-722791` |
| 922635 | Plated Legends - Metal Cards | Renekton, Butcher of the Sands (V.1 - Rare) | skipped | `opp-722820` |
| 922636 | Plated Legends - Metal Cards | Zed, Master of Shadows (V.1 - Rare) | skipped | `opp-722830` |
| 922637 | Plated Legends - Metal Cards | Nasus, Curator of the Sands (V.1 - Rare) | skipped | `opp-722816` |
| 922638 | Plated Legends - Metal Cards | Shen, Eye of Twilight (V.1 - Rare) | skipped | `opp-722829` |
| 922639 | Plated Legends - Metal Cards | Jayce, Defender of Tomorrow (V.1 - Rare) | skipped | `opp-722795` |
| 922640 | Plated Legends - Metal Cards | Kennen, Heart of the Tempest (V.1 - Rare) | skipped | `opp-722810` |
| 922641 | Plated Legends - Metal Cards | Mel, Soul's Reflection (V.1 - Rare) | skipped | `opp-722814` |
| 922642 | Plated Legends - Metal Cards | Ambessa, Matriarch of War (V.1 - Rare) | skipped | `opp-722793` |
| 922644 | Plated Legends - Metal Cards | Annie, Dark Child (V.1 - Rare) | skipped | `opp-689178` |
| 922645 | Plated Legends - Metal Cards | Garen, Might of Demacia (V.1 - Rare) | skipped | `opp-689181` |
| 922646 | Plated Legends - Metal Cards | Lux, Lady of Luminosity (V.1 - Rare) | skipped | `opp-689180` |
| 922647 | Plated Legends - Metal Cards | Master Yi, Wuju Bladesman (V.1 - Rare) | skipped | `opp-689179` |

## Flesh and Blood

| product | shelf | name | before | after |
|---|---|---|---|---|
| 663168 | Uprising | Aether Ashwing // Ash (Cold Foil) | twin | `upr043_275748_coldfoil` |
| 663169 | Uprising | Aether Ashwing // Ash (Marvel) | twin | `upr043_275749_coldfoil` |
| 804341 | Rosetta | Shock Charmers (Regular) | refused | foreign |
| 804342 | Rosetta | Arcanite Skullcap (Regular) | refused | foreign |

## One Piece

| product | shelf | name | before | after |
|---|---|---|---|---|
| 700885 | Paramount War | Brook (OP02-040) | `op02-040_486363`, `op02-040_486363_foil` | `op02-040_486363_foil` |
| 700886 | Paramount War | Monkey.D.Luffy (OP02-041) (V.1) | `op02-041_486367`, `op02-041_486367_foil` | `op02-041_486367_foil` |
| 729839 | Special Tournament Promos | Spandam (OP03-086) (V.1) | twin | `op03-086_514192_foil` |
| 729840 | Special Tournament Promos | Spandam (OP03-086) (V.2) | twin | `op03-086_514189_foil` |
| 729841 | Special Tournament Promos | Spandam (OP03-086) (V.3) | twin | `op03-086_514190_foil` |
| 765979 | Reprints | Brook (OP02-040) | refused | `op02-040_486363` |
| 765980 | Reprints | Monkey.D.Luffy (OP02-041) | error | `op02-041_486367` |
| 766636 | Special Tournament Promos | Monkey.D.Luffy (P-001) (V.2) | twin | `p-001_544773_foil` |
| 766638 | Special Tournament Promos | Monkey.D.Luffy (P-001) (V.4) | twin | `p-001_544775_foil` |
| 766652 | Special Tournament Promos | Trafalgar Law (ST03-008) (V.4) | twin | `st03-008_544789_foil` |
| 766654 | Special Tournament Promos | Trafalgar Law (ST03-008) (V.6) | twin | `st03-008_544793_foil` |
| 768136 | Romance Dawn (Pre-Errata) | Trafalgar Law (OP01-002) (V.1) | twin | `op01-002_ct277476` |
| 768161 | Romance Dawn (Pre-Errata) | Bepo (OP01-049) | error | `op01-049_ct277562_foil` |
| 768180 | Romance Dawn (Pre-Errata) | Officer Agents (OP01-087) | error | `op01-087_ct277564` |
| 840707 | Unnumbered Promos | Trafalgar Law (OP07-047) (V.1) | twin | `op07-047_646725_foil` |
| 840709 | Special Tournament Promos | Trafalgar Law (OP07-047) (V.1) | twin | `op07-047_646726_foil` |
| 852388 | The Best Vol.2 | Roronoa Zoro (OP06-118) | `op06-118_656164`, `op06-118_656164_foil` | `op06-118_656164_foil` |
| 852482 | The Best Vol.2 | Basil Hawkins (OP10-109) (V.1) | `op10-109_656132`, `op10-109_656132_foil` | `op10-109_656132_foil` |
| 852614 | The Best Vol.2 | Charlotte Brulee (ST20-003) (V.1) | `st20-003_581063` | `st20-003_656007` |
| 852800 | Learn Together Deck Set 01 | Roronoa Zoro (OP06-118) | twin | `op06-118_656164` |
| 852811 | Learn Together Deck Set 01 | Basil Hawkins (OP10-109) | error | `op10-109_656132` |
| 902485 | Winner Cards | Monkey.D.Luffy (P-161) | `p-161_733376_foil` | skipped |

## Notes

- Riftbound: the 49 links are inference from four agreeing signals (the shelf's Plated Legend ribbon and CardTrader's naming, CardTrader's Prize Wall blueprints linking this shelf's retired ids while its Best Of blueprints link others, sellers' notes, and supply), not a published id. Each lands on a metal Prize Wall nonfoil row of its own legend and none on a Best Of row. 67 products of the shelf stay skipped: 58 V.2 Regional Championship foils and 9 Radiance V.1.
- One Piece 902485 is skipped on purpose: its picture is the P-110 winner card that 904170 already prices; 923867 is the real P-161.
- One Piece 852614 is the only product where the table and CardTrader's bridge disagree; the table now answers first, in the scraper and in cardgamecorner's bridge alike.
- The 2024 Vol.2 Online readings of P-001 and ST03-008 rest on small Cardmarket pictures where the stamp is barely legible; CardTrader's Regional 2024 blueprints carry the same TCGplayer ids.
- Where before or after shows two ids, the product priced a non-foil and a foil row; the four booster foils now price the foil row alone.
