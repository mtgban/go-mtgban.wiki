# Sweep 2026-12-23: CardTrader sealed, categories skipped whole

_Evidence for [mtgban/go-mtgban#1920](https://github.com/mtgban/go-mtgban/pull/1920), measured in the 2026-12-23 sweep._


Replay of the 2026-12-23 CardTrader blueprint capture through the sealed scraper's own placement, master 332398477 against the pull request's tip d9e368f0d, on the 2026-12-23 datastores. The independent reviewer re-ran the replay with a harness of their own and got the same rows.

| game | blueprints | landed before | landed after | log lines before | log lines after |
|---|---|---|---|---|---|
| onepiece | 843 | 348 | 348 | 154 | 94 |
| lorcana | 393 | 146 | 146 | 133 | 12 |
| riftbound | 251 | 57 | 57 | 70 | 44 |
| fleshandblood | 594 | 201 | 201 | 51 | 26 |
| gundam | 176 | 76 | 76 | 51 | 23 |

Per blueprint: gained 0, lost 0, moved 0. 260 blueprints went from refused ("unknown card name") to skipped; nothing else changed verdict. Each of the 260 is a `cardtraderId` entry of mtgban/non-mtg-sealed's `ignore.yaml` (17673b3), and none shares a TCGplayer or Cardmarket id with a sealed product of the datastores. No blueprint of these categories lands by id, bridge or name, before or after.

One Piece 374928, "3rd Anniversary Set | English Version", is filed in Deck Boxes under the name of 374926, which lands by id on the set. The two images tell them apart: [374926](https://www.cardtrader.com/uploads/blueprints/image/374926/preview_3rd-anniversary-set-english-version-premium-bandai-products.jpg) shows the full set, [374928](https://www.cardtrader.com/uploads/blueprints/image/374928/preview_3rd-anniversary-set-english-version-premium-bandai-products-374928.jpg) the deck box alone.

Fifteen of the eighteen Lorcana Complete Sets blueprints link a TCGplayer id the datastore holds as a card, not a sealed product: puzzle inserts and lore cards, already ignored as loose cards.

## Lines gone, by category

| game | category | holds | blueprints |
|---|---|---|---|
| onepiece | 198 | deck boxes | 50 |
| onepiece | 253 | uncut sheets | 6 |
| onepiece | 257 | memorabilia | 4 |
| lorcana | 229 | memorabilia | 73 |
| lorcana | 231 | complete sets | 18 |
| lorcana | 221 | albums | 7 |
| lorcana | 269 | dice | 15 |
| lorcana | 282 | storage boxes | 3 |
| lorcana | 329 | books | 5 |
| riftbound | 268 | memorabilia | 13 |
| riftbound | 265 | albums | 11 |
| riftbound | 267 | deck boxes | 2 |
| fleshandblood | 177 | books | 1 |
| fleshandblood | 212 | dice | 6 |
| fleshandblood | 286 | complete sets | 18 |
| gundam | 280 | memorabilia | 18 |
| gundam | 279 | deck boxes | 7 |
| gundam | 287 | dice | 3 |

## Blueprints skipped

### onepiece 198, deck boxes

| blueprint | name | version |
|---|---|---|
| 244836 | Shanks Storage Box |  |
| 244839 | Portgas D. Ace Storage Box |  |
| 244841 | Eustass "Captain" Kid Storage Box |  |
| 244843 | Trafalgar Law Storage Box |  |
| 244853 | Monkey.D.Luffy Storage Box |  |
| 244854 | One Piece Card Game Storage Box |  |
| 244855 | Limited Edition "DON!!" Storage Box |  |
| 244856 | 25th Anniversary Storage Box |  |
| 244863 | Nami Storage Box |  |
| 244865 | One Piece Card Game Storage Box | Black |
| 244866 | Storage Box "Ace/Sabo/Luffy" |  |
| 272154 | Storage Box "Nami & Robin" |  |
| 272155 | Storage Box "Zoro & Sanji" |  |
| 282198 | Storage Box "Former Four Emperors" |  |
| 315240 | Official Card Case Premium Edition Vol.1 / Monkey.D.Luffy | Red |
| 315241 | Official Card Case Premium Edition Vol.1 / 3D2Y | Blue |
| 364853 | "Nami" Storage Box | Official Storage Box Premium Vol.2 |
| 364854 | "Yamato" Storage Box | Official Storage Box Premium Vol.2 |
| 365949 | Heroines Special Set Storage Box | Empty Box |
| 374927 | 3rd Anniversary Set Storage Box | Empty Box |
| 374928 | 3rd Anniversary Set | English Version |
| 397301 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Rorona Zoro |
| 397302 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Buggy the Clown |
| 397303 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Sanji |
| 397304 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Nami |
| 397305 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Tony Tony Chopper |
| 397306 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Monkey D. Luffy |
| 397307 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Arlong |
| 397308 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Usopp |
| 397309 | Ultimate Guard ONE PIECE Boulder Deck Case 100+ | Koby |
| 397648 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Luffy |
| 397649 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Nami |
| 397650 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Sanji |
| 397651 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Zoro |
| 397652 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Chopper |
| 397653 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Usopp |
| 397654 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Sketch |
| 397655 | Ultimate Guard / Netflix Onepiece SideWinder Deck Case 80+ | Devil Fruits |
| 397656 | Netflix One Piece Flip Case Omnihive 1000+ |  |
| 402311 | Official Storage Box - Flame-Flame Fruit Coliseum Edition |  |
| 405640 | "Arlong" NETFLIX One Piece Boulder Deck Case 100+ |  |
| 405641 | "Nami" NETFLIX One Piece Boulder Deck Case 100+ |  |
| 405647 | "Koby" NETFLIX One Piece Boulder Deck Case 100+ |  |
| 405648 | "Buggy the Clown" NETFLIX One Piece Boulder Deck Case 100+ |  |
| 405659 | "Roronoa Zoro" NETFLIX One Piece Boulder Deck Case 100+ |  |
| 406509 | ST15-ST20 Release Event Storage Box |  |
| 408400 | Card Case Vol. 1 | Boa Hancock |
| 414659 | One Piece Heroines Precious Storage Box | Empty Box |
| 417585 | Ultimate Guard / Netflix Onepiece Flip'n'Tray Xenoskin 80+ | Sketch |
| 426320 | Supply Set A "Gunko" Storage Box | Empty Box |

### onepiece 253, uncut sheets

| blueprint | name | version |
|---|---|---|
| 295862 | Championship 2024 Uncut Sheet Vol.1 |  |
| 357375 | Uncut Sheet OP-12 | OP12 |
| 406301 | Uncut Sheet OP-13 | OP13 |
| 406302 | Uncut Sheet OP-14 | OP14 |
| 406303 | Uncut Sheet OP-15 | OP15 |
| 406304 | Uncut Sheet OP-16 | OP16 |

### onepiece 257, memorabilia

| blueprint | name | version |
|---|---|---|
| 327595 | BVB × ONE PIECE Matchday 2025 / Goodie Bundle | Promo Card + Scarf + Sticker Sheet |
| 408319 | Monkey.D.Luffy 4th Anniversary Holographic Sticker | Card Sticker Vol.1 |
| 408320 | Nami 4th Anniversary Holographic Sticker | Card Sticker Vol.1 |
| 408321 | Tony Tony.Chopper 4th Anniversary Holographic Sticker | Card Sticker Vol.1 |

### lorcana 229, memorabilia

| blueprint | name | version |
|---|---|---|
| 262782 | Lorcana League Lore Tracker |  |
| 262783 | Lorcana League First Season Pin | Blue |
| 262784 | "Scar - Fiery Usurper" Pin |  |
| 262785 | "Ariel - Whoseit Collector" Pin |  |
| 262786 | "Mickey Mouse - Brave Little Tailor" Pin |  |
| 262787 | "Maleficent - Sinister Visitor" Pin |  |
| 282074 | "Stitch - Covert Agent" Pin |  |
| 282075 | "Sheriff of Nottingham - Corrupt Official" Pin |  |
| 282077 | Lorcana League Second Season Pin | Green |
| 282079 | Lorcana League Third Season Pin | Grey |
| 282810 | "Rapunzel - Gifted Artist" Pin |  |
| 282811 | "Winnie The Pooh - Hunny Wizard" Pin |  |
| 282812 | Lorcana League Second Season Lore Tracker |  |
| 295902 | "Madam Mim - Purple Dragon" Pin |  |
| 295903 | "Kida - Atlantean" Pin |  |
| 295904 | Lorcana League Fourth Season Pin | Red |
| 297735 | "Sisu - Emboldened Warrior" Pin |  |
| 297736 | "Hades - Infernal Schemer" Pin |  |
| 297737 | "Winnie The Pooh - Hunny Wizard" Lore Tracker |  |
| 311911 | "Cinderella - Stouthearted" Pin |  |
| 322899 | Lorcana League Sixth Season Pin | Purple |
| 322900 | Lorcana League Fifth Season Pin | Yellow |
| 322901 | 1st Anniversary Golden Mickey Pin |  |
| 322902 | "Baymax - Personal Healthcare Companion" Pin |  |
| 322903 | "Tigger - In the Crow's Nest" Pin |  |
| 322904 | "Tinker Bell - Giant Fairy" Lore Tracker |  |
| 322905 | Into the Inklands: Lore Tracker |  |
| 322907 | Ursula's Return: Illumineer's Trove Lore Tracker | Illumineer's Trove |
| 322908 | Shimmering Skies: Illumineer’s Trove Lore Tracker | Illumineer’s Trove |
| 322916 | Azurite Sea: "Stitch - Alien Buccaneer" Lore Tracker |  |
| 322917 | Lorcana League: Azurite Sea Lore Tracker |  |
| 331599 | Archazia's Island: "Belle - Mechanic Extraordinaire" Lore Tracker |  |
| 331600 | "Bolt – Superdog" Pin |  |
| 331601 | "Mad Hatter – Unruly Eccentric" Pin |  |
| 331602 | "Amber Ink" Pin |  |
| 337008 | Elsa Lore Tracker |  |
| 337013 | Bolt - Super Dog Lore Tracker |  |
| 337016 | Jafar - High Sultan Lore Tracker |  |
| 337025 | Rapunzel - High Climber Lore Tracker |  |
| 337027 | "Captain Hook – The Pirate King" Pin |  |
| 337029 | "Into the Unknown" Pin |  |
| 353316 | "Lilo - Best Explorer Ever" Pin |  |
| 353317 | "Aurora - Holding Court" Pin |  |
| 353318 | "Gaston - Intellectual Powerhouse" Pin |  |
| 353319 | "Winnie The Pooh - Hunny Wizard" Sticker | Sticker |
| 353320 | Lorcana Challenge "Elsa - Ice Maker" Pin |  |
| 353321 | "Emerald Ink" Pin |  |
| 353322 | "Circle of Life" Lore Tracker |  |
| 353323 | "I2I" Lore Tracker |  |
| 356675 | "Spooky Sight" Lore Tracker |  |
| 356676 | "Ariel - Ethereal Voice" Sticker | Sticker |
| 356677 | "Ruby Ink" Pin |  |
| 372424 | "Ariel - Ethereal Voice" Lore Tracker |  |
| 379005 | "Warm and Happy" Lore Tracker |  |
| 379006 | Winterspell Lore Tracker |  |
| 391174 | Wilds Unknown Lore Tracker |  |
| 391176 | "Steel Ink" Pin |  |
| 391177 | "Amethyst Ink" Pin |  |
| 401860 | "Winnie the Pooh - Hunny Archmage" Lore Tracker |  |
| 402941 | "With a Few Good Friends" Lore Tracker |  |
| 406639 | "Woody - Leader of the Toys" Sticker | Sticker |
| 412813 | Lorcana Challenge "Be Prepared" Pin |  |
| 412817 | Lorcana Challenge "Madam Mim - Resourceful Trickster" Pin |  |
| 412818 | Lorcana Challenge "Ursula - Deceiver" Pin |  |
| 412820 | Lorcana Challenge "Gaston - Superior Archer" Pin |  |
| 412821 | "Mickey Mouse Brave Little Tailor" Pin |  |
| 412822 | "The Great Hunny Rescue" Pin |  |
| 412824 | "A Whole New World" Pin | World Championship |
| 412825 | "Sapphire Ink" Pin |  |
| 417626 | "Mike Wazowski - Well-Rounded Entertainer" Pin | 2026 Best Buddies Bundle Costco Exclusive |
| 417637 | "Hyperia City Inkdrop" Lore Tracker |  |
| 424324 | "Baymax - Qualified Physician" Sticker | Hyperia City Organized Play |
| 424325 | "Mamá Coco - Visiting the Park" Lore Tracker |  |

### lorcana 231, complete sets

| blueprint | name | version |
|---|---|---|
| 270187 | Minnie Mouse - Wide-Eyed Diver Puzzle Insert Set | Set of 4 Cards |
| 272383 | Mickey Mouse - Brave Little Tailor Puzzle Insert | Set of 4 Cards |
| 285223 | Disney 100 Collector's Promo Set | Set of 6 Cards |
| 297485 | Ursula - Sea Witch Queen Puzzle Insert Set | Set of 9 Cards |
| 315061 | Azurite Sea Puzzle Insert Set | Set of 9 Cards |
| 336940 | Reign of Jafar - Puzzle Insert Set | Set of 9 Cards |
| 336953 | Reign of Jafar - Version 2 Puzzle Insert Set | Set of 9 Cards |
| 377830 | Winterspell Puzzle Set | Set of 9 Cards |
| 379016 | Winterspell Puzzle Lore Set | Set of 9 Cards |
| 380775 | Fabled Puzzle Set | Set of 9 Cards |
| 380776 | Archazia's Island Puzzle Set | Set of 9 Cards / Version 1 |
| 380777 | Archazia's Island Puzzle Set | Set of 9 Cards / Version 2 |
| 380778 | Whispers in the Well Case Files Set | Set of 18 Lore Cards |
| 391090 | Wilds Unknown Puzzle Set | Set of 9 Cards |
| 406265 | Attack of th Vine! Puzzle Set | Set of 9 Cards |
| 416855 | Reign of Jafar Lore Set | Set of 19 Cards |
| 416906 | Archazia's Island Lore Set | Set of 20 Cards |
| 418936 | Hyperia City Puzzle Insert | Set of 9 Cards |

### lorcana 221, albums

| blueprint | name | version |
|---|---|---|
| 291182 | The First Chapter: 9-Pocket Binder |  |
| 322896 | Azurite Sea: "Stitch" 9-Pocket Binder | Azurite Sea Stitch Collector's Gift Set |
| 346038 | Fabled: 9-Pocket Binder |  |
| 353315 | Fabled: "Mickey Mouse - Brave Little Tailor" Portfolio |  |
| 403215 | Attack of the Vine!: "Rapunzel - High Climber" Portfolio |  |
| 414534 | Fabled: "Mickey & Minnie" 9-Pocket Binder |  |
| 417934 | Hyperia City: "Woody & Buzz Lightyear" 9-Pocket Binder |  |

### lorcana 269, dice

| blueprint | name | version |
|---|---|---|
| 331593 | Into the Inklands Dice Set |  |
| 331594 | Archazia's Island Dice Set |  |
| 331595 | Ursula's Return Dice Set |  |
| 331596 | Azurite Sea Dice Set |  |
| 331597 | Shimmering Skies Dice Set |  |
| 337024 | Reign of Jafar Dice Set |  |
| 353324 | Fabled Dice Set |  |
| 372425 | Whispers in the Well Dice Set |  |
| 385254 | Winterspell Dice Set |  |
| 401857 | Attack of the Vine! Dice Set | 6 Dice |
| 401858 | Attack of the Vine! Dice Set | 4 Dice |
| 412635 | Wilds Unknown Dice Set |  |
| 412636 | Wilds Unknown D6 Die |  |
| 417624 | Hyperia City Illumineer's Trove Dice Set | 6 dices |
| 417634 | Hyperia City Pre-Release Dice Set | 4 dices |

### lorcana 282, storage boxes

| blueprint | name | version |
|---|---|---|
| 385256 | Winterspell Storage Box |  |
| 417270 | Beast Storage Box |  |
| 417271 | Scrooge McDuck Storage Box |  |

### lorcana 329, books

| blueprint | name | version |
|---|---|---|
| 417265 | Official Collector’s Guide: Sets 1–4 |  |
| 417266 | Official Collector’s Guide: Sets 5–8 |  |
| 417267 | Official Collector’s Guide: Sets 9–13 |  |
| 417268 | Quest of Wonders: An Illumineer’s Lorebook |  |
| 417269 | A Visual Guide Through the Magical Realm |  |

### riftbound 268, memorabilia

| blueprint | name | version |
|---|---|---|
| 330880 | Gold Coin New Year Exclusive |  |
| 359015 | Origins Proving Grounds: "Annie" Double-Sided Acrylic Standee |  |
| 359016 | Origins Proving Grounds: "Garen" Double-Sided Acrylic Standee |  |
| 359020 | Origins Proving Grounds: "Lux" Double-Sided Acrylic Standee |  |
| 359024 | Origins Proving Grounds: "Master Yi" Double-Sided Acrylic Standee |  |
| 374737 | 2026 Silver Poro Coin | Lunar Revel 2026 |
| 374742 | 2026 Gold Poro Coin | Lunar Revel 2026 |
| 400795 | T1 Worlds Champion Metal Die | Black & Gold |
| 400796 | T1 Worlds Champion Metal Die | Red |
| 408694 | Vendetta: Kayle vs Morgana Display Frame |  |
| 408695 | Vendetta: Vi vs Jinx Display Frame |  |
| 408696 | Vendetta: Jayce vs Viktor Display Frame |  |
| 408697 | Vendetta: Ambessa vs Mel Display Frame |  |

### riftbound 265, albums

| blueprint | name | version |
|---|---|---|
| 379349 | 9-Pocket "Miss Fortune - Buccaneer" Binder |  |
| 379350 | 9-Pocket "Lee Sin - Ascetic" Binder |  |
| 379351 | 9-Pocket "Kai'Sa - Evolutionary" Binder |  |
| 379353 | Spiritforged Classic Series 9-Pocket Binder |  |
| 379361 | Spiritforged: 9-Pocket "Irelia - Graceful" Binder |  |
| 379362 | Spiritforged: 9-Pocket "Fiora - Worthy" Binder |  |
| 379370 | Spiritforged: 9-Pocket "Ezreal - Dashing" Binder |  |
| 400793 | T1 Worlds Champion Binder |  |
| 403214 | Radiance: 9-Pocket Collector Binder |  |
| 408700 | Legacy: 9-Pocket Collector Binder |  |
| 424249 | K/DA Couture Collection: Card Display Book | Empty |

### riftbound 267, deck boxes

| blueprint | name | version |
|---|---|---|
| 400792 | T1 Worlds Champion Deckbox |  |
| 400794 | T1 Worlds Champion Storage Box |  |

### fleshandblood 177, books

| blueprint | name | version |
|---|---|---|
| 203996 | World Guide Vol. 1: Welcome to Rathe |  |

### fleshandblood 212, dice

| blueprint | name | version |
|---|---|---|
| 255140 | Flesh and Blood Die - Red |  |
| 255141 | Flesh and Blood Die - Black |  |
| 255142 | Flesh and Blood Die - Orange |  |
| 255143 | TCGTed Die - Red |  |
| 255144 | TCGTed Die - Blue |  |
| 255145 | TCGTed Die - Green |  |

### fleshandblood 286, complete sets

| blueprint | name | version |
|---|---|---|
| 364516 | "Treasure Island" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364517 | "Chart the High Seas" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364518 | "Valda, Seismic Impact" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364519 | "Riptide, Lurker of the Deep" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364520 | "Marlynn, Treasure Hunter" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364521 | "Gravy Bones, Shipwrecked Looter" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364522 | "Lyath Goldmane, Vile Savant" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364523 | "Pleiades, Superstar" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364524 | "Tuffnut, Bumbling Hulkster" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364525 | "Uzuri, Switchblade" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364526 | "Taipanis, Dracai of Judgement" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364527 | "Kano, Dracai of Aether" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364528 | "Emperor, Dracai of Aesir" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364529 | "Puffin, Hightail" Macro Puzzle Card Set | Set of 9 Art Cards |
| 364530 | "Kayo, Underhanded Cheat" Macro Puzzle Card Set | Set of 9 Art Cards |
| 390063 | "Eye of Ophidia" Macro Puzzle Card Set | Set of 9 Art Cards |
| 390073 | "Riches of Tropal-Dhani" Macro Puzzle Card Set | Set of 9 Art Cards |
| 390083 | "Heart of Fyendal" Macro Puzzle Card Set | Set of 9 Art Cards |

### gundam 280, memorabilia

| blueprint | name | version |
|---|---|---|
| 342276 | Gundam Assemble: "TP-001 Gundam" / A01 | ST01 |
| 342277 | Gundam Assemble: "TP-002 Guncannon" / A03 | ST01 |
| 342278 | Gundam Assemble: "TP-003 Guntank" / A2 | ST01 |
| 342280 | Gundam Assemble: "TP-004A Leo" | ST02 |
| 342291 | Gundam Assemble: "TP-004B Leo" | ST02 |
| 342292 | Gundam Assemble: "TP-005 Tallgeese" | ST02 |
| 342295 | Gundam Assemble: "TP-006 Char's Zaku Ⅱ" | ST03 |
| 342296 | Gundam Assemble: "TP-007A Zaku Ⅱ" | ST03 |
| 342297 | Gundam Assemble: "TP-007B Zaku Ⅱ" | ST03 |
| 342300 | Gundam Assemble: "TP-009 Launch Strike Gundam" | ST04 |
| 342302 | Gundam Assemble: "TP-010 Sword Strike Gundam" | ST04 |
| 342308 | Gundam Assemble: "Skygrasper" | ST04 |
| 359456 | Gundam Assemble: "TP-011 Gundam Barbatos 4th Form" | PC01A |
| 359457 | Gundam Assemble: "TP-012 Graze Custom" | PC01A |
| 359458 | Gundam Assemble: "TP-013 CGS New Mobile Worker" | PC01A |
| 359459 | Gundam Assemble: "TP-014 GQuuuuuuX (Omega Psycommu)" | PC02A |
| 359460 | Gundam Assemble: "TP-015 Red Gundam" | PC02A |
| 359461 | Gundam Assemble: TP-016 GFreD" | PC02A |

### gundam 279, deck boxes

| blueprint | name | version |
|---|---|---|
| 353488 | Mobile Suit Gundam Wing Storage Box | Empty Box |
| 353490 | Iron-Blooded Orphans Sleeves Storage Box | Empty Box |
| 397727 | "Strike Freedom Gundam" Half Storage Box | Empty Box |
| 397728 | "Shining Gundam" Half Storage Box | Empty Box |
| 397729 | "Nu Gundam" Half Storage Box | Empty Box |
| 402851 | 1st Anniversary Set Storage Box |  |
| 408193 | GD01 Release Event Storage Box | Empty Box |

### gundam 287, dice

| blueprint | name | version |
|---|---|---|
| 374967 | Edition Beta Counter Die |  |
| 374968 | Damage Counter Die |  |
| 380144 | Damage Counter Die | ST-09 |

## Left logged

Same shape, not part of this change: Gundam dividers 316 (4), Riftbound dice 206 and 330 (2), Flesh and Blood deck boxes 205 (1), Riftbound complete sets 283 (3, one a 36-rune pack). One Piece albums 199 keeps its word rule, since 400460 lands by id there (7 binder lines stay).
