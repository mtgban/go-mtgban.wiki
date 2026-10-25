# CardTrader FaB treatment guard and unrowed shelves

_Evidence for [mtgban/go-mtgban#1293](https://github.com/mtgban/go-mtgban/pull/1293), measured in the 2026-10-24 sweep._


Per-listing moves from the production-path replay of the frozen CardTrader captures against the 2026-10-23 datastores, master 7644dbf33 versus the PR head. Strict listing mapping: Flesh and Blood 98.835% to 99.597%, Pokemon 99.903% to 99.953%, Yu-Gi-Oh 99.744% unchanged. No listing moves from one landing to another, and none lands to refused.

## Flesh and Blood (silent to landed)

125 card keys, 218 listings. 104 land through the blueprint's own TCGplayer id, 21 by name onto a printing with no promo type. Where the seller's foil flag names a foil the card is not sold in, the listing lands on the card's only other foil (a deliberate policy: a treatment no printing at the number is sold in names nothing, so the blueprint's product stands).

| listings | blueprint | seller flags | card | landed on |
|---|---|---|---|---|
| 1 | 158948 | fin=Rainbow Foil,1st=false | Dash, Inventor Extraordinaire (HER009) | 1steditioncoldfoil |
| 7 | 158953 | fin=Cold Foil,1st=false | Crazy Brew (FAB016) | nonfoil |
| 1 | 158954 | fin=false,1st=false | Kayo, Berserker Runt (HER025) | coldfoil |
| 2 | 158961 | fin=Rainbow Foil,1st=false | Blessing of Deliverance (Blue) (LGS025) | nonfoil |
| 9 | 158971 | fin=Rainbow Foil,1st=false | Sic 'Em Shot (Red) (LGS035) | nonfoil |
| 5 | 158978 | fin=Rainbow Foil,1st=false | Voltic Bolt (Yellow) (LGS042) | nonfoil |
| 1 | 209585 | fin=Gold Foil,1st=false | Ebon Fold (FAB072) | coldfoil golden |
| 8 | 214595 | fin=Regular,1st=false | Helio's Mitre (UPR183) | coldfoil |
| 1 | 224445 | fin=false,1st=false | Fai, Rising Rebellion (HER065) | rainbowfoil |
| 1 | 239621 | fin=Gold Foil,1st=false | Romping Club (FAB095) | coldfoil golden |
| 1 | 239623 | fin=Gold Foil,1st=false | Crucible of Aetherweave (FAB097) | coldfoil golden |
| 1 | 239624 | fin=Gold Foil,1st=false | Iris of Reality (FAB098) | coldfoil golden |
| 1 | 239626 | fin=Gold Foil,1st=false | Vest of the First Fist (FAB100) | coldfoil golden |
| 1 | 239629 | fin=Gold Foil,1st=false | Halo of Illumination (FAB103) | coldfoil golden |
| 1 | 241089 | fin=,1st=false | Quiver of Abyssal Depths (OUT095) | rainbowfoil |
| 1 | 255097 | fin=false,1st=false | Angelic Wrath (Yellow) (LGS162) | rainbowfoil |
| 7 | 262170 | fin=Rainbow Foil,1st=false | Professor Teklovossen (TCC001) | nonfoil |
| 1 | 262455 | fin=Regular,1st=false | Edge of Autumn (TCC078) | rainbowfoil |
| 1 | 262604 | fin=Regular,1st=false | Ira, Crimson Haze (TCC077) | rainbowfoil |
| 1 | 263342 | fin=false,1st=false | Teklovossen (HER099) | rainbowfoil |
| 1 | 271238 | fin=Gold Foil,1st=false | Shriek Razors (FAB168) | coldfoil |
| 1 | 271240 | fin=Gold Foil,1st=false | Raydn, Duskbane (FAB145) | coldfoil golden |
| 1 | 271243 | fin=Gold Foil,1st=false | Aether Ironweave (FAB149) | coldfoil golden |
| 1 | 271245 | fin=Gold Foil,1st=false | Silken Form (FAB151) | coldfoil golden |
| 1 | 273806 | fin=Rainbow Foil,1st=false | Deathmatch Arena (HVY000) | coldfoil |
| 1 | 281852 | fin=Gold Foil,1st=false | Ragamuffin's Hat (FAB187) | coldfoil golden |
| 1 | 288932 | fin=Regular,1st=false | Nuu (NUU001) | rainbowfoil |
| 1 | 289033 | fin=Regular,1st=false | Enigma (ENG001) | rainbowfoil |
| 1 | 289295 | fin=Regular,1st=false | Zen (ZEN001) | rainbowfoil |
| 1 | 295147 | fin=Gold Foil,1st=false | Gallantry Gold (FAB104) | coldfoil golden |
| 2 | 295175 | fin=Cold Foil,1st=false | Zen State (FAB244) | rainbowfoil |
| 8 | 296225 | fin=Regular,1st=false | Target Totalizer (AAZ004) | rainbowfoil |
| 3 | 296240 | fin=Regular,1st=false | Sharp Shooters (AAZ006) | rainbowfoil |
| 2 | 297856 | fin=Regular,1st=false | Aurora (AUR001) | rainbowfoil |
| 5 | 308911 | fin=Rainbow Foil,1st=false | Jarl Vetreidi (AJV001) | nonfoil |
| 1 | 314626 | fin=Cold Foil,1st=false | Intellect Penalty (JDG000) | nonfoil |
| 1 | 317955 | fin=Regular,1st=false | Dragonscaler Flight Path (HNT143) | rainbowfoil |
| 1 | 323389 | fin=Gold Foil,1st=false | Time Skippers (FAB256) | coldfoil golden |
| 1 | 328151 | fin=false,1st=false | Ira, Scarlet Revenger (HER136) | coldfoil |
| 1 | 329518 | fin=Regular,1st=false | Puffin, Hightail (Marvel) (SEA001) | coldfoil marvel |
| 1 | 329524 | fin=Regular,1st=false | Goldfin Harpoon (SEA093) | coldfoil treasure+marvel |
| 1 | 329525 | fin=Regular,1st=false | Conqueror of the High Seas (SEA130) | coldfoil treasure |
| 1 | 329527 | fin=Regular,1st=false | Gold (SEA244) | rainbowfoil treasure+marvel |
| 1 | 329543 | fin=Regular,1st=false | Marlynn, Treasure Hunter (Marvel) (SEA082) | coldfoil marvel |
| 1 | 331881 | fin=false,1st=false | Polly Cranka (SEA003) | rainbowfoil |
| 1 | 333616 | fin=Regular,1st=false | Moray le Fay (SEA051) | coldfoil marvel |
| 1 | 333618 | fin=Regular,1st=false | Wailer Humperdinck (SEA052) | coldfoil marvel |
| 1 | 333620 | fin=Regular,1st=false | Kelpie, Tangled Mess (SEA059) | coldfoil marvel |
| 1 | 333622 | fin=Regular,1st=false | Limpit, Hop-a-long (SEA060) | coldfoil marvel |
| 1 | 333622 | fin=false,1st=false | Limpit, Hop-a-long (SEA060) | coldfoil marvel |
| 1 | 333624 | fin=Regular,1st=false | Scooba, Salty Sea Dog (SEA061) | coldfoil marvel |
| 1 | 333628 | fin=Regular,1st=false | Chowder, Hearty Cook (SEA075) | coldfoil marvel |
| 1 | 333630 | fin=Regular,1st=false | Cutty Shark, Quick Clip (SEA076) | coldfoil marvel |
| 1 | 333630 | fin=false,1st=false | Cutty Shark, Quick Clip (SEA076) | coldfoil marvel |
| 2 | 333634 | fin=false,1st=false | Shelly, Hardened Traveler (SEA078) | coldfoil marvel |
| 1 | 333636 | fin=Regular,1st=false | Swabbie (SEA079) | coldfoil marvel |
| 1 | 333670 | fin=Regular,1st=false | Gold-Baited Hook (SEA125) | coldfoil treasure |
| 1 | 333673 | fin=Regular,1st=false | Expedition to Blackwater Strait (SEA156) | coldfoil treasure |
| 1 | 333674 | fin=Regular,1st=false | Expedition to Dreadfall Reach (SEA157) | coldfoil treasure |
| 1 | 334531 | fin=Regular,1st=false | Rust Belt (SEA009) | coldfoil treasure |
| 1 | 334537 | fin=Regular,1st=false | Glidewell Fins (SEA097) | coldfoil treasure |
| 1 | 334539 | fin=Regular,1st=false | Tip the Barkeep (SEA132) | coldfoil treasure |
| 1 | 334542 | fin=Regular,1st=false | HMS Kraken (SEA135) | coldfoil treasure |
| 1 | 334545 | fin=Regular,1st=false | Pilfer the Wreck (Red) (SEA138) | coldfoil treasure |
| 1 | 334552 | fin=Regular,1st=false | Sea Floor Salvage (SEA146) | coldfoil treasure |
| 1 | 334554 | fin=Regular,1st=false | Shifting Tides (SEA148) | coldfoil treasure |
| 1 | 334556 | fin=Regular,1st=false | Throw Caution to the Wind (SEA150) | coldfoil treasure |
| 1 | 334558 | fin=Regular,1st=false | Battalion Barque (Red) (SEA152) | coldfoil treasure |
| 1 | 334560 | fin=Regular,1st=false | Battalion Barque (Blue) (SEA154) | coldfoil treasure |
| 1 | 334561 | fin=Regular,1st=false | Golden Tipple (Red) (SEA159) | coldfoil treasure |
| 1 | 334562 | fin=Regular,1st=false | Golden Tipple (Yellow) (SEA160) | coldfoil treasure |
| 1 | 334564 | fin=Regular,1st=false | Gold Hunter Lightsail (SEA162) | coldfoil treasure |
| 1 | 334567 | fin=Regular,1st=false | Gold Hunter Ketch (SEA165) | coldfoil treasure |
| 1 | 334568 | fin=Regular,1st=false | Swiftwater Sloop (Red) (SEA166) | coldfoil treasure |
| 1 | 334569 | fin=Regular,1st=false | Swiftwater Sloop (Yellow) (SEA167) | coldfoil treasure |
| 1 | 334582 | fin=Regular,1st=false | Helmsman's Peak (SEA180) | coldfoil treasure |
| 1 | 334583 | fin=Regular,1st=false | Captain's Coat (SEA181) | coldfoil treasure |
| 1 | 337641 | fin=Regular,1st=false | Boom Grenade (Red) (GEM040) | coldfoil |
| 1 | 337650 | fin=Cold Foil,1st=false | Jittery Bones (Red) (GEM049) | rainbowfoil |
| 1 | 344905 | fin=false,1st=false | Valda Brightaxe (Marvel) (MPG002) | coldfoil marvel |
| 1 | 344949 | fin=Regular,1st=false | Test of Iron Grip (MPG025) | rainbowfoil extendedart |
| 2 | 349852 | fin=Cold Foil,1st=false | Spellbound Creepers (CON004) | rainbowfoil marvel |
| 3 | 350046 | fin=Rainbow Foil,1st=false | Concealed Object (SUP097) | coldfoil |
| 2 | 350517 | fin=Rainbow Foil,1st=false | Laughing Knee-Slappers (SUP065) | coldfoil |
| 5 | 350519 | fin=Regular,1st=false | Kayo, Strong-arm (Marvel) (SUP064) | coldfoil marvel |
| 9 | 350539 | fin=Rainbow Foil,1st=false | Stand Strong (SUP169) | coldfoil |
| 1 | 351293 | fin=,1st=false | Hinewhitu, Hautipua (SUP009) | coldfoil pleiadessuperstar+marvel |
| 1 | 352509 | fin=Regular,1st=false | King Kraken Harpoon (SEA085) | rainbowfoil extendedart |
| 1 | 352511 | fin=Regular,1st=false | King Shark Harpoon (SEA086) | rainbowfoil extendedart |
| 1 | 352514 | fin=Rainbow Foil,1st=false | Pleiades (APS002) | nonfoil |
| 1 | 360530 | fin=Gold Foil,1st=false | Bunker Beard (FAB369) | nonfoil |
| 1 | 364864 | fin=Gold Foil,1st=false | Summit, the Unforgiving (FAB295) | coldfoil golden |
| 4 | 372212 | fin=Cold Foil,1st=false | Confidence (FAB394) | nonfoil |
| 1 | 372548 | fin=Rainbow Foil,1st=false | Assembly Module (Blue) (PEN067) | coldfoil |
| 1 | 372659 | fin=Regular,1st=false | Cheating Scoundrel (Red) (PEN169) | rainbowfoil extendedart |
| 1 | 372760 | fin=Regular,1st=false | Whispering Mist (Blue) (PEN267) | rainbowfoil extendedart |
| 6 | 372794 | fin=Cold Foil,1st=false | Leave Em Speechless (Blue) (PEN301) | rainbowfoil |
| 1 | 373050 | fin=Gold Foil,1st=false | Pouncing Paws (FAB367) | nonfoil |
| 1 | 373090 | fin=Regular,1st=false | Blunten (Yellow) (PEN049) | rainbowfoil extendedart |
| 1 | 373091 | fin=Regular,1st=false | Mind Meets Might (Red) (PEN128) | rainbowfoil extendedart |
| 1 | 373093 | fin=Regular,1st=false | Tome Of Pandemonium (Yellow) (PEN277) | rainbowfoil extendedart |
| 5 | 374658 | fin=Rainbow Foil,1st=false | Colors of Aria (FAB426) | coldfoil |
| 1 | 374663 | fin=Cold Foil,1st=false | Wild Ride (Yellow) (Marvel) (TNP002) | rainbowfoil |
| 1 | 374665 | fin=Cold Foil,1st=false | Infecting Shot (Red) (Marvel) (TNP004) | rainbowfoil |
| 1 | 374667 | fin=Cold Foil,1st=false | Infecting Shot (Blue) (Marvel) (TNP006) | rainbowfoil |
| 1 | 374668 | fin=Cold Foil,1st=false | Emeritus Scolding (Red) (Marvel) (TNP007) | rainbowfoil |
| 1 | 374669 | fin=Cold Foil,1st=false | Emeritus Scolding (Yellow) (Marvel) (TNP008) | rainbowfoil |
| 1 | 374671 | fin=Cold Foil,1st=false | Warrior's Valor (Red) (Marvel) (TNP010) | rainbowfoil |
| 2 | 374672 | fin=Cold Foil,1st=false | Warrior's Valor (Yellow) (Marvel) (TNP011) | rainbowfoil |
| 2 | 374680 | fin=Cold Foil,1st=false | Staunch Response (Red) (Marvel) (TNP019) | rainbowfoil |
| 1 | 374681 | fin=Cold Foil,1st=false | Staunch Response (Yellow) (Marvel) (TNP020) | rainbowfoil |
| 1 | 374682 | fin=Cold Foil,1st=false | Staunch Response (Blue) (Marvel) (TNP021) | rainbowfoil |
| 2 | 374684 | fin=Cold Foil,1st=false | Flic Flak (Yellow) (Marvel) (TNP023) | rainbowfoil |
| 1 | 374690 | fin=Cold Foil,1st=false | Zipper Hit (Yellow) (Marvel) (TNP029) | rainbowfoil |
| 1 | 374691 | fin=Cold Foil,1st=false | Zipper Hit (Blue) (Marvel) (TNP030) | rainbowfoil |
| 1 | 385472 | fin=Regular,1st=false | Stand Tall (MPW037) | rainbowfoil extendedart |
| 1 | 385503 | fin=Gold Foil,1st=false | Two-Faced (FAB414) | nonfoil |
| 1 | 391722 | fin=Regular,1st=false | Plutonic Starplate (OMN141) | rainbowfoil |
| 7 | 391839 | fin=Regular,1st=false | Starfield Touch (OMN250) | coldfoil |
| 6 | 392185 | fin=Rainbow Foil,1st=false | Flowstate Embodiment (FAB476) | coldfoil |
| 1 | 394798 | fin=Regular,1st=false | Proclamation of Combat (JDG078) | coldfoil |
| 1 | 402100 | fin=Regular,1st=false | Usurp the Shadow Throne (IAR110) | rainbowfoil |
| 1 | 402151 | fin=Regular,1st=false | Reach of the Abyss (IAR160) | rainbowfoil |
| 4 | 413627 | fin=Regular,1st=false | Viserai, Between Worlds (IAR107) | coldfoil marvel |
| 1 | 413630 | fin=Cold Foil,1st=false | Hoodwink (JDG091) | rainbowfoil |

Silent FaB card keys go from 185 to 60; 46 of the 60 are unknown-variant faces that predate this change and 12 are sibling contradictions kept silent on purpose (Goldkiss Rum 329559, Cintari Saber 281847, ...). Three golden Cold Foil promos (FAB367, FAB369, FAB414) land on rows the datastore files as Normal; an upstream CSV was prepared for datastore-gen.

## Pokemon (refused to skipped)

20 blueprint keys, 23 listings: 11 on the Stellar Miracle shelf and 9 on Misprints, both with no catalog row. In the blueprint pass 3 wrong Stellar Miracle landings (Alcremie to PFL 044, Ledyba to 2022SWSH 1, Scorbunny to 2021SWSH 16) become skips, with 132 Stellar Miracle, 52 Stellar Miracle Deck Build Box and 21 Misprints refusals.

| listings | blueprint | before | after |
|---|---|---|---|
| 2 | 251374 | refused | skipped |
| 2 | 253698 | refused | skipped |
| 1 | 293963 | refused | skipped |
| 1 | 293977 | refused | skipped |
| 1 | 294721 | refused | skipped |
| 1 | 294722 | refused | skipped |
| 1 | 294752 | refused | skipped |
| 1 | 294766 | refused | skipped |
| 1 | 294775 | refused | skipped |
| 1 | 294804 | refused | skipped |
| 1 | 294811 | refused | skipped |
| 1 | 294830 | refused | skipped |
| 1 | 295026 | refused | skipped |
| 1 | 337153 | refused | skipped |
| 1 | 374259 | refused | skipped |
| 1 | 374260 | refused | skipped |
| 1 | 374264 | refused | skipped |
| 2 | 374268 | refused | skipped |
| 1 | 374269 | refused | skipped |
| 1 | 374270 | refused | skipped |

## Yu-Gi-Oh

No listing moves. In the blueprint pass 82927 goes from refused to skipped and 82928 from ORCS-ENSE2 to skipped: the Official Magazine Promos (YGMU) are Italian only and have no set in the datastore.
