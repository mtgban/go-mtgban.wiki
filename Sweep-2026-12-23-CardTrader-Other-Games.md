# Sweep 2026-12-23: CardTrader non-Magic, gained and moved listings

_Evidence for [mtgban/go-mtgban#1908](https://github.com/mtgban/go-mtgban/pull/1908), measured in the 2026-12-23 sweep._


Replay of the 2026-12-23 CardTrader feed through `processProducts`, master 332398477 against the pull request, on that day's datastores. A key is one blueprint under one set of listing flags (language, finish, edition). Keys with the same blueprint and the same before and after share a row; 0 listings means the replay held a stand-in key for a blueprint with nothing listed.

| game | landed / refused / silent before | after |
|---|---|---|
| Yu-Gi-Oh | 80456 / 113 / 494 | 80465 / 112 / 486 |
| Pokemon | 44435 / 38072 / 2943 | 44438 / 38067 / 2945 |
| Riftbound | 2510 / 134 / 12 | 2452 / 109 / 95 |
| Flesh and Blood | 18219 / 1407 / 100 | 18210 / 1416 / 100 |
| Gundam | 2206 / 11 / 35 | 2208 / 11 / 33 |
| Lorcana | 6667 / 21 / 64 | 6667 / 21 / 64 |
| One Piece | 7953 / 237 / 239 | 7953 / 237 / 239 |

These counts include stand-ins and non-English shelves, so they are not mapping rates.

## Yu-Gi-Oh

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 108024 | Tour Guide From the Underworld | Oversized | Duel Overload | 2 | 5 | DUOV DUOV-EN057 1stedition (TCGplayer 210265) | DUOV unlimited (TCGplayer 210878) |
| 288189 | Purrely | Platinum Secret Rare | 25th Anniversary Rarity Collection II | 2 | 29 | RA02 RA02-EN018 1stedition (TCGplayer 550973) | RA02 RA02-EN018 1stedition (TCGplayer 550971) |
| 288191 | Purrely | Prismatic Collector's Rare | 25th Anniversary Rarity Collection II | 2 | 27 | RA02 RA02-EN018 1stedition (TCGplayer 550971) | RA02 RA02-EN018 1stedition (TCGplayer 550974) |
| 288192 | Purrely | Prismatic Ultimate Rare | 25th Anniversary Rarity Collection II | 2 | 28 | RA02 RA02-EN018 1stedition (TCGplayer 550974) | RA02 RA02-EN018 1stedition (TCGplayer 550973) |
| 341993 | Blackwing - Gale the Whirlwind | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 0 | silent | 25YC 25YC-ENP03 limited |
| 341996 | Shaddoll Fusion | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 0 | silent | 25YC 25YC-ENP09 limited |
| 342000 | The Arrival Cyberse @Ignister | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 1 | silent | 25YC 25YC-ENP07 limited |
| 342002 | Pot of Desires | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 4 | silent | 25YC 25YC-ENP10 limited |
| 342004 | Gagaga Magician | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 2 | silent | 25YC 25YC-ENP04 limited |
| 342005 | D/D/D Wave High King Caesar | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 0 | silent | 25YC 25YC-ENP06 limited |
| 342006 | Effect Veiler | Ultra Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 0 | silent | 25YC 25YC-EN002 limited |
| 342008 | Dante, Traveler of the Burning Abyss | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 2 | silent | 25YC 25YC-ENP05 limited |
| 342010 | Cyber Dragon | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 1 | silent | 25YC 25YC-ENP02 limited |
| 342011 | Charge of the Light Brigade | Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 1 | silent | 25YC 25YC-ENP08 limited |
| 342013 | Card Trooper | Super Rare / World Championship Qualifier | Championship Prize Cards 2025 | 1 | 1 | silent | 25YC 25YC-EN003 limited |
| 346316 | Cyber Dragon | Rare / World Championship Series | Championship Prize Cards 2025 | 1 | 0 | 25YC 25YC-ENP02 limited | 25YC 25YC-ENP02 limited (TCGplayer 637083) |
| 360351 | Hecahands Yadel | Starlight Rare | Phantom Revenge | 2 | 26 | PHRE PHRE-EN002 1stedition (TCGplayer 665403) | PHRE PHRE-EN002 1stedition (TCGplayer 668954) |
| 404796 | Performapal Skullcrobat Joker | Common | Legendary Arc-V Decks | 2 | 39 | LAVD LAVD-ENO03 1stedition (TCGplayer 708269) | LAVD LAVD-ENO03 1stedition (TCGplayer 708270) |
| 404797 | Performapal Skullcrobat Joker | Secret Rare | Legendary Arc-V Decks | 2 | 37 | LAVD LAVD-ENO03 1stedition (TCGplayer 708270) | LAVD LAVD-ENO03 1stedition (TCGplayer 708269) |
| 404835 | Speedroid Terrortop | Common | Legendary Arc-V Decks | 2 | 39 | LAVD LAVD-ENS03 1stedition (TCGplayer 708348) | LAVD LAVD-ENS03 1stedition (TCGplayer 708349) |
| 404836 | Speedroid Terrortop | Ultra Rare | Legendary Arc-V Decks | 2 | 36 | LAVD LAVD-ENS03 1stedition (TCGplayer 708349) | LAVD LAVD-ENS03 1stedition (TCGplayer 708348) |
| 404838 | Speedroid Taketomborg | Common | Legendary Arc-V Decks | 2 | 37 | LAVD LAVD-ENS05 1stedition (TCGplayer 708351) | LAVD LAVD-ENS05 1stedition (TCGplayer 708352) |
| 404839 | Speedroid Taketomborg | Ultra Rare | Legendary Arc-V Decks | 2 | 40 | LAVD LAVD-ENS05 1stedition (TCGplayer 708352) | LAVD LAVD-ENS05 1stedition (TCGplayer 708351) |
| 404849 | Speedroid Darumaknocker | Common | Legendary Arc-V Decks | 2 | 32 | LAVD LAVD-ENS15 1stedition (TCGplayer 708362) | LAVD LAVD-ENS15 1stedition (TCGplayer 708363) |
| 404850 | Speedroid Darumaknocker | Ultra Rare | Legendary Arc-V Decks | 2 | 34 | LAVD LAVD-ENS15 1stedition (TCGplayer 708363) | LAVD LAVD-ENS15 1stedition (TCGplayer 708362) |
| 404870 | Hi-Speedroid Glider #2 | Common | Legendary Arc-V Decks | 2 | 38 | LAVD LAVD-ENS35 1stedition (TCGplayer 708383) | LAVD LAVD-ENS35 1stedition (TCGplayer 708384) |
| 404871 | Hi-Speedroid Glider #2 | Ultra Rare | Legendary Arc-V Decks | 2 | 38 | LAVD LAVD-ENS35 1stedition (TCGplayer 708384) | LAVD LAVD-ENS35 1stedition (TCGplayer 708383) |
| 404872 | Hi-Speedroid Rubber Band Shooter | Common | Legendary Arc-V Decks | 1 | 35 | LAVD LAVD-ENS36 1stedition (TCGplayer 708385) | LAVD LAVD-ENS36 1stedition (TCGplayer 708386) |
| 404873 | Hi-Speedroid Rubber Band Shooter | Ultra Rare | Legendary Arc-V Decks | 2 | 39 | LAVD LAVD-ENS36 1stedition (TCGplayer 708386) | LAVD LAVD-ENS36 1stedition (TCGplayer 708385) |
| 415386 | Solemn Judgment | Super Rare / YCS Stamp | Championship Prize Cards 2026 | 1 | 1 | OP12 OP12-EN003 unlimited (TCGplayer 205790) | refused |
| 64296 | Flamvell Commando | Ultimate Rare | Ancient Prophecy | 1 | 7 | ANPR ANPR-EN086 unlimited (TCGplayer 33209) | ANPR ANPR-EN086 unlimited (TCGplayer 58482) |
| 64297 | Flamvell Commando | Ultra Rare | Ancient Prophecy | 1 | 5 | ANPR ANPR-EN086 unlimited (TCGplayer 58482) | ANPR ANPR-EN086 unlimited (TCGplayer 33209) |
| 64297 | Flamvell Commando | Ultra Rare | Ancient Prophecy | 1 | 3 | ANPR ANPR-EN086 1stedition (TCGplayer 58482) | ANPR ANPR-EN086 1stedition (TCGplayer 33209) |
| 68013 | Dance Princess of the Ice Barrier | Oversized | Starstrike Blast | 1 | 0 | STBL STBL-EN033 unlimited (TCGplayer 38567) | MISC STBL-EN033 1stedition (TCGplayer 605078) |
| 69411 | Ancient Gear Gadjiltron Dragon | Oversized | Structure Deck: Machine Re-Volt | 1 | 0 | SD10 SD10-EN001 unlimited (TCGplayer 25558) | VBX SD10-EN001 limited (TCGplayer 181001) |
| 70061 | Odd-Eyes Vortex Dragon | Oversized | Dimension of Chaos | 1 | 0 | refused | MISC DOCS-EN045 1stedition (TCGplayer 605079) |
| 70988 | Blue-Eyes White Dragon | Secret Rare | Duelist of the Roses | 1 | 0 | refused | silent |
| 70989 | Exodia the Forbidden One | Secret Rare | Duelist of the Roses | 1 | 0 | VDP DDS-003 unlimited (TCGplayer 22942) | silent |
| 70990 | Dark Magician | Secret Rare | Duelist of the Roses | 1 | 1 | FL1 FL1-EN002 limited (TCGplayer 25361) | silent |
| 71171 | Machina Fortress | Oversized | Structure Deck: Machina Mayhem | 1 | 0 | SDMM SDMM-EN001 unlimited (TCGplayer 34641) | VBX SDMM-EN001 limited (TCGplayer 181002) |
| 72252 | Gem-Knight Tourmaline | Common | Star Pack Arc-V | 2 | 8 | SP15 SP15-EN001 1stedition (TCGplayer 99879) | SP15 SP15-EN001 1stedition (TCGplayer 99880) |
| 72257 | Lava Battleguard | Common | Star Pack Arc-V | 2 | 8 | SP15 SP15-EN003 1stedition (TCGplayer 99887) | SP15 SP15-EN003 1stedition (TCGplayer 99888) |
| 72262 | XX-Saber Boggart Knight | Common | Star Pack Arc-V | 2 | 7 | SP15 SP15-EN006 1stedition (TCGplayer 99859) | SP15 SP15-EN006 1stedition (TCGplayer 99860) |
| 72265 | Constellar Algiedi | Shatterfoil | Star Pack Arc-V | 1 | 1 | SP15 SP15-EN007 1stedition (TCGplayer 99797) | SP15 SP15-EN007 1stedition (TCGplayer 99798) |
| 72268 | Mobius the Mega Monarch | Common | Star Pack Arc-V | 2 | 4 | SP15 SP15-EN009 1stedition (TCGplayer 99807) | SP15 SP15-EN009 1stedition (TCGplayer 99808) |
| 72270 | Stargazer Magician | Common | Star Pack Arc-V | 2 | 11 | SP15 SP15-EN010 1stedition (TCGplayer 99803) | SP15 SP15-EN010 1stedition (TCGplayer 99804) |
| 72280 | Performapal Hip Hippo | Common | Star Pack Arc-V | 2 | 10 | SP15 SP15-EN015 1stedition (TCGplayer 99815) | SP15 SP15-EN015 1stedition (TCGplayer 99816) |
| 72286 | Aria the Melodious Diva | Common | Star Pack Arc-V | 2 | 5 | SP15 SP15-EN018 1stedition (TCGplayer 99863) | SP15 SP15-EN018 1stedition (TCGplayer 99864) |
| 72288 | Mozarta the Melodious Maestra | Shatterfoil | Star Pack Arc-V | 2 | 7 | SP15 SP15-EN019 1stedition (TCGplayer 99809) | SP15 SP15-EN019 1stedition (TCGplayer 99810) |
| 72297 | Performapal Fire Mufflerlion | Common | Star Pack Arc-V | 2 | 12 | SP15 SP15-EN024 1stedition (TCGplayer 99811) | SP15 SP15-EN024 1stedition (TCGplayer 99812) |
| 72307 | Raidraptor - Vanishing Lanius | Shatterfoil | Star Pack Arc-V | 2 | 6 | SP15 SP15-EN029 1stedition (TCGplayer 99837) | SP15 SP15-EN029 1stedition (TCGplayer 99838) |
| 72312 | Frightfur Bear | Common | Star Pack Arc-V | 2 | 9 | SP15 SP15-EN031 1stedition (TCGplayer 99875) | SP15 SP15-EN031 1stedition (TCGplayer 99876) |
| 72313 | Rune-Eyes Pendulum Dragon | Common | Star Pack Arc-V | 2 | 10 | SP15 SP15-EN032 1stedition (TCGplayer 99839) | SP15 SP15-EN032 1stedition (TCGplayer 99840) |
| 72316 | X-Saber Souza | Shatterfoil | Star Pack Arc-V | 2 | 12 | SP15 SP15-EN033 1stedition (TCGplayer 99793) | SP15 SP15-EN033 1stedition (TCGplayer 99794) |
| 72320 | Constellar Pleiades | Shatterfoil | Star Pack Arc-V | 2 | 8 | SP15 SP15-EN035 1stedition (TCGplayer 99789) | SP15 SP15-EN035 1stedition (TCGplayer 99790) |
| 72324 | Polymerization | Common | Star Pack Arc-V | 2 | 7 | SP15 SP15-EN038 1stedition (TCGplayer 99791) | SP15 SP15-EN038 1stedition (TCGplayer 99792) |
| 72326 | Gem-Knight Fusion | Common | Star Pack Arc-V | 2 | 8 | SP15 SP15-EN039 1stedition (TCGplayer 99795) | SP15 SP15-EN039 1stedition (TCGplayer 99796) |
| 72329 | Hippo Carnival | Shatterfoil | Star Pack Arc-V | 2 | 7 | SP15 SP15-EN040 1stedition (TCGplayer 99881) | SP15 SP15-EN040 1stedition (TCGplayer 99882) |
| 72337 | Illusion Balloons | Common | Star Pack Arc-V | 2 | 7 | SP15 SP15-EN044 1stedition (TCGplayer 99883) | SP15 SP15-EN044 1stedition (TCGplayer 99884) |
| 72340 | Command Performance | Common | Star Pack Arc-V | 2 | 5 | SP15 SP15-EN046 1stedition (TCGplayer 99867) | SP15 SP15-EN046 1stedition (TCGplayer 99868) |
| 72347 | Wall of Disruption | Common | Star Pack Arc-V | 2 | 10 | SP15 SP15-EN049 1stedition (TCGplayer 99855) | SP15 SP15-EN049 1stedition (TCGplayer 99856) |
| 72599 | Dragunity Arma Leyvaten | Oversized | Structure Deck: Dragunity Legion | 1 | 0 | SDDL SDDL-EN001 unlimited (TCGplayer 39346) | MISC SDDL-EN001 1stedition (TCGplayer 605080) |
| 73238 | Latinum, Exarch of Dark World | Ultimate Rare | Photon Shockwave | 1 | 5 | PHSW PHSW-EN085 unlimited (TCGplayer 57345) | PHSW PHSW-EN085 unlimited (TCGplayer 58392) |
| 73238 | Latinum, Exarch of Dark World | Ultimate Rare | Photon Shockwave | 1 | 6 | PHSW PHSW-EN085 1stedition (TCGplayer 57345) | PHSW PHSW-EN085 1stedition (TCGplayer 58392) |
| 75775 | Tiras, Keeper of Genesis | Oversized | Generation Force | 1 | 0 | GENF GENF-EN044 unlimited (TCGplayer 48063) | MISC GENF-EN044 unlimited (TCGplayer 538842) |
| 78162 | Azure-Eyes Silver Dragon | Oversized | Structure Deck: Saga of Blue-Eyes White Dragon | 1 | 0 | SDBE SDBE-EN040 unlimited (TCGplayer 71265) | VBX SDBE-EN040 limited (TCGplayer 181019) |
| 79651 | Bitron | Starfoil Rare | Star Pack VRAINS | 2 | 9 | SP18 SP18-EN001 1stedition (TCGplayer 163979) | SP18 SP18-EN001 1stedition (TCGplayer 163980) |
| 79655 | Cyberse Wizard | Starfoil Rare | Star Pack VRAINS | 2 | 11 | SP18 SP18-EN003 1stedition (TCGplayer 163983) | SP18 SP18-EN003 1stedition (TCGplayer 163984) |
| 79667 | Linkslayer | Starfoil Rare | Star Pack VRAINS | 2 | 8 | SP18 SP18-EN009 1stedition (TCGplayer 163995) | SP18 SP18-EN009 1stedition (TCGplayer 163996) |
| 79671 | Dotscaper | Starfoil Rare | Star Pack VRAINS | 2 | 4 | SP18 SP18-EN011 1stedition (TCGplayer 163999) | SP18 SP18-EN011 1stedition (TCGplayer 164000) |
| 79677 | Cracking Dragon | Starfoil Rare | Star Pack VRAINS | 2 | 12 | SP18 SP18-EN014 1stedition (TCGplayer 164006) | SP18 SP18-EN014 1stedition (TCGplayer 164005) |
| 79683 | Gouki Riscorpio | Starfoil Rare | Star Pack VRAINS | 2 | 14 | SP18 SP18-EN017 1stedition (TCGplayer 164011) | SP18 SP18-EN017 1stedition (TCGplayer 164012) |
| 79687 | Gouki Twistcobra | Starfoil Rare | Star Pack VRAINS | 2 | 12 | SP18 SP18-EN019 1stedition (TCGplayer 164015) | SP18 SP18-EN019 1stedition (TCGplayer 164016) |
| 79693 | Trickstar Lycoris | Starfoil Rare | Star Pack VRAINS | 2 | 10 | SP18 SP18-EN022 1stedition (TCGplayer 163975) | SP18 SP18-EN022 1stedition (TCGplayer 163976) |
| 79699 | Gateway Dragon | Starfoil Rare | Star Pack VRAINS | 2 | 14 | SP18 SP18-EN025 1stedition (TCGplayer 164019) | SP18 SP18-EN025 1stedition (TCGplayer 164020) |
| 79703 | Linkbelt Wall Dragon | Starfoil Rare | Star Pack VRAINS | 2 | 12 | SP18 SP18-EN027 1stedition (TCGplayer 164023) | SP18 SP18-EN027 1stedition (TCGplayer 164024) |
| 79709 | Altergeist Silquitous | Starfoil Rare | Star Pack VRAINS | 2 | 10 | SP18 SP18-EN030 1stedition (TCGplayer 164030) | SP18 SP18-EN030 1stedition (TCGplayer 164029) |
| 79712 | Link Bumper | Starfoil Rare | Star Pack VRAINS | 2 | 13 | SP18 SP18-EN032 1stedition (TCGplayer 164059) | SP18 SP18-EN032 1stedition (TCGplayer 164058) |
| 79722 | Altergeist Primebanshee | Starfoil Rare | Star Pack VRAINS | 2 | 13 | SP18 SP18-EN037 1stedition (TCGplayer 164068) | SP18 SP18-EN037 1stedition (TCGplayer 164069) |
| 79728 | Trickstar Light Stage | Starfoil Rare | Star Pack VRAINS | 2 | 15 | SP18 SP18-EN040 1stedition (TCGplayer 164035) | SP18 SP18-EN040 1stedition (TCGplayer 164036) |
| 79738 | Three Strikes Barrier | Starfoil Rare | Star Pack VRAINS | 2 | 14 | SP18 SP18-EN045 1stedition (TCGplayer 164046) | SP18 SP18-EN045 1stedition (TCGplayer 164045) |
| 79744 | Altergeist Protocol | Starfoil Rare | Star Pack VRAINS | 2 | 6 | SP18 SP18-EN048 1stedition (TCGplayer 164051) | SP18 SP18-EN048 1stedition (TCGplayer 164052) |
| 81555 | Cyber Dragon Nova | Oversized | Structure Deck: Cyber Dragon Revolution | 1 | 0 | SDCR SDCR-EN038 unlimited (TCGplayer 79520) | VBX SDCR-EN038 limited (TCGplayer 181003) |
| 82118 | Blackwing - Kogarashi the Wanderer | Ultimate Rare | Extreme Victory | 1 | 3 | EXVC EXVC-EN009 unlimited (TCGplayer 40035) | EXVC EXVC-EN009 unlimited (TCGplayer 58404) |
| 82118 | Blackwing - Kogarashi the Wanderer | Ultimate Rare | Extreme Victory | 1 | 5 | EXVC EXVC-EN009 1stedition (TCGplayer 40035) | EXVC EXVC-EN009 1stedition (TCGplayer 58404) |
| 82155 | T.G. Wonder Magician | Ultimate Rare | Extreme Victory | 1 | 6 | EXVC EXVC-EN040 unlimited (TCGplayer 40066) | EXVC EXVC-EN040 unlimited (TCGplayer 58407) |
| 82155 | T.G. Wonder Magician | Ultimate Rare | Extreme Victory | 1 | 12 | EXVC EXVC-EN040 1stedition (TCGplayer 40066) | EXVC EXVC-EN040 1stedition (TCGplayer 58407) |
| 82206 | Gladiator Beast Essedarii | Ultimate Rare | Extreme Victory | 1 | 6 | EXVC EXVC-EN086 unlimited (TCGplayer 40112) | EXVC EXVC-EN086 unlimited (TCGplayer 58412) |
| 82206 | Gladiator Beast Essedarii | Ultimate Rare | Extreme Victory | 1 | 12 | EXVC EXVC-EN086 1stedition (TCGplayer 40112) | EXVC EXVC-EN086 1stedition (TCGplayer 58412) |
| 84644 | Nekroz of Gungnir | Ultimate Rare | Secrets of Eternity | 1 | 3 | SECE SECE-EN044 1stedition (TCGplayer 95490) | SECE SECE-EN044 1stedition (TCGplayer 95491) |
| 86746 | Marincess Sea Horse | Starlight Rare | Rising Rampage | 1 | 2 | RIRA RIRA-EN003 1stedition (TCGplayer 194611) | RIRA RIRA-EN003 1stedition (TCGplayer 194848) |

## Pokemon

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 121229 | Double Colorless Energy | Pokémon League 103/123 | HeartGold & SoulSilver Promos | 1 | 1 | HS 103 nonfoil (TCGplayer 84883) | PR-1539 103 reverseholofoil (TCGplayer 137281) |
| 121229 | Double Colorless Energy | Pokémon League 103/123 | HeartGold & SoulSilver Promos | 1 | 1 | HS 103 reverseholofoil (TCGplayer 84883) | PR-1539 103 reverseholofoil (TCGplayer 137281) |
| 124446 | Chimchar | Holo Promo / 12/17 | POP Series 8 | 1 | 1 | POP-1450 012 nonfoil (TCGplayer 84287) | POP-1450 012 holofoil (TCGplayer 616999) |
| 124453 | Riolu | Holo Promo / 16/17 | POP Series 8 | 1 | 2 | POP-1450 016 nonfoil (TCGplayer 88755) | MCAP 016 holofoil (TCGplayer 616998) |
| 238768 | Latias | Jumbo Oversized | S-P: Sword & Shield Promos | 1 | 1 | refused | silent |
| 238776 | Oricorio | Jumbo Oversized | S-P: Sword & Shield Promos | 1 | 1 | refused | silent |
| 273208 | Metal Energy | 2007 Unnumbered / Holo Promo | League Promos | 1 | 1 | PR-1539 holofoil (TCGplayer 149395) | PR-1539 holofoil (TCGplayer 480652) |
| 351715 | Spiritomb | Reverse Holo Promo 087/132 | Miscellaneous Promos | 1 | 7 | MEG 087 reverseholofoil (TCGplayer 654426) | MCAP 087 reverseholofoil (TCGplayer 661700) |
| 358419 | Deoxys | Non-Holo / 16/107 | Theme Deck & Blisters Exclusives | 1 | 15 | PR-1840 016 holofoil (TCGplayer 174493) | DX 16 nonfoil (TCGplayer 84763) |
| 374072 | Ultra Ball | League Promo / 131/132 | League Promos | 1 | 4 | refused | PR-1539 131 reverseholofoil (TCGplayer 704904) |
| 374073 | Ultra Ball | STAFF / League Promo / 131/132 | League Promos | 1 | 2 | refused | PR-1539 131 reverseholofoil (TCGplayer 710279) |
| 422076 | Kyogre ex | MEP 117 | MEP Black Star Promos | 1 | 6 | refused | MEP 117 holofoil (TCGplayer 731799) |

## Riftbound

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 400787 | Ambessa - The Wolf | Alternate Art | Riftbound x T1 2025 Worlds Champion Collection | 1 | 0 | refused | T12025 T1A001 foil (TCGplayer 716010) |
| 400788 | Xin Zhao - Vigilant | Alternate Art | Riftbound x T1 2025 Worlds Champion Collection | 1 | 0 | refused | T12025 T1A002 foil (TCGplayer 716015) |
| 400789 | Galio - Indefatigable | Alternate Art | Riftbound x T1 2025 Worlds Champion Collection | 1 | 0 | refused | T12025 T1A003 foil (TCGplayer 716020) |
| 400790 | Miss Fortune - Buccaneer | Alternate Art | Riftbound x T1 2025 Worlds Champion Collection | 1 | 0 | refused | T12025 T1A004 foil (TCGplayer 716024) |
| 400791 | Seraphine - Not Alone | Alternate Art | Riftbound x T1 2025 Worlds Champion Collection | 1 | 0 | refused | T12025 T1A005 foil (TCGplayer 716034) |
| 424357 | Blazing Scorcher | Prototype Demo Card | Project K | 1 | 0 | OGN 1 nonfoil (TCGplayer 652771) | silent |
| 424358 | Brazen Buccaneer | Prototype Demo Card | Project K | 1 | 0 | OGN 2 nonfoil (TCGplayer 652772) | silent |
| 424359 | Chemtech Enforcer | Prototype Demo Card | Project K | 1 | 0 | OGN 3 nonfoil (TCGplayer 652773) | silent |
| 424360 | Disintegrate | Prototype Demo Card | Project K | 1 | 0 | OGN 5 nonfoil (TCGplayer 652775) | silent |
| 424361 | Flame Chompers | Prototype Demo Card | Project K | 1 | 0 | OGN 6 nonfoil (TCGplayer 652776) | silent |
| 424362 | Fury Rune | Prototype Demo Card | Project K | 1 | 0 | OGN 7 nonfoil (TCGplayer 652777) | silent |
| 424363 | Legion Rearguard | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424364 | Magma Wurm | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424365 | Noxus Hopeful | Prototype Demo Card | Project K | 1 | 0 | OGN 12 nonfoil (TCGplayer 652783) | silent |
| 424366 | Scrapyard Champion | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424367 | Jinx - Demolitionist | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424368 | Tryndamere - Barbarian | Prototype Demo Card | Project K | 1 | 0 | OGN 34 foil (TCGplayer 652807) | silent |
| 424369 | Vi - Destructive | Prototype Demo Card | Project K | 1 | 0 | OGN 36 foil (TCGplayer 652809) | silent |
| 424370 | Kadregrin the Infernal | Prototype Demo Card | Project K | 1 | 0 | OGN 38 foil (TCGplayer 652811) | silent |
| 424371 | Seal of Fury | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424372 | Volibear - Furious | Prototype Demo Card | Project K | 1 | 0 | OGN 41 foil (TCGplayer 652815) | silent |
| 424373 | Calm Rune | Prototype Demo Card | Project K | 1 | 0 | OGN 42 nonfoil (TCGplayer 652817) | silent |
| 424374 | Clockwork Keeper | Prototype Demo Card | Project K | 1 | 0 | OGN 44 nonfoil (TCGplayer 652820) | silent |
| 424375 | Defy | Prototype Demo Card | Project K | 1 | 0 | OGN 45 nonfoil (TCGplayer 652821) | silent |
| 424376 | En Garde | Prototype Demo Card | Project K | 1 | 1 | OGN 46 nonfoil (TCGplayer 652822) | silent |
| 424377 | Meditation | Prototype Demo Card | Project K | 1 | 0 | OGN 48 nonfoil (TCGplayer 652824) | silent |
| 424378 | Wielder of Water | Prototype Demo Card | Project K | 1 | 0 | OGN 55 nonfoil (TCGplayer 652831) | silent |
| 424379 | Discipline | Prototype Demo Card | Project K | 1 | 0 | OGN 58 nonfoil (TCGplayer 652834) | silent |
| 424380 | Wind Wall | Prototype Demo Card | Project K | 1 | 0 | OGN 64 nonfoil (TCGplayer 652840) | silent |
| 424381 | Seal of Calm | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424382 | Yasuo - Remorseful | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424383 | Mind Rune | Prototype Demo Card | Project K | 1 | 0 | OGN 89 nonfoil (TCGplayer 652869) | silent |
| 424384 | Stupefy | Prototype Demo Card | Project K | 1 | 0 | OGN 95 nonfoil (TCGplayer 652876) | silent |
| 424385 | Watchful Sentry | Prototype Demo Card | Project K | 1 | 0 | OGN 96 nonfoil (TCGplayer 652877) | silent |
| 424386 | Wraith of Echoes | Prototype Demo Card | Project K | 1 | 0 | OGN 118 foil (TCGplayer 652900) | silent |
| 424387 | Unchecked Power | Prototype Demo Card | Project K | 1 | 0 | OGN 123 foil (TCGplayer 652906) | silent |
| 424388 | Challenge | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424389 | Mobilize | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424390 | Physical Rune | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424391 | Stormclaw Ursine | Prototype Demo Card | Project K | 1 | 0 | OGN 137 nonfoil (TCGplayer 652921) | silent |
| 424392 | Catalyst of Aeons | Prototype Demo Card | Project K | 1 | 0 | OGN 138 nonfoil (TCGplayer 652922) | silent |
| 424393 | Carnivorous Snapvine | Prototype Demo Card | Project K | 1 | 0 | OGN 149 foil (TCGplayer 652933) | silent |
| 424394 | Volibear - Imposing | Prototype Demo Card | Project K | 1 | 0 | OGN 158 foil (TCGplayer 652943) | silent |
| 424395 | Deadbloom Predator | Prototype Demo Card | Project K | 1 | 0 | OGN 161 foil (TCGplayer 652947) | silent |
| 424396 | Miss Fortune - Captain | Prototype Demo Card | Project K | 1 | 0 | OGN 162 foil (TCGplayer 652948) | silent |
| 424397 | Cemetery Attendant | Prototype Demo Card | Project K | 1 | 0 | OGN 165 nonfoil (TCGplayer 652953) | silent |
| 424398 | Chaotic Rune | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424399 | Gust | Prototype Demo Card | Project K | 1 | 0 | OGN 169 nonfoil (TCGplayer 652958) | silent |
| 424400 | Rebuke | Prototype Demo Card | Project K | 1 | 0 | OGN 172 nonfoil (TCGplayer 652961) | silent |
| 424401 | Stealthy Pursuer | Prototype Demo Card | Project K | 1 | 0 | OGN 177 nonfoil (TCGplayer 652966) | silent |
| 424402 | Undercover Agent | Prototype Demo Card | Project K | 1 | 0 | OGN 178 nonfoil (TCGplayer 652967) | silent |
| 424403 | Traveling Merchant | Prototype Demo Card | Project K | 1 | 0 | OGN 185 nonfoil (TCGplayer 652974) | silent |
| 424404 | Kayn - Unleashed | Prototype Demo Card | Project K | 1 | 0 | OGN 189 foil (TCGplayer 652978) | silent |
| 424405 | Maddened Marauder | Prototype Demo Card | Project K | 1 | 0 | OGN 191 nonfoil (TCGplayer 652980) | silent |
| 424406 | Jinx - Rebel | Prototype Demo Card | Project K | 1 | 0 | OGN 202 foil (TCGplayer 652993) | silent |
| 424407 | Miss Fortune - Buccaneer | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424408 | Possession | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424409 | Seal of Discord | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424410 | Cruel Patron | Prototype Demo Card | Project K | 1 | 0 | OGN 208 nonfoil (TCGplayer 653001) | silent |
| 424411 | Cull | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424412 | Faithful Manufactor | Prototype Demo Card | Project K | 1 | 0 | OGN 211 nonfoil (TCGplayer 653004) | silent |
| 424413 | Hidden Blade | Prototype Demo Card | Project K | 1 | 0 | OGN 213 nonfoil (TCGplayer 653006) | silent |
| 424414 | Order Rune | Prototype Demo Card | Project K | 1 | 0 | OGN 214 nonfoil (TCGplayer 653007) | silent |
| 424415 | Soaring Scout | Prototype Demo Card | Project K | 1 | 0 | OGN 216 nonfoil (TCGplayer 653010) | silent |
| 424416 | Vanguard Captain | Prototype Demo Card | Project K | 1 | 0 | OGN 218 nonfoil (TCGplayer 653012) | silent |
| 424417 | Machine Evangel | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424418 | Grand Strategem | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424419 | Harnessed Dragon | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424420 | Seal of Unity | Prototype Demo Card | Project K | 1 | 0 | OGN 245 foil (TCGplayer 653042) | silent |
| 424421 | Viktor - Leader | Prototype Demo Card | Project K | 1 | 0 | OGN 246 foil (TCGplayer 653043) | silent |
| 424422 | Volibear - Relentless Storm | Prototype Demo Card | Project K | 1 | 0 | OGN 249 foil (TCGplayer 653047) | silent |
| 424423 | Stormbringer | Prototype Demo Card | Project K | 1 | 0 | OGN 250 foil (TCGplayer 653048) | silent |
| 424424 | Jinx - Loose Cannon | Prototype Demo Card | Project K | 1 | 0 | OGN 251 foil (TCGplayer 653049) | silent |
| 424425 | Super Mega Death Rocket! | Prototype Demo Card | Project K | 1 | 0 | OGN 252 foil (TCGplayer 653050) | silent |
| 424426 | Yasuo - Unforgiven | Prototype Demo Card | Project K | 1 | 0 | OGN 259 foil (TCGplayer 653057) | silent |
| 424427 | Last Breath | Prototype Demo Card | Project K | 1 | 0 | OGN 260 foil (TCGplayer 653058) | silent |
| 424428 | Viktor - Herald of the Arcane | Prototype Demo Card | Project K | 1 | 0 | OGN 265 foil (TCGplayer 653063) | silent |
| 424429 | Siphon Power | Prototype Demo Card | Project K | 1 | 0 | OGN 266 foil (TCGplayer 653064) | silent |
| 424430 | Altar to Unity | Prototype Demo Card | Project K | 1 | 0 | OGN 275 nonfoil (TCGplayer 653069) | silent |
| 424431 | Obelisk of Power | Prototype Demo Card | Project K | 1 | 0 | OGN 284 nonfoil (TCGplayer 653078) | silent |
| 424432 | Reaver's Row | Prototype Demo Card | Project K | 1 | 0 | OGN 285 nonfoil (TCGplayer 653079) | silent |
| 424433 | Targon's Peak | Prototype Demo Card | Project K | 1 | 0 | OGN 289 nonfoil (TCGplayer 653083) | silent |
| 424434 | The Grand Plaza | Prototype Demo Card | Project K | 1 | 0 | OGN 293 nonfoil (TCGplayer 653087) | silent |
| 424435 | Trifarian War Camp | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424436 | Void Gate | Prototype Demo Card | Project K | 1 | 0 | refused | silent |
| 424437 | Windswept Hillock | Prototype Demo Card | Project K | 1 | 0 | OGN 297 nonfoil (TCGplayer 653091) | silent |
| 424438 | Zaun Warrens | Prototype Demo Card | Project K | 1 | 0 | OGN 298 nonfoil (TCGplayer 653092) | silent |
| 424439 | Recruit | Prototype Demo Card | Project K | 1 | 0 | OGN 273 nonfoil (TCGplayer 660171) | silent |

## Lorcana

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 418445 | Minnie Mouse - Urban Visionary | 155/204 / Rainbow Foil / Hyperia City Starter Deck | Promos Year 4 | 1 | 0 | 14 155 nonfoil (TCGplayer 722505) | 14 155 holofoil (TCGplayer 722505) |
| 418550 | Merlin - Profoundly Curious | 057/204 / Rainbow Foil / Hyperia City Starter Deck | Promos Year 4 | 1 | 0 | 14 57 nonfoil (TCGplayer 722407) | 14 57 holofoil (TCGplayer 722407) |
| 418551 | Madam Mim - Resourceful Trickster | 059/204 / Rainbow Foil / Hyperia City Starter Deck | Promos Year 4 | 1 | 0 | 14 59 nonfoil (TCGplayer 722409) | 14 59 holofoil (TCGplayer 722409) |
| 418552 | Baymax - Amped Up | 158/204 / Rainbow Foil / Hyperia City Starter Deck | Promos Year 4 | 1 | 0 | 14 158 nonfoil (TCGplayer 722508) | 14 158 holofoil (TCGplayer 722508) |
| 422086 | Max Goof - Rebellious Teen | 075/204 / Rainbow Foil / Fabled Starter Deck | Promos Year 4 | 1 | 1 | 9 75 coldfoil (TCGplayer 647681) | 9 75 holofoil (TCGplayer 647681) |
| 422087 | Ariel - Singing Mermaid | 015/204 / Rainbow Foil / Fabled Starter Deck | Promos Year 4 | 1 | 3 | 9 15 coldfoil (TCGplayer 647652) | 9 15 holofoil (TCGplayer 647652) |
| 422088 | Powerline - World's Greatest Rock Star | 110/204 / Rainbow Foil / Fabled Starter Deck | Promos Year 4 | 1 | 3 | 9 110 coldfoil (TCGplayer 649224) | 9 110 holofoil (TCGplayer 649224) |

## Flesh and Blood

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 215433 | Teklo Foundry Heart | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC004 unlimitededitionrainbowfoil (TCGplayer 225539) | refused |
| 215477 | Skullbone Crosswrap | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC041 unlimitededitionrainbowfoil (TCGplayer 225631) | refused |
| 215511 | Grasp of the Arknight | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC078 unlimitededitionrainbowfoil (TCGplayer 225688) | refused |
| 215556 | Arcanite Skullcap | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC150 unlimitededitionrainbowfoil (TCGplayer 225886) | refused |
| 215625 | Eye of Ophidia | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC000 unlimitededitionrainbowfoil (TCGplayer 225537) | refused |
| 215635 | Storm Striders | Cold Foil | Arcane Rising - First | 1 | 0 | ARC ARC116 unlimitededitionrainbowfoil (TCGplayer 225800) | refused |
| 215683 | Rhinar |  | Crucible of War - First | 1 | 0 | RNR RNR002 1steditionnormal (TCGplayer 225321) | refused |
| 215727 | Seismic Surge | Rainbow Foil | Crucible of War - First | 1 | 0 | CRU CRU044 unlimitededitionrainbowfoil (TCGplayer 225944) | refused |
| 215877 | Cracked Bauble | Rainbow Foil | Crucible of War - First | 1 | 0 | CRU CRU195 unlimitededitionrainbowfoil (TCGplayer 226044) | refused |
| 216414 | Ice Quake - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE151 unlimitededitionrainbowfoil (TCGplayer 248551) | ELE ELE151 1steditionrainbowfoil (TCGplayer 248551) |
| 216415 | Ice Quake - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE152 unlimitededitionrainbowfoil (TCGplayer 248552) | ELE ELE152 1steditionrainbowfoil (TCGplayer 248552) |
| 216416 | Ice Quake - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE153 unlimitededitionrainbowfoil (TCGplayer 248553) | ELE ELE153 1steditionrainbowfoil (TCGplayer 248553) |
| 216417 | Icy Encounter - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE157 unlimitededitionrainbowfoil (TCGplayer 248560) | ELE ELE157 1steditionrainbowfoil (TCGplayer 248560) |
| 216418 | Icy Encounter - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE158 unlimitededitionrainbowfoil (TCGplayer 248561) | ELE ELE158 1steditionrainbowfoil (TCGplayer 248561) |
| 216420 | Polar Blast - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE166 unlimitededitionrainbowfoil (TCGplayer 248345) | ELE ELE166 1steditionrainbowfoil (TCGplayer 248345) |
| 216421 | Polar Blast - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE167 unlimitededitionrainbowfoil (TCGplayer 248346) | ELE ELE167 1steditionrainbowfoil (TCGplayer 248346) |
| 216421 | Polar Blast - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE167 unlimitededitionnormal (TCGplayer 248346) | ELE ELE167 1steditionnormal (TCGplayer 248346) |
| 216423 | Mark of Lightning |  | Tales of Aria - First | 1 | 1 | ELE ELE174 unlimitededitionnormal (TCGplayer 248363) | ELE ELE174 1steditionnormal (TCGplayer 248363) |
| 216425 | Flash - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE177 unlimitededitionrainbowfoil (TCGplayer 248375) | ELE ELE177 1steditionrainbowfoil (TCGplayer 248375) |
| 216426 | Flash - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE178 unlimitededitionrainbowfoil (TCGplayer 248377) | ELE ELE178 1steditionrainbowfoil (TCGplayer 248377) |
| 216427 | Flash - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE179 unlimitededitionrainbowfoil (TCGplayer 248379) | ELE ELE179 1steditionrainbowfoil (TCGplayer 248379) |
| 216429 | Lightning Press - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE184 unlimitededitionrainbowfoil (TCGplayer 248391) | ELE ELE184 1steditionrainbowfoil (TCGplayer 248391) |
| 216430 | Lightning Press - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE185 unlimitededitionrainbowfoil (TCGplayer 248395) | ELE ELE185 1steditionrainbowfoil (TCGplayer 248395) |
| 216432 | Ball Lightning - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE187 unlimitededitionrainbowfoil (TCGplayer 248399) | ELE ELE187 1steditionrainbowfoil (TCGplayer 248399) |
| 216432 | Ball Lightning - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE187 unlimitededitionnormal (TCGplayer 248399) | ELE ELE187 1steditionnormal (TCGplayer 248399) |
| 216433 | Ball Lightning - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE188 unlimitededitionrainbowfoil (TCGplayer 248567) | ELE ELE188 1steditionrainbowfoil (TCGplayer 248567) |
| 216434 | Lightning Surge - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE189 unlimitededitionnormal (TCGplayer 248402) | ELE ELE189 1steditionnormal (TCGplayer 248402) |
| 216435 | Lightning Surge - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE190 unlimitededitionrainbowfoil (TCGplayer 248405) | ELE ELE190 1steditionrainbowfoil (TCGplayer 248405) |
| 216435 | Lightning Surge - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE190 unlimitededitionnormal (TCGplayer 248405) | ELE ELE190 1steditionnormal (TCGplayer 248405) |
| 216436 | Lightning Surge - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE191 unlimitededitionnormal (TCGplayer 248407) | ELE ELE191 1steditionnormal (TCGplayer 248407) |
| 216437 | Heaven's Claws - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE192 unlimitededitionrainbowfoil (TCGplayer 248411) | ELE ELE192 1steditionrainbowfoil (TCGplayer 248411) |
| 216437 | Heaven's Claws - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE192 unlimitededitionnormal (TCGplayer 248411) | ELE ELE192 1steditionnormal (TCGplayer 248411) |
| 216438 | Heaven's Claws - Yellow |  | Tales of Aria - First | 1 | 2 | ELE ELE193 unlimitededitionrainbowfoil (TCGplayer 248414) | ELE ELE193 1steditionrainbowfoil (TCGplayer 248414) |
| 216438 | Heaven's Claws - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE193 unlimitededitionnormal (TCGplayer 248414) | ELE ELE193 1steditionnormal (TCGplayer 248414) |
| 216441 | Embolden - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE206 unlimitededitionrainbowfoil (TCGplayer 248446) | ELE ELE206 1steditionrainbowfoil (TCGplayer 248446) |
| 216443 | Embolden - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE208 unlimitededitionrainbowfoil (TCGplayer 248455) | ELE ELE208 1steditionrainbowfoil (TCGplayer 248455) |
| 216445 | Thump - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE210 unlimitededitionnormal (TCGplayer 248464) | ELE ELE210 1steditionnormal (TCGplayer 248464) |
| 216446 | Thump - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE211 unlimitededitionnormal (TCGplayer 248468) | ELE ELE211 1steditionnormal (TCGplayer 248468) |
| 216448 | Honing Hood |  | Tales of Aria - First | 1 | 1 | ELE ELE214 unlimitededitionnormal (TCGplayer 248478) | ELE ELE214 1steditionnormal (TCGplayer 248478) |
| 216449 | Over Flex - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE219 unlimitededitionnormal (TCGplayer 248509) | ELE ELE219 1steditionnormal (TCGplayer 248509) |
| 216451 | Over Flex - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE221 unlimitededitionrainbowfoil (TCGplayer 248515) | ELE ELE221 1steditionrainbowfoil (TCGplayer 248515) |
| 216455 | Sutcliffe's Suede Hides |  | Tales of Aria - First | 1 | 1 | ELE ELE225 unlimitededitionnormal (TCGplayer 248534) | ELE ELE225 1steditionnormal (TCGplayer 248534) |
| 216458 | Sigil of Suffering - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE228 unlimitededitionnormal (TCGplayer 248539) | ELE ELE228 1steditionnormal (TCGplayer 248539) |
| 216459 | Sigil of Suffering - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE229 unlimitededitionrainbowfoil (TCGplayer 248540) | ELE ELE229 1steditionrainbowfoil (TCGplayer 248540) |
| 216459 | Sigil of Suffering - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE229 unlimitededitionnormal (TCGplayer 248540) | ELE ELE229 1steditionnormal (TCGplayer 248540) |
| 216460 | Singeing Steelblade - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE230 unlimitededitionrainbowfoil (TCGplayer 248543) | ELE ELE230 1steditionrainbowfoil (TCGplayer 248543) |
| 216460 | Singeing Steelblade - Red |  | Tales of Aria - First | 1 | 1 | ELE ELE230 unlimitededitionnormal (TCGplayer 248543) | ELE ELE230 1steditionnormal (TCGplayer 248543) |
| 216461 | Singeing Steelblade - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE231 unlimitededitionrainbowfoil (TCGplayer 248545) | ELE ELE231 1steditionrainbowfoil (TCGplayer 248545) |
| 216461 | Singeing Steelblade - Yellow |  | Tales of Aria - First | 1 | 1 | ELE ELE231 unlimitededitionnormal (TCGplayer 248545) | ELE ELE231 1steditionnormal (TCGplayer 248545) |
| 216462 | Singeing Steelblade - Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE232 unlimitededitionnormal (TCGplayer 248547) | ELE ELE232 1steditionnormal (TCGplayer 248547) |
| 216463 | Ragamuffin's Hat |  | Tales of Aria - First | 1 | 1 | ELE ELE233 unlimitededitionnormal (TCGplayer 248548) | ELE ELE233 1steditionnormal (TCGplayer 248548) |
| 216464 | Deep Blue |  | Tales of Aria - First | 1 | 1 | ELE ELE234 unlimitededitionnormal (TCGplayer 248550) | ELE ELE234 1steditionnormal (TCGplayer 248550) |
| 216465 | Cracker Jax |  | Tales of Aria - First | 1 | 1 | ELE ELE235 unlimitededitionnormal (TCGplayer 248554) | ELE ELE235 1steditionnormal (TCGplayer 248554) |
| 216466 | Runaways |  | Tales of Aria - First | 1 | 1 | ELE ELE236 unlimitededitionnormal (TCGplayer 248557) | ELE ELE236 1steditionnormal (TCGplayer 248557) |
| 216472 | Oldhim, Grandfather of Eternity // Shiver |  | Tales of Aria - First | 1 | 1 | ELE ELE001//ELE033 unlimitededitionnormal (TCGplayer 250013) | ELE ELE001//ELE033 1steditionnormal (TCGplayer 250013) |

## Gundam

| blueprint | card | version | expansion | keys | listings | before | after |
|---|---|---|---|---|---|---|---|
| 423040 | Mutual Attraction | Winner Pack 06 | Winner Pack | 1 | 2 | silent | GCG-PR GD05-106 holofoil (TCGplayer 735349) |
| 423041 | Mutual Attraction | Store Tournament / Participation | Store Tournament Promos | 1 | 2 | silent | GCG-PR GD05-106 nonfoil (TCGplayer 735348) |
