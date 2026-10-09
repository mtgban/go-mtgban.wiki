# CardTrader fixes, per-listing moves

_Evidence for [mtgban/go-mtgban#1196](https://github.com/mtgban/go-mtgban/pull/1196), measured in the 2026-10-09 sweep._


Production-path replay of the CardTrader captures, base 33bf5f0f9 against the PR tip. Only keys that changed are listed; every other key is identical.

## Magic: gained (RNA deck cards on the Prerelease shelf)

| listings | card | landed |
|---|---|---|
| 60 | Charging War Boar | RNA/271/nonfoil |
| 140 | Domri's Nodorog | RNA/272/nonfoil |
| 65 | Domri, City Smasher | RNA/269/foil |
| 62 | Dovin's Automaton | RNA/268/nonfoil |
| 126 | Dovin's Dismissal | RNA/267/nonfoil |
| 30 | Dovin, Architect of Law | RNA/265/foil |
| 48 | Elite Arrester | RNA/266/nonfoil |
| 40 | Forest | RNA/264/foil |
| 89 | Forest | RNA/264/nonfoil |
| 35 | Island | RNA/261/nonfoil |
| 47 | Island | RNA/261/foil |
| 44 | Mountain | RNA/263/nonfoil |
| 38 | Mountain | RNA/263/foil |
| 31 | Plains | RNA/260/nonfoil |
| 47 | Plains | RNA/260/foil |
| 62 | Ragefire | RNA/270/nonfoil |
| 73 | Swamp | RNA/262/nonfoil |
| 32 | Swamp | RNA/262/foil |

## Magic: foil moves (nonfoil id to foil sibling)

| listings | shelf | card | from | to |
|---|---|---|---|---|
| 7 | Commander Legends: Battle for Baldur's Gate | The Initiative // Undercity | TCLB/20/nonfoil | TCLB/20/foil |
| 1 | Commander: Dominaria United | Stang Twin | TDMU/21/nonfoil | TDMU/21/foil |
| 60 | Duskmourn: House of Horror Collectors | Victor, Valgavoths's Seneschal | DSK/364/nonfoil | DSK/364/foil |
| 44 | Foundations | Spirit // Cat | TFDN/7/nonfoil | TFDN/7/foil |
| 41 | Innistrad: Midnight Hunt | Kessig Naturalist // Lord of Ulvenwald | MID/231/nonfoil | MID/231/foil |
| 83 | Innistrad: Midnight Hunt Collectors | Kessig Naturalist // Lord of Ulvenwald | MID/310/nonfoil | MID/310/foil |
| 52 | Modern Horizons | Shapeshifter | TMH1/1/nonfoil | TMH1/1/foil |
| 16 | Secret Lair Drop Series | Day of Judgement | SLD/1858/nonfoil | SLD/1858★/foil |
| 21 | Secret Lair Drop Series | Doric, Nature's Warden // Doric, Owlbear Avenger | SLD/1241/nonfoil | SLD/1241/foil |
| 30 | Secret Lair Drop Series | Hawkins National Laboratory // The Upside Down | SLD/609/nonfoil | SLD/609/foil |
| 13 | Secret Lair Drop Series | Temporal Tresspass | SLD/2190/nonfoil | SLD/2190★/foil |
| 41 | Tarkir: Dragonstorm Promos | Mardu Siegebreakers | PTDM/206p/nonfoil | PTDM/206p/foil |
| 1 | The Lost Caverns of Ixalan | Dinosaur Egg | TLCI/11/nonfoil | TLCI/11/foil |
| 56 | Unfinity Collectors | Grand Marshal Marcie | UNF/260/nonfoil | UNF/260/foil |
| 27 | Universes Beyond: Fallout | Three Dog, Galaxy News | PIP/120/nonfoil | PIP/120/foil |
| 18 | Universes Beyond: Fallout Collectors | Three Dog, Galaxy News | PIP/430/nonfoil | PIP/430/foil |
| 21 | Unstable | Hazmat Suit | UST/57/nonfoil | UST/57/foil |

Non-English listings on the same shelf (48 keys, 321 listings) were refused before and are now skipped silently as other-language rows.

## Pokemon: gained

| blueprint | vendor name | landed (name, set, number, finish) |
|---|---|---|
| 120070 | Clefairy / 20th Anniversary Holo Promo 50/83 | Clefairy / MCAP / 050 / holofoil / toysrus / 050-083_136645 |
| 228430 | Arcanine BREAK / Jumbo Oversized  /  180 | Arcanine BREAK / PR-1528 / XY180 / holofoil /  / xy180_131869 |
| 299914 | Jacq / 175  /  Armarouge 49 | Jacq - Armarouge 49 / BTA / 175 / nonfoil /  / 175-198 |
| 299930 | Basic Lightning Energy / 004  /  Pikachu 7 | Basic Lightning Energy - Pikachu 7 / BA24 / 004 / nonfoil /  / 004 |
| 323065 | Snorlax GX / Jumbo Oversized  /  069 | Snorlax GX / PR-1528 / SM05 / nonfoil /  / sm05 |
| 337188 | Team Rocket's Giovanni / Holo  /  DRI 174 | Team Rocket's Giovanni / MCAP / 174 / holofoil / cosmosholo / 174-182_639952 |
| 341092 | Pikachu VMAX / Jumbo Oversized  /  286 | Pikachu VMAX / PR-1528 / SWSH286 / holofoil /  / swsh286_478425 |
| 396495 | Pikachu / MEP 093  /  Winner Stamp | Pikachu / MEP / 093 / nonfoil / winner / 093 |

## Flesh and Blood and One Piece

| game | change | blueprint | vendor name | landing |
|---|---|---|---|---|
| fleshandblood | gained | 215671 | Azalea, Ace in the Hole // Azalea | Azalea // Azalea, Ace in the Hole / ARC / ARC039//ARC038 / 1steditionnormal /  / arc039-arc038_225528_1steditionnormal |
| onepiece | lost (was the genuine card) | 389844 | Monkey.D.Luffy | Monkey.D.Luffy / OP07 / OP07-109 / foil /  / op07-109_545907_foil |

## Yu-Gi-Oh

| change | kind | blueprint | vendor name | landing |
|---|---|---|---|---|
| lost | blueprint | 171002 | The Winged Dragon of Ra / Secret Rare - Misprint | The Winged Dragon of Ra / KICO / KICO-EN065 / 1stedition /  / kico-en065_243520_1stedition |
| lost | blueprint | 208974 | Red-Eyes B. Dragon / Ultra Rare  /  Limited Edition | Red-Eyes B. Dragon / JMP / JMP-002 / unlimited /  / jmp-002_22950_unlimited |
| lost | blueprint | 208975 | Magician of Black Chaos / Secret Rare  /  Misprint | Magician of Black Chaos / PP01 / PP01-EN001 / unlimited /  / pp01-en001_26343_unlimited |
| lost | blueprint | 208976 | Book of Moon / Secret Rare  /  Misprint | Book of Moon / LC03 / LCYW-EN270 / unlimited /  / lcyw-en270_67070_unlimited |
| lost | blueprint | 256919 | Dark Magician / Reverse Foil  /  Secret Rare Misprint | Dark Magician / BPT-1341 / BPT-001 / limited /  / bpt-001_22794_limited |
| lost | blueprint | 256920 | Dragon Ice / Super Vehicroid - Stealth Union  /  Secret Rare Misprint | Dragon Ice / GLAS / GLAS-EN084 / unlimited /  / glas-en084_26331_unlimited |
| lost | blueprint | 256921 | Fairy Meteor Crush / Spiritualism  /  Misprint | Fairy Meteor Crush / DB1 / DB1-EN178 / unlimited /  / db1-en178_23714_unlimited |
| lost | blueprint | 256922 | Fissure / Bazoo the Soul Eater  /  Misprint | Fissure / DB1 / DB1-EN117 / unlimited /  / db1-en117_23653_unlimited |
| lost | blueprint | 272196 | Blade Knight / Misprint Foil  /  CT1-002 | Blade Knight / CT1 / CT1-EN002 / limited /  / ct1-en002_23341_limited |
| lost | blueprint | 297417 | The Flute of Summoning Kuriboh / Counterfeit UDA Promo | The Flute of Summoning Kuriboh / RR / MDP2-EN004K / unlimited /  / mdp2-en004k_617869_unlimited |
| lost | blueprint | 297428 | Elemental HERO Electrum / Counterfeit UDA Promo  /  Silver Stamp | Elemental Hero Electrum / MDP2 / MDP2-EN001 / limited /  / mdp2-en001_26559_limited |
| gained | blueprint | 346313 | Effect Veiler / Ultra Rare  /  YCS Stamp | Effect Veiler / 25YC / 25YC-EN002 / limited /  / 25yc-en002_637080_limited |
| lost | blueprint | 76664 | Junk Synchron / Super Rare | Junk Synchron / DPCT / DPCT-ENY01 / limited /  / dpct-eny01_57129_limited |
| lost | blueprint | 76666 | Black-Winged Dragon / Ultra Rare | Black-Winged Dragon / L5DD / L5DD-ENS03 / 1stedition /  / l5dd-ens03_661335_1stedition |
| lost | blueprint | 76668 | Blackwing - Kalut the Moon Shadow / Super Rare | Blackwing - Kalut the Moon Shadow / AP04 / AP04-EN005 / unlimited /  / ap04-en005_79460_unlimited |
| lost | blueprint | 76670 | Shield Warrior / Super Rare | Shield Warrior / DP08 / DP08-EN007 / unlimited /  / dp08-en007_32917_unlimited |
| lost | listing | 171002 | The Winged Dragon of Ra / Secret Rare - Misprint | The Winged Dragon of Ra / KICO / KICO-EN065 / 1stedition /  / kico-en065_243520_1stedition |
| lost | listing | 208974 | Red-Eyes B. Dragon / Ultra Rare  /  Limited Edition | Red-Eyes B. Dragon / JMP / JMP-002 / unlimited /  / jmp-002_22950_unlimited |
| lost | listing | 272196 | Blade Knight / Misprint Foil  /  CT1-002 | Blade Knight / CT1 / CT1-EN002 / limited /  / ct1-en002_23341_limited |
| lost | listing | 297428 | Elemental HERO Electrum / Counterfeit UDA Promo  /  Silver Stamp | Elemental Hero Electrum / MDP2 / MDP2-EN001 / limited /  / mdp2-en001_26559_limited |
| gained | listing | 346313 | Effect Veiler / Ultra Rare  /  YCS Stamp | Effect Veiler / 25YC / 25YC-EN002 / limited /  / 25yc-en002_637080_limited |

Also: blueprint 76676 and 44 Advent Calendar blueprints stop being refused (skipped); 208973 stays refused with one "no row for JMP-EN001" line per listing.
