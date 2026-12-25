# Sweep 2026-12-23: Shopify stores, pictures and Magic wording, gained and moved listings

_Evidence for [mtgban/go-mtgban#1926](https://github.com/mtgban/go-mtgban/pull/1926), measured in the 2026-12-23 sweep and again after the 2026-12-25 rework._

Replay of one capture of each of the 15 shops through the scraper, master 5e477ea6a against the pull request tip abc11b739, on the same datastores. One line per distinct listing (title and finish) that changed, grouped by shop: title, variant, SKU, where it was before and after, and the price.

## Totals

| Game | Transition | Listings |
|---|---|---|
| Magic | Moved to another printing | 36 |
| Magic | Landed to skipped | 19 |
| Magic | Refused to landed | 1994 |
| Magic | Foreign to landed (printings made in Japanese alone) | 311 |
| Magic | Unread to landed | 5 |
| Magic | Unread grade to landed | 9 |
| Magic | Refused to skipped quietly (art cards, minigames, blank cards) | 73 |
| Magic | Foreign to skipped (unpriced before and after) | 494 |
| Magic | Foreign to unread grade | 1 |
| Pokemon | Refused to landed | 88 |
| One Piece | Moved to another printing | 2 |
| One Piece | Refused to landed | 54 |
| Riftbound | Refused to landed | 26 |
| Lorcana | Refused to landed | 2 |
| Lorcana | Skipped to landed | 1 |

No listing goes from landed to refused in any game. Yu-Gi-Oh!, Flesh and Blood, Gundam do not change.

## Magic

### Moved to another printing (36)

astralgames

```
Vesuva (Halo Foil) [Secret Lair Countdown Kit] | Near Mint Foil | SLC-22-HF-EN-FO-1 | SLC|22|foil|English|poster+borderless -> SLC|49|foil|English|halofoil+poster+borderless | 57.8
Altar of the Brood (Halo Foil) [Secret Lair Countdown Kit] | Near Mint Foil | SLC-1-HF-EN-FO-1 | SLC|1|foil|English|borderless -> SLC|28|foil|English|halofoil+borderless | 65.1
Tamiyo's Safekeeping (Confetti Foil) [Secret Lair Drop Series] | Near Mint Foil | SLD-2320-CONFETTI-EN-FO- | SLD|2320★|foil|English|universesbeyond+borderless -> SLD|2335|foil|English|confettifoil+universesbeyond+borderless | 36.2
The Lonely Mountain (Borderless) (0248) (Surge Foil) [The Hobbit] | Near Mint Foil | HOB-248-SURGE-EN-FO-1 | HOB|248|foil|English|poster+universesbeyond+borderless -> HOB|284|foil|English|surgefoil+universesbeyond+borderless | 26.8
```

fusiongaming

```
(Thick Stock Display Commander) Mishra, Eminent One (039) (Retro) [The Brothers' War Commander] | Near Mint Foil | Z0MTGCommTB-F5(Thick Sto | BRC|22|foil|English| -> BRC|39|etched|English|thick+retroframe | 0.5
(Thick Stock Display Commander) Nalia de'Arnise (Foil Etched) [Commander Legends: Battle for Baldur's Gate] | Near Mint Foil | Z0MTGComLeg2BBG-F5(Thick | CLB|11|foil|English| -> CLB|934|etched|English|thick | 0.5
(Thick Stock Display Commander) Faldorn, Dread Wolf Herald (Foil Etched) [Commander Legends: Battle for Baldur | Near Mint Foil | Z0MTGComLeg2BBG-F5(Thick | CLB|11|foil|English| -> CLB|932|etched|English|thick | 2.1
Hall of Storm Giants (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Hall of Stor | AFR|257|nonfoil|English| -> AFR|354|nonfoil|English|boosterfun+showcase | 2.1
Serum Visions (2323) (Confetti Foil) [Secret Lair Drop Series] | Near Mint Foil | Z0MTGSLD-F5Serum Visions | SLD|2323★|foil|English|universesbeyond+borderless -> SLD|2338|foil|English|confettifoil+universesbeyond+borderless | 13.5
Distant Melody (2311) (Confetti Foil) [Secret Lair Drop Series] | Near Mint Foil | Z0MTGSLD-F5Distant Melod | SLD|2311★|foil|English|universesbeyond+borderless -> SLD|2326|foil|English|confettifoil+universesbeyond+borderless | 10.7
The Lonely Mountain (Borderless) (0284) (Surge Foil) [The Hobbit] | Near Mint Foil | HOB-248-SURGE-EN-FO-1 | HOB|248|foil|English|poster+universesbeyond+borderless -> HOB|284|foil|English|surgefoil+universesbeyond+borderless | 46.1
```

gamezilla

```
Ulalek, Fused Atrocity (Borderless) (Ripple Foil) [Modern Horizons 3 Commander] | LP+ Fredericton Foil | M3C-16-RIPPLE-EN-FO-4 | M3C|16|foil|English|portrait+borderless -> M3C|143|foil|English|boosterfun+portrait+ripplefoil+borderless | 54.1
Exalted Sunborn (Showcase) (Fracture Foil) [Edge of Eternities] | LP Saint John Foil | EOE-358-FRACTURE-EN-FO-5 | EOE|358|foil|English|boosterfun+japanshowcase+showcase -> EOE|384|foil|English|boosterfun+fracturefoil+japanshowcase+showcase | 487.9
Phyrexian Altar (Halo Foil) [Secret Lair Countdown Kit] | NM Saint John Foil | SLC-16-HF-EN-FO-3 | SLC|16|foil|English|poster+borderless -> SLC|43|foil|English|halofoil+poster+borderless | 249.9
Orcish Bowmasters (Borderless) (Surge Foil) [The Hobbit: Eternal-Legal] | NM Saint John Foil | HOC-19-SURGE-EN-FO-3 | HOC|19|foil|English|universesbeyond+borderless -> HOC|59|foil|English|surgefoil+universesbeyond+borderless | 271.5
Unbreakable Formation (Surge Foil) [Secret Lair Countdown Kit] | LP+ Fredericton Foil | SLC-56-SURGE-EN-FO-4 | SLC|56|foil|English|universesbeyond+borderless -> SLC|87|foil|English|surgefoil+universesbeyond+borderless | 28.7
```

spankys

```
Aurelia, Exemplar of Justice (Retro Frame) (Serial Numbered) [Ravnica Remastered] Foil | Near Mint | MTG-RVR-356-F-J9JJU96J8W | RVR|356|foil|English|boosterfun+retroframe -> RVR|356z|foil|English|boosterfun+doublerainbow+serialized+retroframe | 371.7
Massacre Girl (Retro Frame) (Serial Numbered) [Ravnica Remastered] Foil | Near Mint | MTG-RVR-328-F-GM9K8BFGQU | RVR|328|foil|English|boosterfun+retroframe -> RVR|328z|foil|English|boosterfun+doublerainbow+serialized+retroframe | 900
```

totalcards

```
Magic The Gathering - Dominaria - Sage of Lat-Nam (Foil) - 64/269 | Default Title | MTGSCDOM64F | DOM|64|nonfoil|English| -> DOM|64|foil|English| | 0.45
Magic The Gathering - Dominaria - Zahid, Djinn of the Lamp (Foil) - 76/269 | Default Title | MTGSCDOM76F | DOM|76|nonfoil|English| -> DOM|76|foil|English| | 1.95
Magic The Gathering - Dominaria - Vicious Offering (Foil) - 110/269 | Default Title | MTGSCDOM110F | DOM|110|nonfoil|English| -> DOM|110|foil|English| | 0.18
Magic The Gathering - Dominaria - Shivan Fire (Foil) – 142/269 | Default Title | MTGSCDOM142F | DOM|142|nonfoil|English| -> DOM|142|foil|English| | 0.18
Magic The Gathering - Dominaria - Befuddle (Foil) - 45/269 | Default Title | MTGSCDOM45F | DOM|45|nonfoil|English| -> DOM|45|foil|English| | 0.28
Magic The Gathering - Dominaria - Gaea’s Protector (Foil) - 162/269 | Default Title | MTGSCDOM162F | DOM|162|nonfoil|English| -> DOM|162|foil|English| | 0.18
Magic The Gathering - Dominaria - Jousting Lance (Foil) – 221/269 | Default Title | MTGSCDOM221F | DOM|221|nonfoil|English| -> DOM|221|foil|English| | 0.18
Magic The Gathering - Battlebond - Nimbus Champion (Foil) - 37/254 | Default Title | MTGSCBBD37F | BBD|37|nonfoil|English| -> BBD|37|foil|English| | 0.28
Magic The Gathering - Battlebond - Totally Lost (Foil) - 135/254 | Default Title | MTGSCBBD135F | BBD|135|nonfoil|English| -> BBD|135|foil|English| | 0.14
Magic The Gathering - Battlebond - Shoulder to Shoulder (Foil) - 105/254 | Default Title | MTGSCBBD105F | BBD|105|nonfoil|English| -> BBD|105|foil|English| | 0.19
Magic The Gathering - Battlebond - Daggerdrome Imp (Foil) - 140/254 | Default Title | MTGSCBBD140F | BBD|140|nonfoil|English| -> BBD|140|foil|English| | 0.19
Magic The Gathering - Battlebond - Juggernaut (Foil) - 238/254 | Default Title | MTGSCBBD238F | BBD|238|nonfoil|English| -> BBD|238|foil|English| | 0.25
Magic The Gathering - Battlebond - Pierce Strider (Foil) - 244/254 | Default Title | MTGSCBBD244F | BBD|244|nonfoil|English| -> BBD|244|foil|English| | 0.25
Magic The Gathering - Battlebond - Mountain (Foil) - 253/254 | Default Title | MTGSCBBD253F | BBD|253|nonfoil|English| -> BBD|253|foil|English| | 0.65
Magic The Gathering - Battlebond - Spectral Searchlight (Foil) - 246/254 | Default Title | MTGSCBBD246F | BBD|246|nonfoil|English| -> BBD|246|foil|English| | 0.45
Magic The Gathering - Kaldheim Commander - Ranar the Ever-Watchful (Foil) - 2/119 | Default Title | MTG-KHC-002-F | KHC|2|nonfoil|English| -> KHC|2|foil|English| | 4.95
Magic The Gathering - Strixhaven - Mystical Archive - Defiant Strike (Etched Foil) - 3e | Default Title | MTGSC-STA-3e | STA|3|nonfoil|English| -> STA|3|etched|English| | 0.28
Magic The Gathering - Strixhaven - Mystical Archive - Electrolyze (Etched Foil) - 60e | Default Title | MTGSC-STA-60e | STA|60|nonfoil|English| -> STA|60|etched|English| | 2.95
```

### Landed to skipped (19)

wizardtower

```
Golem (009) // Rock (011) Double-Side Token (TCMR) - Foil | NM - Near Mint | MTG-446-F0-0156-1 | TCMR|9|foil|English|token -> unsupported | 1.75
Violent Echoes (20/54) Art Card (FRA) - Gold-Stamped Signature | NM - Near Mint |  | FRA|95|nonfoil|English| -> unsupported | 7
Ferocity of the Hunt (26/54) Art Card (FRA) | NM - Near Mint |  | FRA|134|nonfoil|English| -> unsupported | 2.5
Way of the Warlord (33/54) Art Card (FRA) | NM - Near Mint |  | FRA|255|nonfoil|English| -> unsupported | 2.5
Countersculpt (06/54) Art Card (FRA) - Gold-Stamped Signature | NM - Near Mint |  | FRA|25|nonfoil|English| -> unsupported | 7
Violent Echoes (20/54) Art Card (FRA) | NM - Near Mint |  | FRA|95|nonfoil|English| -> unsupported | 2.5
Hallway Heckler (17/54) Art Card (FRA) | NM - Near Mint |  | FRA|85|nonfoil|English| -> unsupported | 2.5
Emrakul, the Exigent Doom (01/54) Art Card (FRA) | NM - Near Mint |  | FRA|1|nonfoil|English| -> unsupported | 2.5
Something Worth Saving (22/54) Art Card (FRA) - Gold-Stamped Signature | NM - Near Mint |  | FRA|114|nonfoil|English| -> unsupported | 7
Unsummon (09/54) Art Card (FRA) | NM - Near Mint |  | FRA|46|nonfoil|English| -> unsupported | 2.5
Unsummon (09/54) Art Card (FRA) - Gold-Stamped Signature | NM - Near Mint |  | FRA|46|nonfoil|English| -> unsupported | 7
Something Worth Saving (22/54) Art Card (FRA) | NM - Near Mint |  | FRA|114|nonfoil|English| -> unsupported | 2.5
Cast Away Doubt (10/54) Art Card (FRA) | NM - Near Mint |  | FRA|51|nonfoil|English| -> unsupported | 2.5
Hallway Heckler (17/54) Art Card (FRA) - Gold-Stamped Signature | NM - Near Mint |  | FRA|85|nonfoil|English| -> unsupported | 7
Tether Technician (19/54) Art Card (FRA) | NM - Near Mint |  | FRA|94|nonfoil|English| -> unsupported | 2.5
Grim Repriser (27/54) Art Card (FRA) | NM - Near Mint |  | FRA|136|nonfoil|English| -> unsupported | 2.5
Countersculpt (06/54) Art Card (FRA) | NM - Near Mint |  | FRA|25|nonfoil|English| -> unsupported | 2.5
Tethermage's Advantage (23/54) Art Card (FRA) | NM - Near Mint |  | FRA|117|nonfoil|English| -> unsupported | 2.5
Mind Meanderer (28/54) Art Card (FRA) | NM - Near Mint |  | FRA|141|nonfoil|English| -> unsupported | 2.5
```

### Refused to landed (1994)

astralgames

```
Deathcap Glade [Secrets of Strixhaven Promos] | Near Mint | PSOS-253-EN-NF-1 | landed on another printing: PSOS 253 -> PSOS|253p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.8
Emeritus of Conflict [Secrets of Strixhaven Promos] | Near Mint | PSOS-113-EN-NF-1 | landed on another printing: PSOS 113 -> PSOS|113p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.8
Restoration Seminar [Secrets of Strixhaven Promos] | Near Mint | PSOS-30-EN-NF-1 | landed on another printing: PSOS 30 -> PSOS|30p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4.8
Temple Garden [Lorwyn Eclipsed Promos] | Near Mint | PPECL-268-EN-NF-1 | landed on another printing: PPECL 268 -> PECL|268p|nonfoil|English|planeswalkerstamped+promopack+stamped | 7.7
Glen Elendra's Answer [Lorwyn Eclipsed Promos] | Near Mint | PPECL-52-EN-NF-1 | landed on another printing: PPECL 52 -> PECL|52p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.5
Blood Crypt [Lorwyn Eclipsed Promos] | Near Mint | PPECL-262-EN-NF-1 | landed on another printing: PPECL 262 -> PECL|262p|nonfoil|English|planeswalkerstamped+promopack+stamped | 9.1
Aurora Awakener [Lorwyn Eclipsed Promos] | Near Mint | PPECL-165-EN-NF-1 | landed on another printing: PPECL 165 -> PECL|165p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.2
Crop Rotation (Graphic Novel Insert) [Media Promos] | Near Mint Foil | MEDIA-9-EN-FO-1 | landed on another printing: MEDIA 9 on Crop Rotation|PMEI|2025-9|foil -> PMEI|2025-9|foil|English|mediainsert | 13.9
Spider-Man, Miles Morales [Marvel's Spider-Man Promos] | Near Mint Foil | PSPM-P8-EN-FO-1 | aliasing detected ~ Spider-Man, Miles Morales|PMEI|2025-23|foil|Englis -> PMEI|2025-23|foil|English|mediainsert+resale+universesbeyond | 7.8
Dark Ritual (Graphic Novel Insert) [Media Promos] | Near Mint Foil | PMEI-5-GN-EN-FO-1 | landed on another printing: PMEI 5 on Dark Ritual|PMEI|2025-8|foil -> PMEI|2025-8|foil|English|mediainsert | 17
Spectacular Spider-Man (Borderless) [Marvel's Spider-Man Prerelease Promos] | Near Mint Foil | PSPL-14-EN-FO-1 | landed on another printing: PSPL 14 on Spectacular Spider-Man|PSPM|14s -> PSPM|14s|foil|English|datestamped+prerelease+universesbeyond+borderless | 24.3
Wedding Ring (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | SPE-7-WR-EN-NF-1 | aliasing detected ~ Wedding Ring|LCC|102|nonfoil|English|boxtopper+bor -> MAR|7|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 8.4
Ponder (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | SPE-13-PON-EN-FO-1 | aliasing detected ~ Ponder|MAR|13|foil|English|boosterfun+sourcemateri -> MAR|13|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 11.3
Path to Exile (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | SPE-4-PTE-EN-NF-1 | aliasing detected ~ Path to Exile|CMM|626|nonfoil|English|boosterfun+b -> MAR|4|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 4.1
Robe of Stars (Showcase) [Edge of Eternities Special Guests] | Near Mint | EOSG-121-EN-NF-1 | landed on another printing: EOSG 121 on Robe of Stars|AFC|11|nonfoil -> SPG|121|nonfoil|English|boosterfun+poster+borderless | 14.4
Robe of Stars (Showcase) [Edge of Eternities Special Guests] | Near Mint Foil | EOSG-121-EN-FO-1 | landed on another printing: EOSG 121 on Robe of Stars|AFC|11|nonfoil -> SPG|121|foil|English|boosterfun+poster+borderless | 21.6
Voltaic Key (Graphic Novel Insert) [Media Promos] | Near Mint Foil | PMEI-11-VK-EN-FO-1 | landed on another printing: PMEI 11 on Voltaic Key|PMEI|2024-11|foil -> PMEI|2024-11|foil|English|mediainsert | 16.3
Sliver Overlord (Showcase) [Edge of Eternities Special Guests] | Near Mint | EOSG-128-EN-NF-1 | aliasing detected ~ Sliver Overlord|H09|24|foil|English||mythic||37075 -> SPG|128|nonfoil|English|boosterfun+poster+borderless | 31.3
Culling Ritual [Wizards Play Network 2025] | Lightly Played | PW25-1-CR-EN-NF-2 | landed on another printing: PW25 1 on Culling Ritual|PW25|4|nonfoil -> PW25|4|nonfoil|English|commanderparty+ffiv+universesbeyond+wizardsplaynetwork+borderless | 3.7
Torgal, Clive's Companion - Yoshimaru, Ever Faithful (MagicCon: Las Vegas 2025) [MagicFest 2025] | Near Mint | PF25-1-TORGAL-EN-NF-1 | landed on another printing: PF25 1 on Yoshimaru, Ever Faithful|PF25|5| -> PF25|5|nonfoil|English|ffxvi+universesbeyond+borderless | 36
Jenova, Ancient Calamity (Extended Art) [FINAL FANTASY] | Near Mint | FIN-228-EXT-EN-NF-1 | landed on another printing: FIN 228 -> FIN|493|nonfoil|English|boosterfun+ffvii+universesbeyond+extendedart | 3.4
Vincent Valentine // Galian Beast (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil | FIN-582//528-EN-FO-1 | landed on another printing: FIN 582 on Vincent Valentine // Galian Bea -> FIN|528|foil|English|boosterfun+ffvii+surgefoil+universesbeyond+borderless | 46.3
Duress (Graphic Novel Insert) [Media Promos] | Near Mint Foil | PMEI-7-EN-FO-1 | landed on another printing: PMEI 7 on Duress|PMEI|2024-10|foil -> PMEI|2024-10|foil|English|mediainsert | 7.9
The First Sliver (Future Sight) [MagicFest 2019] | Near Mint Foil | SLD-3-FIRST-SLIVER-EN-FO | unknown edition -> PF25|3|foil|English| | 29.9
Galvanic Blast (Borderless) [Aetherdrift Special Guests] | Near Mint | SDFT-90-EN-NF-1 | aliasing detected ~ Galvanic Blast|SLD|1732|nonfoil|English|universesb -> SPG|90|nonfoil|English|boosterfun+borderless | 5.2
Chandra's Ignition (Borderless) [Aetherdrift Special Guests] | Lightly Played | SDFT-89-EN-NF-2 | aliasing detected ~ Chandra's Ignition|SLD|1594|nonfoil|English|univer -> SPG|89|nonfoil|English|boosterfun+borderless | 18.2
Shock (Graphic Novel Insert) [Media Promos] | Near Mint Foil | PMEI-8-EN-FO-1 | landed on another printing: PMEI 8 on Shock|PMEI|2024-9|foil -> PMEI|2024-9|foil|English|mediainsert | 1.9
Darksteel Colossus [Wizards Play Network 2024] | Lightly Played Foil | PW24-1-COLOSSUS-EN-FO-2 | landed on another printing: PW24 1 on Darksteel Colossus|PW24|19|foil -> PW24|19|foil|English|wizardsplaynetwork+borderless | 3.3
Diabolic Edict (Graphic Novel Insert) [Media Promos] | Near Mint Foil | PRM-6-EN-FO-1 | landed on another printing: PRM 6 on Diabolic Edict|PMEI|2024-5|foil -> PMEI|2024-5|foil|English|mediainsert | 12.1
Entity Tracker (0053) [Duskmourn: House of Horror Prerelease Promos] | Near Mint Foil | PDSK-53-EN-FO-1 | landed on another printing: PDSK 53 -> PDSK|53s|foil|English|datestamped+prerelease | 1.3
Soul Warden (Borderless) [Duskmourn: House of Horror Special Guests] | Near Mint Foil | DSKSPG-65-EN-FO-1 | aliasing detected ~ Soul Warden|SLD|1708★|foil|English|borderless|rare -> SPG|65|foil|English|boosterfun+borderless | 13.4
Phantasmal Image (Borderless) [Duskmourn: House of Horror Special Guests] | Near Mint | DSKSPG-67-EN-NF-1 | aliasing detected ~ Phantasmal Image|SLD|2306|nonfoil|English|universe -> SPG|67|nonfoil|English|boosterfun+borderless | 9.1
Sword of Fire and Ice (Borderless) [Bloomburrow Special Guests] | Near Mint | SBLB-62-EN-NF-1 | aliasing detected ~ Sword of Fire and Ice|2XM|365|nonfoil|English|boos -> SPG|62|nonfoil|English|boosterfun+borderless | 32.5
Transmutation Font [Wizards Play Network 2024] | Near Mint Foil | PW24-1-TRANSMUTATION-EN- | landed on another printing: PW24 1 on Transmutation Font|PW24|11|foil -> PW24|11|foil|English|bringafriend+wizardsplaynetwork | 2.1
Zndrsplt, Eye of Wisdom (Display Commander) [Secret Lair Drop Promos] | Lightly Played | PSLD-379-EN-NF-2 | landed on another printing: PSLD 379 on Zndrsplt, Eye of Wisdom|SLD|37 -> SLD|379★|nonfoil|English|thick+borderless | 6.5
Okaun, Eye of Chaos (Display Commander) [Secret Lair Drop Promos] | Lightly Played | PSLD-380-EN-NF-2 | landed on another printing: PSLD 380 on Okaun, Eye of Chaos|SLD|380★|n -> SLD|380★|nonfoil|English|thick+borderless | 5.1
Olivia, Mobilized for War (Sketch) [Secret Lair Drop Promos] | Near Mint Foil | PSLD-699-EN-FO-1 | aliasing detected ~ Olivia, Mobilized for War|SLD|492|foil|English||my -> SLD|699|foil|English|sldbonus | 3.7
Huntmaster of the Fells // Ravager of the Fells (Sketch) [Secret Lair Drop Promos] | Near Mint | PSLD-700//700-EN-NF-1 | aliasing detected ~ Huntmaster of the Fells // Ravager of the Fells|SL -> SLD|700|nonfoil|English|sldbonus | 1
Ghost Quarter (Sketch) [Secret Lair Drop Promos] | Near Mint Foil | PSLD-679-EN-FO-1 | aliasing detected ~ Ghost Quarter|SLD|468|foil|English||rare||273638|7 -> SLD|679|foil|English|sldbonus | 3.3
Collective Voyage [Secret Lair Drop Series] | Lightly Played | SLD-1008-VOYAGE-EN-NF-2 | landed on another printing: SLD 1008 on Collective Voyage|SLD|1009|non -> SLD|1009|nonfoil|English|borderless | 9.9
Vandalblast [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-170-EN-NF-1 | landed on another printing: PHED 170 on Vandalblast|PLST|C15-170|nonfo -> PLST|C15-170|nonfoil|English| | 5.4
Tavern Scoundrel [Secret Lair: Heads I Win, Tails You Lose] | Near Mint Foil | PHED-144-TAVERN-SCOUNDRE | landed on another printing: PHED 144 on Tavern Scoundrel|PLST|MH2-144| -> PLST|MH2-144|foil|English| | 3
Shadowspear [Secret Lair: Heads I Win, Tails You Lose] | Lightly Played | PHED-236-EN-NF-2 | landed on another printing: PHED 236 on Shadowspear|PLST|THB-236|nonfo -> PLST|THB-236|nonfoil|English| | 33
Seize the Day [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-147-EN-NF-1 | landed on another printing: PHED 147 on Seize the Day|PLST|UMA-147|non -> PLST|UMA-147|nonfoil|English| | 11.2
Ponder [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-125-EN-NF-1 | aliasing detected ~ Ponder|PLST|C21-125|nonfoil|English||common||27535 -> PLST|C21-125|nonfoil|English| | 3.8
Planar Chaos [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-97-EN-NF-1 | landed on another printing: PHED 97 on Planar Chaos|PLST|JUD-97|nonfoi -> PLST|JUD-97|nonfoil|English| | 7.2
Muddle the Mixture [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-60-EN-NF-1 | landed on another printing: PHED 60 on Muddle the Mixture|PLST|RAV-60| -> PLST|RAV-60|nonfoil|English| | 2.2
Mogg Assassin [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-88-EN-NF-1 | landed on another printing: PHED 88 on Mogg Assassin|PLST|EXO-88|nonfo -> PLST|EXO-88|nonfoil|English| | 1.2
Karplusan Minotaur [Secret Lair: Heads I Win, Tails You Lose] | Near Mint Foil | PHED-86-EN-FO-1 | landed on another printing: PHED 86 on Karplusan Minotaur|PLST|CSP-86| -> PLST|CSP-86|foil|English| | 5.8
Impulsive Maneuvers [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-197-EN-NF-1 | landed on another printing: PHED 197 on Impulsive Maneuvers|PLST|ODY-1 -> PLST|ODY-197|nonfoil|English| | 4.7
Goblin Archaeologist [Secret Lair: Heads I Win, Tails You Lose] | Near Mint Foil | PHED-8-EN-FO-1 | landed on another printing: PHED 8 on Goblin Archaeologist|PLST|DST-63 -> PLST|DST-63|foil|English| | 2.9
Chandra's Ignition [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-137-EN-NF-1 | landed on another printing: PHED 137 on Chandra's Ignition|PLST|ORI-13 -> PLST|ORI-137|nonfoil|English| | 7.3
Sunken Hollow (Extended Art) (Surge Foil) [Fallout] | Near Mint Foil | PIP-824-EXTENDED-SURGE-E | landed on another printing: PIP 824 -> PIP|1042|foil|English|surgefoil+universesbeyond+extendedart | 5.4
Harold and Bob, First Numens (Extended Art) (Surge Foil) [Fallout] | Near Mint Foil | PIP-606-EXTENDED-SURGE-E | landed on another printing: PIP 606 -> PIP|926|foil|English|surgefoil+universesbeyond+extendedart | 1.5
Tireless Tracker (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint | MKMSPG-26-EN-NF-1 | aliasing detected ~ Tireless Tracker|INR|318|nonfoil|English|boosterfu -> SPG|26|nonfoil|English|boosterfun+borderless | 3.7
Ghostly Prison (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint Foil | MKMSPG-19-EN-FO-1 | aliasing detected ~ Ghostly Prison|SLD|7042|foil|English|sldbonus+univ -> SPG|19|foil|English|boosterfun+borderless | 57.4
Show and Tell (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint | MKMSPG-21-EN-NF-1 | aliasing detected ~ Show and Tell|MAR|60|nonfoil|English|sourcemateria -> SPG|21|nonfoil|English|boosterfun+borderless | 8.9
Cryptic Command (Qualifier) [Pro Tour Promos] | Near Mint Foil | PPRO-1-QUAL-EN-FO-1 | landed on another printing: PPRO 1 on Cryptic Command|PPRO|2020-1|foil -> PPRO|2020-1|foil|English|tourney | 8.9
Sol Ring [MagicFest 2019] | Lightly Played | PF19-1-EN-NF-2 | landed on another printing: PF19 1 on Sol Ring|PF19|7|nonfoil -> PF19|7|nonfoil|English| | 4.2
Sol Ring [MagicFest 2019] | Lightly Played Foil | PF19-1-EN-FO-2 | landed on another printing: PF19 1 on Sol Ring|PF19|7|foil -> PF19|7|foil|English| | 5.7
Pyroblast [Wizards Play Network 2023] | Near Mint | PRM-2-PYROBLAST-EN-NF-1 | landed on another printing: PRM 2 on Pyroblast|PW23|8|nonfoil -> PW23|8|nonfoil|English|wizardsplaynetwork+borderless | 16.4
Voidmage Husher [IDW Comics 2013] | Moderately Played | PI13-P10-EN-NF-3 | landed on another printing: PI13 P10 on Voidmage Husher|PIDW|10|nonfoi -> PIDW|10|nonfoil|English|mediainsert | 1.7
Syphon Mind [Wizards Play Network 2010] | Moderately Played Foil | PWP10-40-EN-FO-3 | aliasing detected ~ Syphon Mind|C14|165|nonfoil|English||common||94327 -> DCI|40|foil|English| | 2.1
Plague Myr [Wizards Play Network 2011] | Moderately Played Foil | PWP11-65-EN-FO-3 | aliasing detected ~ Plague Myr|DCI|65|foil|English||rare||57642|e068a3 -> DCI|65|foil|English| | 14.5
Scent of Cinder [Media Promos] | Lightly Played | PMEI-96A-EN-NF-2 | landed on another printing: PMEI 96a on Scent of Cinder|PMEI|1999-1|no -> PMEI|1999-1|nonfoil|English|mediainsert | 6.7
Standstill [IDW Comics 2012] | Lightly Played | PIDW-P7-EN-NF-2 | landed on another printing: PIDW P7 on Standstill|PIDW|7|nonfoil -> PIDW|7|nonfoil|English|mediainsert | 7.7
Liliana Vess (Duels of the Planeswalkers Promos) [Duels of the Planeswalkers Promos 2010] | Moderately Played Foil | PDP10-PS3-2010-EN-FO-3 | landed on another printing: PDP10 PS3 on Liliana Vess|PDP10|1|foil -> PDP10|1|foil|English|duels | 11.1
Breath of Malfegor [IDW Comics 2012] | Lightly Played | PIDW-P8-EN-NF-2 | landed on another printing: PIDW P8 on Breath of Malfegor|PIDW|8|nonfo -> PIDW|8|nonfoil|English|mediainsert | 5.9
Fireball [Media Promos] | Moderately Played | PMEI-4-FIREBALL-EN-NF-3 | landed on another printing: PMEI 4 on Fireball|PMEI|1995-1|nonfoil -> PMEI|1995-1|nonfoil|English|mediainsert | 0.9
Path to Exile [Wizards Play Network 2009] | Heavily Played Foil | PWP09-24-EN-FO-4 | aliasing detected ~ Path to Exile|2X2|23|foil|English||uncommon||27646 -> DCI|24|foil|English| | 15.8
Warmonger [Media Promos] | Near Mint Foil | PMEI-225-EN-FO-1 | landed on another printing: PMEI 225 on Warmonger|PMEI|1999-2|foil -> PMEI|1999-2|foil|English|mediainsert | 4.5
Yavimaya, Cradle of Growth [The List] | Near Mint | PLIST-409-EN-NF-1 | landed on another printing: PLIST 409 on Yavimaya, Cradle of Growth|PL -> PLST|M3C-409|nonfoil|English| | 13.3
Tana, the Bloodsower [MagicFest 2026] | Near Mint Foil | PF26-2-TTB-EN-FO-1 | landed on another printing: PF26 2 on Tana, the Bloodsower|PF26|15|foi -> PF26|15|foil|English| | 4.1
```

fusiongaming

```
Stoneforge Mystic (Borderless) [Outlaws of Thunder Junction Special Guests] | Lightly Played Foil | Z0MTGMagic0SPG-F6Stonefo | aliasing detected ~ Stoneforge Mystic|2XM|337|foil|English|boosterfun+ -> SPG|29|foil|English|boosterfun+borderless | 152.6
Arcane Signet (Retro) [30th Anniversary Promos] | Near Mint Foil | Z0MTGPromo1mtg-F5Arcane  | aliasing detected ~ Arcane Signet|P30M|1F|foil|English||rare||482666|e -> P30M|1P|foil|English|retroframe | 12.4
(Thick Stock Display Commander) Galadriel, Elven-Queen [The Lord of the Rings: Tales of Middle-Earth Commander | Near Mint Foil | Z0MTGCommTLord-F5(Thick  | unknown edition -> LTC|83|etched|English|thick+universesbeyond | 0.5
Prismatic Ending (Borderless) [Modern Horizons 3 Special Guests] | Near Mint | Z0MTGMagic0SPG-0Prismati | aliasing detected ~ Prismatic Ending|SLD|1868|nonfoil|English|ffx+univ -> SPG|40|nonfoil|English|boosterfun+borderless | 3.6
Geological Appraiser [The Lost Caverns of Ixalan Promo Pack] | Near Mint | Z0MTGPromoPack-0Geologic | landed on another printing:   on Geological Appraiser|LCI|407|nonfoil -> LCI|407|nonfoil|English|promopack | 0.6
Encore Electromancer - Snapcaster Mage (Rainbow Foil) [Secret Lair Drop Series] | Near Mint Foil | Z0MTGSLD-F5Encore Electr | several printings fit: Snapcaster Mage|SLD|808★|foil -> SLD|808★|foil|English|sldbonus+universesbeyond+borderless | 5499.99
Toski, Bearer of Secrets (Borderless) [Bloomburrow Special Guests] | Lightly Played | Z0MTGMagic0SPG-1Toski, B | aliasing detected ~ Toski, Bearer of Secrets|SLD|1930|nonfoil|English| -> SPG|60|nonfoil|English|boosterfun+borderless | 24.8
Muerra, Trash Tactician [Bloomburrow Promo Pack] | Near Mint | Z0MTGPromoPack-0Muerra,  | landed on another printing:   on Muerra, Trash Tactician|PBLB|227p|non -> PBLB|227p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
Pawpatch Recruit [Bloomburrow Promo Pack] | Moderately Played | Z0MTGPromoPack-2Pawpatch | landed on another printing:   on Pawpatch Recruit|PBLB|187p|nonfoil -> PBLB|187p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.7
Innkeeper's Talent [Bloomburrow Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Innkeep | landed on another printing:   on Innkeeper's Talent|PBLB|180p|foil -> PBLB|180p|foil|English|planeswalkerstamped+promopack+stamped | 20
Thundertrap Trainer [Bloomburrow Promo Pack] | Near Mint | Z0MTGPromoPack-0Thundert | landed on another printing:   on Thundertrap Trainer|PBLB|78p|nonfoil -> PBLB|78p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.8
Kitnap [Bloomburrow Promo Pack] | Near Mint | Z0MTGPromoPack-0Kitnap [ | landed on another printing:   on Kitnap|PBLB|53p|nonfoil -> PBLB|53p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.9
Whiskervale Forerunner [Bloomburrow Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Whisker | landed on another printing:   on Whiskervale Forerunner|PBLB|40p|foil -> PBLB|40p|foil|English|planeswalkerstamped+promopack+stamped | 1.1
Dawn's Truce [Bloomburrow Promo Pack] | Lightly Played | Z0MTGPromoPack-1Dawn's T | landed on another printing:   on Dawn's Truce|PBLB|9p|nonfoil -> PBLB|9p|nonfoil|English|planeswalkerstamped+promopack+stamped | 14.5
Beza, the Bounding Spring [Bloomburrow Promo Pack] | Near Mint | Z0MTGPromoPack-0Beza, th | landed on another printing:   on Beza, the Bounding Spring|PBLB|2p|non -> PBLB|2p|nonfoil|English|planeswalkerstamped+promopack+stamped | 17
Fell [Bloomburrow Promo Pack] | Near Mint | Z0MTGPromoPack-0Fell [Bl | landed on another printing:   on Fell|BLB|383|nonfoil -> BLB|383|nonfoil|English|promopack | 1.5
Hop to It [Bloomburrow Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Hop to  | landed on another printing:   on Hop to It|BLB|381|foil -> BLB|381|foil|English|promopack | 1.1
Soul Warden (Borderless) [Duskmourn: House of Horror Special Guests] | Lightly Played Foil | Z0MTGMagic0SPG-F6Soul Wa | aliasing detected ~ Soul Warden|SLD|1708★|foil|English|borderless|rare -> SPG|65|foil|English|boosterfun+borderless | 21.8
(Thick Stock Display Commander) Ixhel, Scion of Atraxa (Foil Etched) [Phyrexia: All Will Be One Commander] | Near Mint Foil | Z0MTGCommPh-F5(Thick Sto | unknown edition -> ONC|29|etched|English|thick | 1.1
Thornspire Verge [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Thornsp | landed on another printing:   on Thornspire Verge|PDSK|270p|foil -> PDSK|270p|foil|English|planeswalkerstamped+promopack+stamped | 9.9
Rip, Spawn Hunter [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Rip, Spa | landed on another printing:   on Rip, Spawn Hunter|PDSK|228p|nonfoil -> PDSK|228p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.5
Rip, Spawn Hunter [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Rip, Sp | landed on another printing:   on Rip, Spawn Hunter|PDSK|228p|foil -> PDSK|228p|foil|English|planeswalkerstamped+promopack+stamped | 0.5
Peer Past the Veil [Duskmourn: House of Horror Promo Pack] | Lightly Played | Z0MTGPromoPack-1Peer Pas | landed on another printing:   on Peer Past the Veil|PDSK|226p|nonfoil -> PDSK|226p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.47
Overlord of the Hauntwoods [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Overlord | landed on another printing:   on Overlord of the Hauntwoods|PDSK|194p| -> PDSK|194p|nonfoil|English|planeswalkerstamped+promopack+stamped | 28
Overlord of the Balemurk [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Overlord | landed on another printing:   on Overlord of the Balemurk|PDSK|113p|no -> PDSK|113p|nonfoil|English|planeswalkerstamped+promopack+stamped | 34
Overlord of the Balemurk [Duskmourn: House of Horror Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Overlor | landed on another printing:   on Overlord of the Balemurk|PDSK|113p|fo -> PDSK|113p|foil|English|planeswalkerstamped+promopack+stamped | 30.1
Nashi, Searcher in the Dark [Duskmourn: House of Horror Promo Pack] | Lightly Played | Z0MTGPromoPack-1Nashi, S | landed on another printing:   on Nashi, Searcher in the Dark|PDSK|223p -> PDSK|223p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
Marina Vendrell [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Marina V | landed on another printing:   on Marina Vendrell|PDSK|221p|nonfoil -> PDSK|221p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.5
Kaito, Bane of Nightmares [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Kaito, B | landed on another printing:   on Kaito, Bane of Nightmares|PDSK|220p|n -> PDSK|220p|nonfoil|English|planeswalkerstamped+promopack+stamped | 15.5
Gloomlake Verge [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Gloomlak | landed on another printing:   on Gloomlake Verge|PDSK|260p|nonfoil -> PDSK|260p|nonfoil|English|planeswalkerstamped+promopack+stamped | 23
Abhorrent Oculus [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Abhorre | landed on another printing:   on Abhorrent Oculus|PDSK|42p|foil -> PDSK|42p|foil|English|planeswalkerstamped+promopack+stamped | 22.8
Serum Visions [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-129-EN-NF-1 | landed on another printing: PHED 129 on Serum Visions|PLST|C21-129|non -> PLST|C21-129|nonfoil|English| | 1.7
Niv-Mizzet, Parun [Secret Lair: Heads I Win, Tails You Lose] | Moderately Played Foil | PHED-192-EN-FO-3 | landed on another printing: PHED 192 on Niv-Mizzet, Parun|PLST|GRN-192 -> PLST|GRN-192|foil|English| | 11.5
Island (Battlebound) [Secret Lair: Heads I Win, Tails You Lose] | Near Mint Foil | PHED-251-BATTLEBOUND-EN- | aliasing detected ~ Island|PLST|AKH-258|nonfoil|English||common||49630 -> PLST|BBD-251|foil|English| | 0.4
Zimone, All-Questioning [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Zimone,  | landed on another printing:   on Zimone, All-Questioning|PDSK|241p|non -> PDSK|241p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.5
Winter, Misanthropic Guide [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Winter, | landed on another printing:   on Winter, Misanthropic Guide|PDSK|240p| -> PDSK|240p|foil|English|planeswalkerstamped+promopack+stamped | 0.5
Victor, Valgavoth's Seneschal [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Victor,  | landed on another printing:   on Victor, Valgavoth's Seneschal|PDSK|23 -> PDSK|238p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
The Swarmweaver (0236) [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0The Swar | landed on another printing:   on The Swarmweaver|PDSK|236p|nonfoil -> PDSK|236p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.7
The Swarmweaver (0236) [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5The Swa | landed on another printing:   on The Swarmweaver|PDSK|236p|foil -> PDSK|236p|foil|English|planeswalkerstamped+promopack+stamped | 1.1
Spire Garden [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Near Mint Foil | Z0MTGPromoDated-F5Spire  | landed on another printing:   on Spire Garden|CLB|361|foil -> PCLB|361s|foil|English|datestamped+prerelease | 30.9
Sea of Clouds [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Lightly Played Foil | Z0MTGPromoDated-F6Sea of | landed on another printing:   on Sea of Clouds|CLB|360|foil -> PCLB|360s|foil|English|datestamped+prerelease | 36.8
Owlbear Cub [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Moderately Played Foil | Z0MTGPromoDated-F7Owlbea | landed on another printing:   on Owlbear Cub|CLB|246|foil -> PCLB|246s|foil|English|datestamped+prerelease | 22.5
Karlach, Fury of Avernus [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Lightly Played Foil | Z0MTGPromoDated-F6Karlac | landed on another printing:   on Karlach, Fury of Avernus|CLB|186|foil -> PCLB|186s|foil|English|datestamped+prerelease | 55.6
Cultist of the Absolute [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Near Mint Foil | Z0MTGPromoDated-F5Cultis | landed on another printing:   on Cultist of the Absolute|CLB|123|foil -> PCLB|123s|foil|English|datestamped+prerelease | 15.5
Baldur's Gate [Commander Legends: Battle for Baldur's Gate Prerelease Promos] | Moderately Played Foil | Z0MTGPromoDated-F7Baldur | landed on another printing:   on Baldur's Gate|CLB|345|foil -> PCLB|345s|foil|English|datestamped+prerelease | 9
(Thick Stock Display Commander) Kotori, Pilot Prodigy [Kamigawa: Neon Dynasty Commander] | Near Mint Foil | Z0MTGCommKam-F5(Thick St | unknown edition -> NEC|78|etched|English|boosterfun+thick | 0.5
(Thick Stock Display Commander) Chishiro, the Shattered Blade [Kamigawa: Neon Dynasty Commander] | Near Mint Foil | Z0MTGCommKam-F5(Thick St | unknown edition -> NEC|77|etched|English|boosterfun+thick | 0.8
(Thick Stock Display Commander) Strefan, Maurer Progenitor [Innistrad: Crimson Vow Commander] | Moderately Played Foil | Z0MTGCommIC-F7(Thick Sto | unknown edition -> OVOC|2|etched|English|thick | 0.6
(Thick Stock Display Commander) Vrondiss, Rage of Ancients [Dungeons & Dragons: Adventures in the Forgotten Re | Lightly Played Foil | Z0MTGCommAd-F6(Thick Sto | unknown edition -> OAFC|4|etched|English|thick | 0.6
(Thick Stock Display Commander) Zaffai, Thunder Conductor [Commander 2021] | Near Mint Foil | Z0MTGCom21-F5(Thick Stoc | unknown edition -> OC21|4|etched|English|thick | 0.5
(Thick Stock Display Commander) Willowdusk, Essence Seer [Commander 2021] | Near Mint Foil | Z0MTGCom21-F5(Thick Stoc | unknown edition -> OC21|6|etched|English|thick | 0.6
Temple of the Dragon Queen (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Temple of th | aliasing detected ~ Temple of the Dragon Queen|AFR|260|nonfoil|English -> AFR|357|nonfoil|English|boosterfun+showcase | 0.7
Dragon's Fire [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Dragon's Fir | aliasing detected ~ Dragon's Fire|AFR|139|nonfoil|English||common||243 -> AFR|139|nonfoil|English| | 0.6
Plummet [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Plummet [Dun | aliasing detected ~ Plummet|A25|183|nonfoil|English||common||161883|8c -> AFR|199|nonfoil|English| | 0.25
Plummet [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Plummet [Du | aliasing detected ~ Plummet|A25|183|foil|English||common||161883|8c8ab -> AFR|199|foil|English| | 0.5
Boots of Speed [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Boots of Spe | aliasing detected ~ Boots of Speed|AFR|133|nonfoil|English||common||24 -> AFR|133|nonfoil|English| | 0.5
Thieves' Tools [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Thieves' Too | aliasing detected ~ Thieves' Tools|AFR|122|nonfoil|English||common||24 -> AFR|122|nonfoil|English| | 0.5
Grim Bounty [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Grim Bounty  | aliasing detected ~ Grim Bounty|AFR|106|nonfoil|English||common||24358 -> AFR|106|nonfoil|English| | 0.4
Grim Bounty [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Grim Bounty | aliasing detected ~ Grim Bounty|AFR|106|foil|English||common||243589|b -> AFR|106|foil|English| | 0.5
Temple of the Dragon Queen [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Temple of th | aliasing detected ~ Temple of the Dragon Queen|AFR|260|nonfoil|English -> AFR|260|nonfoil|English| | 0.6
Plate Armor [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Plate Armor  | aliasing detected ~ Plate Armor|AFR|32|nonfoil|English||uncommon||2434 -> AFR|32|nonfoil|English| | 0.6
Plate Armor [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Plate Armor | aliasing detected ~ Plate Armor|AFR|32|foil|English||uncommon||243408| -> AFR|32|foil|English| | 0.7
Rust Monster [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Rust Monster | aliasing detected ~ Rust Monster|AFR|161|nonfoil|English||uncommon||24 -> AFR|161|nonfoil|English| | 0.25
Rust Monster [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Rust Monste | aliasing detected ~ Rust Monster|AFR|161|foil|English||uncommon||24340 -> AFR|161|foil|English| | 0.7
Reaper's Talisman [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Reaper's Ta | aliasing detected ~ Reaper's Talisman|AFR|117|foil|English||uncommon|| -> AFR|117|foil|English| | 0.6
Vampire Spawn [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Vampire Spaw | aliasing detected ~ Vampire Spawn|AFR|123|nonfoil|English||common||243 -> AFR|123|nonfoil|English| | 0.4
Vampire Spawn [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Vampire Spa | aliasing detected ~ Vampire Spawn|AFR|123|foil|English||common||243387 -> AFR|123|foil|English| | 0.9
Sudden Insight [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Sudden Insig | aliasing detected ~ Sudden Insight|AFR|77|nonfoil|English||uncommon||2 -> AFR|77|nonfoil|English| | 0.25
Sudden Insight [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Sudden Insi | aliasing detected ~ Sudden Insight|AFR|77|foil|English||uncommon||2433 -> AFR|77|foil|English| | 0.25
The Book of Exalted Deeds [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0The Book of  | aliasing detected ~ The Book of Exalted Deeds|AFR|4|nonfoil|English||m -> AFR|4|nonfoil|English| | 16.8
The Book of Exalted Deeds [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6The Book of | aliasing detected ~ The Book of Exalted Deeds|AFR|4|foil|English||myth -> AFR|4|foil|English| | 16.6
Magic Missile [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Magic Missil | aliasing detected ~ Magic Missile|AFR|154|nonfoil|English||uncommon||2 -> AFR|154|nonfoil|English| | 0.5
Dire Wolf Prowler [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Dire Wolf Pr | aliasing detected ~ Dire Wolf Prowler|AFR|179|nonfoil|English||common| -> AFR|179|nonfoil|English| | 0.4
Dire Wolf Prowler [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Dire Wolf P | aliasing detected ~ Dire Wolf Prowler|AFR|179|foil|English||common||24 -> AFR|179|foil|English| | 0.5
Minimus Containment [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Minimus Cont | aliasing detected ~ Minimus Containment|AFR|24|nonfoil|English||common -> AFR|24|nonfoil|English| | 0.5
Minimus Containment [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Minimus Con | aliasing detected ~ Minimus Containment|AFR|24|foil|English||common||2 -> AFR|24|foil|English| | 0.6
Old Gnawbone [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Old Gnawbone | aliasing detected ~ Old Gnawbone|AFR|197|nonfoil|English||mythic||2432 -> AFR|197|nonfoil|English| | 80
Old Gnawbone [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Old Gnawbon | aliasing detected ~ Old Gnawbone|AFR|197|foil|English||mythic||243293| -> AFR|197|foil|English| | 95
Minsc, Beloved Ranger [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Minsc, Belo | aliasing detected ~ Minsc, Beloved Ranger|AFR|227|foil|English||mythic -> AFR|227|foil|English| | 1
Ingenious Smith [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Ingenious Sm | aliasing detected ~ Ingenious Smith|AFR|21|nonfoil|English||uncommon|| -> AFR|21|nonfoil|English| | 0.4
Delina, Wild Mage [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Delina, Wild | aliasing detected ~ Delina, Wild Mage|AFR|138|nonfoil|English||rare||2 -> AFR|138|nonfoil|English| | 8.3
Delina, Wild Mage [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Delina, Wil | aliasing detected ~ Delina, Wild Mage|AFR|138|foil|English||rare||2432 -> AFR|138|foil|English| | 10.3
Swarming Goblins [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Swarming Gob | aliasing detected ~ Swarming Goblins|AFR|162|nonfoil|English||common|| -> AFR|162|nonfoil|English| | 0.6
Swarming Goblins [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Swarming Go | aliasing detected ~ Swarming Goblins|AFR|162|foil|English||common||243 -> AFR|162|foil|English| | 0.5
Contact Other Plane [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Contact Othe | aliasing detected ~ Contact Other Plane|AFR|52|nonfoil|English||common -> AFR|52|nonfoil|English| | 0.25
Improvised Weaponry [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Improvised W | aliasing detected ~ Improvised Weaponry|AFR|150|nonfoil|English||commo -> AFR|150|nonfoil|English| | 0.4
Improvised Weaponry [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Improvised  | aliasing detected ~ Improvised Weaponry|AFR|150|foil|English||common|| -> AFR|150|foil|English| | 0.4
Battle Cry Goblin [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Battle Cry  | aliasing detected ~ Battle Cry Goblin|AFR|132|foil|English||uncommon|| -> AFR|132|foil|English| | 4.6
Wish [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played | Z0MTGAdvFR-1Wish [Dungeo | aliasing detected ~ Wish|AFR|166|nonfoil|English||rare||243170|3ed021d -> AFR|166|nonfoil|English| | 0.7
Wish [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Wish [Dunge | aliasing detected ~ Wish|AFR|166|foil|English||rare||243170|3ed021d2-e -> AFR|166|foil|English| | 1.1
Hunter's Mark [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Hunter's Mar | aliasing detected ~ Hunter's Mark|AFR|188|nonfoil|English||uncommon||2 -> AFR|188|nonfoil|English| | 0.4
Hunter's Mark [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Hunter's Ma | aliasing detected ~ Hunter's Mark|AFR|188|foil|English||uncommon||2431 -> AFR|188|foil|English| | 0.25
Skullport Merchant [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Skullport Me | aliasing detected ~ Skullport Merchant|AFR|120|nonfoil|English||uncomm -> AFR|120|nonfoil|English| | 0.3
Skullport Merchant [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Skullport M | aliasing detected ~ Skullport Merchant|AFR|120|foil|English||uncommon| -> AFR|120|foil|English| | 0.6
You Find Some Prisoners [Dungeons & Dragons: Adventures in the Forgotten Realms] | Moderately Played Foil | Z0MTGAdvFR-F7You Find So | aliasing detected ~ You Find Some Prisoners|AFR|169|foil|English||unco -> AFR|169|foil|English| | 1.1
Den of the Bugbear [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Den of the B | aliasing detected ~ Den of the Bugbear|AFR|254|nonfoil|English||rare|| -> AFR|254|nonfoil|English| | 2.9
Den of the Bugbear (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Den of the B | aliasing detected ~ Den of the Bugbear|AFR|254|nonfoil|English||rare|| -> AFR|351|nonfoil|English|boosterfun+showcase | 4.6
Cave of the Frost Dragon [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Cave of the | aliasing detected ~ Cave of the Frost Dragon|AFR|253|foil|English||rar -> AFR|253|foil|English| | 0.8
Cave of the Frost Dragon (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Cave of the  | aliasing detected ~ Cave of the Frost Dragon|AFR|253|nonfoil|English|| -> AFR|350|nonfoil|English|boosterfun+showcase | 2
Cave of the Frost Dragon (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Cave of the | aliasing detected ~ Cave of the Frost Dragon|AFR|253|foil|English||rar -> AFR|350|foil|English|boosterfun+showcase | 3
Mimic [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Mimic [Dunge | aliasing detected ~ Mimic|AFR|249|nonfoil|English||common||243192|9da9 -> AFR|249|nonfoil|English| | 0.4
Mimic [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Mimic [Dung | aliasing detected ~ Mimic|AFR|249|foil|English||common||243192|9da96aa -> AFR|249|foil|English| | 0.5
Plundering Barbarian [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Plundering B | aliasing detected ~ Plundering Barbarian|AFR|158|nonfoil|English||comm -> AFR|158|nonfoil|English| | 0.6
Charmed Sleep [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Charmed Slee | aliasing detected ~ Charmed Sleep|AFR|50|nonfoil|English||common||2430 -> AFR|50|nonfoil|English| | 0.3
You Hear Something on Watch [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0You Hear Som | aliasing detected ~ You Hear Something on Watch|AFR|42|nonfoil|English -> AFR|42|nonfoil|English| | 0.4
You Hear Something on Watch [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5You Hear So | aliasing detected ~ You Hear Something on Watch|AFR|42|foil|English||c -> AFR|42|foil|English| | 0.25
Fifty Feet of Rope [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Fifty Feet o | aliasing detected ~ Fifty Feet of Rope|AFR|244|nonfoil|English||uncomm -> AFR|244|nonfoil|English| | 0.5
Fifty Feet of Rope [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Fifty Feet  | aliasing detected ~ Fifty Feet of Rope|AFR|244|foil|English||uncommon| -> AFR|244|foil|English| | 0.5
Orb of Dragonkind [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Orb of Drago | aliasing detected ~ Orb of Dragonkind|AFR|157|nonfoil|English||rare||2 -> AFR|157|nonfoil|English| | 1.9
Minion of the Mighty [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Minion of t | aliasing detected ~ Minion of the Mighty|AFR|156|foil|English||rare||2 -> AFR|156|foil|English| | 2
Evolving Wilds (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Evolving Wi | aliasing detected ~ Evolving Wilds|AFR|256|foil|English||common||24299 -> AFR|353|foil|English|boosterfun+showcase | 1.6
Evolving Wilds (Dungeon Module) [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Evolving Wil | aliasing detected ~ Evolving Wilds|40K|277|nonfoil|English|universesbe -> AFR|353|nonfoil|English|boosterfun+showcase | 0.6
Evolving Wilds [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Evolving Wil | aliasing detected ~ Evolving Wilds|40K|277|nonfoil|English|universesbe -> AFR|256|nonfoil|English| | 0.4
Evolving Wilds [Dungeons & Dragons: Adventures in the Forgotten Realms] | Lightly Played Foil | Z0MTGAdvFR-F6Evolving Wi | aliasing detected ~ Evolving Wilds|AFR|256|foil|English||common||24299 -> AFR|256|foil|English| | 0.5
Cloister Gargoyle [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Cloister Gar | aliasing detected ~ Cloister Gargoyle|AFR|7|nonfoil|English||uncommon| -> AFR|7|nonfoil|English| | 0.4
Cloister Gargoyle [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Cloister Ga | aliasing detected ~ Cloister Gargoyle|AFR|7|foil|English||uncommon||24 -> AFR|7|foil|English| | 0.5
Power Word Kill [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Power Word K | aliasing detected ~ Power Word Kill|AFR|114|nonfoil|English||uncommon| -> AFR|114|nonfoil|English| | 0.5
Portable Hole [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint | Z0MTGAdvFR-0Portable Hol | aliasing detected ~ Portable Hole|AFR|33|nonfoil|English||uncommon||23 -> AFR|33|nonfoil|English| | 0.6
Portable Hole [Dungeons & Dragons: Adventures in the Forgotten Realms] | Near Mint Foil | Z0MTGAdvFR-F5Portable Ho | aliasing detected ~ Portable Hole|AFR|33|foil|English||uncommon||23919 -> AFR|33|foil|English| | 1
Whirlwind Denial (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Whirlwind | aliasing detected ~ Whirlwind Denial|STA|23|etched|English||uncommon|| -> STA|23|etched|English| | 0.8
Tendrils of Agony (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Tendrils  | aliasing detected ~ Tendrils of Agony|F08|4|foil|English|fnm+tourney|r -> STA|34|etched|English| | 2.7
Tainted Pact (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Tainted P | aliasing detected ~ Tainted Pact|ODY|164|foil|English||rare||9439|c513 -> STA|33|etched|English| | 70
Strategic Planning (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Strategic | aliasing detected ~ Strategic Planning|C13|59|nonfoil|English||uncommo -> STA|20|etched|English| | 0.7
Snakeskin Veil (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Snakeskin | aliasing detected ~ Snakeskin Veil|KHM|194|foil|English||common||23018 -> STA|57|etched|English| | 2.2
Sign in Blood (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Sign in B | aliasing detected ~ Sign in Blood|ARC|25|nonfoil|English||common||3722 -> STA|32|etched|English| | 8.8
Revitalize (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Revitaliz | aliasing detected ~ Revitalize|KHM|23|foil|English||common||230742|3a9 -> STA|9|etched|English| | 0.7
Primal Command (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Primal Co | aliasing detected ~ Primal Command|ARC|66|nonfoil|English||rare||37205 -> STA|55|etched|English| | 6
Memory Lapse (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Lightly Played Foil | Z0MTGStrixMa-F6Memory La | aliasing detected ~ Memory Lapse|5ED|103|nonfoil|English||common||2271 -> STA|16|etched|English| | 3.5
Lightning Helix (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Lightning | aliasing detected ~ Lightning Helix|DDH|23|nonfoil|English||uncommon|| -> STA|62|etched|English| | 3.7
Increasing Vengeance (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Increasin | aliasing detected ~ Increasing Vengeance|C19|147|nonfoil|English||rare -> STA|40|etched|English| | 9.8
Grapeshot (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Grapeshot | aliasing detected ~ Grapeshot|DDS|16|nonfoil|English||common||129476|8 -> STA|39|etched|English| | 11.7
Gods Willing (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Lightly Played Foil | Z0MTGStrixMa-F6Gods Will | aliasing detected ~ Gods Willing|A25|16|foil|English||common||161877|9 -> STA|7|etched|English| | 4.2
Ephemerate (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Ephemerat | aliasing detected ~ Ephemerate|H1R|1|etched|English|boosterfun+retrofr -> STA|5|etched|English| | 27.7
Electrolyze (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Electroly | aliasing detected ~ Electrolyze|CMD|197|nonfoil|English||uncommon||473 -> STA|60|etched|English| | 1.4
Divine Gambit (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Divine Ga | aliasing detected ~ Divine Gambit|KHM|8|foil|English||uncommon||230198 -> STA|4|etched|English| | 0.6
Defiant Strike (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Defiant S | aliasing detected ~ Defiant Strike|KTK|7|foil|English||common||93222|3 -> STA|3|etched|English| | 0.7
Dark Ritual (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Dark Ritu | aliasing detected ~ Dark Ritual|2ED|99|nonfoil|English||common||9027|c -> STA|26|etched|English| | 28.3
Counterspell (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Countersp | aliasing detected ~ Counterspell|2ED|55|nonfoil|English||uncommon||902 -> STA|15|etched|English| | 17
Agonizing Remorse (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Agonizing | aliasing detected ~ Agonizing Remorse|STA|24|etched|English||uncommon| -> STA|24|etched|English| | 0.7
Adventurous Impulse (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Adventuro | aliasing detected ~ Adventurous Impulse|DOM|153|foil|English||common|| -> STA|49|etched|English| | 0.7
Abundant Harvest (Foil Etched) [Strixhaven: School of Mages Mystical Archive] | Damaged Foil | Z0MTGStrixMa-F9Abundant  | aliasing detected ~ Abundant Harvest|MH2|147|foil|English||common||239 -> STA|48|etched|English| | 0.6
Tendrils of Agony [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Tendrils  | aliasing detected ~ Tendrils of Agony|F08|4|foil|English|fnm+tourney|r -> STA|34|foil|English| | 3.6
Eliminate [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Eliminate  | aliasing detected ~ Eliminate|M21|97|nonfoil|English||uncommon||215516 -> STA|30|nonfoil|English| | 0.4
Eliminate [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Eliminate | aliasing detected ~ Eliminate|M21|97|foil|English||uncommon||215516|f8 -> STA|30|foil|English| | 0.6
Tainted Pact [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Tainted Pa | aliasing detected ~ Tainted Pact|ODY|164|nonfoil|English||rare||9439|c -> STA|33|nonfoil|English| | 48.6
Tainted Pact [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Tainted P | aliasing detected ~ Tainted Pact|ODY|164|foil|English||rare||9439|c513 -> STA|33|foil|English| | 85.8
Grapeshot [Strixhaven: School of Mages Mystical Archive] | Lightly Played Foil | Z0MTGStrixMa-F6Grapeshot | aliasing detected ~ Grapeshot|DDS|16|nonfoil|English||common||129476|8 -> STA|39|foil|English| | 19.1
Divine Gambit [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Divine Gam | aliasing detected ~ Divine Gambit|KHM|8|nonfoil|English||uncommon||230 -> STA|4|nonfoil|English| | 0.25
Divine Gambit [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Divine Ga | aliasing detected ~ Divine Gambit|KHM|8|foil|English||uncommon||230198 -> STA|4|foil|English| | 0.6
Regrowth [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Regrowth [ | aliasing detected ~ Regrowth|2ED|215|nonfoil|English||uncommon||9182|2 -> STA|56|nonfoil|English| | 1.9
Agonizing Remorse [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Agonizing  | aliasing detected ~ Agonizing Remorse|STA|24|nonfoil|English||uncommon -> STA|24|nonfoil|English| | 0.25
Agonizing Remorse [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Agonizing | aliasing detected ~ Agonizing Remorse|STA|24|foil|English||uncommon||2 -> STA|24|foil|English| | 0.6
Natural Order [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Natural O | aliasing detected ~ Natural Order|EMA|177|foil|English||mythic||118476 -> STA|54|foil|English| | 55
Increasing Vengeance [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Increasing | aliasing detected ~ Increasing Vengeance|C19|147|nonfoil|English||rare -> STA|40|nonfoil|English| | 6.7
Lightning Helix [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Lightning  | aliasing detected ~ Lightning Helix|2X2|243|nonfoil|English||uncommon| -> STA|62|nonfoil|English| | 0.9
Compulsive Research [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Compulsive | aliasing detected ~ Compulsive Research|C14|102|nonfoil|English||commo -> STA|14|nonfoil|English| | 0.6
Gift of Estates [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Gift of E | aliasing detected ~ Gift of Estates|9ED|15★|foil|English||uncommon||12 -> STA|6|foil|English| | 3.9
Adventurous Impulse [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Adventurou | aliasing detected ~ Adventurous Impulse|DOM|153|nonfoil|English||commo -> STA|49|nonfoil|English| | 0.5
Adventurous Impulse [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Adventuro | aliasing detected ~ Adventurous Impulse|DOM|153|foil|English||common|| -> STA|49|foil|English| | 0.6
Mana Tithe [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Mana Tithe | aliasing detected ~ Mana Tithe|P08|4|nonfoil|English|playerrewards|rar -> STA|8|nonfoil|English| | 3.4
Mana Tithe [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Mana Tith | aliasing detected ~ Mana Tithe|P08|4|nonfoil|English|playerrewards|rar -> STA|8|foil|English| | 6.3
Approach of the Second Sun [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Approach o | aliasing detected ~ Approach of the Second Sun|AKH|4|nonfoil|English|| -> STA|1|nonfoil|English| | 13.8
Revitalize [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Revitaliz | aliasing detected ~ Revitalize|J25|244|nonfoil|English||common||590471 -> STA|9|foil|English| | 0.7
Electrolyze [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Electroly | aliasing detected ~ Electrolyze|CMD|197|nonfoil|English||uncommon||473 -> STA|60|foil|English| | 0.9
Primal Command [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Primal Com | aliasing detected ~ Primal Command|ARC|66|nonfoil|English||rare||37205 -> STA|55|nonfoil|English| | 2.2
Infuriate [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Infuriate | aliasing detected ~ Infuriate|J25|565|nonfoil|English||common||590353| -> STA|41|foil|English| | 0.6
Crux of Fate [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Crux of Fa | aliasing detected ~ Crux of Fate|C17|107|nonfoil|English||rare||139805 -> STA|25|nonfoil|English| | 5.7
Memory Lapse [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Memory Lap | aliasing detected ~ Memory Lapse|5ED|103|nonfoil|English||common||2271 -> STA|16|nonfoil|English| | 1.8
Memory Lapse [Strixhaven: School of Mages Mystical Archive] | Moderately Played Foil | Z0MTGStrixMa-F7Memory La | aliasing detected ~ Memory Lapse|5ED|103|nonfoil|English||common||2271 -> STA|16|foil|English| | 5.5
Ephemerate [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Ephemerat | aliasing detected ~ Ephemerate|H1R|1|foil|English|boosterfun+retrofram -> STA|5|foil|English| | 28.6
Defiant Strike [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Defiant S | aliasing detected ~ Defiant Strike|J25|187|nonfoil|English||common||59 -> STA|3|foil|English| | 0.6
Whirlwind Denial [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Whirlwind  | aliasing detected ~ Whirlwind Denial|J25|388|nonfoil|English||uncommon -> STA|23|nonfoil|English| | 0.5
Whirlwind Denial [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Whirlwind | aliasing detected ~ Whirlwind Denial|J25|388|nonfoil|English||uncommon -> STA|23|foil|English| | 0.7
Mind's Desire [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Mind's Des | aliasing detected ~ Mind's Desire|C21|123|nonfoil|English||rare||23635 -> STA|17|nonfoil|English| | 2.9
Day Of Judgment [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Day Of Jud | aliasing detected ~ Day of Judgment|E02|2|nonfoil|English||rare||14928 -> STA|2|nonfoil|English| | 6.3
Krosan Grip [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Krosan Gri | aliasing detected ~ Krosan Grip|C13|153|nonfoil|English||uncommon||721 -> STA|53|nonfoil|English| | 3.7
Urza's Rage [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Urza's Rag | aliasing detected ~ Urza's Rage|C15|169|nonfoil|English||rare||108060| -> STA|47|nonfoil|English| | 0.5
Lightning Bolt [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Lightning | aliasing detected ~ Lightning Bolt|2ED|162|nonfoil|English||common||91 -> STA|42|foil|English| | 10.2
Strategic Planning [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Strategic  | aliasing detected ~ Strategic Planning|C13|59|nonfoil|English||uncommo -> STA|20|nonfoil|English| | 0.25
Strategic Planning [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Strategic | aliasing detected ~ Strategic Planning|C13|59|nonfoil|English||uncommo -> STA|20|foil|English| | 0.8
Counterspell [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Counterspe | aliasing detected ~ Counterspell|2ED|55|nonfoil|English||uncommon||902 -> STA|15|nonfoil|English| | 12.3
Counterspell [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Countersp | aliasing detected ~ Counterspell|2ED|55|nonfoil|English||uncommon||902 -> STA|15|foil|English| | 19.8
Shock [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Shock [St | aliasing detected ~ Shock|6ED|206|nonfoil|English||common||2733|68a68d -> STA|44|foil|English| | 0.7
Abundant Harvest [Strixhaven: School of Mages Mystical Archive] | Lightly Played | Z0MTGStrixMa-1Abundant H | aliasing detected ~ Abundant Harvest|CMM|269|nonfoil|English||common|| -> STA|48|nonfoil|English| | 0.6
Blue Sun's Zenith [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Blue Sun's | aliasing detected ~ Blue Sun's Zenith|A25|44|nonfoil|English||rare||16 -> STA|12|nonfoil|English| | 8
Opt [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Opt [Strix | aliasing detected ~ Opt|DOM|60|nonfoil|English||common||162901|25f2e4d -> STA|19|nonfoil|English| | 0.7
Demonic Tutor [Strixhaven: School of Mages Mystical Archive] | Near Mint | Z0MTGStrixMa-0Demonic Tu | aliasing detected ~ Demonic Tutor|2ED|105|nonfoil|English||uncommon||9 -> STA|27|nonfoil|English| | 140.1
Demonic Tutor [Strixhaven: School of Mages Mystical Archive] | Near Mint Foil | Z0MTGStrixMa-F5Demonic T | aliasing detected ~ Demonic Tutor|2ED|105|nonfoil|English||uncommon||9 -> STA|27|foil|English| | 199.99
Fabricate (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Fabrica | aliasing detected ~ Fabricate|SLD|2090★|foil|English|universesbeyond+b -> SPG|20|foil|English|boosterfun+borderless | 42.5
Gamble (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint | Z0MTGMagic0SPG-0Gamble ( | aliasing detected ~ Gamble|DMR|433|nonfoil|English|boosterfun+borderle -> SPG|24|nonfoil|English|boosterfun+borderless | 42.3
Drown in the Loch (Borderless) [Murders at Karlov Manor Special Guests] | Near Mint | Z0MTGMagic0SPG-0Drown in | aliasing detected ~ Drown in the Loch|SLD|1790|nonfoil|English|borderl -> SPG|27|nonfoil|English|boosterfun+borderless | 11.3
Sword of Light and Shadow (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Sword of L | landed on another printing:   on Sword of Light and Shadow|2XM|298|non -> 2XM|366|nonfoil|English|boosterfun+boxtopper+borderless | 46.7
Sword of Light and Shadow (Toppers) [Double Masters] | Lightly Played Foil | Z0MTGDouble1-F6Sword of  | landed on another printing:   on Sword of Light and Shadow|2XM|298|foi -> 2XM|366|foil|English|boosterfun+boxtopper+borderless | 50.5
Thoughtseize (Toppers) [Double Masters] | Lightly Played Foil | Z0MTGDouble1-F6Thoughtse | landed on another printing:   on Thoughtseize|2XM|109|foil -> 2XM|344|foil|English|boosterfun+boxtopper+borderless | 31.1
Avacyn, Angel of Hope (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Avacyn, An | landed on another printing:   on Avacyn, Angel of Hope|2XM|8|nonfoil -> 2XM|335|nonfoil|English|boosterfun+boxtopper+borderless | 120
Batterskull (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Batterskul | landed on another printing:   on Batterskull|2XM|234|nonfoil -> 2XM|356|nonfoil|English|boosterfun+boxtopper+borderless | 18.9
Blood Moon (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Blood Moo | landed on another printing:   on Blood Moon|2XM|118|foil -> 2XM|346|foil|English|boosterfun+boxtopper+borderless | 21.4
Goblin Guide (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Goblin Gui | landed on another printing:   on Goblin Guide|2XM|127|nonfoil -> 2XM|347|nonfoil|English|boosterfun+boxtopper+borderless | 3.4
Goblin Guide (Toppers) [Double Masters] | Lightly Played Foil | Z0MTGDouble1-F6Goblin Gu | landed on another printing:   on Goblin Guide|2XM|127|foil -> 2XM|347|foil|English|boosterfun+boxtopper+borderless | 3.2
Fatal Push (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Fatal Push | landed on another printing:   on Fatal Push|2XM|93|nonfoil -> 2XM|343|nonfoil|English|boosterfun+boxtopper+borderless | 18.8
Chrome Mox (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Chrome Mox | landed on another printing:   on Chrome Mox|2XM|240|nonfoil -> 2XM|358|nonfoil|English|boosterfun+boxtopper+borderless | 300
Chrome Mox (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Chrome Mo | landed on another printing:   on Chrome Mox|2XM|240|foil -> 2XM|358|foil|English|boosterfun+boxtopper+borderless | 360
Phyrexian Metamorph (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Phyrexian  | landed on another printing:   on Phyrexian Metamorph|2XM|61|nonfoil -> 2XM|341|nonfoil|English|boosterfun+boxtopper+borderless | 30
Phyrexian Metamorph (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Phyrexian | landed on another printing:   on Phyrexian Metamorph|2XM|61|foil -> 2XM|341|foil|English|boosterfun+boxtopper+borderless | 32.8
Mox Opal (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Mox Opal ( | landed on another printing:   on Mox Opal|2XM|275|nonfoil -> 2XM|362|nonfoil|English|boosterfun+boxtopper+borderless | 525
Mox Opal (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Mox Opal  | landed on another printing:   on Mox Opal|2XM|275|foil -> 2XM|362|foil|English|boosterfun+boxtopper+borderless | 550
Academy Ruins (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Academy R | landed on another printing:   on Academy Ruins|2XM|309|foil -> 2XM|369|foil|English|boosterfun+boxtopper+borderless | 43.2
Crop Rotation (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Crop Rotat | landed on another printing:   on Crop Rotation|2XM|161|nonfoil -> 2XM|349|nonfoil|English|boosterfun+boxtopper+borderless | 35
Crop Rotation (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Crop Rota | landed on another printing:   on Crop Rotation|2XM|161|foil -> 2XM|349|foil|English|boosterfun+boxtopper+borderless | 40
Wurmcoil Engine (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Wurmcoil  | landed on another printing:   on Wurmcoil Engine|2XM|308|foil -> 2XM|368|foil|English|boosterfun+boxtopper+borderless | 26
Exploration (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Exploratio | landed on another printing:   on Exploration|2XM|167|nonfoil -> 2XM|351|nonfoil|English|boosterfun+boxtopper+borderless | 100
Exploration (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Explorati | landed on another printing:   on Exploration|2XM|167|foil -> 2XM|351|foil|English|boosterfun+boxtopper+borderless | 120
Dark Confidant (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Dark Confi | landed on another printing:   on Dark Confidant|2XM|81|nonfoil -> 2XM|342|nonfoil|English|boosterfun+boxtopper+borderless | 16.7
Noble Hierarch (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Noble Hier | landed on another printing:   on Noble Hierarch|2XM|177|nonfoil -> 2XM|352|nonfoil|English|boosterfun+boxtopper+borderless | 30
Sneak Attack (Toppers) [Double Masters] | Moderately Played Foil | Z0MTGDouble1-F7Sneak Att | landed on another printing:   on Sneak Attack|2XM|145|foil -> 2XM|348|foil|English|boosterfun+boxtopper+borderless | 27.2
Urza's Tower (Toppers) [Double Masters] | Lightly Played Foil | Z0MTGDouble1-F6Urza's To | landed on another printing:   on Urza's Tower|2XM|331|foil -> 2XM|372|foil|English|boosterfun+boxtopper+borderless | 70
Karn Liberated (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Karn Liber | landed on another printing:   on Karn Liberated|2XM|1|nonfoil -> 2XM|333|nonfoil|English|boosterfun+boxtopper+borderless | 18.4
Karn Liberated (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Karn Libe | landed on another printing:   on Karn Liberated|2XM|1|foil -> 2XM|333|foil|English|boosterfun+boxtopper+borderless | 18
Sword of War and Peace (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Sword of W | landed on another printing:   on Sword of War and Peace|2XM|300|nonfoi -> 2XM|367|nonfoil|English|boosterfun+boxtopper+borderless | 44.4
Expedition Map (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Expedition | landed on another printing:   on Expedition Map|2XM|255|nonfoil -> 2XM|359|nonfoil|English|boosterfun+boxtopper+borderless | 24.5
Expedition Map (Toppers) [Double Masters] | Near Mint Foil | Z0MTGDouble1-F5Expeditio | landed on another printing:   on Expedition Map|2XM|255|foil -> 2XM|359|foil|English|boosterfun+boxtopper+borderless | 23.1
Kaalia of the Vast (Toppers) [Double Masters] | Near Mint | Z0MTGDouble1-0Kaalia of  | landed on another printing:   on Kaalia of the Vast|2XM|204|nonfoil -> 2XM|354|nonfoil|English|boosterfun+boxtopper+borderless | 50
Atraxa, Praetors' Voice (Toppers) [Double Masters] | Lightly Played Foil | Z0MTGDouble1-F6Atraxa, P | landed on another printing:   on Atraxa, Praetors' Voice|2XM|190|foil -> 2XM|353|foil|English|boosterfun+boxtopper+borderless | 104.5
Polyraptor (Borderless) [The Lost Caverns of Ixalan Special Guests] | Near Mint | Z0MTGMagic0SPG-0Polyrapt | aliasing detected ~ Polyraptor|SLD|2194|nonfoil|English|borderless|myt -> SPG|12|nonfoil|English|boosterfun+borderless | 27.4
Polyraptor (Borderless) [The Lost Caverns of Ixalan Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Polyrap | aliasing detected ~ Polyraptor|SLD|2194★|foil|English|borderless|mythi -> SPG|12|foil|English|boosterfun+borderless | 33.3
Ghalta, Primal Hunger (Borderless) [The Lost Caverns of Ixalan Special Guests] | Lightly Played Foil | Z0MTGMagic0SPG-F6Ghalta, | aliasing detected ~ Ghalta, Primal Hunger|FDC|8|foil|English|borderles -> SPG|11|foil|English|boosterfun+borderless | 38.6
Plains (1) [Core Set 2020 Promo Pack] | Near Mint | Z0MTGPromoPack-0Plains ( | landed on another printing:   on Plains|PPP1|1|nonfoil -> PPP1|1|nonfoil|English|promopack+stamped | 0.8
Plains (1) [Core Set 2020 Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Plains  | landed on another printing:   on Plains|PPP1|1|foil -> PPP1|1|foil|English|promopack+stamped | 2
Island (2) [Core Set 2020 Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Island  | landed on another printing:   on Island|PPP1|2|foil -> PPP1|2|foil|English|promopack+stamped | 0.9
Forest (5) [Core Set 2020 Promo Pack] | Near Mint | Z0MTGPromoPack-0Forest ( | landed on another printing:   on Forest|PPP1|5|nonfoil -> PPP1|5|nonfoil|English|promopack+stamped | 1.8
Forest (5) [Core Set 2020 Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Forest  | landed on another printing:   on Forest|PPP1|5|foil -> PPP1|5|foil|English|promopack+stamped | 2.1
Mountain (4) [Core Set 2020 Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Mountai | landed on another printing:   on Mountain|PPP1|4|foil -> PPP1|4|foil|English|promopack+stamped | 1.8
Lord of Atlantis (Borderless) [The Lost Caverns of Ixalan Special Guests] | Near Mint | Z0MTGMagic0SPG-0Lord of  | aliasing detected ~ Lord of Atlantis|MAR|56|nonfoil|English|sourcemate -> SPG|1|nonfoil|English|boosterfun+borderless | 26.3
Thunderous Debut [Wilds of Eldraine Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Thunder | landed on another printing:   on Thunderous Debut|PWOE|190p|foil -> PWOE|190p|foil|English|planeswalkerstamped+promopack+stamped | 0.9
Virtue of Strength // Garenbrig Growth [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Virtue o | landed on another printing:   on Virtue of Strength // Garenbrig Growt -> PWOE|197p|nonfoil|English|planeswalkerstamped+promopack+stamped | 8.8
Lord Skitter, Sewer King [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Lord Ski | landed on another printing:   on Lord Skitter, Sewer King|PWOE|97p|non -> PWOE|97p|nonfoil|English|planeswalkerstamped+promopack+stamped | 8
Agatha's Soul Cauldron [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Agatha's | landed on another printing:   on Agatha's Soul Cauldron|PWOE|242p|nonf -> PWOE|242p|nonfoil|English|planeswalkerstamped+promopack+stamped | 68.3
Beseech the Mirror [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Beseech  | landed on another printing:   on Beseech the Mirror|PWOE|82p|nonfoil -> PWOE|82p|nonfoil|English|planeswalkerstamped+promopack+stamped | 33.1
Eriette of the Charmed Apple [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Eriette  | landed on another printing:   on Eriette of the Charmed Apple|PWOE|202 -> PWOE|202p|nonfoil|English|planeswalkerstamped+promopack+stamped | 9
Blossoming Tortoise [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Blossomi | landed on another printing:   on Blossoming Tortoise|PWOE|163p|nonfoil -> PWOE|163p|nonfoil|English|planeswalkerstamped+promopack+stamped | 10.9
Bramble Familiar // Fetch Quest [Wilds of Eldraine Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Bramble | landed on another printing:   on Bramble Familiar // Fetch Quest|PWOE| -> PWOE|164p|foil|English|planeswalkerstamped+promopack+stamped | 2
Restless Spire [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Restless | landed on another printing:   on Restless Spire|PWOE|260p|nonfoil -> PWOE|260p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
Rotisserie Elemental [Wilds of Eldraine Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Rotisse | landed on another printing:   on Rotisserie Elemental|PWOE|148p|foil -> PWOE|148p|foil|English|planeswalkerstamped+promopack+stamped | 0.5
Gruff Triplets [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Gruff Tr | landed on another printing:   on Gruff Triplets|PWOE|172p|nonfoil -> PWOE|172p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.5
Torch the Tower [Wilds of Eldraine Promo Pack] | Near Mint | Z0MTGPromoPack-0Torch th | landed on another printing:   on Torch the Tower|WOE|378|nonfoil -> WOE|378|nonfoil|English|promopack | 2
Torch the Tower [Wilds of Eldraine Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Torch t | landed on another printing:   on Torch the Tower|WOE|378|foil -> WOE|378|foil|English|promopack | 5.4
Sleight of Hand [Wilds of Eldraine Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Sleight | landed on another printing:   on Sleight of Hand|WOE|376|foil -> WOE|376|foil|English|promopack | 1.6
Brazen Borrower // Pretty Theft [Wilds of Eldraine Commander] | Near Mint | Z0MTGCommWi-0Brazen Borr | unknown card name -> WOC|85|nonfoil|English| | 2.2
(Thick Stock Display Commander) Ellivere of the Wild Court [Wilds of Eldraine Commander] | Near Mint Foil | Z0MTGCommWi-F5(Thick Sto | aliasing detected ~ Realm-Cloaked Giant // Cast Off|BLC|149|nonfoil|En -> WOC|57|etched|English|thick | 0.5
Woolly Thoctar [Wizards Play Network 2008] | Lightly Played Foil | Z0MTGPromo1mtg-F6Woolly  | aliasing detected ~ Woolly Thoctar|ALA|209|foil|English||uncommon||278 -> DCI|22|foil|English| | 0.6
Pathrazer of Ulamog [Wizards Play Network 2010] | Heavily Played Foil | Z0MTGPromo1mtg-F8Pathraz | aliasing detected ~ Pathrazer of Ulamog|CMM|4|foil|English||uncommon|| -> DCI|46|foil|English| | 6.7
Marisi's Twinclaws [Wizards Play Network 2009] | Lightly Played Foil | Z0MTGPromo1mtg-F6Marisi' | aliasing detected ~ Marisi's Twinclaws|ARB|140|foil|English||uncommon| -> DCI|26|foil|English| | 0.6
Kor Duelist [Wizards Play Network 2009] | Near Mint Foil | Z0MTGPromo1mtg-F5Kor Due | aliasing detected ~ Kor Duelist|DCI|32|foil|English||rare||38197|e826b -> DCI|32|foil|English| | 1.2
Leatherback Baloth [Wizards Play Network 2010] | Lightly Played Foil | Z0MTGPromo1mtg-F6Leather | aliasing detected ~ Leatherback Baloth|DCI|37|foil|English||rare||3820 -> DCI|37|foil|English| | 1.6
Curse of Wizardry [Wizards Play Network 2010] | Near Mint Foil | Z0MTGPromo1mtg-F5Curse o | aliasing detected ~ Curse of Wizardry|DCI|47|foil|English||rare||38426 -> DCI|47|foil|English| | 0.7
Slave of Bolas [Wizards Play Network 2009] | Near Mint Foil | Z0MTGPromo1mtg-F5Slave o | aliasing detected ~ Slave of Bolas|ARB|136|foil|English||uncommon||318 -> DCI|27|foil|English| | 1.4
Hellspark Elemental [Wizards Play Network 2009] | Moderately Played Foil | Z0MTGPromo1mtg-F7Hellspa | aliasing detected ~ Hellspark Elemental|CON|65|foil|English||uncommon| -> DCI|25|foil|English| | 0.9
Kor Firewalker [Wizards Play Network 2010] | Lightly Played Foil | Z0MTGPromo1mtg-F6Kor Fir | aliasing detected ~ Kor Firewalker|A25|21|foil|English||uncommon||1614 -> DCI|36|foil|English| | 1.6
Vampire Nighthawk [Wizards Play Network 2009] | Moderately Played Foil | Z0MTGPromo1mtg-F7Vampire | aliasing detected ~ Vampire Nighthawk|C13|97|nonfoil|English||uncommon -> DCI|33|foil|English| | 9.4
Plague Stinger [Wizards Play Network 2010] | Lightly Played Foil | Z0MTGPromo1mtg-F6Plague  | aliasing detected ~ Plague Stinger|DCI|59|foil|English||rare||57656|56 -> DCI|59|foil|English| | 8.4
Sprouting Thrinax [Wizards Play Network 2008] | Moderately Played Foil | Z0MTGPromo1mtg-F7Sprouti | aliasing detected ~ Sprouting Thrinax|2X2|278|foil|English||uncommon|| -> DCI|21|foil|English| | 0.7
Mind Control [Wizards Play Network 2009] | Near Mint Foil | Z0MTGPromo1mtg-F5Mind Co | aliasing detected ~ Mind Control|DCI|30|foil|English||rare||38434|2c14 -> DCI|30|foil|English| | 3.4
Rise from the Grave [Wizards Play Network 2009] | Near Mint Foil | Z0MTGPromo1mtg-F5Rise fr | aliasing detected ~ Rise from the Grave|C15|134|nonfoil|English||uncom -> DCI|31|foil|English| | 0.8
Golem's Heart [Wizards Play Network 2010] | Near Mint Foil | Z0MTGPromo1mtg-F5Golem's | aliasing detected ~ Golem's Heart|DCI|60|foil|English||rare||71284|163 -> DCI|60|foil|English| | 1.6
MEIKO, Explosive Entertainer - Chandra, Flamecaller (Rainbow Foil) [Secret Lair Drop Series] | Near Mint Foil | Z0MTGSLD-F5MEIKO, Explos | several printings fit: Chandra, Flamecaller|SLD|807★|foil -> SLD|807★|foil|English|sldbonus+universesbeyond+borderless | 3.2
Bloom Tender (Showcase) [Foundations Special Guests] | Near Mint | Z0MTGMagic0SPG-0Bloom Te | aliasing detected ~ Bloom Tender|ECL|324|nonfoil|English|borderless+sh -> SPG|79|nonfoil|English|boosterfun+showcase | 23
Bloom Tender (Showcase) [Foundations Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Bloom T | aliasing detected ~ Bloom Tender|ECL|324|foil|English|borderless+showc -> SPG|79|foil|English|boosterfun+showcase | 27.5
Brazen Scourge (Reprint) [Kaladesh] | Lightly Played | Z0MTGKaladsh-1Brazen Sco | several printings fit: Brazen Scourge|KLD|107|nonfoil -> KLD|107†|nonfoil|English|starterdeck | 0.24
Marauding Mako [Aetherdrift Promo Pack] | Near Mint | Z0MTGPromoPack-0Maraudin | landed on another printing:   on Marauding Mako|DFT|419|nonfoil -> DFT|419|nonfoil|English|promopack | 2.4
Chrome Mox (Borderless) [Aetherdrift Special Guests] | Lightly Played | Z0MTGMagic0SPG-1Chrome M | aliasing detected ~ Chrome Mox|2XM|358|nonfoil|English|boosterfun+boxt -> SPG|92|nonfoil|English|boosterfun+borderless | 237.5
Scorned Villager // Scrounged Scythe (Retro Frame) [Innistrad Remastered] | Near Mint | Z0MTGInnaR-0Scorned Vill | unknown card name -> INR|468|nonfoil|English|retroframe | 0.6
Scorned Villager // Scrounged Scythe [Innistrad Remastered] | Near Mint Foil | Z0MTGInnaR-F5Scorned Vil | unknown card name -> INR|212|foil|English| | 0.7
Galvanic Blast (Borderless) [Aetherdrift Special Guests] | Near Mint | Z0MTGMagic0SPG-0Galvanic | aliasing detected ~ Galvanic Blast|SLD|1732|nonfoil|English|universesb -> SPG|90|nonfoil|English|boosterfun+borderless | 9
The Aetherspark [Aetherdrift Promo Pack] | Near Mint | Z0MTGPromoPack-0The Aeth | landed on another printing:   on The Aetherspark|PDFT|231p|nonfoil -> PDFT|231p|nonfoil|English|planeswalkerstamped+promopack+stamped | 27
Radiant Lotus [Aetherdrift Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Radiant | landed on another printing:   on Radiant Lotus|PDFT|240p|foil -> PDFT|240p|foil|English|planeswalkerstamped+promopack+stamped | 2.9
Radiant Lotus [Aetherdrift Promo Pack] | Near Mint | Z0MTGPromoPack-0Radiant  | landed on another printing:   on Radiant Lotus|PDFT|240p|nonfoil -> PDFT|240p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.9
Oildeep Gearhulk [Aetherdrift Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Oildeep | landed on another printing:   on Oildeep Gearhulk|PDFT|215p|foil -> PDFT|215p|foil|English|planeswalkerstamped+promopack+stamped | 5
Fearless Swashbuckler [Aetherdrift Promo Pack] | Lightly Played | Z0MTGPromoPack-1Fearless | landed on another printing:   on Fearless Swashbuckler|PDFT|204p|nonfo -> PDFT|204p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.47
Beloved Princess (Rainbow Foil) [Secret Lair Drop Series] | Near Mint Foil | Z0MTGSLD-F5Beloved Princ | several printings fit: Beloved Princess|SLD|804★|foil -> SLD|804★|foil|English|sldbonus+universesbeyond+borderless | 10.5
Shiko, Paragon of the Way [Tarkir: Dragonstorm Promo Pack] | Near Mint | Z0MTGPromoPack-0Shiko, P | landed on another printing:   on Shiko, Paragon of the Way|PTDM|223p|n -> PTDM|223p|nonfoil|English|planeswalkerstamped+promopack+stamped | 7
New Way Forward [Tarkir: Dragonstorm Promo Pack] | Near Mint | Z0MTGPromoPack-0New Way  | landed on another printing:   on New Way Forward|PTDM|211p|nonfoil -> PTDM|211p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.5
Neriv, Heart of the Storm [Tarkir: Dragonstorm Promo Pack] | Near Mint | Z0MTGPromoPack-0Neriv, H | landed on another printing:   on Neriv, Heart of the Storm|PTDM|210p|n -> PTDM|210p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4
Narset, Jeskai Waymaster [Tarkir: Dragonstorm Promo Pack] | Near Mint | Z0MTGPromoPack-0Narset,  | landed on another printing:   on Narset, Jeskai Waymaster|PTDM|209p|no -> PTDM|209p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1
Lasyd Prowler [Tarkir: Dragonstorm Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Lasyd P | landed on another printing:   on Lasyd Prowler|PTDM|149p|foil -> PTDM|149p|foil|English|planeswalkerstamped+promopack+stamped | 1
Call the Spirit Dragons [Tarkir: Dragonstorm Promo Pack] | Moderately Played | Z0MTGPromoPack-2Call the | landed on another printing:   on Call the Spirit Dragons|PTDM|174p|non -> PTDM|174p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.48
Channeled Dragonfire [Tarkir: Dragonstorm Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Channel | landed on another printing:   on Channeled Dragonfire|TDM|423|foil -> TDM|423|foil|English|promopack | 0.3
Ambling Stormshell [Tarkir: Dragonstorm Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Ambling | landed on another printing:   on Ambling Stormshell|PTDM|37p|foil -> PTDM|37p|foil|English|planeswalkerstamped+promopack+stamped | 1
Dragonologist [Tarkir: Dragonstorm Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Dragono | landed on another printing:   on Dragonologist|PTDM|42p|foil -> PTDM|42p|foil|English|planeswalkerstamped+promopack+stamped | 2.8
Elspeth, Storm Slayer [Tarkir: Dragonstorm Promo Pack] | Near Mint | Z0MTGPromoPack-0Elspeth, | landed on another printing:   on Elspeth, Storm Slayer|PTDM|11p|nonfoi -> PTDM|11p|nonfoil|English|planeswalkerstamped+promopack+stamped | 98.9
Encroaching Dragonstorm [Tarkir: Dragonstorm Promo Pack] | Lightly Played | Z0MTGPromoPack-1Encroach | landed on another printing:   on Encroaching Dragonstorm|TDM|424|nonfo -> TDM|424|nonfoil|English|promopack | 0.5
Barrensteppe Siege [Tarkir: Dragonstorm Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Barrens | landed on another printing:   on Barrensteppe Siege|PTDM|171p|foil -> PTDM|171p|foil|English|planeswalkerstamped+promopack+stamped | 1
Strategic Betrayal [Tarkir: Dragonstorm Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Strateg | landed on another printing:   on Strategic Betrayal|TDM|422|foil -> TDM|422|foil|English|promopack | 3.4
Niv-Mizzet, Visionary [Duskmourn: House of Horror Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Niv-Miz | landed on another printing:   on Niv-Mizzet, Visionary|PFDN|123p|foil -> PFDN|123p|foil|English|planeswalkerstamped+promopack+stamped | 12.6
Luka Stadium - Strixhaven Stadium (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint | Z0MTGFinalTh-0Luka Stadi | several printings fit: Strixhaven Stadium|FCA|63†|nonfoil -> FCA|63†|nonfoil|English|ffx+sourcematerial+universesbeyond+borderless | 0.5
Luka Stadium - Strixhaven Stadium (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Foil | Z0MTGFinalTh-F5Luka Stad | several printings fit: Strixhaven Stadium|FCA|63†|foil -> FCA|63†|foil|English|ffx+sourcematerial+universesbeyond+borderless | 0.8
Nexus of Fate (Borderless) [Edge of Eternities Special Guests] | Lightly Played | Z0MTGMagic0SPG-1Nexus of | aliasing detected ~ Nexus of Fate|SLD|1498|nonfoil|English|poster+bord -> SPG|122|nonfoil|English|boosterfun+poster+borderless | 12.8
Deafening Silence (Showcase) [Edge of Eternities Special Guests] | Near Mint | Z0MTGMagic0SPG-0Deafenin | aliasing detected ~ Deafening Silence|ELD|10|nonfoil|English||uncommon -> SPG|120|nonfoil|English|boosterfun+poster+borderless | 10.9
Burgeoning (Showcase) [Edge of Eternities Special Guests] | Near Mint | Z0MTGMagic0SPG-0Burgeoni | aliasing detected ~ Burgeoning|C16|143|nonfoil|English||rare||124419|6 -> SPG|126|nonfoil|English|boosterfun+poster+borderless | 57.8
Green Sun's Zenith (Showcase) [Edge of Eternities Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Green S | aliasing detected ~ Green Sun's Zenith|2X2|150|foil|English||rare||276 -> SPG|127|foil|English|boosterfun+poster+borderless | 93.3
Pull Through the Weft [Edge of Eternities Promo Pack] | Moderately Played Foil | Z0MTGPromoPack-F7Pull Th | landed on another printing:   on Pull Through the Weft|EOE|397|foil -> EOE|397|foil|English|promopack | 0.4
Xu-Ifit, Osteoharmonist [Edge of Eternities Promo Pack] | Lightly Played | Z0MTGPromoPack-1Xu-Ifit, | landed on another printing:   on Xu-Ifit, Osteoharmonist|PEOE|127p|non -> PEOE|127p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.7
Thrumming Hivepool [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Thrummin | landed on another printing:   on Thrumming Hivepool|PEOE|247p|nonfoil -> PEOE|247p|nonfoil|English|planeswalkerstamped+promopack+stamped | 5
Nova Hellkite [Edge of Eternities Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Nova He | landed on another printing:   on Nova Hellkite|PEOE|148p|foil -> PEOE|148p|foil|English|planeswalkerstamped+promopack+stamped | 1.6
Kavaron Harrier [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Kavaron  | landed on another printing:   on Kavaron Harrier|EOE|396|nonfoil -> EOE|396|nonfoil|English|promopack | 0.4
Infinite Guideline Station [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Infinite | landed on another printing:   on Infinite Guideline Station|PEOE|219p| -> PEOE|219p|nonfoil|English|planeswalkerstamped+promopack+stamped | 7.4
Evendo, Waking Haven [Edge of Eternities Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Evendo, | landed on another printing:   on Evendo, Waking Haven|PEOE|253p|foil -> PEOE|253p|foil|English|planeswalkerstamped+promopack+stamped | 32.6
Emissary Escort [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Emissary | landed on another printing:   on Emissary Escort|PEOE|56p|nonfoil -> PEOE|56p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.5
Cosmogoyf [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Cosmogoy | landed on another printing:   on Cosmogoyf|PEOE|215p|nonfoil -> PEOE|215p|nonfoil|English|planeswalkerstamped+promopack+stamped | 6.4
Cosmogoyf [Edge of Eternities Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Cosmogo | landed on another printing:   on Cosmogoyf|PEOE|215p|foil -> PEOE|215p|foil|English|planeswalkerstamped+promopack+stamped | 8
Breeding Pool [Edge of Eternities Promo Pack] | Lightly Played | Z0MTGPromoPack-1Breeding | landed on another printing:   on Breeding Pool|PEOE|251p|nonfoil -> PEOE|251p|nonfoil|English|planeswalkerstamped+promopack+stamped | 14.25
Devastating Onslaught [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Devastat | landed on another printing:   on Devastating Onslaught|PEOE|132p|nonfo -> PEOE|132p|nonfoil|English|planeswalkerstamped+promopack+stamped | 6
Cosmogrand Zenith [Edge of Eternities Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Cosmogr | landed on another printing:   on Cosmogrand Zenith|PEOE|9p|foil -> PEOE|9p|foil|English|planeswalkerstamped+promopack+stamped | 11.2
Beyond the Quiet [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Beyond t | landed on another printing:   on Beyond the Quiet|PEOE|7p|nonfoil -> PEOE|7p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
Ugin's Labyrinth [Edge of Eternities Promo Pack] | Near Mint | Z0MTGPromoPack-0Ugin's L | landed on another printing:   on Ugin's Labyrinth|PMH3|233p|nonfoil -> PMH3|233p|nonfoil|English|planeswalkerstamped+promopack+stamped | 19.5
Opposition Agent (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Oppo | aliasing detected ~ Opposition Agent|MAR|19|foil|English|boosterfun+so -> MAR|19|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 67.4
Clever Impersonator (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Cleve | aliasing detected ~ Clever Impersonator|MAR|8|nonfoil|English|boosterf -> MAR|8|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 7.4
Arachnogenesis (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Arach | aliasing detected ~ Arachnogenesis|CMM|647|nonfoil|English|boosterfun+ -> MAR|31|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 14.7
Wedding Ring (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Weddi | aliasing detected ~ Wedding Ring|LCC|102|nonfoil|English|boxtopper+bor -> MAR|7|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 14.4
Ponder (Borderless) [Marvel Universe: Eternal-Legal] | Lightly Played | Z0MTGMarvUniEtrnl-1Ponde | aliasing detected ~ Ponder|MAR|13|nonfoil|English|boosterfun+sourcemat -> MAR|13|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 9.9
Ponder (Borderless) [Marvel Universe: Eternal-Legal] | Lightly Played Foil | Z0MTGMarvUniEtrnl-F6Pond | aliasing detected ~ Ponder|MAR|13|foil|English|boosterfun+sourcemateri -> MAR|13|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 18.4
Reprieve (Borderless) [Marvel Universe: Eternal-Legal] | Lightly Played Foil | Z0MTGMarvUniEtrnl-F6Repr | aliasing detected ~ Reprieve|HOC|17|foil|English|universesbeyond+borde -> MAR|5|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 8.5
Palladium Myr (Retro Frame) [Standard Showdown Promos] | Near Mint Foil | Z0MTGPromo1mtg-F5Palladi | aliasing detected ~ Palladium Myr|C14|258|nonfoil|English||uncommon||9 -> PW25|6|foil|English|commanderparty+wizardsplaynetwork+retroframe | 1.5
Doubling Season (Borderless) [Teenage Mutant Ninja Turtles Eternal-Legal] | Near Mint | Z0MTGTeenTurtsSMC-0Doubl | aliasing detected ~ Doubling Season|2XM|350|nonfoil|English|boosterfun -> PZA|11|nonfoil|English|sourcematerial+universesbeyond+borderless | 50
Doubling Season (Borderless) [Teenage Mutant Ninja Turtles Eternal-Legal] | Near Mint Foil | Z0MTGTeenTurtsSMC-F5Doub | aliasing detected ~ Doubling Season|2XM|350|foil|English|boosterfun+bo -> PZA|11|foil|English|sourcematerial+universesbeyond+borderless | 55
Reluctant Role Model [Duskmourn: House of Horror Promo Pack] | Near Mint | Z0MTGPromoPack-0Reluctan | landed on another printing:   on Reluctant Role Model|PDSK|26p|nonfoil -> PDSK|26p|nonfoil|English|planeswalkerstamped+promopack+stamped | 6.7
Annul [Edge of Eternities Promo Pack] | Moderately Played | Z0MTGPromoPack-2Annul [E | landed on another printing:   on Annul|EOE|394|nonfoil -> EOE|394|nonfoil|English|promopack | 0.4
Annul [Edge of Eternities Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Annul [ | landed on another printing:   on Annul|EOE|394|foil -> EOE|394|foil|English|promopack | 1.1
Manamorphose (Borderless) [Lorwyn Eclipsed Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Manamor | aliasing detected ~ Manamorphose|SLD|1746★|foil|English|universesbeyon -> SPG|142|foil|English|boosterfun+borderless | 26.9
Dolmen Gate (Borderless) [Lorwyn Eclipsed Special Guests] | Near Mint | Z0MTGMagic0SPG-0Dolmen G | aliasing detected ~ Dolmen Gate|SLD|1806|nonfoil|English|borderless|ra -> SPG|145|nonfoil|English|boosterfun+borderless | 45.4
Bitterblossom (Borderless) [Lorwyn Eclipsed Special Guests] | Near Mint | Z0MTGMagic0SPG-0Bitterbl | aliasing detected ~ Bitterblossom|SPG|133|nonfoil|English|boosterfun+b -> SPG|133|nonfoil|English|boosterfun+borderless | 61.4
Door of Destinies (Borderless) [Lorwyn Eclipsed Special Guests] | Near Mint Foil | Z0MTGMagic0SPG-F5Door of | aliasing detected ~ Door of Destinies|SLD|1631★|foil|English|rainbowfo -> SPG|146|foil|English|boosterfun+borderless | 22.6
Idyllic Tutor (Borderless) [Lorwyn Eclipsed Special Guests] | Near Mint | Z0MTGMagic0SPG-0Idyllic  | aliasing detected ~ Idyllic Tutor|SLD|1636|nonfoil|English|universesbe -> SPG|129|nonfoil|English|boosterfun+borderless | 22.3
Spinerock Tyrant (Showcase) [Lorwyn Eclipsed] | Near Mint Foil | Z0MTGLorwnEcl-F5Spineroc | aliasing detected ~ Spinerock Tyrant|ECL|322|foil|English|borderless+s -> ECL|322|foil|English|borderless+showcase | 4.7
Silvergill Mentor [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Silvergi | landed on another printing:   on Silvergill Mentor|ECL|403|nonfoil -> ECL|403|nonfoil|English|promopack | 4.5
Silvergill Mentor [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Silverg | landed on another printing:   on Silvergill Mentor|ECL|403|foil -> ECL|403|foil|English|promopack | 9.2
Steam Vents [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Steam Ve | landed on another printing:   on Steam Vents|PECL|267p|nonfoil -> PECL|267p|nonfoil|English|planeswalkerstamped+promopack+stamped | 18.7
Steam Vents [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Steam V | landed on another printing:   on Steam Vents|PECL|267p|foil -> PECL|267p|foil|English|planeswalkerstamped+promopack+stamped | 21.9
Spinerock Tyrant [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Spineroc | landed on another printing:   on Spinerock Tyrant|PECL|159p|nonfoil -> PECL|159p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4
Sygg's Command [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Sygg's C | landed on another printing:   on Sygg's Command|PECL|244p|nonfoil -> PECL|244p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.8
Mornsong Aria [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Mornsong | landed on another printing:   on Mornsong Aria|PECL|111p|nonfoil -> PECL|111p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.5
Slumbering Walker [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Slumberi | landed on another printing:   on Slumbering Walker|PECL|35p|nonfoil -> PECL|35p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1
Selfless Safewright [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Selfless | landed on another printing:   on Selfless Safewright|PECL|193p|nonfoil -> PECL|193p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.6
Lluwen, Imperfect Naturalist [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Lluwen, | landed on another printing:   on Lluwen, Imperfect Naturalist|PECL|232 -> PECL|232p|foil|English|planeswalkerstamped+promopack+stamped | 1.6
Figure of Fable [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Figure o | landed on another printing:   on Figure of Fable|PECL|224p|nonfoil -> PECL|224p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.2
Emptiness [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Emptines | landed on another printing:   on Emptiness|PECL|222p|nonfoil -> PECL|222p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.6
Bitterbloom Bearer [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Bitterbl | landed on another printing:   on Bitterbloom Bearer|PECL|88p|nonfoil -> PECL|88p|nonfoil|English|planeswalkerstamped+promopack+stamped | 100.8
Ajani, Outland Chaperone [Lorwyn Eclipsed Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Ajani,  | landed on another printing:   on Ajani, Outland Chaperone|PECL|4p|foil -> PECL|4p|foil|English|planeswalkerstamped+promopack+stamped | 4.5
Iron-Shield Elf [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Iron-Shi | landed on another printing:   on Iron-Shield Elf|ECL|404|nonfoil -> ECL|404|nonfoil|English|promopack | 0.6
Iron-Shield Elf [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Iron-Sh | landed on another printing:   on Iron-Shield Elf|ECL|404|foil -> ECL|404|foil|English|promopack | 1.2
Sear [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Sear [Lo | landed on another printing:   on Sear|ECL|405|nonfoil -> ECL|405|nonfoil|English|promopack | 0.6
Catharsis [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Catharsi | landed on another printing:   on Catharsis|PECL|209p|nonfoil -> PECL|209p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1
Sunderflock [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Sunderf | landed on another printing:   on Sunderflock|PECL|74p|foil -> PECL|74p|foil|English|planeswalkerstamped+promopack+stamped | 16.8
Blood Crypt [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Blood Cr | aliasing detected ~ Blood Crypt|PECL|262p|nonfoil|English|planeswalker -> PECL|262p|nonfoil|English|planeswalkerstamped+promopack+stamped | 25.2
Sword of Wealth and Power [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Sword of | landed on another printing:   on Sword of Wealth and Power|PBIG|26p|no -> PBIG|26p|nonfoil|English|planeswalkerstamped+promopack+stamped | 36.2
Torpor Orb [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Torpor  | landed on another printing:   on Torpor Orb|PBIG|27p|foil -> PBIG|27p|foil|English|planeswalkerstamped+promopack+stamped | 10.3
Arcbound Ravager (Borderless) [Teenage Mutant Ninja Turtles Eternal-Legal] | Near Mint | Z0MTGTeenTurtsSMC-0Arcbo | aliasing detected ~ Arcbound Ravager|PZA|14|nonfoil|English|sourcemate -> PZA|14|nonfoil|English|sourcematerial+universesbeyond+borderless | 4.1
Underworld Breach (Borderless) [Teenage Mutant Ninja Turtles Eternal-Legal] | Near Mint Foil | Z0MTGTeenTurtsSMC-F5Unde | aliasing detected ~ Underworld Breach|PZA|10|foil|English|sourcemateri -> PZA|10|foil|English|sourcematerial+universesbeyond+borderless | 15.6
Mirrormind Crown [Lorwyn Eclipsed Promo Pack] | Near Mint | Z0MTGPromoPack-0Mirrormi | landed on another printing:   on Mirrormind Crown|PECL|258p|nonfoil -> PECL|258p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.2
Mirrormind Crown [Lorwyn Eclipsed Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Mirrorm | landed on another printing:   on Mirrormind Crown|PECL|258p|foil -> PECL|258p|foil|English|planeswalkerstamped+promopack+stamped | 2.1
Great Hall of the Biblioplex [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Great H | landed on another printing:   on Great Hall of the Biblioplex|PSOS|257 -> PSOS|257p|foil|English|planeswalkerstamped+promopack+stamped | 3.4
Resonating Lute [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Resonat | landed on another printing:   on Resonating Lute|PSOS|221p|foil -> PSOS|221p|foil|English|planeswalkerstamped+promopack+stamped | 5.2
Nita, Forum Conciliator [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Nita, F | landed on another printing:   on Nita, Forum Conciliator|PSOS|206p|foi -> PSOS|206p|foil|English|planeswalkerstamped+promopack+stamped | 0.5
Mind into Matter [Secrets of Strixhaven Promo Pack] | Lightly Played | Z0MTGPromoPack-1Mind int | landed on another printing:   on Mind into Matter|PSOS|202p|nonfoil -> PSOS|202p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.8
Colorstorm Stallion [Secrets of Strixhaven Promo Pack] | Lightly Played | Z0MTGPromoPack-1Colorsto | landed on another printing:   on Colorstorm Stallion|PSOS|180p|nonfoil -> PSOS|180p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1
Dina's Guidance [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Dina's  | landed on another printing:   on Dina's Guidance|PSOS|184p|foil -> PSOS|184p|foil|English|planeswalkerstamped+promopack+stamped | 3.6
Tragedy Feaster [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Tragedy | landed on another printing:   on Tragedy Feaster|PSOS|102p|foil -> PSOS|102p|foil|English|planeswalkerstamped+promopack+stamped | 2.2
Scheming Silvertongue [Secrets of Strixhaven Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Schemin | landed on another printing:   on Scheming Silvertongue // Sign in Bloo -> PSOS|99p|foil|English|planeswalkerstamped+promopack+stamped | 3.3
Exhibition Tidecaller [Secrets of Strixhaven Promo Pack] | Near Mint | Z0MTGPromoPack-0Exhibiti | landed on another printing:   on Exhibition Tidecaller|PSOS|48p|nonfoi -> PSOS|48p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.9
Witherbloom, the Balancer [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Witherb | landed on another printing:   on Witherbloom, the Balancer|PSOS|245p|f -> PSOS|245p|foil|English|planeswalkerstamped+promopack+stamped | 8
Silverquill, the Disputant [Secrets of Strixhaven Promo Pack] | Near Mint | Z0MTGPromoPack-0Silverqu | landed on another printing:   on Silverquill, the Disputant|PSOS|226p| -> PSOS|226p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.8
Quandrix, the Proof [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Quandri | landed on another printing:   on Quandrix, the Proof|PSOS|218p|foil -> PSOS|218p|foil|English|planeswalkerstamped+promopack+stamped | 4.7
Decorum Dissertation [Secrets of Strixhaven Promo Pack] | Lightly Played | Z0MTGPromoPack-1Decorum  | landed on another printing:   on Decorum Dissertation|PSOS|78p|nonfoil -> PSOS|78p|nonfoil|English|planeswalkerstamped+promopack+stamped | 13.3
Mathemagics [Secrets of Strixhaven Promo Pack] | Lightly Played | Z0MTGPromoPack-1Mathemag | landed on another printing:   on Mathemagics|PSOS|58p|nonfoil -> PSOS|58p|nonfoil|English|planeswalkerstamped+promopack+stamped | 5.9
Emeritus of Ideation [Secrets of Strixhaven Promo Pack] | Near Mint | Z0MTGPromoPack-0Emeritus | landed on another printing:   on Emeritus of Ideation // Ancestral Rec -> PSOS|45p|nonfoil|English|planeswalkerstamped+promopack+stamped | 18
Emeritus of Ideation [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Emeritu | landed on another printing:   on Emeritus of Ideation // Ancestral Rec -> PSOS|45p|foil|English|planeswalkerstamped+promopack+stamped | 20
Restoration Seminar [Secrets of Strixhaven Promo Pack] | Lightly Played | Z0MTGPromoPack-1Restorat | landed on another printing:   on Restoration Seminar|PSOS|30p|nonfoil -> PSOS|30p|nonfoil|English|planeswalkerstamped+promopack+stamped | 7.8
Withering Curse [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Witheri | landed on another printing:   on Withering Curse|PSOS|105p|foil -> PSOS|105p|foil|English|planeswalkerstamped+promopack+stamped | 11.4
Emeritus of Woe [Secrets of Strixhaven Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Emeritu | landed on another printing:   on Emeritus of Woe // Demonic Tutor|PSOS -> PSOS|80p|foil|English|planeswalkerstamped+promopack+stamped | 37.05
The Dawning Archaic [Secrets of Strixhaven Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5The Daw | landed on another printing:   on The Dawning Archaic|PSOS|1p|foil -> PSOS|1p|foil|English|planeswalkerstamped+promopack+stamped | 7.1
Witherbloom Charm [Secrets of Strixhaven Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6Witherb | landed on another printing:   on Witherbloom Charm|SOS|367|foil -> SOS|367|foil|English|promopack | 1.6
Silverquill Charm [Secrets of Strixhaven Promo Pack] | Near Mint | Z0MTGPromoPack-0Silverqu | landed on another printing:   on Silverquill Charm|SOS|366|nonfoil -> SOS|366|nonfoil|English|promopack | 0.4
Molten Duplication [Outlaws of Thunder Junction: The Big Score Promo Pack] | Lightly Played | Z0MTGPromoPack-1Molten D | landed on another printing:   on Molten Duplication|PBIG|14p|nonfoil -> PBIG|14p|nonfoil|English|planeswalkerstamped+promopack+stamped | 23.3
No Mercy (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0No Me | aliasing detected ~ No Mercy|DMR|427|nonfoil|English|boosterfun+border -> MAR|68|nonfoil|English|sourcematerial+universesbeyond+borderless | 28.7
No Mercy (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5No M | aliasing detected ~ No Mercy|DMR|427|foil|English|boosterfun+borderles -> MAR|68|foil|English|sourcematerial+universesbeyond+borderless | 30.1
Captain America, First Avenger (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Capta | aliasing detected ~ Captain America, First Avenger|MAR|88|nonfoil|Engl -> MAR|88|nonfoil|English|sourcematerial+universesbeyond+borderless | 9.5
Captain America, First Avenger (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Capt | aliasing detected ~ Captain America, First Avenger|MAR|88|foil|English -> MAR|88|foil|English|sourcematerial+universesbeyond+borderless | 19
Storm, Force of Nature (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Storm | aliasing detected ~ Storm, Force of Nature|MAR|94|nonfoil|English|sour -> MAR|94|nonfoil|English|sourcematerial+universesbeyond+borderless | 7.5
Primal Vigor (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Prima | aliasing detected ~ Primal Vigor|MAR|81|nonfoil|English|sourcematerial -> MAR|81|nonfoil|English|sourcematerial+universesbeyond+borderless | 10.8
Steelshaper's Gift (Borderless) [Marvel Universe: Eternal-Legal] | Lightly Played | Z0MTGMarvUniEtrnl-1Steel | aliasing detected ~ Steelshaper's Gift|CMM|629|nonfoil|English|booster -> MAR|50|nonfoil|English|sourcematerial+universesbeyond+borderless | 11.6
Iron Man, Titan of Innovation (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Iron | aliasing detected ~ Iron Man, Titan of Innovation|MAR|91|foil|English| -> MAR|91|foil|English|sourcematerial+universesbeyond+borderless | 19.5
Anthem of Champions (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Anthe | aliasing detected ~ Anthem of Champions|FDN|344|nonfoil|English|booste -> MAR|85|nonfoil|English|sourcematerial+universesbeyond+borderless | 1.5
Wolverine, Best There Is (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Wolve | aliasing detected ~ Wolverine, Best There Is|MAR|97|nonfoil|English|so -> MAR|97|nonfoil|English|sourcematerial+universesbeyond+borderless | 21.1
Wolverine, Best There Is (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Wolv | aliasing detected ~ Wolverine, Best There Is|MAR|97|foil|English|sourc -> MAR|97|foil|English|sourcematerial+universesbeyond+borderless | 43.9
Black Panther, Wakandan King (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Blac | aliasing detected ~ Black Panther, Wakandan King|MAR|87|foil|English|s -> MAR|87|foil|English|sourcematerial+universesbeyond+borderless | 9.1
Show and Tell (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Show | aliasing detected ~ Show and Tell|MAR|60|foil|English|sourcematerial+u -> MAR|60|foil|English|sourcematerial+universesbeyond+borderless | 9.4
Ravenous Tyrannosaurus (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint | Z0MTGMarvUniEtrnl-0Raven | aliasing detected ~ Ravenous Tyrannosaurus|MAR|93|nonfoil|English|sour -> MAR|93|nonfoil|English|sourcematerial+universesbeyond+borderless | 8.7
Ravenous Tyrannosaurus (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | Z0MTGMarvUniEtrnl-F5Rave | aliasing detected ~ Ravenous Tyrannosaurus|MAR|93|foil|English|sourcem -> MAR|93|foil|English|sourcematerial+universesbeyond+borderless | 10.9
Return to the Light Realms [Reality Fracture Promo Pack] | Near Mint | Z0MTGPromoPack-0Return t | landed on another printing:   on Return to the Light Realms|PFRA|20p|n -> PFRA|20p|nonfoil|English|planeswalkerstamped+promopack+stamped | 13.8
The Echoverse Fulcrum [Reality Fracture Promo Pack] | Lightly Played Foil | Z0MTGPromoPack-F6The Ech | landed on another printing:   on The Echoverse Fulcrum|PFRA|169p|foil -> PFRA|169p|foil|English|planeswalkerstamped+promopack+stamped | 7.4
Transmutation Font [Reality Fracture Promo Pack] | Near Mint Foil | Z0MTGPromoPack-F5Transmu | landed on another printing:   on Transmutation Font|PBIG|28p|foil -> PBIG|28p|foil|English|planeswalkerstamped+promopack+stamped | 9
Territory Forge [Reality Fracture Promo Pack] | Near Mint | Z0MTGPromoPack-0Territor | landed on another printing:   on Territory Forge|PBIG|15p|nonfoil -> PBIG|15p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.5
Wistfulness [Lorwyn Eclipsed Promo Pack] | Lightly Played | Z0MTGPromoPack-1Wistfuln | landed on another printing:   on Wistfulness|PECL|252p|nonfoil -> PECL|252p|nonfoil|English|planeswalkerstamped+promopack+stamped | 5.9
Sol Ring (Retro Frame) (Love Your LGS 2026) [Wizards Play Network 2026] | Near Mint Foil | PW26-1-EN-FO-1 | landed on another printing: PW26 1 on Sol Ring|PW26|25|foil -> PW26|25|foil|English|wizardsplaynetwork+retroframe | 29.2
```

gametheory

```
Plots That Span Centuries (Schemes) [Promotional Schemes] | Lightly Played | PARC-54-EN-NF-2 | aliasing detected ~ Plots That Span Centuries|DCI|54|nonfoil|English|| -> DCI|54|nonfoil|English| | 11.1
Fireball [Media Promos] | NM-Mint | PMEI-4-FIREBALL-EN-NF-1 | landed on another printing: PMEI 4 on Fireball|PMEI|1995-1|nonfoil -> PMEI|1995-1|nonfoil|English|mediainsert | 1
Corrupt [IDW Comics 2013] | Lightly Played | PI13-P12-EN-NF-2 | landed on another printing: PI13 P12 on Corrupt|PIDW|12|nonfoil -> PIDW|12|nonfoil|English|mediainsert | 7.2
Lightning Hounds [Media Promos] | Lightly Played Foil | PMEI-201A-EN-FO-2 | landed on another printing: PMEI 201a on Lightning Hounds|PMEI|2000-1| -> PMEI|2000-1|foil|English|mediainsert | 0.6
Woolly Thoctar [Wizards Play Network 2008] | NM-Mint Foil | PWPN-22-EN-FO-1 | aliasing detected ~ Woolly Thoctar|ALA|209|foil|English||uncommon||278 -> DCI|22|foil|English| | 0.4
Mountain (4) [Core Set 2020 Promo Pack] | Lightly Played | PPP1-4-EN-NF-2 | landed on another printing: PPP1 4 -> PPP1|4|nonfoil|English|promopack+stamped | 0.7
Island (2) [Core Set 2020 Promo Pack] | NM-Mint | PPP1-2-EN-NF-1 | landed on another printing: PPP1 2 -> PPP1|2|nonfoil|English|promopack+stamped | 0.6
Plains (1) [Core Set 2020 Promo Pack] | NM-Mint | PPP1-1-EN-NF-1 | landed on another printing: PPP1 1 -> PPP1|1|nonfoil|English|promopack+stamped | 0.5
Island (B10) [Ravnica Allegiance Guild Kit] | NM-Mint Foil | GK2-B10-EN-FO-1 | unknown variant -> PRW2|B10|foil|English| | 2.4
Collective Voyage [Secret Lair Drop Series] | NM-Mint Foil | SLD-1008-VOYAGE-EN-FO-1 | landed on another printing: SLD 1008 on Collective Voyage|SLD|1009|foi -> SLD|1009|foil|English|borderless | 11
Transmutation Font [Wizards Play Network 2024] | NM-Mint Foil | PW24-1-TRANSMUTATION-EN- | landed on another printing: PW24 1 on Transmutation Font|PW24|11|foil -> PW24|11|foil|English|bringafriend+wizardsplaynetwork | 2.1
Galvanic Blast (Borderless) [Aetherdrift Special Guests] | Lightly Played | SDFT-90-EN-NF-2 | aliasing detected ~ Galvanic Blast|SLD|1732|nonfoil|English|universesb -> SPG|90|nonfoil|English|boosterfun+borderless | 4.5
Galvanic Blast (Borderless) [Aetherdrift Special Guests] | NM-Mint Foil | SDFT-90-EN-FO-1 | aliasing detected ~ Galvanic Blast|SLD|1732★|foil|English|universesbey -> SPG|90|foil|English|boosterfun+borderless | 6.1
Dragonspeaker Shaman [Wizards Play Network 2025] | NM-Mint Foil | PW25-1-DS-EN-FO-1 | landed on another printing: PW25 1 on Dragonspeaker Shaman|PW25|3|foil -> PW25|3|foil|English|boosterfun+commanderparty+wizardsplaynetwork | 5.1
Luka Stadium - Strixhaven Stadium (Showcase) (Misprint) [FINAL FANTASY : Through the Ages] | NM-Mint Foil | FCA-63-MISPRINT-EN-FO-1 | several printings fit: Strixhaven Stadium|FCA|63†|foil -> FCA|63†|foil|English|ffx+sourcematerial+universesbeyond+borderless | 0.5
Cemetery Gatekeeper [Aetherdrift Promos] | NM-Mint Foil | PDFT-148-EN-FO-1 | aliasing detected ~ Cemetery Gatekeeper|DBL|415|foil|English||mythic|| -> PVOW|148p|foil|English|planeswalkerstamped+promopack+stamped | 3.1
Monstrous Rage (Retro Frame) [Standard Showdown Promos] | NM-Mint Foil | PSSH-2-RAGE-EN-FO-1 | aliasing detected ~ Monstrous Rage|PW25|9|foil|English|standardshowdow -> PW25|9|foil|English|standardshowdown+wizardsplaynetwork+retroframe | 0.6
Mornsong Aria [Lorwyn Eclipsed Promos] | NM-Mint | PPECL-111-EN-NF-1 | landed on another printing: PPECL 111 -> PECL|111p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.9
Flitterwing Nuisance [Lorwyn Eclipsed Promos] | NM-Mint Foil | PPECL-48-EN-FO-1 | landed on another printing: PPECL 48 -> PECL|48p|foil|English|planeswalkerstamped+promopack+stamped | 0.9
Disruptor of Currents [Lorwyn Eclipsed Promos] | NM-Mint | PPECL-47-EN-NF-1 | landed on another printing: PPECL 47 -> PECL|47p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.7
Mirrorform [Lorwyn Eclipsed Promos] | NM-Mint | PPECL-59-EN-NF-1 | landed on another printing: PPECL 59 -> PECL|59p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.4
Courier of Comestibles (Borderless) [Wizards Play Network 2026] | NM-Mint Foil | PW26-4-EN-FO-1 | landed on another printing: PW26 4 on Courier of Comestibles|PW26|6|fo -> PW26|6|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+borderless | 1.7
Hardened Academic [Secrets of Strixhaven Promos] | NM-Mint Foil | PSOS-194-EN-FO-1 | landed on another printing: PSOS 194 -> PSOS|194p|foil|English|planeswalkerstamped+promopack+stamped | 0.5
Ark of Hunger [Secrets of Strixhaven Promos] | NM-Mint | PSOS-173-EN-NF-1 | landed on another printing: PSOS 173 -> PSOS|173p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.4
Joined Researchers [Secrets of Strixhaven Promos] | NM-Mint | PSOS-23-EN-NF-1 | landed on another printing: PSOS 23 -> PSOS|23p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.4
Zephram Cochrane, Warp Pioneer [Star Trek] | NM-Mint | TRK-90-EN-NF-1 | unknown card name -> TRK|90|nonfoil|English|universesbeyond | 0.2
Zephram Cochrane, Warp Pioneer [Star Trek] | NM-Mint Foil | TRK-90-EN-FO-1 | unknown card name -> TRK|90|foil|English|universesbeyond | 0.4
Khaaaaaaaaaaaaaannn! [Star Trek] | NM-Mint | TRK-154-EN-NF-1 | unknown card name -> TRK|154|nonfoil|English|universesbeyond | 0.2
Khaaaaaaaaaaaaaannn! [Star Trek] | NM-Mint Foil | TRK-154-EN-FO-1 | unknown card name -> TRK|154|foil|English|universesbeyond | 0.4
```

gamezilla

```
Jotun Grunt [The List] | NM Saint John | PLIST-307-EN-NF-1 | landed on another printing: PLIST 307 on Jötun Grunt|PLST|CSP-8|nonfoi -> PLST|CSP-8|nonfoil|English| | 0.75
Runed Stalactite [The List] | NM Saint John | PLIST-345-EN-NF-1 | landed on another printing: PLIST 345 on Runed Stalactite|PLST|LRW-260 -> PLST|LRW-260|nonfoil|English| | 0.4
Frost Titan [The List] | NM Saint John | PLIST-309-EN-NF-1 | landed on another printing: PLIST 309 on Frost Titan|PLST|M11-55|nonfo -> PLST|M11-55|nonfoil|English| | 3.99
Vault Skirge [Wizards Play Network 2011] | LP Saint John Foil | PWP11-71-EN-FO-5 | aliasing detected ~ Vault Skirge|DCI|71|foil|English||rare||57654|19db -> DCI|71|foil|English| | 2.6
Griselbrand [Grand Prix Promos] | NM Saint John Foil | PGPX-1-GRISELBRAND-EN-FO | landed on another printing: PGPX 1 on Griselbrand|PGPX|2015|foil -> PGPX|2015|foil|English|tourney | 101.4
Gaze of Granite [IDW Comics 2013] | NM Saint John | PI13-P14-EN-NF-3 | landed on another printing: PI13 P14 on Gaze of Granite|PIDW|14|nonfoi -> PIDW|14|nonfoil|English|mediainsert | 5.1
Plots That Span Centuries (Schemes) [Promotional Schemes] | LP Saint John | PARC-54-EN-NF-5 | aliasing detected ~ Plots That Span Centuries|DCI|54|nonfoil|English|| -> DCI|54|nonfoil|English| | 31.7
Plague Stinger [Wizards Play Network 2010] | LP Saint John Foil | PWP10-59-EN-FO-5 | aliasing detected ~ Plague Stinger|DCI|59|foil|English||rare||57656|56 -> DCI|59|foil|English| | 4
Vampire Nighthawk [Wizards Play Network 2009] | LP Saint John Foil | PWP09-33-EN-FO-5 | aliasing detected ~ Vampire Nighthawk|C13|97|nonfoil|English||uncommon -> DCI|33|foil|English| | 7.3
Electrolyze [IDW Comics 2012] | NM Saint John | PIDW-P3-EN-NF-3 | landed on another printing: PIDW P3 on Electrolyze|PIDW|3|nonfoil -> PIDW|3|nonfoil|English|mediainsert | 2.6
Maul Splicer [Wizards Play Network 2011] | LP+ Moncton Foil | PWP11-72-EN-FO-1 | aliasing detected ~ Maul Splicer|DCI|72|foil|English||rare||57655|69f6 -> DCI|72|foil|English| | 1.99
Arrest [IDW Comics 2012] | LP Saint John | PIDW-P5-EN-NF-5 | landed on another printing: PIDW P5 on Arrest|PIDW|5|nonfoil -> PIDW|5|nonfoil|English|mediainsert | 1.79
Corrupt [IDW Comics 2013] | LP Saint John | PI13-P12-EN-NF-5 | landed on another printing: PI13 P12 on Corrupt|PIDW|12|nonfoil -> PIDW|12|nonfoil|English|mediainsert | 11.2
Standstill [IDW Comics 2012] | NM Saint John | PIDW-P7-EN-NF-3 | landed on another printing: PIDW P7 on Standstill|PIDW|7|nonfoil -> PIDW|7|nonfoil|English|mediainsert | 12.5
Auramancer [Wizards Play Network 2011] | LP Saint John Foil | PWP11-77-EN-FO-5 | aliasing detected ~ Auramancer|A25|6|foil|English||common||161864|3f05 -> DCI|77|foil|English| | 1.79
Scent of Cinder [Media Promos] | LP Saint John | PMEI-96A-EN-NF-5 | landed on another printing: PMEI 96a on Scent of Cinder|PMEI|1999-1|no -> PMEI|1999-1|nonfoil|English|mediainsert | 8
High Tide [IDW Comics 2013] | NM Saint John | PI13-P13-EN-NF-3 | landed on another printing: PI13 P13 on High Tide|PIDW|13|nonfoil -> PIDW|13|nonfoil|English|mediainsert | 18.9
Consume Spirit [IDW Comics 2012] | NM Saint John | PIDW-P6-EN-NF-3 | landed on another printing: PIDW P6 on Consume Spirit|PIDW|6|nonfoil -> PIDW|6|nonfoil|English|mediainsert | 11.6
Progenitus [Grand Prix Promos] | LP Saint John Foil | PGPX-1-PROGENITUS-EN-FO- | landed on another printing: PGPX 1 on Progenitus|PGPX|2017|foil -> PGPX|2017|foil|English|tourney | 3.7
Island (B10) [Ravnica Allegiance Guild Kit] | NM Saint John Foil | GK2-B10-EN-FO-3 | unknown variant -> PRW2|B10|foil|English| | 3.8
Hangarback Walker - Mechagodzilla, Battle Fortress [Love Your LGS 2020] | NM Saint John Foil | PLG20-1-EN-FO-3 | landed on another printing: PLG20 1 on Hangarback Walker|PLG20|2|foil -> PLG20|2|foil|English|godzillaseries+borderless | 22.8
Ornithopter (Blueprint) [Secret Lair Drop Promos] | NM Saint John Foil | PSLD-604-EN-FO-3 | aliasing detected ~ Ornithopter|SLD|604|foil|English|sldbonus+borderle -> SLD|604|foil|English|sldbonus+borderless | 31.2
Breena, the Demagogue (Display Commander) [Commander 2021] | NM Saint John Foil | C21-1-DISPLAY-EN-FO-3 | landed on another printing: C21 1 -> OC21|1|etched|English|thick | 3.99
Osgir, the Reconstructor (Display Commander) [Commander 2021] | LP+ Fredericton Foil | C21-8-DISPLAY-EN-FO-4 | landed on another printing: C21 8 -> OC21|8|etched|English|thick | 3.99
Willowdusk, Essence Seer (Display Commander) [Commander 2021] | NM Saint John Foil | C21-6-DISPLAY-EN-FO-3 | landed on another printing: C21 6 -> OC21|6|etched|English|thick | 3.99
Zaffai, Thunder Conductor (Display Commander) [Commander 2021] | NM Saint John Foil | C21-4-DISPLAY-EN-FO-3 | landed on another printing: C21 4 -> OC21|4|etched|English|thick | 3.99
Millicent, Restless Revenant (Display Commander) [Innistrad: Crimson Vow Commander] | NM Saint John Foil | VOC-1-DISPLAY-EN-FO-3 | landed on another printing: VOC 1 -> OVOC|1|etched|English|thick | 3.99
Kotori, Pilot Prodigy (Showcase Display Commander) [Kamigawa: Neon Dynasty Commander] | NM Saint John Foil | NEC-78-EN-FO-3 | landed on another printing: NEC 78 -> NEC|78|etched|English|boosterfun+thick | 3.99
Faldorn, Dread Wolf Herald (Display Commander) (Foil Etched) [Commander Legends: Battle for Baldur's Gate] | LP+ Moncton Foil | CLB-932-EN-FO-1 | landed on another printing: CLB 932 -> CLB|932|etched|English|thick | 3.99
Nalia de'Arnise (Display Commander) (Foil Etched) [Commander Legends: Battle for Baldur's Gate] | LP+ Moncton Foil | CLB-934-EN-FO-1 | landed on another printing: CLB 934 -> CLB|934|etched|English|thick | 3.99
Nykthos, Shrine to Nyx [Pro Tour Promos] | NM Saint John Foil | PPRO-3-EN-FO-3 | landed on another printing: PPRO 3 on Nykthos, Shrine to Nyx|PPRO|2022 -> PPRO|2022-3|foil|English|tourney | 410.9
Lava Spike (Premier Play) [Pro Tour Promos] | NM Saint John Foil | PPRO-1-PREMIER-PLAY-EN-F | landed on another printing: PPRO 1 on Lava Spike|PPRO|2022-1|foil -> PPRO|2022-1|foil|English|tourney | 6.4
Atraxa, Praetors' Voice (Serialized) [Multiverse Legends] | LP+ Moncton Foil | MUL-33-SERIALIZED-EN-FO- | landed on another printing: MUL 33 -> MUL|163z|foil|English|doublerainbow+serialized+showcase | 7350
Bright-Palm, Soul Awakener (Display Commander) [March of the Machine Commander] | LP+ Moncton Foil | MOC-134-EN-FO-1 | landed on another printing: MOC 134 -> MOC|134|etched|English|thick | 3.99
Brimaz, Blight of Oreskos (Display Commander) [March of the Machine Commander] | LP+ Moncton Foil | MOC-135-EN-FO-1 | landed on another printing: MOC 135 -> MOC|135|etched|English|thick | 3.99
Gimbal, Gremlin Prodigy (Display Commander) [March of the Machine Commander] | LP+ Fredericton Foil | MOC-136-EN-FO-4 | landed on another printing: MOC 136 -> MOC|136|etched|English|thick | 3.99
Kasla, the Broken Halo (Display Commander) [March of the Machine Commander] | LP+ Fredericton Foil | MOC-137-EN-FO-4 | landed on another printing: MOC 137 -> MOC|137|etched|English|thick | 3.99
Themberchaud [Secret Lair Drop Promos] | NM Saint John | PSLD-728-EN-NF-3 | landed on another printing: PSLD 728 on Themberchaud|SLX|28|nonfoil -> SLD|728|nonfoil|English|sldbonus+universesbeyond | 36.4
Themberchaud [Secret Lair Drop Promos] | LP+ Fredericton Foil | PSLD-728-EN-FO-4 | landed on another printing: PSLD 728 on Themberchaud|SLX|28|nonfoil -> SLD|728|foil|English|sldbonus+universesbeyond | 35.7
Anikthea, Hand of Erebos (Display Commander) (Foil Etched) [Commander Masters] | LP+ Moncton Foil | CMM-780-EN-FO-1 | landed on another printing: CMM 780 -> CMM|780|etched|English|thick | 3.99
Commodore Guff (Display Commander) (Foil Etched) [Commander Masters] | LP+ Moncton Foil | CMM-781-EN-FO-1 | landed on another printing: CMM 781 -> CMM|781|etched|English|thick | 3.99
Sliver Gravemother (Display Commander) (Foil Etched) [Commander Masters] | LP+ Moncton Foil | CMM-782-EN-FO-1 | landed on another printing: CMM 782 -> CMM|782|etched|English|thick | 4.9
Zhulodok, Void Gorger (Display Commander) (Foil Etched) [Commander Masters] | LP Saint John Foil | CMM-779-EN-FO-5 | landed on another printing: CMM 779 -> CMM|779|etched|English|thick | 25.3
Frodo, Adventurous Hobbit (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | LP+ Moncton Foil | LTC-82-EN-FO-1 | landed on another printing: LTC 82 -> LTC|82|etched|English|thick+universesbeyond | 3.99
Galadriel, Elven-Queen (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | NM Saint John Foil | LTC-83-EN-FO-3 | landed on another printing: LTC 83 -> LTC|83|etched|English|thick+universesbeyond | 3.99
Eowyn, Shieldmaiden (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | NM Saint John Foil | LTC-81-EN-FO-3 | landed on another printing: LTC 81 -> LTC|81|etched|English|thick+universesbeyond | 3.99
Sauron, Lord of the Rings (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | LP+ Moncton Foil | LTC-84-EN-FO-1 | landed on another printing: LTC 84 -> LTC|84|etched|English|thick+universesbeyond | 3.99
Lobelia Sackville-Baggins (399) [The Lord of the Rings: Tales of Middle-Earth Prerelease Promos] | NM Saint John Foil | PLTR-399-EN-FO-3 | landed on another printing: PLTR 399 -> PLTR|399s|foil|English|datestamped+prerelease+universesbeyond+borderless | 4.5
Ellivere of the Wild Court (Display Commander) [Wilds of Eldraine Commander] | LP+ Fredericton Foil | WOC-57-EN-FO-4 | landed on another printing: WOC 57 -> WOC|57|etched|English|thick | 3.99
Llanowar Elves (Retro) [Media Promos] | NM Saint John Foil | MEDIA-1-LE-EN-FO-3 | aliasing detected ~ Llanowar Elves|DCI|9|foil|English||rare||38201|341 -> PDMU|1★|foil|English|resale+retroframe | 5
Beluna Grandsquall // Seek Thrills(Promo Pack) [Wilds of Eldraine Promos] | NM Saint John | PWOE-220//220-PROMO-EN-N | landed on another printing: PWOE 220 -> PWOE|220p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.99
Ice Out [Wizards Play Network 2023] | NM Saint John | PRM-1-ICEOUT-EN-NF-3 | landed on another printing: PRM 1 on Ice Out|PW23|7|nonfoil -> PW23|7|nonfoil|English|wizardsplaynetwork | 1.99
Pyroblast [Wizards Play Network 2023] | NM Saint John | PRM-2-PYROBLAST-EN-NF-3 | landed on another printing: PRM 2 on Pyroblast|PW23|8|nonfoil -> PW23|8|nonfoil|English|wizardsplaynetwork+borderless | 24.6
Clavileno, First of the Blessed (Display Commander) [The Lost Caverns of Ixalan Commander] | NM Saint John Foil | LCC-122-EN-FO-3 | landed on another printing: LCC 122 -> LCC|122|etched|English|thick | 3.99
Hakbal of the Surging Soul (Display Commander) [The Lost Caverns of Ixalan Commander] | NM Saint John Foil | LCC-123-EN-FO-3 | landed on another printing: LCC 123 -> LCC|123|etched|English|thick | 3.99
Pantlaza, Sun-Favored (Display Commander) [The Lost Caverns of Ixalan Commander] | NM Saint John Foil | LCC-124-EN-FO-3 | landed on another printing: LCC 124 -> LCC|124|etched|English|thick | 3.99
Admiral Brass, Unsinkable (Display Commander) [The Lost Caverns of Ixalan Commander] | NM Saint John Foil | LCC-121-EN-FO-3 | landed on another printing: LCC 121 -> LCC|121|etched|English|thick | 3.99
Drown in the Loch (Open House) [Wizards Play Network 2023] | NM Saint John Foil | WPN-1-EN-FO-3 | landed on another printing: WPN 1 on Drown in the Loch|PW23|4|foil -> PW23|4|foil|English|openhouse+wizardsplaynetwork+retroframe | 1.99
Drown in the Loch (Borderless) [Murders at Karlov Manor Special Guests] | NM Saint John | MKMSPG-27-EN-NF-3 | aliasing detected ~ Drown in the Loch|SLD|1790|nonfoil|English|borderl -> SPG|27|nonfoil|English|boosterfun+borderless | 10.3
Morska, Undersea Sleuth (Display Commander) [Murders at Karlov Manor Commander] | LP+ Fredericton Foil | MKC-51-EN-FO-4 | landed on another printing: MKC 51 -> MKC|51|etched|English|thick | 3.99
Kaust, Eyes of the Glade (Display Commander) [Murders at Karlov Manor Commander] | NM Saint John Foil | MKC-49-EN-FO-3 | landed on another printing: MKC 49 -> MKC|49|etched|English|thick | 3.99
Mirko, Obsessive Theorist (Display Commander) [Murders at Karlov Manor Commander] | NM Saint John Foil | MKC-50-EN-FO-3 | landed on another printing: MKC 50 -> MKC|50|etched|English|thick | 3.99
Dr. Madison Li (Display Commander) [Fallout] | LP+ Moncton Foil | PIP-1066-EN-FO-1 | landed on another printing: PIP 1066 -> PIP|1066|etched|English|thick+universesbeyond | 3.99
Sunken Hollow (Extended Art) (Surge Foil) [Fallout] | NM Saint John Foil | PIP-824-EXTENDED-SURGE-E | landed on another printing: PIP 824 -> PIP|1042|foil|English|surgefoil+universesbeyond+extendedart | 8
Costly Plunder (Retro) [Wizards Play Network 2024] | NM Saint John | PW24-1-PLUNDER-EN-NF-3 | landed on another printing: PW24 1 on Costly Plunder|PW24|14|nonfoil -> PW24|14|nonfoil|English|commanderparty+wizardsplaynetwork+retroframe | 1.99
Ugin's Insight [Modern Horizons 3 Commander] | NM Saint John | M3C-87-EN-NF-3 | landed on another printing: M3C 87 on Ugin's Insight|M3C|196|nonfoil -> M3C|196|nonfoil|English| | 1.99
Disa the Restless (Display Commander) [Modern Horizons 3 Commander] | LP+ Moncton Foil | M3C-144-EN-FO-1 | landed on another printing: M3C 144 -> M3C|144|etched|English|thick | 3.99
Satya, Aetherflux Genius (Display Commander) [Modern Horizons 3 Commander] | LP+ Moncton Foil | M3C-146-EN-FO-1 | landed on another printing: M3C 146 -> M3C|146|etched|English|thick | 3.99
Omo, Queen of Vesuva (Display Commander) [Modern Horizons 3 Commander] | LP+ Fredericton Foil | M3C-145-EN-FO-4 | landed on another printing: M3C 145 -> M3C|145|etched|English|thick | 3.99
Toski, Bearer of Secrets (Borderless) [Bloomburrow Special Guests] | LP+ Fredericton | SBLB-60-EN-NF-4 | aliasing detected ~ Toski, Bearer of Secrets|SLD|1930|nonfoil|English| -> SPG|60|nonfoil|English|boosterfun+borderless | 22.8
Relentless Rats (Borderless) [Bloomburrow Special Guests] | LP+ Moncton Foil | SBLB-57-EN-FO-1 | aliasing detected ~ Relentless Rats|SLD|752|foil|English|sldbonus+bord -> SPG|57|foil|English|boosterfun+borderless | 19.5
Sword of Fire and Ice (Borderless) [Bloomburrow Special Guests] | NM Saint John Foil | SBLB-62-EN-FO-3 | aliasing detected ~ Sword of Fire and Ice|2XM|365|foil|English|booster -> SPG|62|foil|English|boosterfun+borderless | 98.1
Heirloom Blade (Retro Frame) [Wizards Play Network 2024] | LP+ Fredericton | PW24-1-HB-EN-NF-4 | landed on another printing: PW24 1 on Heirloom Blade|PW24|16|nonfoil -> PW24|16|nonfoil|English|commanderparty+wizardsplaynetwork+retroframe | 1.99
Unholy Heat (Borderless) [Duskmourn: House of Horror Special Guests] | LP+ Moncton Foil | DSKSPG-71-EN-FO-1 | aliasing detected ~ Unholy Heat|SLC|70|foil|English|universesbeyond+bo -> SPG|71|foil|English|boosterfun+borderless | 13.3
Phantasmal Image (Borderless) [Duskmourn: House of Horror Special Guests] | LP+ Moncton | DSKSPG-67-EN-NF-1 | aliasing detected ~ Phantasmal Image|SLD|2306|nonfoil|English|universe -> SPG|67|nonfoil|English|boosterfun+borderless | 13.3
Phantasmal Image (Borderless) [Duskmourn: House of Horror Special Guests] | LP+ Moncton Foil | DSKSPG-67-EN-FO-1 | aliasing detected ~ Phantasmal Image|SLD|2306★|foil|English|universesb -> SPG|67|foil|English|boosterfun+borderless | 53.8
Cursed Recording (0131) [Duskmourn: House of Horror Prerelease Promos] | LP+ Fredericton Foil | PDSK-131-EN-FO-4 | landed on another printing: PDSK 131 -> PDSK|131s|foil|English|datestamped+prerelease | 1.99
The Swarmweaver (0236) [Duskmourn: House of Horror Prerelease Promos] | LP+ Fredericton Foil | PDSK-236-EN-FO-4 | landed on another printing: PDSK 236 -> PDSK|236s|foil|English|datestamped+prerelease | 1.99
Leyline of the Void (0106) [Duskmourn: House of Horror Prerelease Promos] | NM Saint John Foil | PDSK-106-EN-FO-3 | landed on another printing: PDSK 106 -> PDSK|106s|foil|English|datestamped+prerelease | 1.99
Patchwork Banner [Media Promos] | NM Saint John Foil | PMEI-1-PATCHWORK-BANNER- | landed on another printing: PMEI 1 on Patchwork Banner|PMEI|2024-7|foi -> PMEI|2024-7|foil|English|mediainsert+resale | 5.2
Liliana of the Dark Realms [Media Promos] | LP+ Moncton Foil | PMEI-4-LILIANA-EN-FO-1 | landed on another printing: PMEI 4 on Liliana of the Dark Realms|PMEI| -> PMEI|2024-8|foil|English|mediainsert+resale | 12.5
Chandra's Ignition (Borderless) [Aetherdrift Special Guests] | NM Saint John Foil | SDFT-89-EN-FO-3 | aliasing detected ~ Chandra's Ignition|SLD|1594★|foil|English|rainbowf -> SPG|89|foil|English|boosterfun+borderless | 58.8
The First Sliver (Future Sight) [MagicFest 2019] | NM Saint John Foil | SLD-3-FIRST-SLIVER-EN-FO | unknown edition -> PF25|3|foil|English| | 45.5
Second City [Secret Lair Drop Series] | NM Saint John | SLD-SC-EN-NF-3 | landed on another printing: SLD on Second City|PF25|4|nonfoil -> PF25|4|nonfoil|English|playtest | 0.6
Serra the Benevolent (Retro Frame) [MagicFest 2019] | NM Saint John Foil | SLD-1-SERRA-EN-FO-3 | unknown edition -> PF25|1|foil|English|retroframe | 6.4
Nicol Bolas, Planeswalker [Media Promos] | NM Saint John Foil | PMEI-10-EN-FO-3 | landed on another printing: PMEI 10 on Nicol Bolas, Planeswalker|PMEI| -> PMEI|2025-10|foil|English|mediainsert | 3.99
Ancient Amphitheater (LRW) [The List] | LP+ Fredericton | PLIST-266-EN-NF-4 | landed on another printing: PLIST 266 on Ancient Amphitheater|PLST|LRW -> PLST|LRW-266|nonfoil|English| | 1.99
All-You-Can-Eat Buffet [Mystery Booster Playtest Cards] | LP+ Moncton | MB1-BUFFET-EN-NF-1 | landed on another printing: PLST on All-You-Can-Eat Buffet|PF25|8|nonf -> PF25|8|nonfoil|English|playtest | 1.99
Jenova, Ancient Calamity (Extended Art) [FINAL FANTASY] | NM Saint John | FIN-228-EXT-EN-NF-3 | landed on another printing: FIN 228 -> FIN|493|nonfoil|English|boosterfun+ffvii+universesbeyond+extendedart | 6.1
Sliver Overlord (Showcase) [Edge of Eternities Special Guests] | NM Saint John | EOSG-128-EN-NF-3 | aliasing detected ~ Sliver Overlord|H09|24|foil|English||mythic||37075 -> SPG|128|nonfoil|English|boosterfun+poster+borderless | 48.3
Deafening Silence (Showcase) [Edge of Eternities Special Guests] | NM Saint John | EOSG-120-EN-NF-3 | aliasing detected ~ Deafening Silence|ELD|10|nonfoil|English||uncommon -> SPG|120|nonfoil|English|boosterfun+poster+borderless | 10.2
Burgeoning (Showcase) [Edge of Eternities Special Guests] | LP+ Fredericton Foil | EOSG-126-EN-FO-4 | aliasing detected ~ Burgeoning|C16|143|nonfoil|English||rare||124419|6 -> SPG|126|foil|English|boosterfun+poster+borderless | 58.7
Green Sun's Zenith (Showcase) [Edge of Eternities Special Guests] | NM Saint John | EOSG-127-EN-NF-3 | aliasing detected ~ Green Sun's Zenith|2X2|150|nonfoil|English||rare|| -> SPG|127|nonfoil|English|boosterfun+poster+borderless | 55.6
Voltaic Key (Graphic Novel Insert) [Media Promos] | NM Saint John Foil | PMEI-11-VK-EN-FO-3 | landed on another printing: PMEI 11 on Voltaic Key|PMEI|2024-11|foil -> PMEI|2024-11|foil|English|mediainsert | 26
Arcane Signet (CommandFest 2025) [MagicFest 2023] | LP+ Fredericton | MFP-1-AS-EN-NF-4 | landed on another printing: MFP 1 on Arcane Signet|PF25|10|nonfoil -> PF25|10|nonfoil|English|commanderpromo | 7.8
Scourge of Valkas (Retro Frame) [MagicFest 2024] | NM Saint John Foil | SLD-2-VALKAS-EN-FO-3 | unknown edition -> PF25|14|foil|English|retroframe | 8.99
Lightning Bolt (Future Sight Frame) [MagicFest 2024] | NM Saint John Foil | SLD-1-LIGHTNING-EN-FO-3 | unknown edition -> PF25|13|foil|English| | 14.99
Wedding Ring (Borderless) [Marvel Universe: Eternal-Legal] | NM Saint John | SPE-7-WR-EN-NF-3 | aliasing detected ~ Wedding Ring|LCC|102|nonfoil|English|boxtopper+bor -> MAR|7|nonfoil|English|boosterfun+sourcematerial+universesbeyond+borderless | 12.9
Cloud, Midgar Mercenary [FINAL FANTASY Promos] | NM Saint John Foil | PPRO-1-UMP-EN-FO-3 | landed on another printing: PPRO 1 on Cloud, Midgar Mercenary|PFIN|10s -> PMEI|2025-21|foil|English|ffvii+mediainsert+universesbeyond | 67
Mary Jane Watson [Wizards Play Network 2025] | LP+ Fredericton Foil | PW25-4-EN-FO-4 | landed on another printing: PW25 4 on Mary Jane Watson|PW25|11|foil -> PW25|11|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 5.1
Kaalia of the Vast (Costco Bundle) [Modern Horizons 3 Promos] | LP+ Moncton Foil | PMH3-13-KAALIA-EN-FO-1 | unknown edition -> PMEI|2025-19|foil|English|mediainsert+resale | 5.9
Trinket Mage (Retro Frame) [Standard Showdown Promos] | LP+ Fredericton Foil | PSSH-1-EN-FO-4 | aliasing detected ~ Trinket Mage|5DN|39|foil|English||common||11904|4c -> PW25|8|foil|English|wizardsplaynetwork+retroframe | 1.99
Cheer [Happy Holidays] | NM Saint John Foil | H25-1-EN-FO-3 | landed on another printing: H25 1 on Cheer|HHO|25|foil -> HHO|25|foil|English|event | 65.7
Trystan's Command [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-247-EN-NF-4 | landed on another printing: PPECL 247 -> PECL|247p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Tam, Mindful First-Year [Lorwyn Eclipsed Promos] | NM Saint John | PPECL-245-EN-NF-3 | landed on another printing: PPECL 245 -> PECL|245p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.9
Silvergill Mentor [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-403-EN-NF-4 | landed on another printing: PPECL 403 on Silvergill Mentor|ECL|69|nonf -> ECL|403|nonfoil|English|promopack | 0.9
Meek Attack [Lorwyn Eclipsed Promos] | NM Saint John | PPECL-151-EN-NF-3 | landed on another printing: PPECL 151 -> PECL|151p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.99
Lavaleaper [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-150-EN-NF-4 | landed on another printing: PPECL 150 -> PECL|150p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Kinscaer Sentry [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-22-EN-NF-4 | landed on another printing: PPECL 22 -> PECL|22p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Glen Elendra Guardian [Lorwyn Eclipsed Promos] | NM Saint John | PPECL-51-EN-NF-3 | landed on another printing: PPECL 51 -> PECL|51p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Emptiness [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-222-EN-NF-4 | landed on another printing: PPECL 222 -> PECL|222p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.99
Catharsis [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-209-EN-NF-4 | landed on another printing: PPECL 209 -> PECL|209p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.99
Bristlebane Battler [Lorwyn Eclipsed Promos] | LP+ Moncton | PPECL-168-EN-NF-1 | landed on another printing: PPECL 168 -> PECL|168p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3.99
Adept Watershaper [Lorwyn Eclipsed Promos] | LP+ Moncton | PPECL-3-EN-NF-1 | landed on another printing: PPECL 3 -> PECL|3p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Disruptor of Currents [Lorwyn Eclipsed Promos] | NM Saint John | PPECL-47-EN-NF-3 | landed on another printing: PPECL 47 -> PECL|47p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Spider-Man, Miles Morales [Marvel's Spider-Man Promos] | LP+ Fredericton Foil | PSPM-P8-EN-FO-4 | aliasing detected ~ Spider-Man, Miles Morales|PMEI|2025-23|foil|Englis -> PMEI|2025-23|foil|English|mediainsert+resale+universesbeyond | 12.7
Courier of Comestibles (Borderless) [Wizards Play Network 2026] | LP+ Fredericton | PW26-4-EN-NF-4 | landed on another printing: PW26 4 on Courier of Comestibles|PW26|6|no -> PW26|6|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+borderless | 1.99
Spicy Oatmeal Pizza (Borderless) [Wizards Play Network 2026] | LP+ Fredericton | PW26-3-EN-NF-4 | landed on another printing: PW26 3 on Spicy Oatmeal Pizza|PW26|7|nonfo -> PW26|7|nonfoil|English|universesbeyond+wizardsplaynetwork+borderless | 1.99
Bilbo, Luckwearer (Extended Art) [Media Promos] | LP+ Moncton | PRM-2-EXTENDED-EN-NF-1 | unknown edition -> PW26|15|nonfoil|English|commanderparty+universesbeyond+wizardsplaynetwork+extendedart | 0.9
Gilded Lotus [Wizards Play Network 2026] | NM Saint John Foil | PW26-1-GL-EN-FO-3 | landed on another printing: PW26 1 on Gilded Lotus|PW26|3|foil -> PW26|3|foil|English|wizardsplaynetwork | 4.5
Deathcap Glade [Secrets of Strixhaven Promos] | LP+ Fredericton Foil | PSOS-253-EN-FO-4 | landed on another printing: PSOS 253 -> PSOS|253p|foil|English|planeswalkerstamped+promopack+stamped | 4.9
Planar Engineering [Secrets of Strixhaven Promos] | NM Saint John | PSOS-158-EN-NF-3 | landed on another printing: PSOS 158 -> PSOS|158p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.1
Molten-Core Maestro [Secrets of Strixhaven Promos] | LP+ Fredericton | PSOS-125-EN-NF-4 | landed on another printing: PSOS 125 -> PSOS|125p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Scheming Silvertongue [Secrets of Strixhaven Promos] | LP+ Fredericton | PSOS-99-EN-NF-4 | landed on another printing: PSOS 99 -> PSOS|99p|nonfoil|English|planeswalkerstamped+promopack+stamped | 2.2
Withering Curse [Secrets of Strixhaven Promos] | NM Saint John | PSOS-105-EN-NF-3 | landed on another printing: PSOS 105 -> PSOS|105p|nonfoil|English|planeswalkerstamped+promopack+stamped | 3
The Misty Mountains Cold [The Hobbit Promos] | LP+ Fredericton Foil | HOBP-321-EN-FO-4 | landed on another printing: HOBP 321 on The Misty Mountains Cold|HOB|1 -> HOB|321|foil|English|bundle+universesbeyond | 1.99
Avengers Tower [Marvel Super Heroes Promos] | NM Saint John Foil | PMEI-2-EN-FO-3 | aliasing detected ~ Avengers Tower|MSH|260|foil|English|universesbeyon -> PMEI|2026-19|foil|English|mediainsert+resale+universesbeyond | 1.99
Loyal Tutor [Reality Fracture Promos] | NM Saint John | PFRA-14-EN-NF-3 | landed on another printing: PFRA 14 -> PFRA|14p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4.3
Lyra, Archangel of Dawn [Reality Fracture Promos] | NM Saint John | PFRA-201-EN-NF-3 | landed on another printing: PFRA 201 -> PFRA|201p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4.9
Shipwreck Marsh [Reality Fracture Promos] | NM Saint John | PFRA-189-EN-NF-3 | landed on another printing: PFRA 189 -> PFRA|189p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4.1
Carnivorous Cultivator (Extended Art) [Reality Fracture] | LP+ Fredericton | FRA-100-EA-EN-NF-4 | landed on another printing: FRA 100 -> FRA|430|nonfoil|English|extendedart | 1.99
Tana, the Bloodsower [MagicFest 2026] | NM Saint John Foil | PF26-2-TTB-EN-FO-3 | landed on another printing: PF26 2 on Tana, the Bloodsower|PF26|15|foi -> PF26|15|foil|English| | 7.8
Tymna the Weaver [MagicFest 2026] | NM Saint John Foil | PF26-3-TTW-EN-FO-3 | landed on another printing: PF26 3 on Tymna the Weaver|PF26|16|foil -> PF26|16|foil|English| | 67.7
Dance of the Dead [MagicFest 2026] | NM Saint John Foil | PF26-1-DOTD-EN-FO-3 | landed on another printing: PF26 1 on Dance of the Dead|PF26|14|foil -> PF26|14|foil|English| | 25.6
Lluwen, Imperfect Naturalist [Lorwyn Eclipsed Promos] | LP+ Fredericton | PPECL-232-EN-NF-4 | landed on another printing: PPECL 232 -> PECL|232p|nonfoil|English|planeswalkerstamped+promopack+stamped | 1.99
Zephram Cochrane, Warp Pioneer [Star Trek] | NM Saint John | TRK-90-EN-NF-3 | unknown card name -> TRK|90|nonfoil|English|universesbeyond | 0.9
Zephram Cochrane, Warp Pioneer [Star Trek] | LP+ Fredericton Foil | TRK-90-EN-FO-4 | unknown card name -> TRK|90|foil|English|universesbeyond | 0.9
Khaaaaaaaaaaaaaannn! [Star Trek] | NM Saint John | TRK-154-EN-NF-3 | unknown card name -> TRK|154|nonfoil|English|universesbeyond | 0.9
```

hairyt

```
Kamahl, Pit Fighter [15th Anniversary] | Near Mint Foil | P15A-214-EN-FO-1 | landed on another printing: P15A 214 on Kamahl, Pit Fighter|P15A|2|foi -> P15A|2|foil|English| | 1.9
Fire // Ice [Friday Night Magic 2006] | Lightly Played Foil | 12-F06-EN-FO-2 | landed on another printing: 12 F6 on Fire // Ice|F06|12a|foil -> F06|12a|foil|English|fnm+tourney | 10.4
Sylvan Ranger [Wizards Play Network 2011] | Lightly Played Foil | PWP11-70-EN-FO-2 | aliasing detected ~ Sylvan Ranger|C14|216|nonfoil|English||common||943 -> DCI|70|foil|English| | 2.3
Thran Quarry [Junior Super Series] | Moderately Played Foil | PSUS-329-EN-FO-3 | landed on another printing: PSUS 329 on Thran Quarry|PSUS|1|foil -> PSUS|1|foil|English|tourney | 39.6
Gaze of Granite [IDW Comics 2013] | Near Mint | PI13-P14-EN-NF-1 | landed on another printing: PI13 P14 on Gaze of Granite|PIDW|14|nonfoi -> PIDW|14|nonfoil|English|mediainsert | 4.1
Mind Control [Wizards Play Network 2009] | Lightly Played Foil | PWP09-30-EN-FO-2 | aliasing detected ~ Mind Control|DCI|30|foil|English||rare||38434|2c14 -> DCI|30|foil|English| | 2.4
Sprouting Thrinax [Wizards Play Network 2008] | Lightly Played Foil | PWPN-21-EN-FO-2 | aliasing detected ~ Sprouting Thrinax|2X2|278|foil|English||uncommon|| -> DCI|21|foil|English| | 0.6
Plots That Span Centuries (Schemes) [Promotional Schemes] | Heavily Played | PARC-54-EN-NF-4 | aliasing detected ~ Plots That Span Centuries|DCI|54|nonfoil|English|| -> DCI|54|nonfoil|English| | 11.8
Emrakul, the Aeons Torn (Regional PTQ) [Pro Tour Promos] | Near Mint Foil | PPRO-1-EMRAKUL-REGIONAL- | landed on another printing: PPRO 1 on Emrakul, the Aeons Torn|PPRO|201 -> PPRO|2017|foil|English|tourney | 172.7
Plague Stinger [Wizards Play Network 2010] | Near Mint Foil | PWP10-59-EN-FO-1 | aliasing detected ~ Plague Stinger|DCI|59|foil|English||rare||57656|56 -> DCI|59|foil|English| | 7.2
Skinrender [Wizards Play Network 2010] | Near Mint Foil | PWP10-63-EN-FO-1 | aliasing detected ~ Skinrender|2X2|91|foil|English||uncommon||276860|c -> DCI|63|foil|English| | 8.1
Breath of Malfegor [IDW Comics 2012] | Lightly Played | PIDW-P8-EN-NF-2 | landed on another printing: PIDW P8 on Breath of Malfegor|PIDW|8|nonfo -> PIDW|8|nonfoil|English|mediainsert | 7.6
Feast of Blood [IDW Comics 2012] | Moderately Played | PIDW-P4-EN-NF-3 | landed on another printing: PIDW P4 on Feast of Blood|PIDW|4|nonfoil -> PIDW|4|nonfoil|English|mediainsert | 3.6
Maul Splicer [Wizards Play Network 2011] | Moderately Played Foil | PWP11-72-EN-FO-3 | aliasing detected ~ Maul Splicer|DCI|72|foil|English||rare||57655|69f6 -> DCI|72|foil|English| | 0.8
Kor Firewalker [Wizards Play Network 2010] | Lightly Played Foil | PWP10-36-EN-FO-2 | aliasing detected ~ Kor Firewalker|A25|21|foil|English||uncommon||1614 -> DCI|36|foil|English| | 1.2
Balduvian Horde (Worlds) [World Championship Promos] | Lightly Played Foil | PWOR-167-EN-FO-2 | landed on another printing: PWOR 167 on Balduvian Horde|PWOR|1|foil -> PWOR|1|foil|English|datestamped+tourney | 16
Circle of Flame [Wizards Play Network 2011] | Near Mint Foil | PWP11-78-EN-FO-1 | aliasing detected ~ Circle of Flame|DCI|78|foil|English||rare||71897|a -> DCI|78|foil|English| | 7.6
Hellspark Elemental [Wizards Play Network 2009] | Lightly Played Foil | PWP09-25-EN-FO-2 | aliasing detected ~ Hellspark Elemental|CON|65|foil|English||uncommon| -> DCI|25|foil|English| | 0.7
Slave of Bolas [Wizards Play Network 2009] | Near Mint Foil | PWP09-27-EN-FO-1 | aliasing detected ~ Slave of Bolas|ARB|136|foil|English||uncommon||318 -> DCI|27|foil|English| | 1.1
Tormented Soul [Wizards Play Network 2011] | Moderately Played Foil | PWP11-76-EN-FO-3 | aliasing detected ~ Tormented Soul|DCI|76|foil|English||rare||71282|ce -> DCI|76|foil|English| | 6.1
Scent of Cinder [Media Promos] | Heavily Played | PMEI-96A-EN-NF-4 | landed on another printing: PMEI 96a on Scent of Cinder|PMEI|1999-1|no -> PMEI|1999-1|nonfoil|English|mediainsert | 6.4
Shrine of Burning Rage [Wizards Play Network 2011] | Lightly Played Foil | PWP11-73-EN-FO-2 | aliasing detected ~ Shrine of Burning Rage|DCI|73|foil|English||rare|| -> DCI|73|foil|English| | 3.7
Marisi's Twinclaws [Wizards Play Network 2009] | Lightly Played Foil | PWP09-26-EN-FO-2 | aliasing detected ~ Marisi's Twinclaws|ARB|140|foil|English||uncommon| -> DCI|26|foil|English| | 0.5
Serra Avatar [Junior Super Series] | Moderately Played Foil | PSUS-45-EN-FO-3 | landed on another printing: PSUS 45 on Serra Avatar|PSUS|2|foil -> PSUS|2|foil|English|tourney | 51.1
Progenitus [Grand Prix Promos] | Moderately Played Foil | PGPX-1-PROGENITUS-EN-FO- | landed on another printing: PGPX 1 on Progenitus|PGPX|2017|foil -> PGPX|2017|foil|English|tourney | 2.9
Arcbound Ravager (MC Qualifier) [Pro Tour Promos] | Near Mint Foil | PPRO-1-MC-QUALIFIER-EN-F | landed on another printing: PPRO 1 on Arcbound Ravager|PPRO|2019|foil -> PPRO|2019|foil|English|tourney | 18
Plains (2018) [Grand Prix Promos] | Moderately Played Foil | PGPX-1-2018-EN-FO-3 | landed on another printing: PGPX 1 on Plains|PGPX|2018a|foil -> PGPX|2018a|foil|English|tourney | 4.1
Mountain (4) [Core Set 2020 Promo Pack] | Near Mint | PPP1-4-EN-NF-1 | landed on another printing: PPP1 4 -> PPP1|4|nonfoil|English|promopack+stamped | 1.1
Mountain (4) [Core Set 2020 Promo Pack] | Near Mint Foil | PPP1-4-EN-FO-1 | landed on another printing: PPP1 4 -> PPP1|4|foil|English|promopack+stamped | 1.6
Forest (5) [Core Set 2020 Promo Pack] | Near Mint | PPP1-5-EN-NF-1 | landed on another printing: PPP1 5 -> PPP1|5|nonfoil|English|promopack+stamped | 1.5
Runed Stalactite [The List] | Near Mint | PLIST-345-EN-NF-1 | landed on another printing: PLIST 345 on Runed Stalactite|PLST|LRW-260 -> PLST|LRW-260|nonfoil|English| | 0.3
Royal Assassin [Junior Super Series] | Lightly Played Foil | PSUS-2-EN-FO-2 | landed on another printing: PSUS 2 on Royal Assassin|PSUS|11|foil -> PSUS|11|foil|English|tourney | 56.6
Willowdusk, Essence Seer (Display Commander) [Commander 2021] | Near Mint Foil | C21-6-DISPLAY-EN-FO-1 | landed on another printing: C21 6 -> OC21|6|etched|English|thick | 0.49
Zaffai, Thunder Conductor (Display Commander) [Commander 2021] | Near Mint Foil | C21-4-DISPLAY-EN-FO-1 | landed on another printing: C21 4 -> OC21|4|etched|English|thick | 0.49
Vrondiss, Rage of Ancients (Display Commander) [Dungeons & Dragons: Adventures in the Forgotten Realms Command | Near Mint Foil | AFC-4-DISPLAY-EN-FO-1 | landed on another printing: AFC 4 -> OAFC|4|etched|English|thick | 0.6
Galea, Kindler of Hope (Display Commander) [Dungeons & Dragons: Adventures in the Forgotten Realms Commander] | Near Mint Foil | AFC-1-DISPLAY-EN-FO-1 | landed on another printing: AFC 1 -> OAFC|1|etched|English|thick | 0.49
Desolate Lighthouse [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-269-DESOLATE-LIGHTH | landed on another printing: PHED 269 on Desolate Lighthouse|PLST|C20-2 -> PLST|C20-269|nonfoil|English| | 0.49
Yusri, Fortune's Flame [Secret Lair: Heads I Win, Tails You Lose] | Near Mint | PHED-218-EN-NF-1 | landed on another printing: PHED 218 on Yusri, Fortune's Flame|PLST|MH -> PLST|MH2-218|nonfoil|English| | 0.49
Izzet Boilerworks [Secret Lair: Heads I Win, Tails You Lose] | Near Mint Foil | PHED-241-EN-FO-1 | aliasing detected ~ Izzet Boilerworks|PLST|GK1-47|nonfoil|English||com -> PLST|IMA-241|foil|English| | 0.6
Anhelo, the Painter (Display Commander) [Streets of New Capenna Commander] | Near Mint Foil | NCC-186-EN-FO-1 | landed on another printing: NCC 186 -> NCC|186|etched|English|thick | 0.6
Perrie, the Pulverizer (Display Commander) [Streets of New Capenna Commander] | Near Mint Foil | NCC-190-EN-FO-1 | landed on another printing: NCC 190 -> NCC|190|etched|English|thick | 0.49
Kamiz, Obscura Oculus (Display Commander) [Streets of New Capenna Commander] | Near Mint Foil | NCC-188-EN-FO-1 | landed on another printing: NCC 188 -> NCC|188|etched|English|thick | 0.49
Kitt Kanto, Mayhem Diva (Display Commander) [Streets of New Capenna Commander] | Near Mint Foil | NCC-189-EN-FO-1 | landed on another printing: NCC 189 -> NCC|189|etched|English|thick | 0.49
Lava Spike (Premier Play) [Pro Tour Promos] | Near Mint | PPRO-1-PREMIER-PLAY-EN-N | landed on another printing: PPRO 1 on Lava Spike|PPRO|2022-1|nonfoil -> PPRO|2022-1|nonfoil|English|tourney | 1
Brimaz, Blight of Oreskos (Display Commander) [March of the Machine Commander] | Near Mint Foil | MOC-135-EN-FO-1 | landed on another printing: MOC 135 -> MOC|135|etched|English|thick | 0.49
Bright-Palm, Soul Awakener (Display Commander) [March of the Machine Commander] | Near Mint Foil | MOC-134-EN-FO-1 | landed on another printing: MOC 134 -> MOC|134|etched|English|thick | 0.49
Gimbal, Gremlin Prodigy (Display Commander) [March of the Machine Commander] | Near Mint Foil | MOC-136-EN-FO-1 | landed on another printing: MOC 136 -> MOC|136|etched|English|thick | 0.5
Kasla, the Broken Halo (Display Commander) [March of the Machine Commander] | Near Mint Foil | MOC-137-EN-FO-1 | landed on another printing: MOC 137 -> MOC|137|etched|English|thick | 0.49
Sidar Jabari of Zhalfir (Display Commander) [March of the Machine Commander] | Near Mint Foil | MOC-138-EN-FO-1 | landed on another printing: MOC 138 -> MOC|138|etched|English|thick | 0.6
Ellivere of the Wild Court (Display Commander) [Wilds of Eldraine Commander] | Near Mint Foil | WOC-57-EN-FO-1 | landed on another printing: WOC 57 -> WOC|57|etched|English|thick | 0.49
Ice Out [Wizards Play Network 2023] | Lightly Played | PRM-1-ICEOUT-EN-NF-2 | landed on another printing: PRM 1 on Ice Out|PW23|7|nonfoil -> PW23|7|nonfoil|English|wizardsplaynetwork | 0.5
Admiral Brass, Unsinkable (Display Commander) [The Lost Caverns of Ixalan Commander] | Near Mint Foil | LCC-121-EN-FO-1 | landed on another printing: LCC 121 -> LCC|121|etched|English|thick | 0.49
Kaust, Eyes of the Glade (Display Commander) [Murders at Karlov Manor Commander] | Near Mint Foil | MKC-49-EN-FO-1 | landed on another printing: MKC 49 -> MKC|49|etched|English|thick | 0.5
Morska, Undersea Sleuth (Display Commander) [Murders at Karlov Manor Commander] | Near Mint Foil | MKC-51-EN-FO-1 | landed on another printing: MKC 51 -> MKC|51|etched|English|thick | 0.5
Mirko, Obsessive Theorist (Display Commander) [Murders at Karlov Manor Commander] | Near Mint Foil | MKC-50-EN-FO-1 | landed on another printing: MKC 50 -> MKC|50|etched|English|thick | 0.5
Dr. Madison Li (Display Commander) [Fallout] | Near Mint Foil | PIP-1066-EN-FO-1 | landed on another printing: PIP 1066 -> PIP|1066|etched|English|thick+universesbeyond | 0.49
Diabolic Tutor [Wizards Play Network 2024] | Near Mint Foil | PW24-1-DT-EN-FO-1 | landed on another printing: PW24 1 on Diabolic Tutor|PW24|13|foil -> PW24|13|foil|English|openhouse+wizardsplaynetwork+retroframe | 3
Heirloom Blade (Retro Frame) [Wizards Play Network 2024] | Near Mint | PW24-1-HB-EN-NF-1 | landed on another printing: PW24 1 on Heirloom Blade|PW24|16|nonfoil -> PW24|16|nonfoil|English|commanderparty+wizardsplaynetwork+retroframe | 0.49
Heirloom Blade (Retro Frame) [Wizards Play Network 2024] | Near Mint Foil | PW24-1-HB-EN-FO-1 | landed on another printing: PW24 1 on Heirloom Blade|PW24|16|foil -> PW24|16|foil|English|commanderparty+wizardsplaynetwork+retroframe | 1.1
Cursed Recording (0131) [Duskmourn: House of Horror Prerelease Promos] | Near Mint Foil | PDSK-131-EN-FO-1 | landed on another printing: PDSK 131 -> PDSK|131s|foil|English|datestamped+prerelease | 0.9
Burgeoning (Showcase) [Edge of Eternities Special Guests] | Near Mint Foil | EOSG-126-EN-FO-1 | aliasing detected ~ Burgeoning|C16|143|nonfoil|English||rare||124419|6 -> SPG|126|foil|English|boosterfun+poster+borderless | 50.4
Culling Ritual [Wizards Play Network 2025] | Near Mint Foil | PW25-1-CR-EN-FO-1 | landed on another printing: PW25 1 on Culling Ritual|PW25|4|foil -> PW25|4|foil|English|commanderparty+ffiv+universesbeyond+wizardsplaynetwork+borderless | 24.2
Emissary Escort (Bundle) [Edge of Eternities Promo Pack] | Near Mint Foil | PEOE-399-EN-FO-1 | landed on another printing: PEOE 399 on Emissary Escort|PEOE|56p|foil -> EOE|399|foil|English|bundle | 0.49
Counterspell (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | SPE-9-CS-EN-FO-1 | aliasing detected ~ Counterspell|CMM|630|foil|English|boosterfun+borde -> MAR|9|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 25.2
Nine Lives (Borderless) [Marvel Universe: Eternal-Legal] | Near Mint Foil | SPE-3-NL-EN-FO-1 | aliasing detected ~ Nine Lives|MAR|3|foil|English|boosterfun+sourcemat -> MAR|3|foil|English|boosterfun+sourcematerial+universesbeyond+borderless | 9.6
Spider-Ham, Peter Porker [Wizards Play Network 2025] | Near Mint Foil | PW25-2-SHPP-EN-FO-1 | landed on another printing: PW25 2 on Spider-Ham, Peter Porker|PW25|10 -> PW25|10|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 1.5
Gran-Gran [Wizards Play Network 2025] | Near Mint Foil | PW25-1-EN-FO-1 | landed on another printing: PW25 1 on Gran-Gran|PW25|14|foil -> PW25|14|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 16
Silvergill Mentor [Lorwyn Eclipsed Promos] | Near Mint | PPECL-403-EN-NF-1 | landed on another printing: PPECL 403 on Silvergill Mentor|ECL|69|nonf -> ECL|403|nonfoil|English|promopack | 1
Vendilion Clique [Spotlight Series] | Near Mint | PRM-2-EN-NF-1 | landed on another printing: PRM 2 on Vendilion Clique|PSPL|8|nonfoil -> PSPL|8|nonfoil|English| | 90
Lightning Bolt (Borderless) [Wizards Play Network 2026] | Near Mint Foil | PW26-2-BORDERLESS-EN-FO- | landed on another printing: PW26 2 on Lightning Bolt|PW26|5|foil -> PW26|5|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork+borderless | 25
Spicy Oatmeal Pizza (Borderless) [Wizards Play Network 2026] | Near Mint Foil | PW26-3-EN-FO-1 | landed on another printing: PW26 3 on Spicy Oatmeal Pizza|PW26|7|foil -> PW26|7|foil|English|universesbeyond+wizardsplaynetwork+borderless | 2.2
Gilded Lotus [Wizards Play Network 2026] | Near Mint Foil | PW26-1-GL-EN-FO-1 | landed on another printing: PW26 1 on Gilded Lotus|PW26|3|foil -> PW26|3|foil|English|wizardsplaynetwork | 3.4
Undercover Skull [Marvel Super Heroes] | Near Mint | MSH-194-EN-NF-1 | unknown card name -> MSH|194|nonfoil|English|universesbeyond | 0.25
Undercover Skull [Marvel Super Heroes] | Near Mint Foil | MSH-194-EN-FO-1 | unknown card name -> MSH|194|foil|English|universesbeyond | 0.4
Sundown Pass [Secrets of Strixhaven Promos] | Near Mint | PSOS-264-EN-NF-1 | landed on another printing: PSOS 264 -> PSOS|264p|nonfoil|English|planeswalkerstamped+promopack+stamped | 4.2
Suspend Aggression [Secrets of Strixhaven Promos] | Near Mint | PSOS-236-EN-NF-1 | landed on another printing: PSOS 236 -> PSOS|236p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.8
Nita, Forum Conciliator [Secrets of Strixhaven Promos] | Near Mint | PSOS-206-EN-NF-1 | landed on another printing: PSOS 206 -> PSOS|206p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.49
Colorstorm Stallion [Secrets of Strixhaven Promos] | Near Mint | PSOS-180-EN-NF-1 | landed on another printing: PSOS 180 -> PSOS|180p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.8
Tragedy Feaster [Secrets of Strixhaven Promos] | Near Mint Foil | PSOS-102-EN-FO-1 | landed on another printing: PSOS 102 -> PSOS|102p|foil|English|planeswalkerstamped+promopack+stamped | 1.8
Withering Curse [Secrets of Strixhaven Promos] | Near Mint Foil | PSOS-105-EN-FO-1 | landed on another printing: PSOS 105 -> PSOS|105p|foil|English|planeswalkerstamped+promopack+stamped | 9.2
Decorum Dissertation [Secrets of Strixhaven Promos] | Near Mint Foil | PSOS-78-EN-FO-1 | landed on another printing: PSOS 78 -> PSOS|78p|foil|English|planeswalkerstamped+promopack+stamped | 12.3
Swords to Plowshares (DSC) [The List] | Near Mint | PLIST-106-EN-NF-1 | landed on another printing: PLIST 106 on Swords to Plowshares|PLST|DSC -> PLST|DSC-106|nonfoil|English| | 2.5
Vraska, Soul of Stone [Reality Fracture Promos] | Near Mint Foil | PFRA-277-EN-FO-1 | landed on another printing: PFRA 277 -> PFRA|277p|foil|English|planeswalkerstamped+promopack+stamped | 6.8
Venser's Journal [The List] | Near Mint | PLIST-273-EN-NF-1 | landed on another printing: PLIST 273 on Venser's Journal|PLST|C21-273 -> PLST|C21-273|nonfoil|English| | 6.7
Crystal Ball (Retro Frame) [Wizards Play Network 2026] | Near Mint | PW26-2-CB-EN-NF-1 | landed on another printing: PW26 2 on Crystal Ball|PW26|21|nonfoil -> PW26|21|nonfoil|English|commanderparty+playpromo+wizardsplaynetwork+retroframe | 0.49
Zephram Cochrane, Warp Pioneer [Star Trek] | Near Mint | TRK-90-EN-NF-1 | unknown card name -> TRK|90|nonfoil|English|universesbeyond | 0.35
Zephram Cochrane, Warp Pioneer [Star Trek] | Near Mint Foil | TRK-90-EN-FO-1 | unknown card name -> TRK|90|foil|English|universesbeyond | 0.5
Khaaaaaaaaaaaaaannn! [Star Trek] | Near Mint Foil | TRK-154-EN-FO-1 | unknown card name -> TRK|154|foil|English|universesbeyond | 0.5
```

kingdomtitans

```
Silverquill Charm [PPSOS - 365] | Near Mint / English / Norm | 9255307 | landed on another printing: PSOS 365 on Silverquill Charm|SOS|366|nonf -> SOS|366|nonfoil|English|promopack | 0.99
Silverquill Charm [PPSOS - 365] | Near Mint / English / Foil | 9255312 | landed on another printing: PSOS 365 on Silverquill Charm|SOS|366|foil -> SOS|366|foil|English|promopack | 0.99
Storm Crow [POR] | Near Mint / English / Norm | 11183 | several printings fit: POR -> POR|69|nonfoil|English| | 0.99
Sengir Bats [HML - 57] | Heavily Played / English / | 351615 | several printings fit: HML 57 -> HML|57a|nonfoil|English| | 0.99
Spectral Adversary [MID - 77] | Lightly Played / English / | 5169382 | several printings fit: MID 77 and id on Spectral Adversary|MID|341|non -> MID|77|nonfoil|English| | 0.99
Golbez, Crystal Collector [FIN - 225] | Near Mint / English / Norm | 8748160 | several printings fit: FIN 225 and id on Golbez, Crystal Collector|FIN -> FIN|225|nonfoil|English|ffiv+universesbeyond | 0.99
Mosswood Dreadknight [WOE - 231] | Near Mint / English / Norm | 7384989 | several printings fit: WOE 231 and id on Mosswood Dreadknight // Dread -> WOE|231|nonfoil|English| | 0.99
Imperious Perfect (CHAMPS) [LIST - C9] | Near Mint / English / Norm | 4589765 | landed on another printing: PLST C9 on Imperious Perfect|PLST|PCMP-9|n -> PLST|PCMP-9|nonfoil|English| | 21.99
Island (Alayna Danner) [SSP - 2] | Lightly Played / English / | 3803729 | aliasing detected ~ Island|2ED|291|nonfoil|English||common||9100|68271 -> PSS3|2|foil|English|instore+standardshowdown | 0.99
Mister Fantastic, Reed Richards [SSP - 2] | Near Mint / English / Foil | 9310164 | aliasing detected ~ Mister Fantastic, Reed Richards|MSH|66|foil|Englis -> PW26|10|foil|English|commanderparty+universesbeyond+wizardsplaynetwork | 3.49
Memory Lapse [HML - 32] | Near Mint / English / Norm | 18406 | several printings fit: HML 32 -> HML|32a|nonfoil|English| | 0.99
Spider-Ham, Peter Porker [PLAY - 2] | Near Mint / English / Norm | 8961919 | landed on another printing: PLAY 2 on Spider-Ham, Peter Porker|PW25|10 -> PW25|10|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 0.99
Island (2017 Gift Pack - Poole) [GBP - 2] | Near Mint / English / Foil | 3525914 | aliasing detected ~ Island|PAL00|9|foil|English|arenaleague|rare||3800 -> G17|2|foil|English|giftbox+instore | 0.99
Sultai Ascendancy [UMP - 3] | Moderately Played / Englis | 1278199 | landed on another printing: UMP 3 on Sultai Ascendancy|CP2|3|foil -> CP2|3|foil|English| | 0.99
Push Your Luck (2-3-6) [UNF - 224] | Near Mint / English / Norm | 5835477 | several printings fit: UNF 224 -> UNF|224a|nonfoil|English| | 0.99
Incite Insight [LIST - 16] | Near Mint / English / Foil | 5835199 | landed on another printing: PLST 16 on Incite Insight|ULST|16|foil -> ULST|16|foil|English| | 0.99
Merry-Go-Round (2-6) [UNF - 222] | Near Mint / English / Norm | 5833156 | several printings fit: UNF 222 -> UNF|222a|nonfoil|English| | 0.99
Bilbo, Luckwearer (Extended Art) [UMP - 2] | Near Mint / English / Norm | 9419970 | landed on another printing: UMP 2 on Bilbo, Luckwearer // Burglar's Pl -> PW26|15|nonfoil|English|commanderparty+universesbeyond+wizardsplaynetwork+extendedart | 0.99
Bilbo, Luckwearer (Extended Art) [UMP - 2] | Near Mint / English / Foil | 9280527 | landed on another printing: UMP 2 on Bilbo, Luckwearer // Burglar's Pl -> PW26|15|foil|English|commanderparty+universesbeyond+wizardsplaynetwork+extendedart | 3.49
An Unexpected Party (Extended Art) [UMP - 1] | Near Mint / English / Norm | 9419980 | landed on another printing: UMP 1 on An Unexpected Party // At the Doo -> PW26|14|nonfoil|English|universesbeyond+wizardsplaynetwork+extendedart | 0.99
An Unexpected Party (Extended Art) [UMP - 1] | Near Mint / English / Foil | 9280522 | landed on another printing: UMP 1 on An Unexpected Party // At the Doo -> PW26|14|foil|English|universesbeyond+wizardsplaynetwork+extendedart | 1.99
Echo, Perceptive Prodigy [SSP - 1] | Near Mint / English / Norm | 9310149 | aliasing detected ~ Echo, Perceptive Prodigy|MSH|51|nonfoil|English|un -> PW26|11|nonfoil|English|commanderparty+universesbeyond+wizardsplaynetwork | 0.99
Island (487) (Borderless) (Galaxy Foil) [UNF] | Near Mint / English / Foil | 5832909 | landed on another printing: UNF  on Island|UNF|487|foil -> UNF|487|foil|English|boosterfun+galaxyfoil | 3.49
Dark Deed [SSP - 3] | Near Mint / English / Foil | 9341782 | aliasing detected ~ Dark Deed|MSH|93|foil|English|universesbeyond|unco -> PW26|12|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 3.49
Go for the Throat [SSP - 3] | Near Mint / English / Foil | 7895329 | aliasing detected ~ Go for the Throat|2X2|76|foil|English||uncommon||2 -> PCBB|3|foil|English|standardshowdown+borderless | 8.99
```

smokeandmirrors

```
Adorned Pouncer (2) (GAME) | Near Mint - Foil | 3449025 | aliasing detected ~ Adorned Pouncer|HOU|2|foil|English||rare||134858|8 -> PHOU|2|foil|English|gameday+setpromo | 14.8
Island - Izzet (A03) (3) (LARP) | Near Mint - Foil | 3844199 | landed on another printing: LARP 3 on Island|PRWK|A03|foil -> PRWK|A03|foil|English| | 2.5
Water Gun Balloon Game (538) (LARP) | Near Mint - Foil | 5830174 | aliasing detected ~ Water Gun Balloon Game|UND|85|nonfoil|English||rar -> UNF|538|foil|English|release | 0.5
Lightning Bolt (1) (MFP) | Near Mint | 3928532 | unknown edition -> PF19|1|nonfoil|English| | 4.8
Scavenging Ooze (3) (MEDIA) | Lightly Played - Foil | 1129614 | aliasing detected ~ Scavenging Ooze|C16|166|nonfoil|English||rare||124 -> PDP14|3|foil|English|duels | 0.5
Emblem - Garruk, Apex Predator (3) (MED3) | Near Mint | 4048878 | unknown card name -> TMED|W3|nonfoil|English|token | 4.5
Forest (Rebecca Guay) (5) (SSP) | Near Mint - Foil | 3482308 | aliasing detected ~ Forest|SPM|193|foil|English|universesbeyond|common -> PSS2|5|foil|English|instore+standardshowdown | 0.8
Spell Queller (10) (UMP) | Near Mint | 5242978 | aliasing detected ~ Spell Queller|EMN|189|nonfoil|English||rare||12028 -> Q06|10|nonfoil|English| | 0.5
Isolate (3) (UMP) | Near Mint | 5243018 | aliasing detected ~ Isolate|M19|17|nonfoil|English||rare||169271|3d9ce -> Q06|3|nonfoil|English| | 0.5
Silkwrap (4) (UMP) | Near Mint | 5243023 | aliasing detected ~ Silkwrap|DTK|38|nonfoil|English||uncommon||96598|6 -> Q06|4|nonfoil|English| | 0.5
Fatal Push (8) (FNM) | Near Mint - Foil | 3554948 | unknown edition -> F17|8|foil|English|fnm+tourney | 1.7
Vampire Nocturnus (PSN 2013) (MEDIA) | Near Mint | 5474681 | aliasing detected ~ Vampire Nocturnus|M10|118|nonfoil|English||mythic| -> PDP13|3|nonfoil|English|duels | 9.4
Black Sun's Zenith (68) (GAME) | Near Mint - Foil | 477571 | aliasing detected ~ Black Sun's Zenith|C14|136|nonfoil|English||rare|| -> DCI|68|foil|English|gameday | 28.5
Gwenom, Remorseless (286) (UMP) | Near Mint - Foil | 8907015 | landed on another printing: UMP 286 on Gwenom, Remorseless|SPM|56|foil -> SPM|286|foil|English|bundle+universesbeyond | 3.3
Captain America, Living Legend (3) (MEDIA) | Near Mint - Foil | 9382429 | landed on another printing: MEDIA 3 on Captain America, Living Legend| -> PMEI|2026-16|foil|English|mediainsert+universesbeyond | 13
Beast of Burden (No Date) (5) (PRE) | Near Mint - Foil | 5234481 | landed on another printing:  5 on Beast of Burden|PULG|122†|foil -> PULG|122†|foil|English|prerelease | 32.4
Borg Queen, Perfection Manifest (Extended Art) (5) (MEDIA) | Near Mint - Foil | 9562043 | landed on another printing: MEDIA 5 on Borg Queen, Perfection Manifest -> PURL|2026-3|foil|English|convention+universesbeyond+extendedart | 23.9
Vito, Thorn of the Dusk Rose (127) (MEDIA) | Near Mint - Foil | 5240507 | aliasing detected ~ Vito, Thorn of the Dusk Rose|J22|487|nonfoil|Engli -> PM21|127★|foil|English|resale | 13.4
```

spankys

```
Kamahl, Pit Fighter (15th Anniversary) [15th Anniversary Cards] Foil | Near Mint Foil | MTG-UMP-214-F-TVAUOG4A8R | landed on another printing: UMP 214 on Kamahl, Pit Fighter|P15A|2|foil -> P15A|2|foil|English| | 1.4
Goblin Offensive [Anthologies] | Near Mint | MTG-ATH-192-GT4ZN3LVQL-1 | landed on another printing: ATH 192 on Goblin Offensive|ATH|37|nonfoil -> ATH|37|nonfoil|English| | 2
Lord of the Pit [Duel Decks Anthology: Divine vs. Demonic] Foil | Near Mint Foil | MTG-DD3-F-WS8QIPY2LD-1 | landed on another printing: DD3 on Lord of the Pit|DVD|30|foil -> DVD|30|foil|English| | 0.7
Icy Manipulator [Friday Night Magic 2005] Foil | Near Mint Foil | MTG-FNM-F-BIZONAO4LD-1 | landed on another printing: FNM on Icy Manipulator|F05|12|foil -> F05|12|foil|English|fnm+tourney | 14.8
Royal Herbalist (Man) [Alliances] | Near Mint | MTG-ALL-148-I9NYVRPEVN-1 | landed on another printing: ALL 148 on Royal Herbalist|ALL|15a|nonfoil -> ALL|15a|nonfoil|English| | 0.2
Deadly Insect (Red Robe) [Alliances] | Near Mint | MTG-ALL-065-EBJHVSBFGY-1 | landed on another printing: ALL 65 on Deadly Insect|ALL|86b|nonfoil -> ALL|86b|nonfoil|English| | 0.2
Farrel's Zealot [Fallen Empires] | Near Mint | MTG-FEM-MBJ6KIPDCS-1 | several printings fit: FEM -> FEM|3a|nonfoil|English| | 0.2
Mutilate [Duel Decks Anthology: Garruk vs. Liliana] | Near Mint | MTG-DD3-PKHOUJA4BF-1 | landed on another printing: DD3 on Mutilate|GVL|55|nonfoil -> GVL|55|nonfoil|English| | 2.2
Mesa Falcon [Version 2] [Homelands] | Near Mint | MTG-HML-010-C2VK8BA9GM-1 | several printings fit: HML 10 -> HML|10b|nonfoil|English| | 0.2
Monstrous Growth [Portal] | Near Mint | MTG-POR-JILDYNVRJH-1 | several printings fit: POR -> POR|173†|nonfoil|English| | 0.2
Wild Mongrel [Friday Night Magic 2006] Foil | Near Mint Foil | MTG-FNM-F-IQOCBZH9RB-1 | landed on another printing: FNM on Wild Mongrel|F06|6|foil -> F06|6|foil|English|fnm+tourney | 5.7
Samite Alchemist [Version 2] [Homelands] | Near Mint | MTG-HML-013-EHARXBTIGU-1 | several printings fit: HML 13 -> HML|13b|nonfoil|English| | 0.2
Labyrinth Minotaur [Version 2] [Homelands] | Near Mint | MTG-HML-030-VDMX6Y6LSD-1 | several printings fit: HML 30 -> HML|30b|nonfoil|English| | 0.2
Carapace [Homelands] | Near Mint | MTG-HML-055-FZZP9G9HYX-1 | aliasing detected ~ Carapace|HML|84a|nonfoil|English||common||4465|071 -> HML|84a|nonfoil|English| | 0.2
Soldevi Sage (2 Candles) [Alliances] | Near Mint | MTG-ALL-052-KEQMBUTKXB-1 | landed on another printing: ALL 52 on Soldevi Sage|ALL|34a|nonfoil -> ALL|34a|nonfoil|English| | 0.2
Martyrdom (Wounded on Ground) [Alliances] | Near Mint | MTG-ALL-139-WO5VO6NKXZ-1 | landed on another printing: ALL 139 on Martyrdom|ALL|10b|nonfoil -> ALL|10b|nonfoil|English| | 0.3
Hungry Mist [Homelands] | Near Mint | MTG-HML-088-PBWQKKCCB3-1 | several printings fit: HML 88 -> HML|88a|nonfoil|English| | 0.2
Feast of the Unicorn [Homelands] | Near Mint | MTG-HML-C0ZGCOJHGF-1 | several printings fit: HML -> HML|47a|nonfoil|English| | 0.2
Giant Tortoise [Arabian Nights] | Near Mint | MTG-ARN-53PFCYKNO2-1 | several printings fit: ARN -> ARN|15|nonfoil|English| | 3.4
Rakdos Cackler [Friday Night Magic 2013] Foil | Near Mint Foil | MTG-FNM-F-ABCGTISR0M-1 | landed on another printing: FNM on Rakdos Cackler|F13|7|foil -> F13|7|foil|English|fnm+tourney | 0.5
Anaconda (Flavor Text) [Portal] | Near Mint | MTG-POR-N7IHO3NFFC-1 | several printings fit: Anaconda|POR|158|nonfoil -> POR|158|nonfoil|English| | 0.2
Guile [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-EOKDBQXB45-1 | landed on another printing: DD3 on Guile|JVC|14|nonfoil -> JVC|14|nonfoil|English| | 0.7
Awesome Presence (Man Being Chased) [Alliances] | Near Mint | MTG-ALL-035-XTHETULMYL-1 | landed on another printing: ALL 35 on Awesome Presence|ALL|23b|nonfoil -> ALL|23b|nonfoil|English| | 0.2
Abrupt Decay [World Magic Cup Qualifiers] Foil | Near Mint | MTG-WMCQ-001-F-9C2BUYEV9 | landed on another printing: WMCQ 1 on Abrupt Decay|WMC|2016|foil -> WMC|2016|foil|English|tourney | 25.4
Jace's Ingenuity [Friday Night Magic 2011] Foil | Near Mint Foil | MTG-FNM-F-X8FTYQNBGZ-1 | landed on another printing: FNM on Jace's Ingenuity|F11|7|foil -> F11|7|foil|English|fnm+tourney | 0.9
Basal Thrull [Fallen Empires] | Near Mint | MTG-FEM-2HVLNNPM5P-1 | several printings fit: FEM -> FEM|34a|nonfoil|English| | 0.4
Cemetery Gate [Homelands] | Near Mint | MTG-HML-005-CQZ0NLEHDV-1 | aliasing detected ~ Cemetery Gate|HML|44a|nonfoil|English||common||446 -> HML|44a|nonfoil|English| | 0.2
Gaea's Touch [The Dark] | Moderately Played | MTG-DRK-3ZTNIQZBY8-2 | several printings fit: DRK -> DRK|77|nonfoil|English| | 1.4
Willow Faerie [Version 2] [Homelands] | Near Mint | MTG-HML-099-J0NVEKWBKR-1 | several printings fit: HML 99 -> HML|99b|nonfoil|English| | 0.2
Skeletal Vampire [Duel Decks Anthology: Garruk vs. Liliana] | Near Mint | MTG-DD3-K9EPV5VH57-1 | landed on another printing: DD3 on Skeletal Vampire|GVL|46|nonfoil -> GVL|46|nonfoil|English| | 0.6
Kjeldoran Escort (Green Blanketed Dog) [Alliances] | Near Mint | MTG-ALL-134-MTQUZVV6LK-1 | landed on another printing: ALL 134 on Kjeldoran Escort|ALL|7a|nonfoil -> ALL|7a|nonfoil|English| | 0.3
Sylvan Messenger [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-FL9LL9EF4H-1 | landed on another printing: DD3 on Sylvan Messenger|EVG|12|nonfoil -> EVG|12|nonfoil|English| | 0.5
Goblin Sledder [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-QZGU42176C-1 | landed on another printing: DD3 on Goblin Sledder|EVG|41|nonfoil -> EVG|41|nonfoil|English| | 2
Balduvian War-Makers (Gen. Varchild Flavor) [Alliances] | Near Mint | MTG-ALL-098-YMGQUUZS0V-1 | landed on another printing: ALL 98 on Balduvian War-Makers|ALL|66a|non -> ALL|66a|nonfoil|English| | 0.2
Order of Leitbur [Fallen Empires] | Near Mint | MTG-FEM-3CWRCPYV1J-1 | several printings fit: FEM -> FEM|16c|nonfoil|English| | 0.3
Fevered Strength [Alliances] | Near Mint | MTG-ALL-011-8TN72HGJLV-1 | aliasing detected ~ Fevered Strength|ALL|50a|nonfoil|English||common|| -> ALL|50a|nonfoil|English| | 0.2
Benthic Explorers (On the Rocks) [Alliances] | Near Mint | MTG-ALL-037-XSZUNJG6FS-1 | landed on another printing: ALL 37 on Benthic Explorers|ALL|24a|nonfoi -> ALL|24a|nonfoil|English| | 0.2
Thran Quarry [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-329-F-IAW9K9IGCG | landed on another printing: JSS 329 on Thran Quarry|PSUS|1|foil -> PSUS|1|foil|English|tourney | 64.8
Abbey Matron [Homelands] | Near Mint | MTG-HML-103-URIEKCRVUB-1 | aliasing detected ~ Abbey Matron|HML|2a|nonfoil|English||common||4436| -> HML|2a|nonfoil|English| | 0.2
Wirewood Lodge [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-HSADMCXLMJ-1 | landed on another printing: DD3 on Wirewood Lodge|EVG|27|nonfoil -> EVG|27|nonfoil|English| | 12.7
Proud Mentor [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-20S-F-EUSQFBER8 | landed on another printing: LARP 20s on Proud Mentor|PBBD|20s|foil -> PBBD|20s|foil|English|datestamped+prerelease+setpromo | 0.2
Wyluli Wolf [Arabian Nights] | Near Mint | MTG-ARN-FX6PCIXPYM-1 | several printings fit: ARN -> ARN|55|nonfoil|English| | 11.1
Spore Cloud [Fallen Empires] | Near Mint | MTG-FEM-6VEMAQEBVT-1 | several printings fit: FEM -> FEM|72a|nonfoil|English| | 0.3
Thorn Thallid [Fallen Empires] | Near Mint | MTG-FEM-VCBSE0FCMH-1 | several printings fit: FEM -> FEM|80a|nonfoil|English| | 0.3
Reprisal (Red Dragon) [Alliances] | Near Mint | MTG-ALL-145-MDFFQAD64G-1 | landed on another printing: ALL 145 on Reprisal|ALL|13a|nonfoil -> ALL|13a|nonfoil|English| | 0.3
Mountain (342) [Ice Age] | Near Mint | MTG-ICE-342-TJRPABVUHS-1 | landed on another printing: ICE 342 on Mountain|ICE|378|nonfoil -> ICE|378|nonfoil|English| | 1
Thirst for Knowledge [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-TZQOSIITVE-1 | landed on another printing: FNM on Thirst for Knowledge|F08|9|foil -> F08|9|foil|English|fnm+tourney | 4.7
Gaze of Granite (IDW Comics 2013) [IDW Comics Inserts] | Near Mint | MTG-MEDIA-P14-4WWBHIGELU | landed on another printing: MEDIA P14 on Gaze of Granite|PIDW|14|nonfo -> PIDW|14|nonfoil|English|mediainsert | 2.9
Fungal Shambler (Sanskrit) [Apocalypse Promos] Foil | Near Mint Foil | MTG-PRE-100-F-TMY9GPQVQH | landed on another printing:  100 -> PAPC|100|foil|Sanskrit|datestamped+prerelease | 13.7
Orcish Veteran [Fallen Empires] | Near Mint | MTG-FEM-CS0FIBB9H7-1 | several printings fit: FEM -> FEM|62a|nonfoil|English| | 0.2
Reya Dawnbringer [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-ZU0ZCQDW9N-1 | landed on another printing: DD3 on Reya Dawnbringer|DVD|13|nonfoil -> DVD|13|nonfoil|English| | 4.5
Golem Token [Judge Gift Cards 2013] | Near Mint | MTG-JDG-001-OMSLDNIXGM-1 | landed on another printing: JDG 1 on Golem|J13|9|nonfoil -> J13|9|nonfoil|English|judgegift+token | 1.2
Monstrous Growth (Flavor Text) [Portal] | Near Mint | MTG-POR-SZEKURE3AZ-1 | several printings fit: Monstrous Growth|POR|173|nonfoil -> POR|173|nonfoil|English| | 0.2
Rowan Kenrith [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-256S-F-ME0JHDF4 | landed on another printing: LARP 256s on Rowan Kenrith|PBBD|256s|foil -> PBBD|256s|foil|English|datestamped+prerelease+setpromo | 5.2
Swamp Mosquito (Fallen Tree) [Alliances] | Near Mint | MTG-ALL-031-7EF16OZ7TJ-1 | landed on another printing: ALL 31 on Swamp Mosquito|ALL|63a|nonfoil -> ALL|63a|nonfoil|English| | 0.2
Atog [Antiquities] | Near Mint | MTG-ATQ-TEFLKIFBVV-1 | several printings fit: ATQ -> ATQ|23|nonfoil|English| | 3.6
Wash Out (IDW Comics 2014) [IDW Comics Inserts] | Near Mint | MTG-MEDIA-P15-T6JSEE8VKW | landed on another printing: MEDIA P15 on Wash Out|PIDW|15|nonfoil -> PIDW|15|nonfoil|English|mediainsert | 7.5
Wing Shards [Friday Night Magic 2007] Foil | Near Mint Foil | MTG-FNM-F-VT6GUH1QVO-1 | landed on another printing: FNM on Wing Shards|F07|9|foil -> F07|9|foil|English|fnm+tourney | 3.2
Mirri, Cat Warrior [Anthologies] | Near Mint | MTG-ATH-114-M4UZ3L3DYZ-1 | landed on another printing: ATH 114 on Mirri, Cat Warrior|ATH|60|nonfo -> ATH|60|nonfoil|English| | 4.3
Find // Finality [Guilds of Ravnica Promos] Foil | Near Mint Foil | PGRN-225-EN-FO-1 | landed on another printing:   on Find // Finality|PGRN|225s|foil -> PGRN|225s|foil|English|datestamped+prerelease+setpromo | 0.5
Plains (345) [Ice Age] | Near Mint | MTG-ICE-345-BHYSVGRG1K-1 | landed on another printing: ICE 345 on Plains|ICE|366|nonfoil -> ICE|366|nonfoil|English| | 0.8
Hand of Death [Portal] | Near Mint | MTG-POR-9PJPNYRKJU-1 | several printings fit: POR -> POR|96|nonfoil|English| | 0.2
Plains (160) [Portal Second Age] | Near Mint | MTG-P02-160-XOKTLZQCKX-1 | landed on another printing: P02 160 on Plains|P02|151|nonfoil -> P02|151|nonfoil|English| | 0.6
Silent Specter [Onslaught Promos] Foil | Near Mint Foil | MTG-PRE-018-F-VJHZIRDO3C | landed on another printing:  18 on Silent Specter|PONS|169|foil -> PONS|169|foil|English|datestamped+prerelease | 3.5
Whipcorder [Friday Night Magic 2003] Foil | Moderately Played Foil | MTG-FNM-F-5HL4PNNZ0D-2 | landed on another printing: FNM on Whipcorder|F03|9|foil -> F03|9|foil|English|fnm+tourney | 3.3
Phantasmal Fiend (Doorway) [Alliances] | Near Mint | MTG-ALL-021-LMYGIWH7EK-1 | landed on another printing: ALL 21 on Phantasmal Fiend|ALL|57b|nonfoil -> ALL|57b|nonfoil|English| | 0.2
Soul of Zendikar [Duels of the Planeswalkers 2015 Promos] Foil | Near Mint Foil | MTG-MEDIA-201-F-DNK0ILQ0 | landed on another printing: MEDIA 201 on Soul of Zendikar|PDP15|2|foil -> PDP15|2|foil|English|duels | 0.3
Warmonger [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-225-F-OT3HY9QN | landed on another printing: MEDIA 225 on Warmonger|PMEI|1999-2|foil -> PMEI|1999-2|foil|English|mediainsert | 4.5
Torture [Homelands] | Near Mint | MTG-HML-059-4GYECQRCMR-1 | several printings fit: HML 59 -> HML|59a|nonfoil|English| | 0.2
Storm Crow (Flying Left) [Alliances] | Near Mint | MTG-ALL-055-4RPOWEY3DV-1 | landed on another printing: ALL 55 on Storm Crow|ALL|36b|nonfoil -> ALL|36b|nonfoil|English| | 0.2
Sengir Bats (Version 2) [Homelands] | Near Mint | MTG-HML-057-NGGHANU0ZQ-1 | several printings fit: HML 57 -> HML|57b|nonfoil|English| | 0.2
Glistener Elf [Friday Night Magic 2012] Foil | Near Mint Foil | MTG-FNM-F-X76LVHXEOT-1 | landed on another printing: FNM on Glistener Elf|F12|1|foil -> F12|1|foil|English|fnm+tourney | 9.9
Very Cryptic Command (C) [Unstable] | Near Mint | MTG-UST-049-VGDIHGIWGZ-1 | several printings fit: UST 49 -> UST|49c|nonfoil|English| | 2.5
Tidal Flats [Fallen Empires] | Near Mint | MTG-FEM-SJVLHUFIVG-1 | several printings fit: FEM -> FEM|27a|nonfoil|English| | 0.3
Mountain (341) [Ice Age] | Near Mint | MTG-ICE-341-JIABSD7ZWN-1 | landed on another printing: ICE 341 on Mountain|ICE|377|nonfoil -> ICE|377|nonfoil|English| | 0.8
Shrink [Homelands] | Near Mint | MTG-HML-097-PEQKQDCB2K-1 | several printings fit: HML 97 -> HML|97a|nonfoil|English| | 0.2
Oubliette [Arabian Nights] | Near Mint | MTG-ARN-YADEXTYMF4-1 | several printings fit: ARN -> ARN|31|nonfoil|English| | 33.2
Bull Hippo (Flavor Text) [Portal] | Near Mint | MTG-POR-97KVJAMG0S-1 | several printings fit: Bull Hippo|POR|160|nonfoil -> POR|160|nonfoil|English| | 0.4
Whip Vine (Ensnared Bird) [Alliances] | Near Mint | MTG-ALL-090-WQBU41HATD-1 | landed on another printing: ALL 90 on Whip Vine|ALL|103b|nonfoil -> ALL|103b|nonfoil|English| | 0.3
Sin Collector [Friday Night Magic 2013] Foil | Near Mint Foil | MTG-FNM-F-VWPI8HMKYP-1 | landed on another printing: FNM on Sin Collector|F13|12|foil -> F13|12|foil|English|fnm+tourney | 0.4
Disenchant [Friday Night Magic 2003] Foil | Near Mint Foil | MTG-FNM-F-6YZLTY2W0R-1 | landed on another printing: FNM on Disenchant|F03|13|foil -> F03|13|foil|English|fnm+tourney | 25.3
Otherworldly Journey [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-2UZ1DUSTLZ-1 | landed on another printing: DD3 on Otherworldly Journey|DVD|16|nonfoil -> DVD|16|nonfoil|English| | 0.5
Gorilla Berserkers [Alliances] | Near Mint | MTG-ALL-076-JNFRJYDURI-1 | aliasing detected ~ Gorilla Berserkers|ALL|93a|nonfoil|English||common -> ALL|93a|nonfoil|English| | 0.3
Impetuous Protege [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-19S-F-AGQLSXCYI | landed on another printing: LARP 19s on Impetuous Protege|PBBD|19s|foi -> PBBD|19s|foil|English|datestamped+prerelease+setpromo | 0.3
Hypnotic Specter [Anthologies] | Lightly Played | MTG-ATH-008-MJIH5FETOW-4 | landed on another printing: ATH 8 on Hypnotic Specter|ATH|24|nonfoil -> ATH|24|nonfoil|English| | 3.3
Erg Raiders [Arabian Nights] | Near Mint | MTG-ARN-GITOQKCQY9-1 | several printings fit: ARN -> ARN|25|nonfoil|English| | 5
Soltari Priest [Friday Night Magic 2002] Foil | Near Mint Foil | MTG-FNM-F-MJBAIQSDYD-1 | landed on another printing: FNM on Soltari Priest|F02|1|foil -> F02|1|foil|English|fnm+tourney | 17.3
Blaring Captain [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-14S-F-BRJRIFC6S | landed on another printing: LARP 14s on Blaring Captain|PBBD|14s|foil -> PBBD|14s|foil|English|datestamped+prerelease+setpromo | 0.2
Scavenging Ooze [Duels of the Planeswalkers 2014 Promos] Foil | Near Mint Foil | MTG-MEDIA-001-F-X8VY9CH4 | landed on another printing: MEDIA 1 on Scavenging Ooze|PDP14|3|foil -> PDP14|3|foil|English|duels | 0.6
Benthic Explorers [Alliances] | Near Mint | MTG-ALL-037-SWF1IT8IW8-1 | aliasing detected ~ Benthic Explorers|ALL|24a|nonfoil|English||common| -> ALL|24b|nonfoil|English| | 0.2
Storm Shaman (Female) [Alliances] | Near Mint | MTG-ALL-119-NSCHXQCSFI-1 | landed on another printing: ALL 119 on Storm Shaman|ALL|81b|nonfoil -> ALL|81b|nonfoil|English| | 0.2
Guerrilla Tactics (Cliff) [Alliances] | Near Mint | MTG-ALL-111-THZXPUNHED-1 | landed on another printing: ALL 111 on Guerrilla Tactics|ALL|74b|nonfo -> ALL|74b|nonfoil|English| | 0.2
Sengir Bats [Homelands] | Near Mint | MTG-HML-057-O1R5UUXYMT-1 | several printings fit: HML 57 -> HML|57a|nonfoil|English| | 0.2
Army of Allah [Arabian Nights] | Near Mint | MTG-ARN-BYFHGL8BCR-1 | several printings fit: ARN -> ARN|2|nonfoil|English| | 24.2
Memory Lapse [Homelands] | Near Mint | MTG-HML-032-ZMEHQIQOKX-1 | several printings fit: HML 32 -> HML|32a|nonfoil|English| | 0.5
Knight of the Kitchen Sink (F) [Unstable] | Near Mint | MTG-UST-012-DOYDMWCUKU-1 | several printings fit: UST 12 -> UST|12f|nonfoil|English| | 0.4
Fireblast [Friday Night Magic 2001] Foil | Moderately Played Foil | MTG-FNM-007-F-AK2YEFBYP8 | landed on another printing: FNM 7 on Fireblast|F01|12|foil -> F01|12|foil|English|fnm+tourney | 104.4
Bird Token [League Tokens 2013] | Near Mint | MTG-LEP-001-51LGUB5KF4-1 | landed on another printing: LEP 1 on Bird|L13|2|nonfoil -> L13|2|nonfoil|English|instore+league+token | 1.7
Folk of An-Havva [Version 2] [Homelands] | Near Mint | MTG-HML-0Z3HBHVJFO-1 | several printings fit: HML -> HML|87b|nonfoil|English| | 0.2
Beast of Burden [Urza's Legacy Promos] Foil | Near Mint Foil | MTG-PRE-005-F-FSPAWAEKB8 | landed on another printing:  5 on Beast of Burden|PULG|122|foil -> PULG|122|foil|English|datestamped+prerelease | 8.3
Mountain (158) [Portal Second Age] | Near Mint | MTG-P02-158-7K2GCV9BRC-1 | landed on another printing: P02 158 on Mountain|P02|161|nonfoil -> P02|161|nonfoil|English| | 1
Swamp (B) (301) [Revised Edition] | Heavily Played | MTG-3ED-301-IXLQM4I2WN-3 | unknown variant -> 3ED|299|nonfoil|English| | 0.3
Noble Steeds (Trees in Forefront) [Alliances] | Near Mint | MTG-ALL-141-9P848BDU2C-1 | landed on another printing: ALL 141 on Noble Steeds|ALL|11a|nonfoil -> ALL|11a|nonfoil|English| | 0.3
Goblin Sleigh Ride [Happy Holidays] Foil | Near Mint Foil | MTG-SPECIAL-001-F-XQKJEI | landed on another printing: SPECIAL 1 on Goblin Sleigh Ride|HHO|15|foi -> HHO|15|foil|English|datestamped+event | 23.4
High Tide [Fallen Empires] | Near Mint | MTG-FEM-2C5URKFV9V-1 | several printings fit: FEM -> FEM|18a|nonfoil|English| | 0.9
Swamp (353) [Ice Age] | Near Mint | MTG-ICE-353-KZVTKIOE2H-1 | landed on another printing: ICE 353 on Swamp|ICE|373|nonfoil -> ICE|373|nonfoil|English| | 1.4
Poison Counter Token [New Phyrexia Tokens] | Near Mint | MTG-NPH-KHP3AHBV21-1 | landed on another printing: NPH on Poison Counter|TNPH|5|nonfoil -> TNPH|5|nonfoil|English|setpromo+token | 0.4
Steward of Valeron [URL/Convention Promos] Foil | Near Mint Foil | MTG-MEDIA-2009-F-9YUHHDR | landed on another printing: MEDIA 2009 on Steward of Valeron|PURL|1|fo -> PURL|1|foil|English|convention | 3.6
Gorilla Chieftain (2 Gorillas) [Alliances] | Near Mint | MTG-ALL-078-ZJ8QGBKZDD-1 | landed on another printing: ALL 78 on Gorilla Chieftain|ALL|94a|nonfoi -> ALL|94a|nonfoil|English| | 0.2
Avatar of Discord [Dissension Promos] Foil | Near Mint Foil | MTG-PRE-029-F-BS9GJB2PHI | landed on another printing:  29 on Avatar of Discord|PDIS|140★|foil -> PDIS|140★|foil|English|datestamped+prerelease | 0.9
Oblivion Ring [Friday Night Magic 2009] Foil | Near Mint Foil | MTG-FNM-F-TH9UXFXWZK-1 | landed on another printing: FNM on Oblivion Ring|F09|11|foil -> F09|11|foil|English|fnm+tourney | 7.6
Agent of Stromgald (Woman Holding Staff) [Alliances] | Near Mint | MTG-ALL-095-VNPMHE5EKP-1 | landed on another printing: ALL 95 on Agent of Stromgald|ALL|64a|nonfo -> ALL|64a|nonfoil|English| | 0.4
Cemetery Gate [Version 2] [Homelands] | Near Mint | MTG-HML-005-A0XXFHK6DU-1 | aliasing detected ~ Cemetery Gate|HML|44a|nonfoil|English||common||446 -> HML|44b|nonfoil|English| | 0.2
Wren's Run Vanquisher [Friday Night Magic 2009] Foil | Near Mint Foil | MTG-FNM-F-GXFIO9J4PJ-1 | landed on another printing: FNM on Wren's Run Vanquisher|F09|5|foil -> F09|5|foil|English|fnm+tourney | 2
Whip Vine [Alliances] | Near Mint | MTG-ALL-090-UW4GTI2CYO-1 | aliasing detected ~ Whip Vine|ALL|103a|nonfoil|English||common||81860| -> ALL|103a|nonfoil|English| | 0.2
Anaba Shaman [Version 2] [Homelands] | Near Mint | MTG-HML-086-BUMXCHUZQL-1 | aliasing detected ~ Anaba Shaman|6ED|165|nonfoil|English||common||2469 -> HML|67b|nonfoil|English| | 0.2
Overrun [Duel Decks Anthology: Garruk vs. Liliana] | Near Mint | MTG-DD3-51FOECCUPN-1 | landed on another printing: DD3 on Overrun|GVL|24|nonfoil -> GVL|24|nonfoil|English| | 0.5
Insidious Bookworms [Alliances] | Near Mint | MTG-ALL-013-Q676CDFWOC-1 | aliasing detected ~ Insidious Bookworms|ALL|51a|nonfoil|English||commo -> ALL|51a|nonfoil|English| | 0.2
Priest of Titania [Friday Night Magic 2003] Foil | Near Mint Foil | MTG-FNM-F-DHUVRIDFTU-1 | landed on another printing: FNM on Priest of Titania|F03|5|foil -> F03|5|foil|English|fnm+tourney | 226.8
Torture [Version 2] [Homelands] | Near Mint | MTG-HML-059-FIZZIKCLKE-1 | several printings fit: HML 59 -> HML|59b|nonfoil|English| | 0.2
Dwarven Trader [Homelands] | Near Mint | MTG-HML-QURWECCKQP-1 | several printings fit: HML -> HML|72a|nonfoil|English| | 0.3
Mountain (340) [Ice Age] | Near Mint | MTG-ICE-340-N0EN21IUFO-1 | landed on another printing: ICE 340 on Mountain|ICE|376|nonfoil -> ICE|376|nonfoil|English| | 1.2
Mountain (C) (182) [Fourth Edition] | Near Mint | MTG-4ED-182-GP7YKREBO1-1 | unknown variant -> 4ED|375|nonfoil|English| | 0.4
Slice and Dice [Friday Night Magic 2004] Foil | Near Mint Foil | MTG-FNM-F-SP51DNBTZM-1 | landed on another printing: FNM on Slice and Dice|F04|2|foil -> F04|2|foil|English|fnm+tourney | 1.9
Sliver Token [League Tokens 2013] | Near Mint | MTG-LEP-001-TGVK8IBU7S-1 | landed on another printing: LEP 1 on Sliver|L13|3|nonfoil -> L13|3|nonfoil|English|instore+league+token | 11
Guerrilla Tactics (Kneeling Knight) [Alliances] | Near Mint | MTG-ALL-111-NUQFZ7PSYN-1 | landed on another printing: ALL 111 on Guerrilla Tactics|ALL|74a|nonfo -> ALL|74a|nonfoil|English| | 0.2
Soldevi Sage (Old Woman) [Alliances] | Near Mint | MTG-ALL-052-PZNN2ON6BR-1 | landed on another printing: ALL 52 on Soldevi Sage|ALL|34b|nonfoil -> ALL|34b|nonfoil|English| | 0.2
Lim-Dul's High Guard [Alliances] | Near Mint | MTG-ALL-018-DTULNU0FCD-1 | aliasing detected ~ Lim-Dûl's High Guard|ALL|55a|nonfoil|English||comm -> ALL|55b|nonfoil|English| | 0.3
Dry Spell [Homelands] | Near Mint | MTG-HML-M2DCFMWRCC-1 | several printings fit: HML -> HML|46a|nonfoil|English| | 0.3
Carrier Pigeons [Alliances] | Near Mint | MTG-ALL-126-IATFC1HIGE-1 | aliasing detected ~ Carrier Pigeons|ALL|1a|nonfoil|English||common||81 -> ALL|1a|nonfoil|English| | 0.3
Sylvia Brightspear [Battlebond Promos] Foil | Near Mint | MTG-LARP-10S-F-JPUGPFZML | landed on another printing: LARP 10s on Sylvia Brightspear|PBBD|10s|fo -> PBBD|10s|foil|English|datestamped+prerelease+setpromo | 7.6
Anaba Bodyguard [Version 2] [Homelands] | Near Mint | MTG-HML-084-AEQJNMUOW7-1 | aliasing detected ~ Anaba Bodyguard|10E|187|nonfoil|English||common||1 -> HML|66b|nonfoil|English| | 0.2
Hymn to Tourach [Anthologies] | Near Mint | MTG-ATH-024-BEOIAZCZ2C-1 | landed on another printing: ATH 24 on Hymn to Tourach|ATH|23|nonfoil -> ATH|23|nonfoil|English| | 3.3
Jackal Pup [Friday Night Magic 2001] Foil | Near Mint Foil | MTG-FNM-F-FNTJCGYCNE-1 | landed on another printing: FNM on Jackal Pup|F01|8|foil -> F01|8|foil|English|fnm+tourney | 99
Dirtcowl Wurm [Tempest Promos] | Near Mint | MTG-PRE-001-Q9CLXA55IV-1 | landed on another printing:  1 on Dirtcowl Wurm|PTMP|221|nonfoil -> PTMP|221|nonfoil|English|datestamped+prerelease | 23.9
Goblin Warchief [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-GYUYEYFVE6-1 | landed on another printing: DD3 on Goblin Warchief|EVG|42|nonfoil -> EVG|42|nonfoil|English| | 1.8
Gorilla Shaman [Alliances] | Near Mint | MTG-ALL-107-LWOZ3A7M8N-1 | aliasing detected ~ Gorilla Shaman|ALL|72a|nonfoil|English||common||41 -> ALL|72a|nonfoil|English| | 0.4
Blaze [Portal] | Near Mint | MTG-POR-TKGKK6TOAX-1 | several printings fit: POR -> POR|118†|nonfoil|English| | 0.5
Reef Pirates [Version 2] [Homelands] | Near Mint | MTG-HML-036-CGTIQLRH97-1 | several printings fit: HML 36 -> HML|36a|nonfoil|English| | 0.2
Bird Maiden [Arabian Nights] | Near Mint | MTG-ARN-HJI0PTOHBL-1 | several printings fit: ARN -> ARN|37|nonfoil|English| | 5.2
Rhox [Starter 2000] Foil | Near Mint Foil | MTG-S00-112A-F-BGJQVOGMZ | landed on another printing: S00 112a on Rhox|S00|43|foil -> S00|43|foil|English| | 1.1
Stoneforge Mystic [Grand Prix Promos] Foil | Near Mint Foil | MTG-GPP-001-F-JKVA4AECLC | landed on another printing: GPP 1 on Stoneforge Mystic|PGPX|2016|foil -> PGPX|2016|foil|English|tourney | 26
Gorilla War Cry (Red Club) [Alliances] | Near Mint | MTG-ALL-109-DOWBWSPP0A-1 | landed on another printing: ALL 109 on Gorilla War Cry|ALL|73a|nonfoil -> ALL|73a|nonfoil|English| | 0.2
Island (335) [Ice Age] | Near Mint | MTG-ICE-335-ESDD8GTZH0-1 | landed on another printing: ICE 335 on Island|ICE|369|nonfoil -> ICE|369|nonfoil|English| | 0.7
Bestial Fury (Facing Left) [Alliances] | Near Mint | MTG-ALL-100-ZFMIHHK0SZ-1 | landed on another printing: ALL 100 on Bestial Fury|ALL|67a|nonfoil -> ALL|67a|nonfoil|English| | 0.2
Giant Growth [Friday Night Magic 2000] Foil | Near Mint Foil | MTG-FNM-007-F-OQHDCQDYU7 | landed on another printing: FNM 7 on Giant Growth|FNM|8|foil -> FNM|8|foil|English|fnm+tourney | 7.3
Juggernaut [Friday Night Magic 2005] Foil | Near Mint Foil | MTG-FNM-F-UHVS6MC1EB-1 | landed on another printing: FNM on Juggernaut|F05|7|foil -> F05|7|foil|English|fnm+tourney | 1.3
Royal Herbalist [Alliances] | Near Mint | MTG-ALL-148-C0WMNNFHEA-1 | aliasing detected ~ Royal Herbalist|ALL|15a|nonfoil|English||common||8 -> ALL|15b|nonfoil|English| | 0.2
Goblin Recruiter [Anthologies] | Near Mint | MTG-ATH-014-XUQTOJTSG2-1 | landed on another printing: ATH 14 on Goblin Recruiter|ATH|38|nonfoil -> ATH|38|nonfoil|English| | 11.8
Ley Weaver [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-021-F-AQDOEAL1S | landed on another printing: LARP 21 on Ley Weaver|PBBD|21s|foil -> PBBD|21s|foil|English|datestamped+prerelease+setpromo | 2.2
Samite Alchemist [Homelands] | Near Mint | MTG-HML-013-89LKWKKMBK-1 | several printings fit: HML 13 -> HML|13a|nonfoil|English| | 0.2
Noble Steeds [Alliances] | Near Mint | MTG-ALL-141-YPV7ZDQZDG-1 | aliasing detected ~ Noble Steeds|ALL|11a|nonfoil|English||common||8183 -> ALL|11b|nonfoil|English| | 0.2
Elvish Scout [Fallen Empires] | Near Mint | MTG-FEM-UNWIVAUGPQ-1 | several printings fit: FEM -> FEM|68a|nonfoil|English| | 0.2
Withered Wretch [Friday Night Magic 2003] Foil | Moderately Played Foil | MTG-FNM-F-TLFUTPSR7F-2 | landed on another printing: FNM on Withered Wretch|F03|12|foil -> F03|12|foil|English|fnm+tourney | 12.8
Pyrokinesis [Anthologies] | Near Mint | MTG-ATH-016-AW2SGGSS26-1 | landed on another printing: ATH 16 on Pyrokinesis|ATH|47|nonfoil -> ATH|47|nonfoil|English| | 4.7
False Demise (Underwater) [Alliances] | Near Mint | MTG-ALL-041-WSJIUUHB8F-1 | landed on another printing: ALL 41 on False Demise|ALL|27b|nonfoil -> ALL|27b|nonfoil|English| | 0.4
Gift of the Woods [Alliances] | Near Mint | MTG-ALL-074-B93OJV4AUV-1 | aliasing detected ~ Gift of the Woods|ALL|92a|nonfoil|English||common| -> ALL|92b|nonfoil|English| | 0.2
Swamp (354) [Ice Age] | Near Mint | MTG-ICE-354-PLRLYRJQF8-1 | landed on another printing: ICE 354 on Swamp|ICE|374|nonfoil -> ICE|374|nonfoil|English| | 0.9
Martyrdom [Alliances] | Near Mint | MTG-ALL-139-X5JSDJHTQP-1 | aliasing detected ~ Martyrdom|ALL|10a|nonfoil|English||common||4193|6a -> ALL|10a|nonfoil|English| | 0.5
Soltari Priest (Scholarship Series) [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-001-F-LG42RTETYK | landed on another printing: JSS 1 on Soltari Priest|PSUS|14|foil -> PSUS|14|foil|English|tourney | 5
Gorilla Chieftain (4 Gorillas) [Alliances] | Near Mint | MTG-ALL-078-IMYXT3AC3O-1 | landed on another printing: ALL 78 on Gorilla Chieftain|ALL|94b|nonfoi -> ALL|94b|nonfoil|English| | 0.2
Raging Goblin [Portal] | Near Mint | MTG-POR-5GF9AXAAUQ-1 | several printings fit: POR -> POR|145†|nonfoil|English| | 0.4
Memory Lapse [Version 2] [Homelands] | Near Mint | MTG-HML-032-XA3ZKCCM9F-1 | several printings fit: HML 32 -> HML|32b|nonfoil|English| | 0.4
Errand of Duty (Page Holding Sword) [Alliances] | Near Mint | MTG-ALL-128-T0C2YEMC4T-1 | landed on another printing: ALL 128 on Errand of Duty|ALL|2a|nonfoil -> ALL|2a|nonfoil|English| | 0.3
Carapace [Version 2] [Homelands] | Near Mint | MTG-HML-055-T8PSIB3XDU-1 | landed on another printing: HML 55 on Carapace|5ED|281|nonfoil -> HML|84b|nonfoil|English| | 0.3
Veteran's Voice [Alliances] | Near Mint | MTG-ALL-124-VRAJL8HGRS-1 | aliasing detected ~ Veteran's Voice|ALL|84a|nonfoil|English||common||8 -> ALL|84b|nonfoil|English| | 0.3
Island (B) (178) [Fourth Edition] | Near Mint | MTG-4ED-178-QCRMXKHTUM-1 | unknown variant -> 4ED|368|nonfoil|English| | 0.5
Phyrexian Boon (Man Held Aloft) [Alliances] | Near Mint | MTG-ALL-023-WCNM38VPR1-1 | landed on another printing: ALL 23 on Phyrexian Boon|ALL|58b|nonfoil -> ALL|58b|nonfoil|English| | 0.2
Timberwatch Elf [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-FMWPKX4FBN-1 | landed on another printing: DD3 on Timberwatch Elf|EVG|13|nonfoil -> EVG|13|nonfoil|English| | 2.6
Anaconda [Portal] | Near Mint | MTG-POR-R7JRES2GHI-1 | several printings fit: POR -> POR|158†|nonfoil|English| | 0.4
Elite Cat Warrior [Portal] | Near Mint | MTG-POR-NBORMYLDRT-1 | several printings fit: POR -> POR|163†|nonfoil|English| | 0.3
Aesthir Glider [Anthologies] | Near Mint | MTG-ATH-019-QLYSSSZC9O-1 | landed on another printing: ATH 19 on Aesthir Glider|ATH|67|nonfoil -> ATH|67|nonfoil|English| | 0.4
Kjeldoran Escort [Alliances] | Near Mint | MTG-ALL-134-5JZQ1GCQYK-1 | aliasing detected ~ Kjeldoran Escort|ALL|7a|nonfoil|English||common||8 -> ALL|7b|nonfoil|English| | 0.2
Bestial Fury [Alliances] | Near Mint | MTG-ALL-100-GJMRY6KQTH-1 | aliasing detected ~ Bestial Fury|ALL|67a|nonfoil|English||common||8180 -> ALL|67b|nonfoil|English| | 0.2
Slith Firewalker (Junior Series Europe) [Junior Series Europe] Foil | Near Mint Foil | MTG-JSS-001-F-1XHWZOVYPN | landed on another printing: JSS 1 on Slith Firewalker|PJSE|1E05|foil -> PJSE|1E05|foil|English|tourney | 1.2
Elite Cat Warrior (Flavor Text) [Portal] | Near Mint | MTG-POR-TS74OS6QLN-1 | several printings fit: Elite Cat Warrior|POR|163|nonfoil -> POR|163|nonfoil|English| | 0.3
War Elephant [Arabian Nights] | Near Mint | MTG-ARN-N4TDFYOX93-1 | several printings fit: ARN -> ARN|11|nonfoil|English| | 5
Revenant [Stronghold Promos] | Near Mint | MTG-PRE-002-E0ZIFMJAMO-1 | landed on another printing:  2 on Revenant|PSTH|68|nonfoil -> PSTH|68|nonfoil|English|datestamped+prerelease | 5.7
Twilight Shepherd [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-GEVJA4BBMI-1 | landed on another printing: DD3 on Twilight Shepherd|DVD|11|nonfoil -> DVD|11|nonfoil|English| | 0.9
Snuff Out [Duel Decks Anthology: Garruk vs. Liliana] | Near Mint | MTG-DD3-EA15SSURDK-1 | landed on another printing: DD3 on Snuff Out|GVL|53|nonfoil -> GVL|53|nonfoil|English| | 14.3
Soldier Token (Theros) [League Tokens 2013] | Near Mint | MTG-LEP-001-5JBGRSD4UU-1 | landed on another printing: LEP 1 on Soldier|L13|4|nonfoil -> L13|4|nonfoil|English|instore+league+token | 20.1
Forest (330) [Ice Age] | Near Mint | MTG-ICE-330-NKPELDEXRI-1 | landed on another printing: ICE 330 on Forest|ICE|382|nonfoil -> ICE|382|nonfoil|English| | 0.7
Life // Death [Friday Night Magic 2006] Foil | Moderately Played Foil | MTG-FNM-F-G8FGTLJAZA-2 | landed on another printing: FNM on Life // Death|F06|11a|foil -> F06|11a|foil|English|fnm+tourney | 7.2
Fyndhorn Druid [Alliances] | Near Mint | MTG-ALL-071-RF7JHHPEEF-1 | aliasing detected ~ Fyndhorn Druid|ALL|90a|nonfoil|English||common||41 -> ALL|90a|nonfoil|English| | 0.2
Sacred Mesa [Anthologies] | Near Mint | MTG-ATH-047-RHBRQAXHNY-1 | landed on another printing: ATH 47 on Sacred Mesa|ATH|13|nonfoil -> ATH|13|nonfoil|English| | 0.6
Insidious Bookworms (Single) [Alliances] | Near Mint | MTG-ALL-013-59TNDUZYPF-1 | landed on another printing: ALL 13 on Insidious Bookworms|ALL|51b|nonf -> ALL|51b|nonfoil|English| | 0.2
Swamp (C) (191) [Fourth Edition] | Moderately Played | MTG-4ED-191-BB4DBKOXRB-2 | unknown variant -> 4ED|372|nonfoil|English| | 0.4
Monstrous Hound [Exodus Promos] | Moderately Played | MTG-PRE-003-OI6A9KKFFM-2 | landed on another printing:  3 on Monstrous Hound|PEXO|89|nonfoil -> PEXO|89|nonfoil|English|datestamped+prerelease | 0.6
Elvish Ranger (Male) [Alliances] | Near Mint | MTG-ALL-068-GJKGV692GO-1 | landed on another printing: ALL 68 on Elvish Ranger|ALL|88b|nonfoil -> ALL|88b|nonfoil|English| | 0.2
Undergrowth [Alliances] | Near Mint | MTG-ALL-088-P1JLG6EDHF-1 | aliasing detected ~ Undergrowth|ALL|102a|nonfoil|English||common||8185 -> ALL|102b|nonfoil|English| | 0.2
Plains (343) [Ice Age] | Near Mint | MTG-ICE-343-MLIKRUNAII-1 | landed on another printing: ICE 343 on Plains|ICE|364|nonfoil -> ICE|364|nonfoil|English| | 1
Snapping Drake [Portal] | Near Mint | MTG-POR-D9JNNUQGPH-1 | several printings fit: POR -> POR|67|nonfoil|English| | 0.2
Mesa Falcon [Homelands] | Near Mint | MTG-HML-010-ZD2UWIDAFD-1 | several printings fit: HML 10 -> HML|10a|nonfoil|English| | 0.2
Feast or Famine (Falling into Pit) [Alliances] | Near Mint | MTG-ALL-009-R7NGFYPIY2-1 | landed on another printing: ALL 9 on Feast or Famine|ALL|49a|nonfoil -> ALL|49a|nonfoil|English| | 0.2
Aysen Bureaucrats [Version 2] [Homelands] | Near Mint | MTG-HML-2IUFY3MXQX-1 | several printings fit: HML -> HML|3b|nonfoil|English| | 0.2
Seal of Cleansing [Friday Night Magic 2005] Foil | Near Mint Foil | MTG-FNM-F-KR3EXKEBIT-1 | landed on another printing: FNM on Seal of Cleansing|F05|2|foil -> F05|2|foil|English|fnm+tourney | 8.4
Aliban's Tower [Homelands] | Near Mint | MTG-HML-AQK8QSIZGI-1 | several printings fit: HML -> HML|61a|nonfoil|English| | 0.2
Giant Growth (Junior Super Series) [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-001-F-OON0RZAEFA | landed on another printing: JSS 1 on Giant Growth|PSUS|8|foil -> PSUS|8|foil|English|tourney | 3.9
Awesome Presence [Alliances] | Near Mint | MTG-ALL-ULEXRZYCOZ-1 | several printings fit: ALL -> ALL|23a|nonfoil|English| | 0.2
Swamp (163) [Portal Second Age] | Near Mint | MTG-P02-163-IMJTQJLURD-1 | landed on another printing: P02 163 on Swamp|P02|157|nonfoil -> P02|157|nonfoil|English| | 1.7
Island (336) [Ice Age] | Near Mint | MTG-ICE-336-X7AJTM1Y1N-1 | landed on another printing: ICE 336 on Island|ICE|370|nonfoil -> ICE|370|nonfoil|English| | 0.6
Thopter Pie Network [Happy Holidays] Foil | Near Mint Foil | MTG-SPECIAL-001-F-JOP2MA | landed on another printing: SPECIAL 1 on Thopter Pie Network|HHO|16|fo -> HHO|16|foil|English|datestamped+event | 55
Lightning Rift [Friday Night Magic 2004] Foil | Near Mint Foil | MTG-FNM-F-KOP84UF6HW-1 | landed on another printing: FNM on Lightning Rift|F04|5|foil -> F04|5|foil|English|fnm+tourney | 3.6
Ihsan's Shade [Anthologies] | Near Mint | MTG-ATH-010-810ZYMXIMI-1 | landed on another printing: ATH 10 on Ihsan's Shade|ATH|25|nonfoil -> ATH|25|nonfoil|English| | 0.3
Reprisal (Green Monster) [Alliances] | Near Mint | MTG-ALL-145-U1M9BVTYLX-1 | landed on another printing: ALL 145 on Reprisal|ALL|13b|nonfoil -> ALL|13b|nonfoil|English| | 0.2
Willow Faerie [Homelands] | Near Mint | MTG-HML-099-2IF8GDDE9Y-1 | several printings fit: HML 99 -> HML|99a|nonfoil|English| | 0.3
Swamp (A) (192) [Fourth Edition] | Moderately Played | MTG-4ED-192-TX9MNEQAEG-2 | unknown variant -> 4ED|370|nonfoil|English| | 0.4
Soldevi Sentry (Close-Up) [Alliances] | Near Mint | MTG-ALL-176-6LLV9RBMSB-1 | landed on another printing: ALL 176 on Soldevi Sentry|ALL|132a|nonfoil -> ALL|132a|nonfoil|English| | 0.3
Warrior's Charge (Flavor Text) [Portal] | Near Mint | MTG-POR-OVBVRFH7JM-1 | several printings fit: Warrior's Charge|POR|38|nonfoil -> POR|38|nonfoil|English| | 0.2
Djinn Illuminatus [Guildpact Promos] Foil | Moderately Played Foil | MTG-PRE-028-F-ULSZGD5UJT | landed on another printing:  28 on Djinn Illuminatus|PGPT|142★|foil -> PGPT|142★|foil|English|datestamped+prerelease | 0.8
Slate of Ancestry [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-NYML2OYEDR-1 | landed on another printing: DD3 on Slate of Ancestry|EVG|25|nonfoil -> EVG|25|nonfoil|English| | 0.9
Ambush Party [Homelands] | Near Mint | MTG-HML-8WFUJQJFUY-1 | several printings fit: HML -> HML|63a|nonfoil|English| | 0.2
Anaba Bodyguard [Homelands] | Near Mint | MTG-HML-SXME5JXFCG-1 | several printings fit: HML -> HML|66a|nonfoil|English| | 0.2
Casting of Bones (Hooded Figure) [Alliances] | Near Mint | MTG-ALL-003-EOZ1VNQCE8-1 | landed on another printing: ALL 3 on Casting of Bones|ALL|44b|nonfoil -> ALL|44b|nonfoil|English| | 0.3
Lobotomy [Friday Night Magic 2006] Foil | Near Mint Foil | MTG-FNM-F-MCSRLSCZXB-1 | landed on another printing: FNM on Lobotomy|F06|4|foil -> F06|4|foil|English|fnm+tourney | 1.3
Flowstone Wall [Nemesis] | Near Mint | MTG-NMS-080-O2VVHSTIKD-1 | landed on another printing: NMS 80 on Flowstone Wall|NEM|86|nonfoil -> NEM|86|nonfoil|English| | 0.2
Flowstone Wall [Nemesis] | Near Mint Foil | MTG-NMS-080-O2VVHSTIKD-4 | landed on another printing: NMS 80 on Flowstone Wall|NEM|86|foil -> NEM|86|foil|English| | 0.5
Forest (151) [Portal Second Age] | Near Mint | MTG-P02-151-5DHZQ9ZWGD-1 | landed on another printing: P02 151 on Forest|P02|163|nonfoil -> P02|163|nonfoil|English| | 1.6
Watchwolf [Friday Night Magic 2009] Foil | Near Mint Foil | MTG-FNM-F-R4YYXUIFW7-1 | landed on another printing: FNM on Watchwolf|F09|9|foil -> F09|9|foil|English|fnm+tourney | 1.7
Plains (161) [Portal Second Age] | Near Mint | MTG-P02-161-402CZCNPBE-1 | landed on another printing: P02 161 on Plains|P02|152|nonfoil -> P02|152|nonfoil|English| | 0.8
Errand of Duty [Alliances] | Near Mint | MTG-ALL-128-WHS1DCBYRI-1 | aliasing detected ~ Errand of Duty|ALL|2a|nonfoil|English||common||818 -> ALL|2b|nonfoil|English| | 0.3
Jalum Tome [Anthologies] | Near Mint | MTG-ATH-049-5DZ4VUXH1X-1 | landed on another printing: ATH 49 on Jalum Tome|ATH|68|nonfoil -> ATH|68|nonfoil|English| | 0.4
Stormblood Berserker [DCI Promos] | Near Mint | MTG-GAME-156-WYQZDK3AQT- | landed on another printing: GAME 156 on Stormblood Berserker|DCI|79|no -> DCI|79|nonfoil|English|gameday | 0.4
Silver Knight [Friday Night Magic 2004] Foil | Near Mint Foil | MTG-FNM-F-ANPXI91HHJ-1 | landed on another printing: FNM on Silver Knight|F04|3|foil -> F04|3|foil|English|fnm+tourney | 7.9
Terrain Generator [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-FTCTEEUTK0-1 | landed on another printing: DD3 on Terrain Generator|JVC|29|nonfoil -> JVC|29|nonfoil|English| | 2.5
Astrolabe [Alliances] | Near Mint | MTG-ALL-160-M0ZRACN3E9-1 | aliasing detected ~ Astrolabe|ALL|118a|nonfoil|English||common||81804| -> ALL|118b|nonfoil|English| | 0.2
Dwarven Trader [Version 2] [Homelands] | Near Mint | MTG-HML-ZAIVCK0W0V-1 | several printings fit: HML -> HML|72b|nonfoil|English| | 0.4
Stone-Tongue Basilisk (Arabic) [Odyssey Promos] Foil | Near Mint Foil | MTG-PRE-015-F-UWJRLPNIIU | landed on another printing:  15 on Stone-Tongue Basilisk|PODY|276|foil -> PODY|276|foil|Arabic|datestamped+prerelease | 58.6
Mountain (159) [Portal Second Age] | Near Mint | MTG-P02-159-F1MRYKHQM6-1 | landed on another printing: P02 159 on Mountain|P02|162|nonfoil -> P02|162|nonfoil|English| | 4.4
Volcanic Hammer (Junior Super Series) [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-001-F-ENANWBHTGK | landed on another printing: JSS 1 on Volcanic Hammer|PSUS|7|foil -> PSUS|7|foil|English|tourney | 4.7
Kird Ape [Friday Night Magic 2005] Foil | Near Mint Foil | MTG-FNM-F-BRJTLABGPM-1 | landed on another printing: FNM on Kird Ape|F05|9|foil -> F05|9|foil|English|fnm+tourney | 5.4
Ineffable Blessing (C) [Unstable] | Near Mint | MTG-UST-113-ZJ1CG7YCW3-1 | several printings fit: UST 113 -> UST|113c|nonfoil|English| | 1.3
Ineffable Blessing (C) [Unstable] | Near Mint Foil | MTG-UST-113-ZJ1CG7YCW3-4 | several printings fit: UST 113 -> UST|113c|foil|English| | 5.1
Aysen Bureaucrats [Homelands] | Near Mint | MTG-HML-TAIHHQKJTU-1 | several printings fit: HML -> HML|3a|nonfoil|English| | 0.2
Yavimaya Ancients (Rearing Horse) [Alliances] | Near Mint | MTG-ALL-092-KWSCCVL6JJ-1 | landed on another printing: ALL 92 on Yavimaya Ancients|ALL|104b|nonfo -> ALL|104b|nonfoil|English| | 0.2
Thrull Token [Duel Decks Anthology: Divine vs. Demonic Tokens] | Near Mint | MTG-DD3-FDWUEUAG3W-1 | landed on another printing: DD3 on Thrull|TDVD|7|nonfoil -> TDVD|7|nonfoil|English|token | 2.5
Warrior's Charge [Portal] | Near Mint | MTG-POR-RB5IYGKEKL-1 | several printings fit: POR -> POR|38†|nonfoil|English| | 0.2
Storm Shaman (Male) [Alliances] | Near Mint | MTG-ALL-119-N55XQJLL4E-1 | landed on another printing: ALL 119 on Storm Shaman|ALL|81a|nonfoil -> ALL|81a|nonfoil|English| | 0.2
Poison Counter Token [Mirrodin Besieged Tokens] | Near Mint | MTG-MBS-HAI9GFI2YR-1 | landed on another printing: MBS on Poison Counter|TMBS|6|nonfoil -> TMBS|6|nonfoil|English|setpromo+token | 0.4
Elven Fortress [Fallen Empires] | Near Mint | MTG-FEM-0CB9CENSPB-1 | several printings fit: FEM -> FEM|65a|nonfoil|English| | 0.2
Veteran's Voice (Side-by-side) [Alliances] | Near Mint | MTG-ALL-124-U3EZIADBLE-1 | landed on another printing: ALL 124 on Veteran's Voice|ALL|84a|nonfoil -> ALL|84a|nonfoil|English| | 0.3
Yavimaya Ancients [Alliances] | Near Mint | MTG-ALL-092-5AO19IXKJV-1 | aliasing detected ~ Yavimaya Ancients|ALL|104a|nonfoil|English||common -> ALL|104a|nonfoil|English| | 0.2
Vengevine [World Magic Cup Qualifiers] Foil | Moderately Played Foil | MTG-WMCQ-001-F-JBPZZBJSP | landed on another printing: WMCQ 1 on Vengevine|WMC|2013|foil -> WMC|2013|foil|English|tourney | 12.8
Voice of the Woods [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-RGIO5HRSTX-1 | landed on another printing: DD3 on Voice of the Woods|EVG|14|nonfoil -> EVG|14|nonfoil|English| | 0.5
Soldevi Heretic [Alliances] | Near Mint | MTG-ALL-050-T7ACS5RL8C-1 | aliasing detected ~ Soldevi Heretic|ALL|33a|nonfoil|English||common||8 -> ALL|33b|nonfoil|English| | 0.2
Nafs Asp [Arabian Nights] | Near Mint | MTG-ARN-UC2QF61KZE-1 | several printings fit: ARN -> ARN|52|nonfoil|English| | 4
Serra Angel [Anthologies] | Near Mint | MTG-ATH-057-YWRDHHCDO2-1 | landed on another printing: ATH 57 on Serra Angel|ATH|15|nonfoil -> ATH|15|nonfoil|English| | 1.5
Balduvian Horde [World Championship Promos] Foil | Near Mint Foil | MTG-UMP-167-F-SIOEBCTYRL | landed on another printing: UMP 167 on Balduvian Horde|PWOR|1|foil -> PWOR|1|foil|English|datestamped+tourney | 15.7
Dry Spell [Version 2] [Homelands] | Near Mint | MTG-HML-ESVCZJN0B4-1 | several printings fit: HML -> HML|46b|nonfoil|English| | 0.2
Skyship Weatherlight (Alt. Art Foil) [Planeshift] | Near Mint Foil | MTG-PLS-135-907DHEC37G-4 | landed on another printing: PLS 135 on Skyship Weatherlight|PLS|133★|f -> PLS|133★|foil|English| | 324.6
Phantasmal Fiend (Close-up) [Alliances] | Near Mint | MTG-ALL-021-O00JK7ZGQO-1 | landed on another printing: ALL 21 on Phantasmal Fiend|ALL|57a|nonfoil -> ALL|57a|nonfoil|English| | 0.2
Very Cryptic Command (A) [Unstable] | Near Mint | MTG-UST-049-RQ60GXTCX3-1 | several printings fit: UST 49 -> UST|49a|nonfoil|English| | 1.6
Undergrowth (Holding Axe) [Alliances] | Near Mint | MTG-ALL-088-2X09MW6QCS-1 | landed on another printing: ALL 88 on Undergrowth|ALL|102a|nonfoil -> ALL|102a|nonfoil|English| | 0.3
Chakram Slinger [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-16S-F-UYFB7EA6B | landed on another printing: LARP 16s on Chakram Slinger|PBBD|16s|foil -> PBBD|16s|foil|English|datestamped+prerelease+setpromo | 0.2
Carrier Pigeons (Hand) [Alliances] | Near Mint | MTG-ALL-126-BFYZMTNTVQ-1 | landed on another printing: ALL 126 on Carrier Pigeons|ALL|1b|nonfoil -> ALL|1b|nonfoil|English| | 0.2
Soldevi Steam Beast [Alliances] | Near Mint | MTG-ALL-178-DTYXBPQD1P-1 | aliasing detected ~ Soldevi Steam Beast|ALL|133a|nonfoil|English||comm -> ALL|133a|nonfoil|English| | 0.3
Order of the Ebon Hand [Fallen Empires] | Near Mint | MTG-FEM-2IPEM2XMJZ-1 | several printings fit: FEM -> FEM|42a|nonfoil|English| | 0.3
False Demise (Cave-in) [Alliances] | Near Mint | MTG-ALL-041-FMYSESL9RQ-1 | landed on another printing: ALL 41 on False Demise|ALL|27a|nonfoil -> ALL|27a|nonfoil|English| | 0.3
Hasran Ogress [Arabian Nights] | Near Mint | MTG-ARN-GW1MACP0YL-1 | several printings fit: ARN -> ARN|27|nonfoil|English| | 3.5
Folk of An-Havva [Homelands] | Near Mint | MTG-HML-BPFWUOVO8A-1 | several printings fit: HML -> HML|87a|nonfoil|English| | 0.2
Cloud Pirates [Portal] | Near Mint | MTG-POR-SYAF3EOJQI-1 | several printings fit: POR -> POR|46|nonfoil|English| | 1.9
Resurrection [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-4GGMDK90FQ-1 | landed on another printing: FNM on Resurrection|F08|6|foil -> F08|6|foil|English|fnm+tourney | 3.2
Foresight (White Dress) [Alliances] | Near Mint | MTG-ALL-044-RQXWDSKBIL-1 | landed on another printing: ALL 44 on Foresight|ALL|29a|nonfoil -> ALL|29a|nonfoil|English| | 0.2
Storm Crow (Flying Right) [Alliances] | Near Mint | MTG-ALL-055-ZFBQV1GBQC-1 | landed on another printing: ALL 55 on Storm Crow|ALL|36a|nonfoil -> ALL|36a|nonfoil|English| | 0.2
Soul Collector [Scourge Promos] Foil | Near Mint Foil | MTG-PRE-020-F-KJGYELG4RH | landed on another printing:  20 on Soul Collector|PSCG|74|foil -> PSCG|74|foil|English|datestamped+prerelease | 6.1
Assassin Token [Duel Decks: Jace vs. Vraska Tokens] | Near Mint | MTG-DDM-0T1-QXN52XUUFC-1 | landed on another printing: DDM on Assassin|TDDM|1|nonfoil -> TDDM|1|nonfoil|English|setpromo+token | 0.2
Hungry Mist [Version 2] [Homelands] | Near Mint | MTG-HML-088-ZBB8LZXEDC-1 | several printings fit: HML 88 -> HML|88b|nonfoil|English| | 0.2
Plains (C) (295) [Revised Edition] | Near Mint | MTG-3ED-295-K2Z24S2RX2-1 | unknown variant -> 3ED|294|nonfoil|English| | 0.4
Questing Phelddagrif (Greek) [Planeshift Promos] Foil | Near Mint Foil | MTG-PRE-119-F-JEBRD1SOQD | landed on another printing:  119 -> PPLS|119|foil|Ancient Greek|datestamped+prerelease | 56.2
Corrupt (IDW Comics 2013) [IDW Comics Inserts] | Near Mint | MTG-MEDIA-P12-UN4FHCJXEJ | landed on another printing: MEDIA P12 on Corrupt|PIDW|12|nonfoil -> PIDW|12|nonfoil|English|mediainsert | 8.4
Foresight [Alliances] | Near Mint | MTG-ALL-044-R3VHTYK443-1 | aliasing detected ~ Foresight|ALL|29a|nonfoil|English||common||81821|a -> ALL|29b|nonfoil|English| | 0.2
Taste of Paradise [Alliances] | Near Mint | MTG-ALL-085-MKNJAKG8WM-1 | aliasing detected ~ Taste of Paradise|ALL|100a|nonfoil|English||common -> ALL|100b|nonfoil|English| | 0.2
Quirion Ranger [Friday Night Magic 2001] Foil | Near Mint Foil | MTG-FNM-F-9QLBBCQ4S1-1 | landed on another printing: FNM on Quirion Ranger|F01|9|foil -> F01|9|foil|English|fnm+tourney | 212.9
Armored Pegasus [Portal] | Near Mint | MTG-POR-2DZPP8MMFI-1 | several printings fit: POR -> POR|6|nonfoil|English| | 0.2
Kjeldoran Pride (Bear) [Alliances] | Near Mint | MTG-ALL-137-HTXWRY5YMS-1 | landed on another printing: ALL 137 on Kjeldoran Pride|ALL|9b|nonfoil -> ALL|9b|nonfoil|English| | 0.3
Quicksilver Dragon [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-1ZRSIWLQEY-1 | landed on another printing: DD3 on Quicksilver Dragon|JVC|19|nonfoil -> JVC|19|nonfoil|English| | 0.4
Squadron Hawk [Friday Night Magic 2011] Foil | Lightly Played Foil | MTG-FNM-F-HYKFZV3GQX-4 | landed on another printing: FNM on Squadron Hawk|F11|5|foil -> F11|5|foil|English|fnm+tourney | 3.7
Armor Thrull [Fallen Empires] | Near Mint | MTG-FEM-PGY0ILK1WT-1 | several printings fit: FEM -> FEM|33a|nonfoil|English| | 0.2
Forest (152) [Portal Second Age] | Near Mint | MTG-P02-152-SZTAR648AH-1 | landed on another printing: P02 152 on Forest|P02|164|nonfoil -> P02|164|nonfoil|English| | 1
Skirk Fire Marshal [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-AAAPE1XIEY-1 | landed on another printing: DD3 on Skirk Fire Marshal|EVG|50|nonfoil -> EVG|50|nonfoil|English| | 3.4
Enslaved Scout [Alliances] | Near Mint | MTG-ALL-105-AAFJNFTCAM-1 | aliasing detected ~ Enslaved Scout|ALL|71a|nonfoil|English||common||41 -> ALL|71b|nonfoil|English| | 0.2
Isochron Scepter [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-HB4SAGTQV6-1 | landed on another printing: FNM on Isochron Scepter|F08|11|foil -> F08|11|foil|English|fnm+tourney | 64.8
Forest (153) [Portal Second Age] | Near Mint | MTG-P02-153-H3FLSOJMAE-1 | landed on another printing: P02 153 on Forest|P02|165|nonfoil -> P02|165|nonfoil|English| | 1.2
Swamp Mosquito (Brown Trees) [Alliances] | Near Mint | MTG-ALL-031-50IJUEPKAT-1 | landed on another printing: ALL 31 on Swamp Mosquito|ALL|63b|nonfoil -> ALL|63b|nonfoil|English| | 0.2
Everythingamajig (C) [Unstable] | Near Mint | MTG-UST-147-NK72YNDL9S-1 | several printings fit: UST 147 -> UST|147c|nonfoil|English| | 1.1
Elvish Ranger (Female) [Alliances] | Near Mint | MTG-ALL-068-7XNKW6PNZ0-1 | landed on another printing: ALL 68 on Elvish Ranger|ALL|88a|nonfoil -> ALL|88a|nonfoil|English| | 0.9
Swamp (164) [Portal Second Age] | Near Mint | MTG-P02-164-KKWDVUROTK-1 | landed on another printing: P02 164 on Swamp|P02|158|nonfoil -> P02|158|nonfoil|English| | 4.2
Deadly Insect (Bird) [Alliances] | Near Mint | MTG-ALL-065-MEJQZ1OLTR-1 | landed on another printing: ALL 65 on Deadly Insect|ALL|86a|nonfoil -> ALL|86a|nonfoil|English| | 0.3
Island (A) (179) [Fourth Edition] | Moderately Played | MTG-4ED-179-PYK24MDJ0T-2 | unknown variant -> 4ED|367|nonfoil|English| | 0.4
Siege-Gang Commander [Duel Decks Anthology: Elves vs. Goblins] Foil | Near Mint Foil | MTG-DD3-F-O6APMALELH-1 | landed on another printing: DD3 on Siege-Gang Commander|EVG|32|foil -> EVG|32|foil|English| | 0.6
Promise of Power [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-FWPFOPHFTJ-1 | landed on another printing: DD3 on Promise of Power|DVD|54|nonfoil -> DVD|54|nonfoil|English| | 0.7
Merseine [Fallen Empires] | Near Mint | MTG-FEM-FXHPGJBFMM-1 | several printings fit: FEM -> FEM|23a|nonfoil|English| | 0.2
Rukh Egg [Arabian Nights] | Near Mint | MTG-ARN-BIX1XZW7T2-1 | several printings fit: ARN -> ARN|43|nonfoil|English| | 18.8
Forest (329) [Ice Age] | Near Mint | MTG-ICE-329-4BMRI8YO6T-1 | landed on another printing: ICE 329 on Forest|ICE|381|nonfoil -> ICE|381|nonfoil|English| | 1.2
Forest (C) (285) [Revised Edition] | Heavily Played | MTG-3ED-285-P3WDXXWGKE-3 | unknown variant -> 3ED|306|nonfoil|English| | 0.3
Everythingamajig (B) [Unstable] | Near Mint | MTG-UST-147-XCBJZLMROY-1 | several printings fit: UST 147 -> UST|147b|nonfoil|English| | 1.2
Icatian Moneychanger [Fallen Empires] | Near Mint | MTG-FEM-SVAEATDBEZ-1 | several printings fit: FEM -> FEM|10a|nonfoil|English| | 0.3
Lightning Dragon [Urza's Saga Promos] Foil | Near Mint Foil | MTG-PRE-004-F-I5CKZMFZAE | landed on another printing:  4 on Lightning Dragon|PUSG|202|foil -> PUSG|202|foil|English|datestamped+prerelease | 300
Stench of Decay [Alliances] | Near Mint | MTG-ALL-028-QCTOIIKFN2-1 | aliasing detected ~ Stench of Decay|ALL|61a|nonfoil|English||common||8 -> ALL|61b|nonfoil|English| | 0.2
Lim-Dul's High Guard (Red Armor) [Alliances] | Near Mint | MTG-ALL-018-H7WCEEWDRS-1 | landed on another printing: ALL 18 on Lim-Dûl's High Guard|ALL|55a|non -> ALL|55a|nonfoil|English| | 0.3
Varchild's Crusader (Castle) [Alliances] | Near Mint | MTG-ALL-121-MLRXICZLP3-1 | landed on another printing: ALL 121 on Varchild's Crusader|ALL|82a|non -> ALL|82a|nonfoil|English| | 0.3
Armageddon [Anthologies] | Near Mint | MTG-ATH-046-TC4A4QKODS-1 | landed on another printing: ATH 46 on Armageddon|ATH|1|nonfoil -> ATH|1|nonfoil|English| | 13.4
Viscerid Armor [Alliances] | Near Mint | MTG-ALL-061-PJDQSNNJIC-1 | aliasing detected ~ Viscerid Armor|ALL|41a|nonfoil|English||common||81 -> ALL|41b|nonfoil|English| | 0.2
Reef Pirates [Homelands] | Near Mint | MTG-HML-036-TCJ7RKGIOK-1 | several printings fit: HML 36 -> HML|36b|nonfoil|English| | 0.2
Taste of Paradise (Holding Fruit) [Alliances] | Near Mint | MTG-ALL-085-KEZ4VYX3HK-1 | landed on another printing: ALL 85 on Taste of Paradise|ALL|100a|nonfo -> ALL|100a|nonfoil|English| | 0.2
Lightning Hounds [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-201A-F-TOPIBRJ | landed on another printing: MEDIA 201a on Lightning Hounds|PMEI|2000-1 -> PMEI|2000-1|foil|English|mediainsert | 0.7
Astrolabe (Globe) [Alliances] | Near Mint | MTG-ALL-160-JG57IHEGQC-1 | landed on another printing: ALL 160 on Astrolabe|ALL|118a|nonfoil -> ALL|118a|nonfoil|English| | 0.3
Phyrexian Boon [Alliances] | Near Mint | MTG-ALL-023-16SJXA8AQG-1 | aliasing detected ~ Phyrexian Boon|ALL|58a|nonfoil|English||common||42 -> ALL|58a|nonfoil|English| | 0.2
Rhox War Monk [Friday Night Magic 2011] Foil | Near Mint Foil | MTG-FNM-F-AL6UZ86NGY-1 | landed on another printing: FNM on Rhox War Monk|F11|6|foil -> F11|6|foil|English|fnm+tourney | 0.5
Giant Albatross [Homelands] | Near Mint | MTG-HML-027-7DDSSDYQA9-1 | several printings fit: HML 27 -> HML|27a|nonfoil|English| | 0.2
Ineffable Blessing (D) [Unstable] | Near Mint | MTG-UST-113-3X16F5TEKO-1 | several printings fit: UST 113 -> UST|113d|nonfoil|English| | 1.1
Myr Enforcer [Friday Night Magic 2009] Foil | Near Mint Foil | MTG-FNM-F-IYVDP9BF40-1 | landed on another printing: FNM on Myr Enforcer|F09|2|foil -> F09|2|foil|English|fnm+tourney | 14
Sly Spy (F) [Unstable] | Near Mint | MTG-UST-067-KW9HIA8TPB-1 | several printings fit: UST 67 -> UST|67f|nonfoil|English| | 0.9
Mountain (157) [Portal Second Age] | Near Mint | MTG-P02-157-3B23MNQR1U-1 | landed on another printing: P02 157 on Mountain|P02|160|nonfoil -> P02|160|nonfoil|English| | 0.5
Zombie Wizard Token [Alara Reborn Tokens] | Near Mint | MTG-ARB-8KRGHBXICR-1 | landed on another printing: ARB on Zombie Wizard|TARB|4|nonfoil -> TARB|4|nonfoil|English|setpromo+token | 0.8
Soldevi Sentry [Alliances] | Near Mint | MTG-ALL-176-HPMFHEFMHK-1 | aliasing detected ~ Soldevi Sentry|ALL|132a|nonfoil|English||common||8 -> ALL|132b|nonfoil|English| | 0.2
Ineffable Blessing (A) [Unstable] | Near Mint Foil | MTG-UST-113-FP9OQYDAAG-4 | several printings fit: UST 113 -> UST|113a|foil|English| | 2.7
Magma Jet [Friday Night Magic 2009] Foil | Near Mint Foil | MTG-FNM-F-EYZQ8DPJEV-1 | landed on another printing: FNM on Magma Jet|F09|1|foil -> F09|1|foil|English|fnm+tourney | 0.5
Snapcaster Mage [Pro Tour Promos] Foil | Near Mint Foil | MTG-PTP-001-F-BXILTTR1V1 | landed on another printing: PTP 1 on Snapcaster Mage|PPRO|2016|foil -> PPRO|2016|foil|English|tourney | 39.6
Gorilla Shaman (Holding Baby) [Alliances] | Near Mint | MTG-ALL-107-AUXDRC8YJK-1 | landed on another printing: ALL 107 on Gorilla Shaman|ALL|72b|nonfoil -> ALL|72b|nonfoil|English| | 0.4
Knight Token [League Tokens 2012] | Near Mint | MTG-LEP-001-ZXRFOKVS1I-1 | landed on another printing: LEP 1 on Knight|L12|2|nonfoil -> L12|2|nonfoil|English|instore+league+token | 3.1
Rakdos Pit Dragon [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-HOEFGBROFR-1 | landed on another printing: DD3 on Rakdos Pit Dragon|JVC|44|nonfoil -> JVC|44|nonfoil|English| | 0.3
Reinforcements (Line-up) [Alliances] | Near Mint | MTG-ALL-143-NBASBUFPNA-1 | landed on another printing: ALL 143 on Reinforcements|ALL|12b|nonfoil -> ALL|12b|nonfoil|English| | 0.3
Swamp (165) [Portal Second Age] | Near Mint | MTG-P02-165-6CUKLUFTJJ-1 | landed on another printing: P02 165 on Swamp|P02|159|nonfoil -> P02|159|nonfoil|English| | 1.9
Vodalian Mage [Fallen Empires] | Near Mint | MTG-FEM-0BIKLTFUU9-1 | several printings fit: FEM -> FEM|30a|nonfoil|English| | 0.2
Dark Maze [Homelands] | Near Mint | MTG-HML-EOGMCOPM8S-1 | several printings fit: HML -> HML|25a|nonfoil|English| | 0.2
Scragnoth [Friday Night Magic 2003] Foil | Near Mint Foil | MTG-FNM-F-YFFFNAYBYM-1 | landed on another printing: FNM on Scragnoth|F03|7|foil -> F03|7|foil|English|fnm+tourney | 4.3
Pillar of Flame [Friday Night Magic 2012] Foil | Near Mint Foil | MTG-FNM-F-IDA1P4DTFG-1 | landed on another printing: FNM on Pillar of Flame|F12|11|foil -> F12|11|foil|English|fnm+tourney | 0.4
Luminous Angel [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-I6O16ZA9X2-1 | landed on another printing: DD3 on Luminous Angel|DVD|12|nonfoil -> DVD|12|nonfoil|English| | 1.1
Feral Shadow [Portal] | Near Mint | MTG-POR-SIB2HIYFX7-1 | several printings fit: POR -> POR|93|nonfoil|English| | 0.2
Anaba Shaman [Homelands] | Near Mint | MTG-HML-FBK76WGLGT-1 | several printings fit: HML -> HML|67a|nonfoil|English| | 0.2
Everythingamajig (D) [Unstable] | Near Mint | MTG-UST-147-2NVZDCDMRK-1 | several printings fit: UST 147 -> UST|147d|nonfoil|English| | 1.3
Ajani Vengeant [Shards of Alara Promos] Foil | Near Mint Foil | MTG-LARP-154-F-MTLGCVZFL | landed on another printing: LARP 154 on Ajani Vengeant|PALA|154★|foil -> PALA|154★|foil|English|datestamped+prerelease | 2.1
Reiver Demon [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-GHZL6BNCX3-1 | landed on another printing: DD3 on Reiver Demon|DVD|43|nonfoil -> DVD|43|nonfoil|English| | 1
Raging Kavu (Latin) [Invasion Promos] Foil | Near Mint Foil | MTG-PRE-262-F-NSO93DX9P2 | landed on another printing:  262 -> PINV|262|foil|Latin|datestamped+prerelease | 15.2
Memoricide [Scars of Mirrodin Promos] Foil | Near Mint Foil | MTG-BABP-029-F-I5XF3XYGD | landed on another printing: BABP 29 on Memoricide|PSOM|69★|foil -> PSOM|69★|foil|English|buyabox+setpromo | 0.6
Fevered Strength (Foaming at Mouth) [Alliances] | Near Mint | MTG-ALL-011-TKDAJB9FEG-1 | landed on another printing: ALL 11 on Fevered Strength|ALL|50b|nonfoil -> ALL|50b|nonfoil|English| | 0.2
Teetering Peaks [Friday Night Magic 2011] Foil | Near Mint Foil | MTG-FNM-F-SHE8HJ7X9E-1 | landed on another printing: FNM on Teetering Peaks|F11|9|foil -> F11|9|foil|English|fnm+tourney | 0.7
El-Hajjaj [Fourth Edition] | Near Mint | MTG-4ED-018-PFZUEF5JAG-1 | landed on another printing: 4ED 18 on El-Hajjâj|4ED|134|nonfoil -> 4ED|134|nonfoil|English| | 0.4
Righteous Cause [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-NDYRS8IB7M-1 | landed on another printing: DD3 on Righteous Cause|DVD|22|nonfoil -> DVD|22|nonfoil|English| | 0.6
Scent of Cinder [Media and Collaboration Promos] | Near Mint | MTG-MEDIA-96A-G4MD0XHAGV | landed on another printing: MEDIA 96a on Scent of Cinder|PMEI|1999-1|n -> PMEI|1999-1|nonfoil|English|mediainsert | 7
Kjeldoran Pride (Eagle) [Alliances] | Near Mint | MTG-ALL-137-GX0DFHM8TY-1 | landed on another printing: ALL 137 on Kjeldoran Pride|ALL|9a|nonfoil -> ALL|9a|nonfoil|English| | 0.2
Laquatus's Champion (Russian) [Torment Promos] Foil | Near Mint Foil | MTG-PRE-067-F-YNJU7POFUL | landed on another printing:  67 -> PTOR|67|foil|Russian|datestamped+prerelease | 16.2
Dark Maze [Version 2] [Homelands] | Near Mint | MTG-HML-Q9LTDVA1DM-1 | several printings fit: HML -> HML|25b|nonfoil|English| | 0.2
Remand [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-DRVUXSQVCZ-1 | landed on another printing: FNM on Remand|F08|1|foil -> F08|1|foil|English|fnm+tourney | 15.5
Soldevi Heretic (Blue Robe) [Alliances] | Near Mint | MTG-ALL-050-SVCUUTPTIV-1 | landed on another printing: ALL 50 on Soldevi Heretic|ALL|33a|nonfoil -> ALL|33a|nonfoil|English| | 0.2
Gush [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-T5GZEXCSXQ-1 | landed on another printing: DD3 on Gush|JVC|27|nonfoil -> JVC|27|nonfoil|English| | 3.6
Aliban's Tower [Version 2] [Homelands] | Near Mint | MTG-HML-077-QCW16AMPRR-1 | aliasing detected ~ Aliban's Tower|HML|61a|nonfoil|English||common||44 -> HML|61b|nonfoil|English| | 0.2
Varchild's Crusader [Alliances] | Near Mint | MTG-ALL-121-8ADMQ0GAAC-1 | aliasing detected ~ Varchild's Crusader|ALL|82a|nonfoil|English||commo -> ALL|82b|nonfoil|English| | 0.2
Homarid [Fallen Empires] | Near Mint | MTG-FEM-B6FEG8THDZ-1 | several printings fit: FEM -> FEM|19a|nonfoil|English| | 0.2
Reinforcements (Orc) [Alliances] | Near Mint | MTG-ALL-143-YT5NVMNICG-1 | landed on another printing: ALL 143 on Reinforcements|ALL|12a|nonfoil -> ALL|12a|nonfoil|English| | 0.2
Soul of Ravnica [Duels of the Planeswalkers 2015 Promos] Foil | Near Mint Foil | MTG-MEDIA-078-F-JZWCCMOJ | landed on another printing: MEDIA 78 on Soul of Ravnica|PDP15|1|foil -> PDP15|1|foil|English|duels | 0.3
Agent of Stromgald [Alliances] | Near Mint | MTG-ALL-095-2B8CGWU1YN-1 | aliasing detected ~ Agent of Stromgald|ALL|64a|nonfoil|English||common -> ALL|64b|nonfoil|English| | 0.2
Beast Token (3/3) [Duel Decks: Garruk vs. Liliana Tokens] | Near Mint | MTG-DDD-0T1-MH6HFQFB6S-1 | unknown variant -> TDDD|T1|nonfoil|English|setpromo+token | 1.7
Viscerid Armor (Crashing Wave) [Alliances] | Near Mint | MTG-ALL-061-SGBCE1ROLQ-1 | landed on another printing: ALL 61 on Viscerid Armor|ALL|41a|nonfoil -> ALL|41a|nonfoil|English| | 0.2
Shrink [Version 2] [Homelands] | Near Mint | MTG-HML-097-UOFUUOIT5E-1 | several printings fit: HML 97 -> HML|97b|nonfoil|English| | 0.2
Gift of the Woods (Girl/Lynx) [Alliances] | Near Mint | MTG-ALL-074-JVPWQMS92T-1 | landed on another printing: ALL 74 on Gift of the Woods|ALL|92a|nonfoi -> ALL|92a|nonfoil|English| | 0.3
Elemental Shaman Token [Duel Decks: Jace vs. Chandra Tokens] | Near Mint | MTG-DD2-0T1-1R7XHWZIHE-1 | landed on another printing: DD2 on Elemental Shaman|TDD2|1|nonfoil -> TDD2|1|nonfoil|English|setpromo+token | 0.4
Balduvian War-Makers [Alliances] | Near Mint | MTG-ALL-098-EOQMEUQDW8-1 | aliasing detected ~ Balduvian War-Makers|ALL|66a|nonfoil|English||comm -> ALL|66b|nonfoil|English| | 0.2
Wild Aesthir [Alliances] | Near Mint | MTG-ALL-155-DME5M3A4HC-1 | aliasing detected ~ Wild Aesthir|ALL|21a|nonfoil|English||common||8186 -> ALL|21a|nonfoil|English| | 0.2
Forest (B) (175) [Fourth Edition] | Heavily Played | MTG-4ED-175-SCKNNEWWAG-3 | unknown variant -> 4ED|377|nonfoil|English| | 0.3
Swamp (355) [Ice Age] | Near Mint | MTG-ICE-355-EWGM1JWIPW-1 | landed on another printing: ICE 355 on Swamp|ICE|375|nonfoil -> ICE|375|nonfoil|English| | 0.8
Mishra's Toy Workshop [Happy Holidays] Foil | Near Mint Foil | MTG-SPECIAL-001-F-FSJGOQ | landed on another printing: SPECIAL 1 on Mishra's Toy Workshop|HHO|14| -> HHO|14|foil|English|datestamped+event | 66.1
Fishliver Oil [Arabian Nights] | Near Mint | MTG-ARN-7I8CLF2HJ8-1 | several printings fit: ARN -> ARN|13|nonfoil|English| | 4.8
Serrated Arrows [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-4MEWJWTYIE-1 | landed on another printing: FNM on Serrated Arrows|F08|10|foil -> F08|10|foil|English|fnm+tourney | 2.6
Plains (344) [Ice Age] | Near Mint | MTG-ICE-344-GSSGTYTP6S-1 | landed on another printing: ICE 344 on Plains|ICE|365|nonfoil -> ICE|365|nonfoil|English| | 0.7
Krosan Tusker [Friday Night Magic 2003] Foil | Near Mint Foil | MTG-FNM-F-CKM3ARU8A4-1 | landed on another printing: FNM on Krosan Tusker|F03|11|foil -> F03|11|foil|English|fnm+tourney | 3.9
Storm Crow [Portal] | Near Mint | MTG-POR-REZ4RPZQZ5-1 | several printings fit: POR -> POR|69|nonfoil|English| | 0.3
Elvish Hunter [Fallen Empires] | Near Mint | MTG-FEM-KIAJKSC5QG-1 | several printings fit: FEM -> FEM|67a|nonfoil|English| | 0.2
Everythingamajig (A) [Unstable] | Near Mint | MTG-UST-147-M8ETBFHH85-1 | several printings fit: UST 147 -> UST|147a|nonfoil|English| | 4.9
Everythingamajig (A) [Unstable] | Near Mint Foil | MTG-UST-147-M8ETBFHH85-4 | several printings fit: UST 147 -> UST|147a|foil|English| | 5.5
Gorilla War Cry [Alliances] | Near Mint | MTG-ALL-109-SMF3LOPWS7-1 | aliasing detected ~ Gorilla War Cry|ALL|73a|nonfoil|English||common||8 -> ALL|73b|nonfoil|English| | 0.3
Voidmage Husher (IDW Comics 2013) [IDW Comics Inserts] | Moderately Played | MTG-MEDIA-P10-EBXABAVNSQ | landed on another printing: MEDIA P10 on Voidmage Husher|PIDW|10|nonfo -> PIDW|10|nonfoil|English|mediainsert | 1.1
Heedless One [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-RCXHMIYHGS-1 | landed on another printing: DD3 on Heedless One|EVG|7|nonfoil -> EVG|7|nonfoil|English| | 1.4
Reckless One [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-0RDW8KFFKO-1 | landed on another printing: DD3 on Reckless One|EVG|48|nonfoil -> EVG|48|nonfoil|English| | 2.2
Kuro, Pitlord [Duel Decks Anthology: Divine vs. Demonic] | Near Mint | MTG-DD3-3XUER3H3CG-1 | landed on another printing: DD3 on Kuro, Pitlord|DVD|44|nonfoil -> DVD|44|nonfoil|English| | 0.5
Giant Albatross [Version 2] [Homelands] | Near Mint | MTG-HML-027-JFDX58DHMW-1 | several printings fit: HML 27 -> HML|27b|nonfoil|English| | 0.2
Ophidian [Friday Night Magic 2001] Foil | Near Mint Foil | MTG-FNM-F-N1JC962AOS-1 | landed on another printing: FNM on Ophidian|F01|7|foil -> F01|7|foil|English|fnm+tourney | 6.8
Lat-Nam's Legacy (Scroll) [Alliances] | Near Mint | MTG-ALL-046-PZRXBHGEZE-1 | landed on another printing: ALL 46 on Lat-Nam's Legacy|ALL|30a|nonfoil -> ALL|30a|nonfoil|English| | 0.3
Gorilla Berserkers (Closed Mouth) [Alliances] | Near Mint | MTG-ALL-076-U4B4RBPLM6-1 | landed on another printing: ALL 76 on Gorilla Berserkers|ALL|93b|nonfo -> ALL|93b|nonfoil|English| | 0.2
Goblin Ringleader [Friday Night Magic 2007] Foil | Near Mint Foil | MTG-FNM-F-798BD1MXQH-1 | landed on another printing: FNM on Goblin Ringleader|F07|8|foil -> F07|8|foil|English|fnm+tourney | 6
Searing Spear [Friday Night Magic 2013] Foil | Near Mint Foil | MTG-FNM-F-TPOUS7UDU5-1 | landed on another printing: FNM on Searing Spear|F13|1|foil -> F13|1|foil|English|fnm+tourney | 0.5
Trade Caravan [Homelands] | Near Mint | MTG-HML-MAWEE89SVA-1 | several printings fit: HML -> HML|19a|nonfoil|English| | 0.2
Goblin Legionnaire [Friday Night Magic 2007] Foil | Near Mint Foil | MTG-FNM-F-V5CDB3ZSTS-1 | landed on another printing: FNM on Goblin Legionnaire|F07|6|foil -> F07|6|foil|English|fnm+tourney | 0.8
Qasali Pridemage [Friday Night Magic 2010] Foil | Near Mint Foil | MTG-FNM-F-IU7EJI5U6C-1 | landed on another printing: FNM on Qasali Pridemage|F10|9|foil -> F10|9|foil|English|fnm+tourney | 3
Carnophage [Friday Night Magic 2001] Foil | Near Mint Foil | MTG-FNM-005-F-ES6RLDJVMR | landed on another printing: FNM 5 on Carnophage|F01|10|foil -> F01|10|foil|English|fnm+tourney | 45
Chandra's Fury [URL/Convention Promos] Foil | Near Mint Foil | MTG-MEDIA-2013-F-QRC0CES | landed on another printing: MEDIA 2013 on Chandra's Fury|PURL|5|foil -> PURL|5|foil|English|convention | 23.2
Phyrexian War Beast [Alliances] | Near Mint | MTG-ALL-170-EKJEQ38JRK-1 | aliasing detected ~ Phyrexian War Beast|ALL|127a|nonfoil|English||comm -> ALL|127a|nonfoil|English| | 0.3
Phyrexian War Beast (Facing Right) [Alliances] | Near Mint | MTG-ALL-170-HTRYPOY35U-1 | landed on another printing: ALL 170 on Phyrexian War Beast|ALL|127b|no -> ALL|127b|nonfoil|English| | 0.2
Casting of Bones [Alliances] | Near Mint | MTG-ALL-003-NLAZOSCMTQ-1 | aliasing detected ~ Casting of Bones|ALL|44a|nonfoil|English||common|| -> ALL|44a|nonfoil|English| | 0.3
Izzet Charm [Friday Night Magic 2013] Foil | Near Mint Foil | MTG-FNM-F-HIE5EODT1T-1 | landed on another printing: FNM on Izzet Charm|F13|6|foil -> F13|6|foil|English|fnm+tourney | 1.5
Pendelhaven [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-6A0Q8BGM7Y-1 | landed on another printing: FNM on Pendelhaven|F08|5|foil -> F08|5|foil|English|fnm+tourney | 6.2
Ib Halfheart, Goblin Tactician [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-HIELBGV3KU-1 | landed on another printing: DD3 on Ib Halfheart, Goblin Tactician|EVG| -> EVG|43|nonfoil|English| | 1
Ambush Party [Version 2] [Homelands] | Near Mint | MTG-HML-080-TS1DQCITJ6-1 | landed on another printing: HML 80 on Ambush Party|5ED|208|nonfoil -> HML|63b|nonfoil|English| | 0.2
Enslaved Scout (Horses) [Alliances] | Near Mint | MTG-ALL-105-ADJJD6T5LY-1 | landed on another printing: ALL 105 on Enslaved Scout|ALL|71a|nonfoil -> ALL|71a|nonfoil|English| | 0.2
Savage Twister [Mirage] | Near Mint | MTG-MIR-NA66IJMWXJ-1 | several printings fit: MIR -> MIR|280|nonfoil|English| | 0.3
Labyrinth Minotaur [Homelands] | Near Mint | MTG-HML-030-CPT1VZFDBD-1 | several printings fit: HML 30 -> HML|30a|nonfoil|English| | 0.3
Okaun, Eye of Chaos [Battlebond Promos] Foil | Near Mint Foil | MTG-LARP-006-F-QDVKDASVQ | landed on another printing: LARP 6 on Okaun, Eye of Chaos|PBBD|6s|foil -> PBBD|6s|foil|English|datestamped+prerelease+setpromo | 49.8
Island (334) [Ice Age] | Near Mint | MTG-ICE-334-TTNF9OSA02-1 | landed on another printing: ICE 334 on Island|ICE|368|nonfoil -> ICE|368|nonfoil|English| | 0.9
Hostility [Duel Decks Anthology: Jace vs. Chandra] | Near Mint | MTG-DD3-WTAGM4WMTK-1 | landed on another printing: DD3 on Hostility|JVC|48|nonfoil -> JVC|48|nonfoil|English| | 0.4
Feast of the Unicorn [Version 2] [Homelands] | Near Mint | MTG-HML-YIM2GHKGDL-1 | several printings fit: HML -> HML|47b|nonfoil|English| | 0.3
Blaze (Flavor Text) [Portal] | Near Mint | MTG-POR-I6YHBDAMEZ-1 | several printings fit: Blaze|POR|118|nonfoil -> POR|118|nonfoil|English| | 0.4
Centaur Token [Judge Gift Cards 2012] | Near Mint | MTG-JDG-001-ARK8QZGYVP-1 | landed on another printing: JDG 1 on Centaur|J12|9|nonfoil -> J12|9|nonfoil|English|judgegift+token | 1.2
Sparksmith [Friday Night Magic 2003] Foil | Near Mint Foil | MTG-FNM-F-Y9QDCFPWIQ-1 | landed on another printing: FNM on Sparksmith|F03|10|foil -> F03|10|foil|English|fnm+tourney | 4.3
Plains (Dragon's Maze) (1) [Dragon's Maze Promos] Foil | Near Mint Foil | MTG-PRE-001-F-TTABMYLNAC | landed on another printing:  1 -> PDGM|157★|foil|English|datestamped+prerelease+setpromo | 0.5
Feast or Famine (Knife) [Alliances] | Near Mint | MTG-ALL-009-BU8GATFINZ-1 | landed on another printing: ALL 9 on Feast or Famine|ALL|49b|nonfoil -> ALL|49b|nonfoil|English| | 0.2
Piety [Arabian Nights] | Near Mint | MTG-ARN-ON8JXPJVFZ-1 | several printings fit: ARN -> ARN|8|nonfoil|English| | 3.3
Plains (162) [Portal Second Age] | Near Mint | MTG-P02-162-LSH41MO5KD-1 | landed on another printing: P02 162 on Plains|P02|153|nonfoil -> P02|153|nonfoil|English| | 3.2
Fyndhorn Druid (Facing Right) [Alliances] | Near Mint | MTG-ALL-071-0WCA4EGPRQ-1 | landed on another printing: ALL 71 on Fyndhorn Druid|ALL|90b|nonfoil -> ALL|90b|nonfoil|English| | 0.2
Tectonic Edge [Friday Night Magic 2012] Foil | Near Mint Foil | MTG-FNM-F-XPKU4IR9LE-1 | landed on another printing: FNM on Tectonic Edge|F12|3|foil -> F12|3|foil|English|fnm+tourney | 1.2
Serra Avatar [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-045-F-FIU0B1FLXX | landed on another printing: JSS 45 on Serra Avatar|PSUS|2|foil -> PSUS|2|foil|English|tourney | 49
Fleshbag Marauder [Duel Decks Anthology: Garruk vs. Liliana] | Near Mint | MTG-DD3-MG9NID4WY1-1 | landed on another printing: DD3 on Fleshbag Marauder|GVL|38|nonfoil -> GVL|38|nonfoil|English| | 0.5
Moorish Cavalry [Arabian Nights] | Near Mint | MTG-ARN-Z3FVU8RBXC-1 | several printings fit: ARN -> ARN|7|nonfoil|English| | 5.7
Shrapnel Blast [Friday Night Magic 2008] Foil | Near Mint Foil | MTG-FNM-F-SQNETR1RWV-1 | landed on another printing: FNM on Shrapnel Blast|F08|12|foil -> F08|12|foil|English|fnm+tourney | 3.1
Icatian Infantry [Fallen Empires] | Near Mint | MTG-FEM-AFD6TARRMZ-1 | several printings fit: FEM -> FEM|7a|nonfoil|English| | 0.2
Stench of Decay (Red Flower) [Alliances] | Near Mint | MTG-ALL-028-OJHVH0IFQU-1 | landed on another printing: ALL 28 on Stench of Decay|ALL|61a|nonfoil -> ALL|61a|nonfoil|English| | 0.2
Progenitus [Grand Prix Promos] Foil | Near Mint Foil | MTG-GPP-001-F-NGU77FMMFQ | landed on another printing: GPP 1 on Progenitus|PGPX|2017|foil -> PGPX|2017|foil|English|tourney | 2.8
Forest (328) [Ice Age] | Near Mint | MTG-ICE-328-2GFXN53HCA-1 | landed on another printing: ICE 328 on Forest|ICE|380|nonfoil -> ICE|380|nonfoil|English| | 0.7
Wellwisher [Duel Decks Anthology: Elves vs. Goblins] | Near Mint | MTG-DD3-NP8GLUOKCL-1 | landed on another printing: DD3 on Wellwisher|EVG|15|nonfoil -> EVG|15|nonfoil|English| | 3
Warleader's Helix [Friday Night Magic 2014] Foil | Near Mint Foil | MTG-FNM-F-CXKARMZL95-1 | landed on another printing: FNM on Warleader's Helix|F14|1|foil -> F14|1|foil|English|fnm+tourney | 0.5
Abbey Matron [Version 2] [Homelands] | Near Mint | MTG-HML-103-G35H6NZW7T-1 | aliasing detected ~ Abbey Matron|HML|2a|nonfoil|English||common||4436| -> HML|2b|nonfoil|English| | 0.2
Trade Caravan [Version 2] [Homelands] | Near Mint | MTG-HML-NNFGR2SQG8-1 | several printings fit: HML -> HML|19b|nonfoil|English| | 0.2
Raging Goblin (Flavor Text) [Portal] | Near Mint | MTG-POR-N19RGIEAWL-1 | several printings fit: Raging Goblin|POR|145|nonfoil -> POR|145|nonfoil|English| | 0.4
Wild Aesthir (Blue Mountains) [Alliances] | Near Mint | MTG-ALL-155-JNHTEHCRBP-1 | landed on another printing: ALL 155 on Wild Aesthir|ALL|21b|nonfoil -> ALL|21b|nonfoil|English| | 0.2
Emblem - Dack Fayden [Mythic Edition Tokens] | Near Mint | MTG-MED2-0R2-SI1CJIDTUA- | unknown card name -> TMED|R2|nonfoil|English|token | 2.6
Emblem - Teferi, Hero of Dominaria [Mythic Edition Tokens] | Near Mint | MTG-MED-0G7-BPFREXBMEB-1 | unknown card name -> TMED|G7|nonfoil|English|token | 11.4
Construct Token (003) [Mythic Edition Tokens] | Near Mint | MTG-MED-0G3-0UPZ2HY1IH-1 | unknown variant -> TMED|G3|nonfoil|English|token | 2.4
Arcbound Ravager [Pro Tour Promos] Foil | Near Mint | MTG-WMCQ-001-F-1J52ARM0T | landed on another printing: WMCQ 1 on Arcbound Ravager|PPRO|2019|foil -> PPRO|2019|foil|English|tourney | 13
Island (2) [Grand Prix Promos] Foil | Near Mint Foil | MTG-GPP-002-F-BRXSUFHENQ | landed on another printing: GPP 2 on Island|PGPX|2018b|foil -> PGPX|2018b|foil|English|tourney | 3.4
Mountain (4) [Grand Prix Promos] Foil | Near Mint Foil | MTG-GPP-004-F-6SU4AGCWPN | landed on another printing: GPP 4 on Mountain|PGPX|2018d|foil -> PGPX|2018d|foil|English|tourney | 2.7
Plains (1) [Grand Prix Promos] Foil | Near Mint Foil | MTG-GPP-001-F-BL8CIEH4HQ | landed on another printing: GPP 1 on Plains|PGPX|2018a|foil -> PGPX|2018a|foil|English|tourney | 3.9
Swamp (3) [Grand Prix Promos] Foil | Near Mint | MTG-GPP-003-F-COXT4SRTAY | landed on another printing: GPP 3 on Swamp|PGPX|2018c|foil -> PGPX|2018c|foil|English|tourney | 5.1
Island - Dimir (A01) [GRN Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-A01-F-GHEKSYVBG | landed on another printing: LARP A1 on Island|PRWK|A01|foil -> PRWK|A01|foil|English| | 1.8
Island - Izzet (A03) [GRN Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-A03-F-OQGCLIFQZ | landed on another printing: LARP A3 on Island|PRWK|A03|foil -> PRWK|A03|foil|English| | 2.5
Mountain - Izzet (A04) [GRN Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-004-F-SYXFUXBJL | landed on another printing: LARP 4 on Mountain|PRWK|A04|foil -> PRWK|A04|foil|English| | 3.3
Mountain - Boros (A07) [GRN Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-007-F-ZIH4LT3ZC | landed on another printing: LARP 7 on Mountain|PRWK|A07|foil -> PRWK|A07|foil|English| | 3.5
Island - Azorius (B02) [RNA Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-B02-F-0G16QVEYD | landed on another printing: LARP B2 on Island|PRW2|B02|foil -> PRW2|B02|foil|English| | 3.5
Mountain - Rakdos (B06) [RNA Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-006-F-A9RRLSI9T | landed on another printing: LARP 6 on Mountain|PRW2|B06|foil -> PRW2|B06|foil|English| | 2.6
Plains - Azorius (B01) [RNA Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-B01-F-EOVIFJZBK | landed on another printing: LARP B1 on Plains|PRW2|B01|foil -> PRW2|B01|foil|English| | 2.3
Swamp - Rakdos (B05) [RNA Ravnica Weekend] Foil | Near Mint Foil | MTG-LARP-005-F-YYSBZ31YG | landed on another printing: LARP 5 on Swamp|PRW2|B05|foil -> PRW2|B05|foil|English| | 5.7
Stealer of Secrets (2014 Convention Promo) [URL/Convention Promos] Foil | Near Mint Foil | MTG-MEDIA-2014-F-M8SLLKX | landed on another printing: MEDIA 2014 on Stealer of Secrets|PURL|7|fo -> PURL|7|foil|English|convention | 3.5
Lu Bu, Master-at-Arms (Japan 4/29/99) [Portal: Three Kingdoms Promos] | Near Mint | MTG-PRE-115-AO5NLQKRNC-1 | several printings fit:  115 -> PPTK|115a|nonfoil|English|datestamped+prerelease | 52.4
Dovin, Hand of Control (JP Alternate Art) [War of the Spark Promos] Foil | Near Mint Foil | MTG-PRE-229S★-F-9K1LLKVB | landed on another printing:  229s★ -> PWAR|229s★|foil|Japanese|datestamped+jpwalker+prerelease+setpromo | 9.99
Davriel, Rogue Shadowmage (JP Alternate Art) [War of the Spark Promos] Foil | Near Mint Foil | MTG-PRE-83S★-F-5Y5H8XPMH | landed on another printing:  83s★ -> PWAR|83s★|foil|Japanese|datestamped+jpwalker+prerelease+setpromo | 48
Forest (Skyward) - 1999 Matt Linde (TMP) [World Championship Decks 1999] | Lightly Played | MTG-WCD-GBB2VTTXDX-4 | several printings fit: Forest|WC99|ml347a|nonfoil -> WC99|ml347a|nonfoil|English| | 0.8
Vengeful Dreams - 2003 Daniel Zink (TOR) [World Championship Decks 2003] | Near Mint | MTG-WCD-AOMLSS7WP7-1 | several printings fit: Vengeful Dreams|WC03|dz21|nonfoil -> WC03|dz21|nonfoil|English| | 0.5
Mountain (B) (IE) (287) [Intl. Collectors' Edition] | Near Mint | MTG-IED-287-NE3TQVOHS4-1 | unknown variant -> CEI|298|nonfoil|English| | 5
Forest (B) (IE) (281) [Intl. Collectors' Edition] | Near Mint | MTG-IED-281-DR1PEKFUKH-1 | unknown variant -> CEI|301|nonfoil|English| | 2.8
Swamp (C) (IE) (297) [Intl. Collectors' Edition] | Near Mint | MTG-IED-297-JAD8CJACAF-1 | unknown variant -> CEI|296|nonfoil|English| | 5
Island (C) (IE) (285) [Intl. Collectors' Edition] | Near Mint | MTG-IED-285-9VJJIWDM88-1 | unknown variant -> CEI|293|nonfoil|English| | 7
Island (B) (IE) (284) [Intl. Collectors' Edition] | Near Mint | MTG-IED-284-0OBUNZVFHH-1 | unknown variant -> CEI|292|nonfoil|English| | 5
Elvish Champion (Junior APAC Series) [Junior APAC Series] Foil | Near Mint Foil | MTG-JSS-002-F-8KHTOZGGPM | landed on another printing: JSS 2 on Elvish Champion|PJAS|2U08|foil -> PJAS|2U08|foil|English|tourney | 379.9
Colossification [Ikoria: Lair of Behemoths] Foil | Near Mint Foil | MTG-UMP-364-F-21W0VTYJKU | landed on another printing: UMP 364 on Colossification|IKO|148|foil -> IKO|364|foil|English|bundle | 0.4
Wrath of God [Double Masters] Foil | Near Mint Foil | MTG-LARP-383-F-FAPOTFA3T | landed on another printing: LARP 383 on Wrath of God|2XM|39|foil -> 2XM|383|foil|English|buyabox+release | 3.6
Orah, Skyclave Hierophant (Extended Art) [Zendikar Rising] Foil | Near Mint Foil | MTG-BABP-385-F-JT4S28U4D | landed on another printing: BABP 385 on Orah, Skyclave Hierophant|ZNR| -> ZNR|385|foil|English|buyabox+extendedart | 0.4
Canopy Vista [Battle for Zendikar Promos] | Near Mint | MTG-PPKHM-MPSUVD8YMZ-1 | landed on another printing: PKHM on Canopy Vista|PBFZ|234p|nonfoil -> PBFZ|234p|nonfoil|English|planeswalkerstamped+promopack+setpromo+stamped | 2.4
Prairie Stream [Battle for Zendikar Promos] | Near Mint Foil | MTG-PPKHM-EFUFUCHYAN-4 | landed on another printing: PKHM on Prairie Stream|PBFZ|241p|foil -> PBFZ|241p|foil|English|planeswalkerstamped+promopack+setpromo+stamped | 3
Dragonsguard Elite (Extended Art) [Strixhaven: School of Mages] Foil | Near Mint Foil | MTG-BABP-376-F-8PAOVPMZB | landed on another printing: BABP 376 on Dragonsguard Elite|STX|316|foi -> STX|376|foil|English|buyabox+extendedart | 0.4
Arcane Teachings [The List] | Near Mint | MTG-LIST-78/143-WNVA915Y | several printings fit: PLST 78 -> PLST|JUD-78|nonfoil|English| | 0.3
Vorpal Sword (Extended Art) [Adventures in the Forgotten Realms] Foil | Near Mint Foil | MTG-BABP-396-F-8OXXQPBMR | landed on another printing: BABP 396 on Vorpal Sword|AFR|377|foil -> AFR|396|foil|English|buyabox+extendedart | 4.3
Stasis Snare [The List] | Near Mint | MTG-LIST-050/274-FU7IRO7 | several printings fit: PLST 50 -> PLST|PBFZ-50|nonfoil|English| | 0.3
Champion of the Perished (Extended Art) [Innistrad: Midnight Hunt] Foil | Near Mint Foil | MTG-BABP-385-F-BQ3WVQAUJ | landed on another printing: BABP 385 on Champion of the Perished|MID|3 -> MID|385|foil|English|buyabox+extendedart | 1.1
Royal Assassin (Junior Super Series) [Junior Super Series] Foil | Near Mint Foil | MTG-JSS-002-F-UEOIT5UOVT | landed on another printing: JSS 2 on Royal Assassin|PSUS|11|foil -> PSUS|11|foil|English|tourney | 46.4
Mind Stone (DCI) [Wizards Play Network 2021] Foil | Near Mint Foil | MTG-WPN-001-F-HPTWDQUPGQ | landed on another printing: WPN 1 on Mind Stone|PW21|5|foil -> PW21|5|foil|English|bringafriend+wizardsplaynetwork | 0.5
Geistlight Snare [Innistrad: Crimson Vow] Foil | Near Mint Foil | MTG-PLAY-405-F-QKUSQM3D5 | landed on another printing: PLAY 405 on Geistlight Snare|VOW|60|foil -> VOW|405|foil|English|playpromo | 0.3
Sigarda's Summons (VOW) [Innistrad: Crimson Vow] Foil | Near Mint Foil | MTG-UMP-404-F-YPP7MPJD73 | landed on another printing: UMP 404 on Sigarda's Summons|VOW|36|foil -> VOW|404|foil|English|bundle | 0.4
Dominating Vampire [Innistrad: Crimson Vow] Foil | Near Mint | MTG-PLAY-407-F-RK09ZANFD | landed on another printing: PLAY 407 on Dominating Vampire|VOW|154|foi -> VOW|407|foil|English|playpromo | 0.5
Dominating Vampire [Innistrad: Crimson Vow Promos] | Near Mint | MTG-PPNEO-MLMSHXRZDC-1 | landed on another printing: PNEO on Dominating Vampire|PVOW|154p|nonfo -> PVOW|154p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.4
Dominating Vampire [Innistrad: Crimson Vow Promos] | Near Mint Foil | MTG-PPNEO-MLMSHXRZDC-4 | landed on another printing: PNEO on Dominating Vampire|PVOW|154p|foil -> PVOW|154p|foil|English|planeswalkerstamped+promopack+stamped | 1.5
Last-Minute Chopping [Happy Holidays] Foil | Near Mint Foil | MTG-SPECIAL-001-F-RXLOEE | landed on another printing: SPECIAL 1 on Last-Minute Chopping|HHO|21|f -> HHO|21|foil|English|event | 32.5
Path of Ancestry [Love Your LGS 2021] | Near Mint Foil | MTG-MFP-001-GIUHDPJBKX-4 | landed on another printing: MFP 1 on Path of Ancestry|PLG21|C3|foil -> PLG21|C3|foil|English| | 6.9
Investigator's Journal [Innistrad: Crimson Vow Promos] | Near Mint Foil | MTG-PPNEO-NSM7A09XTC-4 | landed on another printing: PNEO on Investigator's Journal|PVOW|258p|f -> PVOW|258p|foil|English|planeswalkerstamped+promopack+stamped | 0.7
Voldaren Estate [Innistrad: Crimson Vow Promos] | Near Mint | MTG-PPNEO-R49N06MBP8-1 | landed on another printing: PNEO on Voldaren Estate|PVOW|267p|nonfoil -> PVOW|267p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.6
Voldaren Estate [Innistrad: Crimson Vow Promos] | Near Mint Foil | MTG-PPNEO-R49N06MBP8-4 | landed on another printing: PNEO on Voldaren Estate|PVOW|267p|foil -> PVOW|267p|foil|English|planeswalkerstamped+promopack+stamped | 0.8
The Mighty Will Fall (Archenemy: Nicol Bolas) [Archenemy: Nicol Bolas Schemes] | Near Mint | MTG-OVER-015-LTBN00WCWR- | landed on another printing: OVER 15 on The Mighty Will Fall|OE01|10★|n -> OE01|10★|nonfoil|English| | 1.9
Weathered Wayfarer [Double Masters 2022] Foil | Near Mint Foil | MTG-LARP-578-F-VH7ULJARP | landed on another printing: LARP 578 on Weathered Wayfarer|2X2|34|foil -> 2X2|578|foil|English|release | 3
Nykthos, Shrine to Nyx [Pro Tour Promos] | Near Mint | MTG-PTP-003-0U2YKASFLX-1 | landed on another printing: PTP 3 on Nykthos, Shrine to Nyx|PPRO|2022- -> PPRO|2022-3|nonfoil|English|tourney | 70.8
Nykthos, Shrine to Nyx [Pro Tour Promos] | Near Mint Foil | MTG-PTP-003-0U2YKASFLX-4 | landed on another printing: PTP 3 on Nykthos, Shrine to Nyx|PPRO|2022- -> PPRO|2022-3|foil|English|tourney | 275.2
Lava Spike [Pro Tour Promos] | Near Mint | MTG-PTP-001-QCEDFFTB59-1 | landed on another printing: PTP 1 on Lava Spike|PPRO|2022-1|nonfoil -> PPRO|2022-1|nonfoil|English|tourney | 0.7
Bone Shredder (2021 Novel Promo) [Media and Collaboration Promos] Foil | Near Mint | MTG-MEDIA-001-F-GZ2XS07H | landed on another printing: MEDIA 1 on Bone Shredder|PMEI|2025-16|foil -> PMEI|2021-2|foil|Japanese|mediainsert | 6.2
Costume Shop (2-3-6) [Unfinity] | Near Mint | MTG-UNF-206-CHLYNP6NG3-1 | several printings fit: UNF 206 -> UNF|206a|nonfoil|English| | 0.2
Costume Shop (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-CHLYNP6NG3-4 | several printings fit: UNF 206 -> UNF|206a|foil|English| | 0.4
Costume Shop (2-4-6) [Unfinity] | Near Mint | MTG-UNF-206-AKUOCOJYE9-1 | several printings fit: UNF 206 -> UNF|206b|nonfoil|English| | 0.2
Costume Shop (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-AKUOCOJYE9-4 | several printings fit: UNF 206 -> UNF|206b|foil|English| | 0.4
Costume Shop (2-5-6) [Unfinity] | Near Mint | MTG-UNF-206-8TLZ5WKLLU-1 | several printings fit: UNF 206 -> UNF|206c|nonfoil|English| | 0.2
Costume Shop (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-8TLZ5WKLLU-4 | several printings fit: UNF 206 -> UNF|206c|foil|English| | 0.2
Costume Shop (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-EFWLCVOGYV-4 | several printings fit: UNF 206 -> UNF|206d|foil|English| | 0.4
Costume Shop (3-5-6) [Unfinity] | Near Mint | MTG-UNF-206-QZBS6EBJCI-1 | several printings fit: UNF 206 -> UNF|206e|nonfoil|English| | 0.2
Costume Shop (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-QZBS6EBJCI-4 | several printings fit: UNF 206 -> UNF|206e|foil|English| | 0.3
Costume Shop (4-5-6) [Unfinity] | Near Mint | MTG-UNF-206-XLMJPGBTY9-1 | several printings fit: UNF 206 -> UNF|206f|nonfoil|English| | 0.2
Costume Shop (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-206-XLMJPGBTY9-4 | several printings fit: UNF 206 -> UNF|206f|foil|English| | 0.4
Drop Tower (2-3-6) [Unfinity] | Near Mint | MTG-UNF-209-1QYWOFYWVD-1 | several printings fit: UNF 209 -> UNF|209a|nonfoil|English| | 0.4
Drop Tower (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-1QYWOFYWVD-4 | several printings fit: UNF 209 -> UNF|209a|foil|English| | 0.4
Drop Tower (2-4-6) [Unfinity] | Near Mint | MTG-UNF-209-JIDW7Y08KN-1 | several printings fit: UNF 209 -> UNF|209b|nonfoil|English| | 0.2
Drop Tower (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-JIDW7Y08KN-4 | several printings fit: UNF 209 -> UNF|209b|foil|English| | 0.4
Drop Tower (2-5-6) [Unfinity] | Near Mint | MTG-UNF-209-UBINBURCHD-1 | several printings fit: UNF 209 -> UNF|209c|nonfoil|English| | 0.2
Drop Tower (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-UBINBURCHD-4 | several printings fit: UNF 209 -> UNF|209c|foil|English| | 0.4
Drop Tower (3-4-6) [Unfinity] | Near Mint | MTG-UNF-209-UIFB7DIBTQ-1 | several printings fit: UNF 209 -> UNF|209d|nonfoil|English| | 0.2
Drop Tower (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-UIFB7DIBTQ-4 | several printings fit: UNF 209 -> UNF|209d|foil|English| | 0.5
Drop Tower (3-5-6) [Unfinity] | Near Mint | MTG-UNF-209-BJITJGCWYA-1 | several printings fit: UNF 209 -> UNF|209e|nonfoil|English| | 0.2
Drop Tower (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-BJITJGCWYA-4 | several printings fit: UNF 209 -> UNF|209e|foil|English| | 0.4
Drop Tower (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-209-JKMHUNOVG8-4 | several printings fit: UNF 209 -> UNF|209f|foil|English| | 5.4
Foam Weapons Kiosk (2-6) [Unfinity] | Near Mint | MTG-UNF-211-AEELB3VZEG-1 | several printings fit: UNF 211 -> UNF|211a|nonfoil|English| | 0.2
Foam Weapons Kiosk (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-211-AEELB3VZEG-4 | several printings fit: UNF 211 -> UNF|211a|foil|English| | 0.4
Foam Weapons Kiosk (3-6) [Unfinity] | Near Mint | MTG-UNF-211-PXNOTZKCUA-1 | several printings fit: UNF 211 -> UNF|211b|nonfoil|English| | 0.2
Foam Weapons Kiosk (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-211-PXNOTZKCUA-4 | several printings fit: UNF 211 -> UNF|211b|foil|English| | 0.4
Foam Weapons Kiosk (4-6) [Unfinity] | Near Mint | MTG-UNF-211-6L6UHYL7YA-1 | several printings fit: UNF 211 -> UNF|211c|nonfoil|English| | 0.2
Foam Weapons Kiosk (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-211-6L6UHYL7YA-4 | several printings fit: UNF 211 -> UNF|211c|foil|English| | 0.4
Foam Weapons Kiosk (5-6) [Unfinity] | Near Mint | MTG-UNF-211-K2GUUDRFPG-1 | several printings fit: UNF 211 -> UNF|211d|nonfoil|English| | 0.2
Foam Weapons Kiosk (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-211-K2GUUDRFPG-4 | several printings fit: UNF 211 -> UNF|211d|foil|English| | 0.4
Gallery of Legends (3-6) [Unfinity] | Near Mint | MTG-UNF-213-OZSVOQ715H-1 | several printings fit: UNF 213 -> UNF|213a|nonfoil|English| | 0.3
Gallery of Legends (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-213-OZSVOQ715H-4 | several printings fit: UNF 213 -> UNF|213a|foil|English| | 0.5
Gallery of Legends (5-6) [Unfinity] | Near Mint | MTG-UNF-213-T8Z5SA2SYO-1 | several printings fit: UNF 213 -> UNF|213b|nonfoil|English| | 0.3
Gallery of Legends (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-213-T8Z5SA2SYO-4 | several printings fit: UNF 213 -> UNF|213b|foil|English| | 0.5
Guess Your Fate (2-3-4-6) [Unfinity] | Near Mint | MTG-UNF-215-AYEXWCKQMT-1 | several printings fit: UNF 215 -> UNF|215a|nonfoil|English| | 0.2
Guess Your Fate (2-3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-215-AYEXWCKQMT-4 | several printings fit: UNF 215 -> UNF|215a|foil|English| | 0.2
Guess Your Fate (2-3-5-6) [Unfinity] | Near Mint | MTG-UNF-215-4IYBF9HCR9-1 | several printings fit: UNF 215 -> UNF|215b|nonfoil|English| | 0.2
Guess Your Fate (2-3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-215-4IYBF9HCR9-4 | several printings fit: UNF 215 -> UNF|215b|foil|English| | 0.3
Guess Your Fate (2-4-5-6) [Unfinity] | Near Mint | MTG-UNF-215-NA5WD0QCKU-1 | several printings fit: UNF 215 -> UNF|215c|nonfoil|English| | 0.2
Guess Your Fate (2-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-215-NA5WD0QCKU-4 | several printings fit: UNF 215 -> UNF|215c|foil|English| | 0.2
Guess Your Fate (3-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-215-ETN5PVVUJF-4 | several printings fit: UNF 215 -> UNF|215d|foil|English| | 0.5
Spinny Ride (2-3-6) [Unfinity] | Near Mint | MTG-UNF-227-WILKGDPXWI-1 | several printings fit: UNF 227 -> UNF|227a|nonfoil|English| | 0.2
Spinny Ride (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-WILKGDPXWI-4 | several printings fit: UNF 227 -> UNF|227a|foil|English| | 0.6
Spinny Ride (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-SICAGB7PC8-4 | several printings fit: UNF 227 -> UNF|227b|foil|English| | 0.4
Spinny Ride (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-GON4MQUZ2H-4 | several printings fit: UNF 227 -> UNF|227c|foil|English| | 0.5
Spinny Ride (3-4-6) [Unfinity] | Near Mint | MTG-UNF-227-HH7WRWJZHV-1 | several printings fit: UNF 227 -> UNF|227d|nonfoil|English| | 0.2
Spinny Ride (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-HH7WRWJZHV-4 | several printings fit: UNF 227 -> UNF|227d|foil|English| | 0.3
Spinny Ride (3-5-6) [Unfinity] | Near Mint | MTG-UNF-227-99NAYKTERI-1 | several printings fit: UNF 227 -> UNF|227e|nonfoil|English| | 0.2
Spinny Ride (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-99NAYKTERI-4 | several printings fit: UNF 227 -> UNF|227e|foil|English| | 0.5
Spinny Ride (4-5-6) [Unfinity] | Near Mint | MTG-UNF-227-D2Q0SEPE4B-1 | several printings fit: UNF 227 -> UNF|227f|nonfoil|English| | 0.4
Spinny Ride (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-227-D2Q0SEPE4B-4 | several printings fit: UNF 227 -> UNF|227f|foil|English| | 0.5
Centrifuge (3-6) [Unfinity] | Near Mint | MTG-UNF-203-5801GSUXIM-1 | several printings fit: UNF 203 -> UNF|203a|nonfoil|English| | 0.3
Centrifuge (4-6) [Unfinity] | Near Mint | MTG-UNF-203-Q00LFCIQXV-1 | several printings fit: UNF 203 -> UNF|203b|nonfoil|English| | 0.3
Centrifuge (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-203-Q00LFCIQXV-4 | several printings fit: UNF 203 -> UNF|203b|foil|English| | 0.5
Dart Throw (2-3-4-6) [Unfinity] | Near Mint | MTG-UNF-208-KNMNIBY5B0-1 | several printings fit: UNF 208 -> UNF|208a|nonfoil|English| | 0.2
Dart Throw (2-3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-208-KNMNIBY5B0-4 | several printings fit: UNF 208 -> UNF|208a|foil|English| | 0.4
Dart Throw (2-3-5-6) [Unfinity] | Near Mint | MTG-UNF-208-AMA3ER2OM1-1 | several printings fit: UNF 208 -> UNF|208b|nonfoil|English| | 0.2
Dart Throw (2-3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-208-AMA3ER2OM1-4 | several printings fit: UNF 208 -> UNF|208b|foil|English| | 0.4
Fortune Teller (3-4-6) [Unfinity] | Near Mint | MTG-UNF-212-PC1EW2UW0M-1 | several printings fit: UNF 212 -> UNF|212d|nonfoil|English| | 0.2
Fortune Teller (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-PC1EW2UW0M-4 | several printings fit: UNF 212 -> UNF|212d|foil|English| | 0.3
Concession Stand (5-6) [Unfinity] | Near Mint | MTG-UNF-205-7IRVRRUHZM-1 | several printings fit: UNF 205 -> UNF|205d|nonfoil|English| | 0.2
Concession Stand (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-205-7IRVRRUHZM-4 | several printings fit: UNF 205 -> UNF|205d|foil|English| | 0.5
Fortune Teller (2-3-6) [Unfinity] | Near Mint | MTG-UNF-212-ZON6R28YIJ-1 | several printings fit: UNF 212 -> UNF|212a|nonfoil|English| | 0.2
Fortune Teller (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-ZON6R28YIJ-4 | several printings fit: UNF 212 -> UNF|212a|foil|English| | 0.4
Gift Shop (2-3-6) [Unfinity] | Near Mint | MTG-UNF-214-96IRXOABGA-1 | several printings fit: UNF 214 -> UNF|214a|nonfoil|English| | 0.3
Fortune Teller (2-5-6) [Unfinity] | Near Mint | MTG-UNF-212-LELVIPLKST-1 | several printings fit: UNF 212 -> UNF|212c|nonfoil|English| | 0.2
Fortune Teller (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-LELVIPLKST-4 | several printings fit: UNF 212 -> UNF|212c|foil|English| | 0.4
Gift Shop (4-5-6) [Unfinity] | Near Mint | MTG-UNF-214-YULWOSPXSI-1 | several printings fit: UNF 214 -> UNF|214b|nonfoil|English| | 0.3
Gift Shop (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-214-YULWOSPXSI-4 | several printings fit: UNF 214 -> UNF|214b|foil|English| | 0.5
Haunted House (3-6) [Unfinity] | Near Mint | MTG-UNF-217-3VEFGDHYLD-1 | several printings fit: UNF 217 -> UNF|217a|nonfoil|English| | 0.5
Haunted House (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-217-LSSPMH1HYH-4 | several printings fit: UNF 217 -> UNF|217b|foil|English| | 2.3
Hall of Mirrors (2-6) [Unfinity] | Near Mint | MTG-UNF-216-Q7O19PXBFM-1 | several printings fit: UNF 216 -> UNF|216a|nonfoil|English| | 0.8
Hall of Mirrors (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-216-Q7O19PXBFM-4 | several printings fit: UNF 216 -> UNF|216a|foil|English| | 4.9
Fortune Teller (2-4-6) [Unfinity] | Near Mint | MTG-UNF-212-HSKQ8LKD2P-1 | several printings fit: UNF 212 -> UNF|212b|nonfoil|English| | 0.3
Fortune Teller (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-HSKQ8LKD2P-4 | several printings fit: UNF 212 -> UNF|212b|foil|English| | 0.5
The Superlatorium (4-5-6) [Unfinity] | Near Mint | MTG-UNF-230-JPHEJPNBHN-1 | several printings fit: UNF 230 -> UNF|230f|nonfoil|English| | 0.2
The Superlatorium (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-230-JPHEJPNBHN-4 | several printings fit: UNF 230 -> UNF|230f|foil|English| | 0.4
The Superlatorium (3-4-6) [Unfinity] | Near Mint | MTG-UNF-230-WERCNY1RM2-1 | several printings fit: UNF 230 -> UNF|230d|nonfoil|English| | 0.2
The Superlatorium (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-230-WERCNY1RM2-4 | several printings fit: UNF 230 -> UNF|230d|foil|English| | 0.4
The Superlatorium (3-5-6) [Unfinity] | Near Mint | MTG-UNF-230-SGY5Z6R1US-1 | several printings fit: UNF 230 -> UNF|230e|nonfoil|English| | 0.3
The Superlatorium (2-3-6) [Unfinity] | Near Mint | MTG-UNF-230-BOJGPAYZYM-1 | several printings fit: UNF 230 -> UNF|230a|nonfoil|English| | 0.2
The Superlatorium (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-230-BOJGPAYZYM-4 | several printings fit: UNF 230 -> UNF|230a|foil|English| | 0.5
Concession Stand (3-6) [Unfinity] | Near Mint | MTG-UNF-205-TBIXTMANM3-1 | several printings fit: UNF 205 -> UNF|205b|nonfoil|English| | 0.2
Concession Stand (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-205-TBIXTMANM3-4 | several printings fit: UNF 205 -> UNF|205b|foil|English| | 0.3
Dart Throw (2-4-5-6) [Unfinity] | Near Mint | MTG-UNF-208-JSD3SXE6CM-1 | several printings fit: UNF 208 -> UNF|208c|nonfoil|English| | 0.2
Dart Throw (2-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-208-JSD3SXE6CM-4 | several printings fit: UNF 208 -> UNF|208c|foil|English| | 0.5
Fortune Teller (3-5-6) [Unfinity] | Near Mint | MTG-UNF-212-TXOFOBFJQT-1 | several printings fit: UNF 212 -> UNF|212e|nonfoil|English| | 0.2
Fortune Teller (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-TXOFOBFJQT-4 | several printings fit: UNF 212 -> UNF|212e|foil|English| | 0.5
The Superlatorium (2-4-6) [Unfinity] | Near Mint | MTG-UNF-230-63B8AMRM94-1 | several printings fit: UNF 230 -> UNF|230b|nonfoil|English| | 0.2
The Superlatorium (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-230-63B8AMRM94-4 | several printings fit: UNF 230 -> UNF|230b|foil|English| | 0.4
Dart Throw (3-4-5-6) [Unfinity] | Near Mint | MTG-UNF-208-A3FIYFDJKG-1 | several printings fit: UNF 208 -> UNF|208d|nonfoil|English| | 0.2
Dart Throw (3-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-208-A3FIYFDJKG-4 | several printings fit: UNF 208 -> UNF|208d|foil|English| | 0.5
The Superlatorium (2-5-6) [Unfinity] | Near Mint | MTG-UNF-230-WACCGIC5KG-1 | several printings fit: UNF 230 -> UNF|230c|nonfoil|English| | 0.2
The Superlatorium (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-230-WACCGIC5KG-4 | several printings fit: UNF 230 -> UNF|230c|foil|English| | 0.3
Fortune Teller (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-212-CE4JE3IN6J-4 | several printings fit: UNF 212 -> UNF|212f|foil|English| | 0.8
Balloon Stand (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-200-WKAGSLLI2R-4 | several printings fit: UNF 200 -> UNF|200d|foil|English| | 1.2
Balloon Stand (2-6) [Unfinity] | Near Mint | MTG-UNF-200-MZBBIUEMJE-1 | several printings fit: UNF 200 -> UNF|200a|nonfoil|English| | 0.3
Balloon Stand (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-200-MZBBIUEMJE-4 | several printings fit: UNF 200 -> UNF|200a|foil|English| | 2.4
Clown Extruder (4-6) [Unfinity] | Near Mint | MTG-UNF-204-LKURSNBWRC-1 | several printings fit: UNF 204 -> UNF|204c|nonfoil|English| | 0.2
Clown Extruder (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-204-LKURSNBWRC-4 | several printings fit: UNF 204 -> UNF|204c|foil|English| | 0.4
Clown Extruder (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-204-KFPW5GUADZ-4 | several printings fit: UNF 204 -> UNF|204b|foil|English| | 0.5
Cover the Spot (2-3-5-6) [Unfinity] | Near Mint | MTG-UNF-207-4Y2J6GZFDF-1 | several printings fit: UNF 207 -> UNF|207b|nonfoil|English| | 0.2
Cover the Spot (2-3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-207-4Y2J6GZFDF-4 | several printings fit: UNF 207 -> UNF|207b|foil|English| | 0.3
Cover the Spot (2-3-4-6) [Unfinity] | Near Mint | MTG-UNF-207-7KC1EDIMBN-1 | several printings fit: UNF 207 -> UNF|207a|nonfoil|English| | 0.3
Cover the Spot (2-3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-207-7KC1EDIMBN-4 | several printings fit: UNF 207 -> UNF|207a|foil|English| | 0.4
Cover the Spot (3-4-5-6) [Unfinity] | Near Mint | MTG-UNF-207-OY8RKDGXUE-1 | several printings fit: UNF 207 -> UNF|207d|nonfoil|English| | 0.2
Cover the Spot (3-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-207-OY8RKDGXUE-4 | several printings fit: UNF 207 -> UNF|207d|foil|English| | 0.4
Cover the Spot (2-4-5-6) [Unfinity] | Near Mint | MTG-UNF-207-ZVTDATFPAT-1 | several printings fit: UNF 207 -> UNF|207c|nonfoil|English| | 0.2
Cover the Spot (2-4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-207-ZVTDATFPAT-4 | several printings fit: UNF 207 -> UNF|207c|foil|English| | 0.3
Kiddie Coaster (3-4-6) [Unfinity] | Near Mint | MTG-UNF-219-A5IPBPTSEB-1 | several printings fit: UNF 219 -> UNF|219d|nonfoil|English| | 0.2
Kiddie Coaster (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-219-A5IPBPTSEB-4 | several printings fit: UNF 219 -> UNF|219d|foil|English| | 0.4
Memory Test (4-6) [Unfinity] | Near Mint | MTG-UNF-221-IISO6LICAK-1 | several printings fit: UNF 221 -> UNF|221a|nonfoil|English| | 0.3
Memory Test (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-221-IISO6LICAK-4 | several printings fit: UNF 221 -> UNF|221a|foil|English| | 0.4
Merry-Go-Round (2-6) [Unfinity] | Near Mint | MTG-UNF-222-DZ5IN3CM1T-1 | several printings fit: UNF 222 -> UNF|222a|nonfoil|English| | 0.5
Roller Coaster (4-6) [Unfinity] | Near Mint | MTG-UNF-225-APONMMPELF-1 | several printings fit: UNF 225 -> UNF|225c|nonfoil|English| | 0.3
Roller Coaster (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-225-APONMMPELF-4 | several printings fit: UNF 225 -> UNF|225c|foil|English| | 0.3
Roller Coaster (3-6) [Unfinity] | Near Mint | MTG-UNF-225-YQBTQ1Z2RB-1 | several printings fit: UNF 225 -> UNF|225b|nonfoil|English| | 0.3
Roller Coaster (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-225-YQBTQ1Z2RB-4 | several printings fit: UNF 225 -> UNF|225b|foil|English| | 0.7
Roller Coaster (5-6) [Unfinity] | Near Mint | MTG-UNF-225-FFXHUQ9RPI-1 | several printings fit: UNF 225 -> UNF|225d|nonfoil|English| | 0.2
Roller Coaster (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-225-FFXHUQ9RPI-4 | several printings fit: UNF 225 -> UNF|225d|foil|English| | 0.5
Squirrel Stack (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-DSMWJVNKZY-4 | several printings fit: UNF 228 -> UNF|228f|foil|English| | 0.4
Trash Bin (2-6) [Unfinity] | Near Mint | MTG-UNF-232-CWITCKEYEG-1 | several printings fit: UNF 232 -> UNF|232a|nonfoil|English| | 0.2
Trash Bin (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-232-CWITCKEYEG-4 | several printings fit: UNF 232 -> UNF|232a|foil|English| | 0.5
Memory Test (5-6) [Unfinity] | Near Mint | MTG-UNF-221-DLSFADERDA-1 | several printings fit: UNF 221 -> UNF|221b|nonfoil|English| | 0.3
Squirrel Stack (2-4-6) [Unfinity] | Near Mint | MTG-UNF-228-3PMP4HSIYA-1 | several printings fit: UNF 228 -> UNF|228b|nonfoil|English| | 0.2
Squirrel Stack (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-3PMP4HSIYA-4 | several printings fit: UNF 228 -> UNF|228b|foil|English| | 0.3
Scavenger Hunt (2-3-6) [Unfinity] | Near Mint | MTG-UNF-226-GQEDKRYCVE-1 | several printings fit: UNF 226 -> UNF|226a|nonfoil|English| | 0.2
Scavenger Hunt (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-GQEDKRYCVE-4 | several printings fit: UNF 226 -> UNF|226a|foil|English| | 0.4
Squirrel Stack (2-3-6) [Unfinity] | Near Mint | MTG-UNF-228-2QPYN4D92U-1 | several printings fit: UNF 228 -> UNF|228a|nonfoil|English| | 0.3
Squirrel Stack (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-2QPYN4D92U-4 | several printings fit: UNF 228 -> UNF|228a|foil|English| | 0.4
Trivia Contest (2-3-6) [Unfinity] | Near Mint | MTG-UNF-233-RBYO3SCWAU-1 | several printings fit: UNF 233 -> UNF|233a|nonfoil|English| | 0.2
Trivia Contest (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-RBYO3SCWAU-4 | several printings fit: UNF 233 -> UNF|233a|foil|English| | 0.3
Trivia Contest (3-4-6) [Unfinity] | Near Mint | MTG-UNF-233-8OCGSLWZPB-1 | several printings fit: UNF 233 -> UNF|233d|nonfoil|English| | 0.2
Trivia Contest (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-8OCGSLWZPB-4 | several printings fit: UNF 233 -> UNF|233d|foil|English| | 0.4
Trivia Contest (3-5-6) [Unfinity] | Near Mint | MTG-UNF-233-SRCD6G3W4M-1 | several printings fit: UNF 233 -> UNF|233e|nonfoil|English| | 0.2
Trivia Contest (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-SRCD6G3W4M-4 | several printings fit: UNF 233 -> UNF|233e|foil|English| | 0.4
Trivia Contest (4-5-6) [Unfinity] | Near Mint | MTG-UNF-233-1XMKZ0L5IN-1 | several printings fit: UNF 233 -> UNF|233f|nonfoil|English| | 0.2
Trivia Contest (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-1XMKZ0L5IN-4 | several printings fit: UNF 233 -> UNF|233f|foil|English| | 0.5
Squirrel Stack (3-4-6) [Unfinity] | Near Mint | MTG-UNF-228-TQDP60UI7X-1 | several printings fit: UNF 228 -> UNF|228d|nonfoil|English| | 0.2
Squirrel Stack (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-TQDP60UI7X-4 | several printings fit: UNF 228 -> UNF|228d|foil|English| | 0.3
Squirrel Stack (2-5-6) [Unfinity] | Near Mint | MTG-UNF-228-MCZKS524DO-1 | several printings fit: UNF 228 -> UNF|228c|nonfoil|English| | 0.3
Squirrel Stack (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-MCZKS524DO-4 | several printings fit: UNF 228 -> UNF|228c|foil|English| | 0.3
Trivia Contest (2-4-6) [Unfinity] | Near Mint | MTG-UNF-233-CHVSBLTCBJ-1 | several printings fit: UNF 233 -> UNF|233b|nonfoil|English| | 0.2
Trivia Contest (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-CHVSBLTCBJ-4 | several printings fit: UNF 233 -> UNF|233b|foil|English| | 0.5
Trivia Contest (2-5-6) [Unfinity] | Near Mint | MTG-UNF-233-L7O2AYTVUT-1 | several printings fit: UNF 233 -> UNF|233c|nonfoil|English| | 0.2
Trivia Contest (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-233-L7O2AYTVUT-4 | several printings fit: UNF 233 -> UNF|233c|foil|English| | 0.5
Clown Extruder (2-6) [Unfinity] | Near Mint | MTG-UNF-204-B5C6XSGFKE-1 | several printings fit: UNF 204 -> UNF|204a|nonfoil|English| | 0.3
Clown Extruder (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-204-B5C6XSGFKE-4 | several printings fit: UNF 204 -> UNF|204a|foil|English| | 0.3
Clown Extruder (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-204-RS3B7RIISI-4 | several printings fit: UNF 204 -> UNF|204d|foil|English| | 0.5
Merry-Go-Round (5-6) [Unfinity] | Near Mint | MTG-UNF-222-3QHH5LISUL-1 | several printings fit: UNF 222 -> UNF|222b|nonfoil|English| | 0.5
Squirrel Stack (3-5-6) [Unfinity] | Near Mint | MTG-UNF-228-W6YEG1SIVA-1 | several printings fit: UNF 228 -> UNF|228e|nonfoil|English| | 0.2
Squirrel Stack (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-228-W6YEG1SIVA-4 | several printings fit: UNF 228 -> UNF|228e|foil|English| | 0.3
Trash Bin (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-232-IMFCXMI7PW-4 | several printings fit: UNF 232 -> UNF|232b|foil|English| | 0.6
Balloon Stand (3-6) [Unfinity] | Near Mint | MTG-UNF-200-L161OSEXJ0-1 | several printings fit: UNF 200 -> UNF|200b|nonfoil|English| | 0.2
Balloon Stand (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-200-L161OSEXJ0-4 | several printings fit: UNF 200 -> UNF|200b|foil|English| | 0.4
Bumper Cars (2-3-6) [Unfinity] | Near Mint | MTG-UNF-202-SLHVFYWLLK-1 | several printings fit: UNF 202 -> UNF|202a|nonfoil|English| | 0.2
Bumper Cars (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-SLHVFYWLLK-4 | several printings fit: UNF 202 -> UNF|202a|foil|English| | 0.5
Bumper Cars (2-5-6) [Unfinity] | Near Mint | MTG-UNF-202-3EMEWF3D89-1 | several printings fit: UNF 202 -> UNF|202c|nonfoil|English| | 0.4
Bumper Cars (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-3EMEWF3D89-4 | several printings fit: UNF 202 -> UNF|202c|foil|English| | 0.5
Bumper Cars (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-ZIEB02XWYH-4 | several printings fit: UNF 202 -> UNF|202b|foil|English| | 0.4
Bumper Cars (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-MQAEKHNJHK-4 | several printings fit: UNF 202 -> UNF|202d|foil|English| | 0.5
Bumper Cars (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-KHR1IUCOYJ-4 | several printings fit: UNF 202 -> UNF|202f|foil|English| | 0.6
Bumper Cars (3-5-6) [Unfinity] | Near Mint | MTG-UNF-202-55YDMYIGOB-1 | several printings fit: UNF 202 -> UNF|202e|nonfoil|English| | 0.3
Bumper Cars (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-202-55YDMYIGOB-4 | several printings fit: UNF 202 -> UNF|202e|foil|English| | 0.5
Kiddie Coaster (2-3-6) [Unfinity] | Near Mint | MTG-UNF-219-7B3FAWPLV6-1 | several printings fit: UNF 219 -> UNF|219a|nonfoil|English| | 0.2
Kiddie Coaster (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-219-7B3FAWPLV6-4 | several printings fit: UNF 219 -> UNF|219a|foil|English| | 0.5
Kiddie Coaster (2-4-6) [Unfinity] | Near Mint | MTG-UNF-219-BMVS1TKKOF-1 | several printings fit: UNF 219 -> UNF|219b|nonfoil|English| | 0.2
Kiddie Coaster (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-219-BMVS1TKKOF-4 | several printings fit: UNF 219 -> UNF|219b|foil|English| | 0.4
Kiddie Coaster (3-5-6) [Unfinity] | Near Mint | MTG-UNF-219-7IGM5S9QRX-1 | several printings fit: UNF 219 -> UNF|219e|nonfoil|English| | 0.2
Kiddie Coaster (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-219-7IGM5S9QRX-4 | several printings fit: UNF 219 -> UNF|219e|foil|English| | 0.5
Kiddie Coaster (2-5-6) [Unfinity] | Near Mint | MTG-UNF-219-IL1OI3ZNXD-1 | several printings fit: UNF 219 -> UNF|219c|nonfoil|English| | 0.2
Kiddie Coaster (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-219-IL1OI3ZNXD-4 | several printings fit: UNF 219 -> UNF|219c|foil|English| | 0.4
Log Flume (3-6) [Unfinity] | Near Mint | MTG-UNF-220-VZYVXLKMIC-1 | several printings fit: UNF 220 -> UNF|220a|nonfoil|English| | 0.3
Log Flume (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-220-VZYVXLKMIC-4 | several printings fit: UNF 220 -> UNF|220a|foil|English| | 0.5
Log Flume (5-6) [Unfinity] | Near Mint | MTG-UNF-220-GTZWPEOYBS-1 | several printings fit: UNF 220 -> UNF|220b|nonfoil|English| | 0.3
Log Flume (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-220-GTZWPEOYBS-4 | several printings fit: UNF 220 -> UNF|220b|foil|English| | 0.5
Pick-a-Beeble (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-223-JWRPBCVDUP-4 | several printings fit: UNF 223 -> UNF|223f|foil|English| | 0.8
Pick-a-Beeble (2-4-6) [Unfinity] | Near Mint | MTG-UNF-223-3PEA5NBLNR-1 | several printings fit: UNF 223 -> UNF|223b|nonfoil|English| | 0.2
Pick-a-Beeble (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-223-3PEA5NBLNR-4 | several printings fit: UNF 223 -> UNF|223b|foil|English| | 0.4
Pick-a-Beeble (3-5-6) [Unfinity] | Near Mint | MTG-UNF-223-NDBKBH5V5C-1 | several printings fit: UNF 223 -> UNF|223e|nonfoil|English| | 0.2
Pick-a-Beeble (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-223-NDBKBH5V5C-4 | several printings fit: UNF 223 -> UNF|223e|foil|English| | 0.4
Pick-a-Beeble (2-3-6) [Unfinity] | Near Mint | MTG-UNF-223-TFE5QC6CEG-1 | several printings fit: UNF 223 -> UNF|223a|nonfoil|English| | 0.2
Pick-a-Beeble (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-223-TFE5QC6CEG-4 | several printings fit: UNF 223 -> UNF|223a|foil|English| | 0.4
Scavenger Hunt (2-4-6) [Unfinity] | Near Mint | MTG-UNF-226-9FAOIBLE0P-1 | several printings fit: UNF 226 -> UNF|226b|nonfoil|English| | 0.2
Scavenger Hunt (2-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-9FAOIBLE0P-4 | several printings fit: UNF 226 -> UNF|226b|foil|English| | 0.4
Scavenger Hunt (3-4-6) [Unfinity] | Near Mint | MTG-UNF-226-XDGA48XREA-1 | several printings fit: UNF 226 -> UNF|226d|nonfoil|English| | 0.2
Scavenger Hunt (3-4-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-XDGA48XREA-4 | several printings fit: UNF 226 -> UNF|226d|foil|English| | 0.4
Scavenger Hunt (3-5-6) [Unfinity] | Near Mint | MTG-UNF-226-COCQ07SIA5-1 | several printings fit: UNF 226 -> UNF|226e|nonfoil|English| | 0.2
Scavenger Hunt (3-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-COCQ07SIA5-4 | several printings fit: UNF 226 -> UNF|226e|foil|English| | 0.4
Scavenger Hunt (4-5-6) [Unfinity] | Near Mint | MTG-UNF-226-0602AELEJE-1 | several printings fit: UNF 226 -> UNF|226f|nonfoil|English| | 0.2
Scavenger Hunt (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-0602AELEJE-4 | several printings fit: UNF 226 -> UNF|226f|foil|English| | 0.5
Tunnel of Love (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-234-WDXKBBSFVD-4 | several printings fit: UNF 234 -> UNF|234a|foil|English| | 2
Tunnel of Love (3-6) [Unfinity] | Near Mint | MTG-UNF-234-WEK6RVFW9F-1 | several printings fit: UNF 234 -> UNF|234b|nonfoil|English| | 0.8
Tunnel of Love (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-234-WEK6RVFW9F-4 | several printings fit: UNF 234 -> UNF|234b|foil|English| | 5.2
Scavenger Hunt (2-5-6) [Unfinity] | Near Mint | MTG-UNF-226-OE94THCUQ3-1 | several printings fit: UNF 226 -> UNF|226c|nonfoil|English| | 0.2
Scavenger Hunt (2-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-226-OE94THCUQ3-4 | several printings fit: UNF 226 -> UNF|226c|foil|English| | 0.3
Bounce Chamber (4-6) [Unfinity] | Near Mint Foil | MTG-UNF-201-J6R1HCKTQA-4 | several printings fit: UNF 201 -> UNF|201c|foil|English| | 0.9
Bounce Chamber (5-6) [Unfinity] | Near Mint Foil | MTG-UNF-201-N0825MQLU7-4 | several printings fit: UNF 201 -> UNF|201d|foil|English| | 1.3
Bounce Chamber (2-6) [Unfinity] | Near Mint | MTG-UNF-201-3BJA7MARBA-1 | several printings fit: UNF 201 -> UNF|201a|nonfoil|English| | 0.2
Bounce Chamber (2-6) [Unfinity] | Near Mint Foil | MTG-UNF-201-3BJA7MARBA-4 | several printings fit: UNF 201 -> UNF|201a|foil|English| | 0.4
Bounce Chamber (3-6) [Unfinity] | Near Mint | MTG-UNF-201-P8BYABBTTA-1 | several printings fit: UNF 201 -> UNF|201b|nonfoil|English| | 0.3
Bounce Chamber (3-6) [Unfinity] | Near Mint Foil | MTG-UNF-201-P8BYABBTTA-4 | several printings fit: UNF 201 -> UNF|201b|foil|English| | 0.5
Push Your Luck (4-5-6) [Unfinity] | Near Mint | MTG-UNF-224-YDC5HUOJ2K-1 | several printings fit: UNF 224 -> UNF|224b|nonfoil|English| | 0.3
Push Your Luck (4-5-6) [Unfinity] | Near Mint Foil | MTG-UNF-224-YDC5HUOJ2K-4 | several printings fit: UNF 224 -> UNF|224b|foil|English| | 0.5
Push Your Luck (2-3-6) [Unfinity] | Near Mint | MTG-UNF-224-UFF0M7FPZZ-1 | several printings fit: UNF 224 -> UNF|224a|nonfoil|English| | 0.3
Push Your Luck (2-3-6) [Unfinity] | Near Mint Foil | MTG-UNF-224-UFF0M7FPZZ-4 | several printings fit: UNF 224 -> UNF|224a|foil|English| | 0.7
As Luck Would Have It [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-102/216-F-LYFXM | landed on another printing: PLST 102 on As Luck Would Have It|ULST|33| -> ULST|33|foil|English| | 0.4
Avatar of Me [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-017/096-F-FEGK0 | landed on another printing: PLST 17 on Avatar of Me|ULST|12|foil -> ULST|12|foil|English| | 0.3
B-I-N-G-O [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-061/096-F-0OTY5 | landed on another printing: PLST 61 on B-I-N-G-O|ULST|34|foil -> ULST|34|foil|English| | 0.3
Baron Von Count [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-127/216-F-HMCDS | landed on another printing: PLST 127 on Baron Von Count|ULST|43|foil -> ULST|43|foil|English| | 0.5
Better Than One [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-128/216-F-DI7IQ | landed on another printing: PLST 128 on Better Than One|ULST|44|foil -> ULST|44|foil|English| | 0.3
Blast from the Past [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-F-RUWUIXGWQV-1 | landed on another printing: PLST on Blast from the Past|ULST|27|foil -> ULST|27|foil|English| | 0.3
Clocknapper [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-029/216-F-ONL59 | landed on another printing: PLST 29 on Clocknapper|ULST|14|foil -> ULST|14|foil|English| | 0.3
Do-It-Yourself Seraph [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-006/216-F-NTVOZ | landed on another printing: PLST 6 on Do-It-Yourself Seraph|ULST|2|foi -> ULST|2|foil|English| | 0.5
Dr. Julius Jumblemorph [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-130/216-F-TRA0W | landed on another printing: PLST 130 on Dr. Julius Jumblemorph|ULST|46 -> ULST|46|foil|English| | 0.4
Enter the Dungeon [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-036/096-F-GCYCE | landed on another printing: PLST 36 on Enter the Dungeon|ULST|19|foil -> ULST|19|foil|English| | 0.3
Everythingamajig (A) [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-147/216-F-ZUIGZ | landed on another printing: PLST 147 on Everythingamajig|ULST|55|foil -> ULST|55|foil|English| | 2.2
Everythingamajig (F) [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-147/216-F-EAGFR | landed on another printing: PLST 147 on Everythingamajig|ULST|56|foil -> ULST|56|foil|English| | 0.4
Flavor Judge [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-004/096-F-HLFLN | landed on another printing: PLST 4 on Flavor Judge|ULST|3|foil -> ULST|3|foil|English| | 0.3
Graveyard Busybody [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-034/216-F-7SRAW | landed on another printing: PLST 34 on Graveyard Busybody|ULST|15|foil -> ULST|15|foil|English| | 0.3
Grusilda, Monster Masher [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-132/216-F-ISSPS | landed on another printing: PLST 132 on Grusilda, Monster Masher|ULST| -> ULST|48|foil|English| | 0.4
Handy Dandy Clone Machine [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-149/216-F-Y6PIO | landed on another printing: PLST 149 on Handy Dandy Clone Machine|ULST -> ULST|57|foil|English| | 0.3
Hot Fix [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-133/216-F-JGWSP | landed on another printing: PLST 133 on Hot Fix|ULST|49|foil -> ULST|49|foil|English| | 0.3
Incite Insight [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-036/216-F-U6NJV | landed on another printing: PLST 36 on Incite Insight|ULST|16|foil -> ULST|16|foil|English| | 0.3
Ineffable Blessing (A) [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-113/216-F-JJRMB | landed on another printing: PLST 113 on Ineffable Blessing|ULST|38|foi -> ULST|38|foil|English| | 0.4
Infernius Spawnington III, Esq. [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-040/096-F-UO6AC | landed on another printing: PLST 40 on Infernius Spawnington III, Esq. -> ULST|21|foil|English| | 0.3
Jackknight [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-011/216-F-B4TGX | landed on another printing: PLST 11 on Jackknight|ULST|5|foil -> ULST|5|foil|English| | 0.3
Kindslaver [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-150/216-F-8LI1V | landed on another printing: PLST 150 on Kindslaver|ULST|58|foil -> ULST|58|foil|English| | 0.3
Mary O'Kill [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-138/216-F-MD0B4 | landed on another printing: PLST 138 on Mary O'Kill|ULST|50|foil -> ULST|50|foil|English| | 0.3
Masterful Ninja [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-060/216-F-TWL0G | landed on another printing: PLST 60 on Masterful Ninja|ULST|22|foil -> ULST|22|foil|English| | 0.4
Oddly Uneven [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-015/216-F-5NSA2 | landed on another printing: PLST 15 on Oddly Uneven|ULST|6|foil -> ULST|6|foil|English| | 0.3
Ol' Buzzbark [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-134/216-F-YW9VG | landed on another printing: PLST 134 on Ol' Buzzbark|ULST|51|foil -> ULST|51|foil|English| | 0.4
Old Fogey [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-F-4CRLJ5LTGP-1 | landed on another printing: PLST on Old Fogey|ULST|39|foil -> ULST|39|foil|English| | 0.8
Over My Dead Bodies [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-063/216-F-ERXJN | landed on another printing: PLST 63 on Over My Dead Bodies|ULST|23|foi -> ULST|23|foil|English| | 0.5
Phoebe, Head of S.N.E.A.K. [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-135/216-F-BMSCK | landed on another printing: PLST 135 on Phoebe, Head of S.N.E.A.K.|ULS -> ULST|52|foil|English| | 0.4
Richard Garfield, Ph.D. [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-026/096-F-XJCNQ | landed on another printing: PLST 26 on Richard Garfield, Ph.D.|ULST|17 -> ULST|17|foil|English| | 0.9
Rules Lawyer [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-020/216-F-RCDPX | landed on another printing: PLST 20 on Rules Lawyer|ULST|7|foil -> ULST|7|foil|English| | 0.6
Serpentine [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-120/216-F-IYJJG | landed on another printing: PLST 120 on Serpentine|ULST|41|foil -> ULST|41|foil|English| | 0.3
Staying Power [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-013/096-F-LHLND | landed on another printing: PLST 13 on Staying Power|ULST|8|foil -> ULST|8|foil|English| | 0.3
Pippa, Duchess of Dice [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-068/096-F-NOWAV | landed on another printing: PLST 68 on Pippa, Duchess of Dice|ULST|40| -> ULST|40|foil|English| | 0.3
Steamflogger of the Month [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-094/216-F-ZC3AK | landed on another printing: PLST 94 on Steamflogger of the Month|ULST| -> ULST|30|foil|English| | 0.3
Summon the Pack [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-074/216-F-VFB9V | landed on another printing: PLST 74 on Summon the Pack|ULST|25|foil -> ULST|25|foil|English| | 0.7
Surgeon ~General~ Commander [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-072/096-F-PDGEK | landed on another printing: PLST 72 on Surgeon General Commander|ULST| -> ULST|42|foil|English| | 1
Syr Cadian, Knight Owl [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-015/096-F-UI3JI | landed on another printing: PLST 15 on Syr Cadian, Knight Owl|ULST|9|f -> ULST|9|foil|English| | 0.4
The Countdown Is at One [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-080/216-F-TEZBV | landed on another printing: PLST 80 on The Countdown Is at One|ULST|28 -> ULST|28|foil|English| | 0.3
Three-Headed Goblin [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-099/216-F-1QLQQ | landed on another printing: PLST 99 on Three-Headed Goblin|ULST|31|foi -> ULST|31|foil|English| | 0.4
Watermarket [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-166/216-F-GJEMB | landed on another printing: PLST 166 on Watermarket|ULST|62|foil -> ULST|62|foil|English| | 0.3
X [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-137/216-F-2NLXZ | landed on another printing: PLST 137 on X|ULST|53|foil -> ULST|53|foil|English| | 0.3
Yet Another Aether Vortex [The List (Unfinity Foil Edition)] Foil | Near Mint Foil | MTG-LIST-060/096-F-WWCEG | landed on another printing: PLST 60 on Yet Another Aether Vortex|ULST| -> ULST|32|foil|English| | 0.3
Dismember (Phyrexian) [Wizards Play Network 2022] Foil | Near Mint Foil | MTG-WPN-001-F-RPD7IRXBGJ | landed on another printing: WPN 1 on Dismember|PW22|5|foil -> PW22|5|foil|Phyrexian|commanderparty+wizardsplaynetwork | 6.2
Order of Yawgmoth [The List] | Near Mint | MTG-LIST-NOV-71-XTCV9PZO | aliasing detected ~ Order of Yawgmoth|PLST|DDE-11|nonfoil|English||unc -> PLST|DDE-11|nonfoil|English| | 0.4
Elesh Norn, Mother of Machines (Borderless) (Step-and-Compleat Foil) (Showcase) [Phyrexia: All Will Be One] Fo | Near Mint |  | aliasing detected ~ Elesh Norn, Mother of Machines|ONE|419|foil|Englis -> ONE|419|foil|English|boosterfun+stepandcompleat+borderless+showcase | 344.6
Karumonix, the Rat King [Phyrexia: All Will Be One Promos] Foil | Near Mint Foil | PONE-98-PRERELEASE-EN-FO | aliasing detected ~ Karumonix, the Rat King|PONE|98p|foil|English|plan -> PONE|98s|foil|English|datestamped+prerelease | 7.8
Solphim, Mayhem Dominus [Phyrexia: All Will Be One Promos] Foil | Near Mint |  | aliasing detected ~ Solphim, Mayhem Dominus|PONE|150p|foil|English|pla -> PONE|150s|foil|English|datestamped+prerelease | 37.2
Drivnod, Carnage Dominus [Phyrexia: All Will Be One Promos] Foil | Near Mint |  | aliasing detected ~ Drivnod, Carnage Dominus|PONE|90p|foil|English|pla -> PONE|90s|foil|English|datestamped+prerelease | 10.6
Treasure Token [March of the Machine Tokens] | Near Mint | MOM-20-EN-NF-1 | aliasing detected ~ Treasure|TMOM|20|nonfoil|English|token|token||4925 -> TMOM|20|nonfoil|English|token | 0.3
Jolrael, Voice of Zhalfir (Extended Art) [March of the Machine: The Aftermath] Foil | Near Mint Foil | MTG-BABP-230-F-NAV8PCD2O | landed on another printing: BABP 230 on Jolrael, Voice of Zhalfir|MAT| -> MAT|230|foil|English|buyabox+extendedart | 0.4
Beast Within (Phyrexian) [Wizards Play Network 2023] Foil | Near Mint Foil | MTG-WPN-001-F-WDHLLZBST4 | landed on another printing: WPN 1 on Beast Within|PW23|3|foil -> PW23|3|foil|Phyrexian|wizardsplaynetwork | 4.4
Lifecrafter's Bestiary (Retro Frame) [Wizards Play Network 2023] | Near Mint Foil | MTG-WPN-001-CEQII0RWZ9-4 | landed on another printing: WPN 1 on Lifecrafter's Bestiary|PW23|2|foi -> PW23|2|foil|English|commanderparty+wizardsplaynetwork+retroframe | 1
Angel of Serenity (RTR) [The List] Foil | Near Mint Foil | MTG-LIST-001-F-AVQCUEF4U | landed on another printing: PLST 001- on Angel of Serenity|PLST|RTR-1| -> PLST|RTR-1|foil|English| | 3.5
Lotus Petal (Foil Etched) [30th Anniversary Misc Promos] Foil | Near Mint Foil | MTG-UMP-001-F-QPSAK4BXJN | landed on another printing: UMP 1 on Lotus Petal|P30M|2|etched -> P30M|2|etched|English| | 38.7
Mental Misstep (Phyrexian) [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-001-F-F0TELEHQ | landed on another printing: MEDIA 1 on Mental Misstep|PMEI|2023-1|foil -> PMEI|2023-1|foil|Phyrexian|mediainsert | 253
Ice Out [Wizards Play Network 2023] | Near Mint | MTG-WPN-001-TPO9TU4A1A-1 | landed on another printing: WPN 1 on Ice Out|PW23|7|nonfoil -> PW23|7|nonfoil|English|wizardsplaynetwork | 0.4
Cultivate (Bring-a-Friend Promo) [Wizards Play Network 2023] Foil | Near Mint Foil | MTG-UMP-001-F-5YSNJ2EVHX | landed on another printing: UMP 1 on Cultivate|PW23|6|foil -> PW23|6|foil|English|bringafriend+wizardsplaynetwork | 0.5
TARDIS (MagicCon: Las Vegas 2023) [MagicFest 2023] Foil | Near Mint Foil | MTG-UMP-001-F-THOQIVXZJT | landed on another printing: UMP 1 on TARDIS|PF23|4|foil -> PF23|4|foil|English|surgefoil+universesbeyond | 5.6
Cavern of Souls (Neon Yellow) (Borderless) [The Lost Caverns of Ixalan] Foil | Near Mint Foil | MTG-WPN-410B-F-VQJUWO5AS | aliasing detected ~ Cavern of Souls|LCI|345|foil|English|boosterfun+bo -> LCI|410b|foil|English|neonink+neoninkyellow+wizardsplaynetwork+borderless | 76
Ghalta, Stampede Tyrant [The Lost Caverns of Ixalan Promos] Foil | Near Mint |  | aliasing detected ~ Ghalta, Stampede Tyrant|PLCI|185p|foil|English|pla -> PLCI|185s|foil|English|datestamped+prerelease | 63
Heartstone [The List] | Near Mint | MTG-LIST-4ZYZVUYLLL-1 | several printings fit: PLST -> PLST|STH-134|nonfoil|English| | 1.6
Rampant Growth (Foil Etched) [Wizards Play Network 2023] Foil | Near Mint Foil | MTG-WPN-001-F-QCC5LPCNVQ | landed on another printing: WPN 1 on Rampant Growth|PW23|9|etched -> PW23|9|etched|English|universesbeyond+wizardsplaynetwork | 1
Jadelight Spelunker (Extended Art) [The Lost Caverns of Ixalan] Foil | Near Mint Foil | MTG-BABP-403-F-IUN0R2ACZ | landed on another printing: BABP 403 on Jadelight Spelunker|LCI|382|fo -> LCI|403|foil|English|buyabox+extendedart | 0.4
Wojek Investigator (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-036-MORUICTVLG-1 | several printings fit: Wojek Investigator|MKM|36|nonfoil -> MKM|36|nonfoil|English| | 0.4
Ravenous Chupacabra (Retro Frame) [Wizards Play Network 2023] Foil | Moderately Played Foil | MTG-OHP-001-F-JI1CSXXIBJ | landed on another printing: OHP 1 on Ravenous Chupacabra|PW23|10|foil -> PW23|10|foil|English|openhouse+wizardsplaynetwork+retroframe | 1.2
Winged Boots [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-001-F-FWB9BHTT | landed on another printing: MEDIA 1 on Winged Boots|PMEI|2023-7|foil -> PMEI|2023-7|foil|English|mediainsert | 151.1
Seasonal Sequels [Happy Holidays] Foil | Near Mint Foil | MTG-SPECIAL-001-F-PHANKF | landed on another printing: SPECIAL 1 on Seasonal Sequels|HHO|23|foil -> HHO|23|foil|English|event | 19.3
Kraul Whipcracker (red) [Murders at Karlov Manor] | Near Mint | MTG-MKM-213-NCGF9JER15-1 | several printings fit: Kraul Whipcracker|MKM|213|nonfoil -> MKM|213|nonfoil|English| | 0.2
Kraul Whipcracker (red) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-213-NCGF9JER15-4 | several printings fit: Kraul Whipcracker|MKM|213|foil -> MKM|213|foil|English| | 0.3
Undercover Crocodelf (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-239-9V62OKKU10-1 | several printings fit: Undercover Crocodelf|MKM|239|nonfoil -> MKM|239|nonfoil|English| | 0.2
Undercover Crocodelf (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-239-9V62OKKU10-4 | several printings fit: Undercover Crocodelf|MKM|239|foil -> MKM|239|foil|English| | 0.2
Case of the Gorgon's Kiss (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-079-Q44YSSR7GV-1 | several printings fit: Case of the Gorgon's Kiss|MKM|79|nonfoil -> MKM|79|nonfoil|English| | 0.3
Case of the Gorgon's Kiss (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-079-Q44YSSR7GV-4 | several printings fit: Case of the Gorgon's Kiss|MKM|79|foil -> MKM|79|foil|English| | 0.3
Clandestine Meddler (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-082-RTV0WGFIO8-1 | several printings fit: Clandestine Meddler|MKM|82|nonfoil -> MKM|82|nonfoil|English| | 0.3
Clandestine Meddler (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-082-RTV0WGFIO8-4 | several printings fit: Clandestine Meddler|MKM|82|foil -> MKM|82|foil|English| | 0.2
Sudden Setback (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-072-AS426UOTCV-1 | several printings fit: Sudden Setback|MKM|72|nonfoil -> MKM|72|nonfoil|English| | 0.2
Sudden Setback (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-072-AS426UOTCV-4 | several printings fit: Sudden Setback|MKM|72|foil -> MKM|72|foil|English| | 0.3
Case File Auditor (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-007-XJDJ7ZYNP8-1 | several printings fit: Case File Auditor|MKM|7|nonfoil -> MKM|7|nonfoil|English| | 0.2
Case File Auditor (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-007-XJDJ7ZYNP8-4 | several printings fit: Case File Auditor|MKM|7|foil -> MKM|7|foil|English| | 0.4
Break Out (blue) [Murders at Karlov Manor] | Near Mint | MTG-MKM-190-D3FZKTJKGH-1 | several printings fit: Break Out|MKM|190|nonfoil -> MKM|190|nonfoil|English| | 0.2
Surveillance Monitor (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-073-XW8ZASKD2E-1 | several printings fit: Surveillance Monitor|MKM|73|nonfoil -> MKM|73|nonfoil|English| | 0.2
Surveillance Monitor (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-073-XW8ZASKD2E-4 | several printings fit: Surveillance Monitor|MKM|73|foil -> MKM|73|foil|English| | 0.2
Torch the Witness (a) [Murders at Karlov Manor] | Near Mint | MTG-MKM-146-BRXIKDVNMY-1 | several printings fit: Torch the Witness|MKM|146|nonfoil -> MKM|146|nonfoil|English| | 0.3
Torch the Witness (a) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-146-BRXIKDVNMY-4 | several printings fit: Torch the Witness|MKM|146|foil -> MKM|146|foil|English| | 0.3
Kraul Whipcracker (black) [Murders at Karlov Manor] | Near Mint | MTG-MKM-213-XQUNP9Z6XK-1 | several printings fit: Kraul Whipcracker|MKM|213|nonfoil -> MKM|213†|nonfoil|English| | 0.2
Kraul Whipcracker (black) [Murders at Karlov Manor] | Near Mint Foil | MTG-MKM-213-XQUNP9Z6XK-4 | several printings fit: Kraul Whipcracker|MKM|213|foil -> MKM|213†|foil|English| | 0.3
Tenth District Hero [Murders at Karlov Manor Promos] Foil | Near Mint Foil | PRMKM-34-EN-FO-1 | aliasing detected ~ Tenth District Hero|PMKM|34p|foil|English|planeswa -> PMKM|34s|foil|English|datestamped+prerelease | 0.4
Final Showdown [Outlaws of Thunder Junction Promos] | Near Mint | POTJ-11-PROMO-EN-NF-1 | landed on another printing:   on Final Showdown|POTJ|11p|nonfoil -> POTJ|11p|nonfoil|English|planeswalkerstamped+promopack+stamped | 6.5
Transmutation Font [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-LARP-001-F-2KIYZXZY6 | landed on another printing: LARP 1 on Transmutation Font|PW24|11|foil -> PW24|11|foil|English|bringafriend+wizardsplaynetwork | 2.1
Costly Plunder (Retro Frame) [Wizards Play Network 2024] | Near Mint Foil | MTG-WPN-001-PVHWXOWTCW-4 | landed on another printing: WPN 1 on Costly Plunder|PW24|14|foil -> PW24|14|foil|English|commanderparty+wizardsplaynetwork+retroframe | 0.6
Oltec Matterweaver (Extended Art) [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-LARP-002-F-P2DTFMN8V | landed on another printing: LARP 2 on Oltec Matterweaver|PW24|12|foil -> PW24|12|foil|English|bringafriend+wizardsplaynetwork+extendedart | 0.9
Diabolic Tutor [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-WPN-001-F-PJI3OSRHGH | landed on another printing: WPN 1 on Diabolic Tutor|PW24|13|foil -> PW24|13|foil|English|openhouse+wizardsplaynetwork+retroframe | 2.1
Necrodominance [Modern Horizons 3 Promos] Foil | Near Mint Foil | PMH3-102-EN-FO-1 | landed on another printing:   on Necrodominance|PMH3|102s|foil -> PMH3|102s|foil|English|datestamped+prerelease | 12.5
Elvish Mystic (0805) [Secret Lair Drop] | Near Mint | SLD-805-EN-NF-1 | several printings fit: Elvish Mystic|SLD|805|nonfoil -> SLD|805|nonfoil|English|sldbonus+universesbeyond+borderless | 56.5
Maha, Its Feather Night (Borderless) (Showcase) [Bloomburrow] | Near Mint | MTG-BLB-289-MQHSLGBUFZ-1 | unknown card name -> BLB|289|nonfoil|English|boosterfun+borderless | 30
Maha, Its Feather Night (Borderless) (Showcase) [Bloomburrow] | Near Mint Foil | MTG-BLB-289-MQHSLGBUFZ-4 | unknown card name -> BLB|289|foil|English|boosterfun+borderless | 43.1
Maha, Its Feather Night [Bloomburrow] | Near Mint | MTG-BLB-100-FLY8CGYITD-1 | unknown card name -> BLB|100|nonfoil|English| | 18.2
Maha, Its Feather Night [Bloomburrow] | Near Mint Foil | MTG-BLB-100-FLY8CGYITD-4 | unknown card name -> BLB|100|foil|English| | 19.4
Heirloom Blade (Retro Frame) [Wizards Play Network 2024] | Near Mint Foil | MTG-WPN-001-OKMOHYTUAI-4 | landed on another printing: WPN 1 on Heirloom Blade|PW24|16|foil -> PW24|16|foil|English|commanderparty+wizardsplaynetwork+retroframe | 0.8
Convention Maro [MagicFest 2024] | Near Mint | MTG-CMB1-ABGHGCMJGV-1 | landed on another printing: CMB1 on Convention Maro|PF24|2|nonfoil -> PF24|2|nonfoil|English|playtest | 0.3
Ravenous Squirrel (Retro Frame) [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-OHP-001-F-Q25EVUR0MD | landed on another printing: OHP 1 on Ravenous Squirrel|PW24|15|foil -> PW24|15|foil|English|boosterfun+wizardsplaynetwork+retroframe | 0.5
Nashi, Searcher in the Dark [Duskmourn: House of Horror Promos] | Near Mint | DSK-223-PROMO-EN-NF-1 | landed on another printing:   on Nashi, Searcher in the Dark|PDSK|223p -> PDSK|223p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.4
Diabolic Edict (Graphic Novel Insert) [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-006-F-CCIPQA8B | landed on another printing: MEDIA 6 on Diabolic Edict|PMEI|2024-5|foil -> PMEI|2024-5|foil|English|mediainsert | 12.1
Gandalf, White Rider [Tales of Middle-earth Deluxe Commander Kit] Foil | Near Mint Foil | MTG-UMP-002-F-BVEWPCZUSY | aliasing detected ~ Gandalf, White Rider|LTR|290|nonfoil|English|start -> PLTC|2|foil|English|universesbeyond | 4.8
Night's Whisper (Retro Frame) [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-OHP-001-F-HIESTGYU8N | landed on another printing: OHP 1 on Night's Whisper|PW24|18|foil -> PW24|18|foil|English|wizardsplaynetwork+retroframe | 1.2
Crippling Fear (Retro Frame) [WPN & Gateway Promos] | Near Mint Foil | MTG-WPN-001-MK59MVVKMY-4 | landed on another printing: WPN 1 on Crippling Fear|PW24|17|foil -> PW24|17|foil|English|wizardsplaynetwork+retroframe | 1
Darksteel Colossus (Borderless) [Wizards Play Network 2024] Foil | Near Mint Foil | MTG-UMP-001-F-WBRE6A5U4T | landed on another printing: UMP 1 on Darksteel Colossus|PW24|19|foil -> PW24|19|foil|English|wizardsplaynetwork+borderless | 3.5
Patchwork Banner [Media Promos] Foil | Near Mint Foil | MTG-MEDIA-001-F-YERYKMI5 | landed on another printing: MEDIA 1 on Patchwork Banner|PMEI|2024-7|fo -> PMEI|2024-7|foil|English|mediainsert+resale | 3.4
Liliana of the Dark Realms [Media Promos] Foil | Near Mint Foil | MTG-MEDIA-004-F-FIIXC7DV | landed on another printing: MEDIA 4 on Liliana of the Dark Realms|PMEI -> PMEI|2024-8|foil|English|mediainsert+resale | 7.1
Lightning Strike [Standard Showdown Promos] Foil | Near Mint Foil | MTG-SSP-004-F-VOE5SH9GY0 | aliasing detected ~ Lightning Strike|DFT|136|foil|English||common||616 -> PCBB|4|foil|English|standardshowdown+borderless | 3.5
Avacyn's Pilgrim [MagicFest 2025] | Near Mint Foil | MTG-MFP-001-DASAQVFKAD-4 | landed on another printing: MFP 1 on Avacyn's Pilgrim|PF25|1F|foil -> PF25|1F|foil|English| | 6
Dragonspeaker Shaman [Wizards Play Network 2025] | Near Mint Foil | MTG-WPN-001-NTETQTYQDH-4 | landed on another printing: WPN 1 on Dragonspeaker Shaman|PW25|3|foil -> PW25|3|foil|English|boosterfun+commanderparty+wizardsplaynetwork | 5.1
Sword of Forge and Frontier (Borderless) [Unique and Miscellaneous Promos] | Near Mint | MTG-UMP-002-BGTUC3AB5N-1 | landed on another printing: UMP 2 on Sword of Forge and Frontier|PSPL| -> PSPL|3|nonfoil|English|borderless | 21.5
Wastes (0001) [Play Promos] | Near Mint | MTG-PLAY-001-QAIMTJAP6N- | unknown variant -> PLG25|2|nonfoil|English| | 6.4
Duress (Graphic Novel Insert) [Media and Collaboration Promos] Foil | Near Mint Foil | MTG-MEDIA-007-F-BEMPU3EZ | landed on another printing: MEDIA 7 on Duress|PMEI|2024-10|foil -> PMEI|2024-10|foil|English|mediainsert | 7.9
Luka Stadium - Strixhaven Stadium (Showcase) (Misprint) (Borderless) [FINAL FANTASY: Through the Ages] | Near Mint | MTG-FCA-063-R5SSYJ17UN-1 | several printings fit: Strixhaven Stadium|FCA|63†|nonfoil -> FCA|63|nonfoil|English|boosterfun+ffx+sourcematerial+universesbeyond+borderless | 0.3
Sliver Hive (Retro Frame) [Secret Lair Drop Series] Foil | Near Mint Foil | MTG-MFP-002-F-SNJCV1HKEO | landed on another printing: MFP 2 on Sliver Hive|SLD|668|foil -> PF25|7|foil|English|retroframe | 8.9
Beloved Princess (Rainbow Foil) [Secret Lair Drop Series] Foil | Near Mint Foil | SLD-804-JA-FO-1 | several printings fit: Beloved Princess|SLD|804★|foil -> SLD|804★|foil|English|sldbonus+universesbeyond+borderless | 6.1
Ugin, the Spirit Dragon (Retro Frame) [Secret Lair Drop Series] Foil | Near Mint Foil | MTG-MFP-001-F-OPMZJM4LTW | unknown edition -> PF25|6|foil|English|retroframe | 10.3
Squall, SeeD Mercenary (Borderless) [Standard Showdown Promos] Foil | Near Mint Foil | MTG-SSP-002-F-6KJYYLSESM | aliasing detected ~ Squall, SeeD Mercenary|FIN|402|foil|English|booste -> PSS5|2|foil|English|boosterfun+ffviii+instore+standardshowdown+universesbeyond+borderless | 16.1
Snakeskin Veil [Standard Showdown Promos] Foil | Near Mint Foil | MTG-SSP-005-F-DYEZMEVCGS | aliasing detected ~ Snakeskin Veil|CMM|323|foil|English||common||50714 -> PCBB|5|foil|English|standardshowdown+borderless | 7.4
Zidane, Tantalus Thief [WPN & Gateway Promos] Foil | Near Mint Foil | MTG-WPN-005-F-UD1HMQOH4A | unknown edition -> PMEI|2025-26|foil|English|ffix+mediainsert+resale+universesbeyond | 0.3
Cloud, Midgar Mercenary (Borderless) [Pro Tour Promos] | Near Mint Foil | MTG-PTP-001-ZBS7EGRUMP-4 | landed on another printing: PTP 1 on Cloud, Midgar Mercenary|PPRO|2025 -> PPRO|2025-1|foil|English|ffvii+tourney+universesbeyond+borderless | 29999.99
Ultima (Borderless) [Standard Showdown Promos] | Near Mint Foil | MTG-SSP-001-CQIMFXH56C-4 | aliasing detected ~ Ultima|FIN|328|foil|English|boosterfun+ffxiv+unive -> PSS5|1|foil|English|ffxvi+instore+standardshowdown+universesbeyond+borderless | 8.2
Terminal Velocity [Promo Pack: Edge of Eternities] | Near Mint | PEOE-163-EN-NF-1 | landed on another printing:   on Terminal Velocity|PEOE|163p|nonfoil -> PEOE|163p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.3
Terminal Velocity [Promo Pack: Edge of Eternities] | Near Mint Foil | PEOE-163-EN-FO-1 | landed on another printing:   on Terminal Velocity|PEOE|163p|foil -> PEOE|163p|foil|English|planeswalkerstamped+promopack+stamped | 0.3
Culling Ritual (Borderless) [WPN & Gateway Promos] | Near Mint | MTG-WPN-001-RIQSC7HDMF-1 | landed on another printing: WPN 1 on Culling Ritual|PW25|4|nonfoil -> PW25|4|nonfoil|English|commanderparty+ffiv+universesbeyond+wizardsplaynetwork+borderless | 3.9
Culling Ritual (Borderless) [WPN & Gateway Promos] | Near Mint Foil | MTG-WPN-001-RIQSC7HDMF-4 | landed on another printing: WPN 1 on Culling Ritual|PW25|4|foil -> PW25|4|foil|English|commanderparty+ffiv+universesbeyond+wizardsplaynetwork+borderless | 17.5
Sephiroth, Planet's Heir (Costco Bundle) [Unique and Miscellaneous Promos] Foil | Near Mint Foil | MTG-UMP-004-F-LYT8LS5CAT | unknown edition -> PMEI|2025-14|foil|English|ffvii+mediainsert+resale+universesbeyond | 0.9
All-You-Can-Eat Buffet [Mystery Booster: Convention Edition Exclusives] | Near Mint | MTG-CMB1-RQZ84QLA2R-1 | landed on another printing: CMB1 on All-You-Can-Eat Buffet|PF25|8|nonf -> PF25|8|nonfoil|English|playtest | 0.3
Chrome Host Seedshark [Unique and Miscellaneous Promos] Foil | Near Mint Foil | MTG-UMP-004-F-4JH3J17YER | landed on another printing: UMP 4 on Chrome Host Seedshark|PMEI|2025-2 -> PMEI|2025-20|foil|English|mediainsert+resale | 0.3
Spaghetti Junction [Mystery Booster: Convention Edition Exclusives] | Near Mint | MTG-CMB1-8G3KEBY8M8-1 | landed on another printing: CMB1 on Spaghetti Junction|PF25|16|nonfoil -> PF25|16|nonfoil|English|playtest | 0.2
Anti-Venom, Horrifying Healer (Borderless) [Media Promos] Foil | Near Mint | MTG-MEDIA-001-F-SGNR7A5R | landed on another printing: MEDIA 1 on Anti-Venom, Horrifying Healer|P -> LMAR|1|foil|English|boosterfun+universesbeyond+borderless | 46
Colonel John Jameson - Huntmaster of the Fells (Borderless) [Media Promos] Foil | Near Mint Foil | MTG-MEDIA-003-F-1IH3XDBQ | unknown edition -> LMAR|3|foil|English|universesbeyond+borderless | 10.5
Cloud, Midgar Mercenary [Unique and Miscellaneous Promos] Foil | Near Mint Foil | MTG-UMP-001-F-BBG32GI7GB | landed on another printing: UMP 1 on Cloud, Midgar Mercenary|PMEI|2025 -> PMEI|2025-21|foil|English|ffvii+mediainsert+universesbeyond | 42.3
Ultimate Green Goblin [Play Promos] | Near Mint Foil | MTG-PLAY-005-OUGCEGLUCW- | landed on another printing: PLAY 5 on Ultimate Green Goblin|PW25|12|fo -> PW25|12|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 1.8
Spider-Ham, Peter Porker [Play Promos] | Near Mint Foil | MTG-PLAY-002-J7X7C3C4DZ- | landed on another printing: PLAY 2 on Spider-Ham, Peter Porker|PW25|10 -> PW25|10|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 1.1
Mary Jane Watson [Play Promos] | Near Mint Foil | MTG-PLAY-004-SHVC0DML2N- | landed on another printing: PLAY 4 on Mary Jane Watson|PW25|11|foil -> PW25|11|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 3
Carnage, Crimson Chaos [Play Promos] | Near Mint Foil | MTG-PLAY-003-ECFJTWTC3A- | aliasing detected ~ Carnage, Crimson Chaos|PW25|13|foil|English|standa -> PW25|13|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 5.6
Cheer [Special Occasion] Foil | Near Mint Foil | MTG-SPECIAL-001-F-GMWOA6 | landed on another printing: SPECIAL 1 on Cheer|HHO|25|foil -> HHO|25|foil|English|event | 38.8
Gran-Gran [Unique and Miscellaneous Promos] | Near Mint Foil | MTG-UMP-001-T5JLWNJ3M9-4 | landed on another printing: UMP 1 on Gran-Gran|PW25|14|foil -> PW25|14|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 3.2
Unlucky Cabbage Merchant [Unique and Miscellaneous Promos] | Near Mint Foil | MTG-UMP-003-TKRN3FMC9B-4 | landed on another printing: UMP 3 on Unlucky Cabbage Merchant|PW25|15| -> PW25|15|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 1.3
Yuna, Grand Summoner (Borderless) [WPN & Gateway Promos] Foil | Near Mint Foil | MTG-WPN-001-F-MSBE59WHTQ | landed on another printing: WPN 1 on Yuna, Grand Summoner|PW25|16|foil -> PW25|16|foil|English|ffx+playpromo+universesbeyond+wizardsplaynetwork+borderless | 29.6
Aang, Air Nomad [Media Promos] Foil | Near Mint Foil | MTG-MEDIA-001-F-G5FYTSXD | landed on another printing: MEDIA 1 on Aang, Air Nomad|PMEI|2025-25|fo -> PMEI|2025-25|foil|English|mediainsert+resale+universesbeyond | 0.3
Spider-Man, Miles Morales [Unique and Miscellaneous Promos] Foil | Near Mint Foil | MTG-UMP-008-F-ASL7UFOPV8 | landed on another printing: UMP 8 on Spider-Man, Miles Morales|PMEI|20 -> PMEI|2025-23|foil|English|mediainsert+resale+universesbeyond | 7.7
Courier of Comestibles (Borderless) [Unique and Miscellaneous Promos] | Near Mint Foil | MTG-UMP-004-I99OMDRLRZ-4 | landed on another printing: UMP 4 on Courier of Comestibles|PW26|6|foi -> PW26|6|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+borderless | 1.7
Lightning Bolt (Borderless) [Unique and Miscellaneous Promos] | Near Mint Foil | MTG-UMP-002-TNON0FKSZ0-4 | landed on another printing: UMP 2 on Lightning Bolt|PW26|5|foil -> PW26|5|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork+borderless | 9.8
Spicy Oatmeal Pizza (Borderless) [Unique and Miscellaneous Promos] | Near Mint | MTG-UMP-003-IDGBF9XUHD-1 | landed on another printing: UMP 3 on Spicy Oatmeal Pizza|PW26|7|nonfoi -> PW26|7|nonfoil|English|universesbeyond+wizardsplaynetwork+borderless | 0.4
Spicy Oatmeal Pizza (Borderless) [Unique and Miscellaneous Promos] | Near Mint Foil | MTG-UMP-003-IDGBF9XUHD-4 | landed on another printing: UMP 3 on Spicy Oatmeal Pizza|PW26|7|foil -> PW26|7|foil|English|universesbeyond+wizardsplaynetwork+borderless | 1.6
Lightning Greaves (382) (Pool Party Foil) [Secret Lair Drop Series] Foil | Near Mint Foil | MTG-SLD-382-F-ZLNZ5EQ93W | unknown variant -> SLD|IFIYW-9|foil|English|dazzlefoil+universesbeyond | 7
Thrill of Possibility (615) [Secret Lair Drop Series] | Near Mint | MTG-SLD-615-NHCIFF0KLJ-1 | unknown variant -> SLD|IFIYW-3|nonfoil|English|universesbeyond | 0.9
Thrill of Possibility (615) [Secret Lair Drop Series] | Near Mint Foil | MTG-SLD-615-NHCIFF0KLJ-4 | unknown variant -> SLD|IFIYW-3|foil|English|universesbeyond | 0.8
Cyclonic Rift (JP Alternate Art) (Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] Foil | Near Mint Foil | MTG-SOA-152-F-WJXM2EVZI7 | landed on another printing: SOA 152 on Cyclonic Rift|SOA|144|foil -> SOA|144|foil|Japanese|silverscroll+borderless+showcase | 338.6
Appa, Aang's Companion [Media Promos] Foil | Near Mint Foil | MTG-MEDIA-002-F-NQPIHEZL | landed on another printing: MEDIA 2 on Appa, Aang's Companion|PMEI|202 -> PMEI|2026-8|foil|English|mediainsert+resale+universesbeyond | 0.2
An Unexpected Party (Extended Art) [Promo Pack: The Hobbit] | Near Mint | MTG-PRM-001-F-GAFNFR2JZ8 | unknown edition -> PW26|14|nonfoil|English|universesbeyond+wizardsplaynetwork+extendedart | 1.1
Into the Flood Maw (Retro Frame) [WPN & Gateway Promos] Foil | Near Mint | MTG-WPN-001-F-TLZZMF2XHZ | landed on another printing: WPN 1 on Into the Flood Maw|PW26|8|foil -> PW26|8|foil|English|standardshowdown+wizardsplaynetwork+retroframe | 55.3
Into the Flood Maw (Retro Frame) [WPN & Gateway Promos] | Near Mint | MTG-WPN-001-TLZZMF2XHZ-1 | landed on another printing: WPN 1 on Into the Flood Maw|PW26|8|nonfoil -> PW26|8|nonfoil|English|standardshowdown+wizardsplaynetwork+retroframe | 4.1
Access Tunnel (Retro Frame) [WPN & Gateway Promos] Foil | Near Mint | MTG-WPN-002-F-T6KVSBU2QK | landed on another printing: WPN 2 on Access Tunnel|PW26|9|foil -> PW26|9|foil|English|commanderparty+wizardsplaynetwork+retroframe | 1.2
Ancestral Recall (LP) [Unlimited Edition] [PICS] | Lightly Played |  | aliasing detected ~ Ancestral Recall|2ED|48|nonfoil|English||rare||897 -> 2ED|48|nonfoil|English| | 5000
Mox Pearl (Damaged) [Limited Edition Alpha] [PICS] | Damaged |  | aliasing detected ~ Mox Pearl|2ED|264|nonfoil|English||rare||9145|c84e -> LEA|263|nonfoil|English| | 5500
Mox Sapphire (HP) [Unlimited Edition] [PICS] | Heavily Played |  | aliasing detected ~ Mox Sapphire|2ED|266|nonfoil|English||rare||9147|f -> 2ED|266|nonfoil|English| | 4000
Mister Fantastic, Reed Richards [Standard Showdown Promos] Foil | Near Mint | MTG-SSP-002-F-HZNK10VF6C | aliasing detected ~ Mister Fantastic, Reed Richards|MSH|66|foil|Englis -> PW26|10|foil|English|commanderparty+universesbeyond+wizardsplaynetwork | 2.5
Sazh's Chocobo [Unique and Miscellaneous Promos] Foil | Near Mint | MTG-UMP-001-F-CG3QKVYBYH | landed on another printing: UMP 1 on Sazh's Chocobo|PMEI|2026-17|foil -> PMEI|2026-17|foil|English|mediainsert+resale+universesbeyond | 0.7
Spider-Man, Peter Parker [Unique and Miscellaneous Promos] Foil | Near Mint | MTG-UMP-003-F-QN1EAPBEYB | landed on another printing: UMP 3 on Spider-Man, Peter Parker|PMEI|202 -> PMEI|2026-9|foil|English|mediainsert+resale+universesbeyond | 1
Quietus Spike [101/500] (Schematic) (Serial Numbered) [The Brothers' War Retro Artifacts] Foil | Near Mint Foil |  | landed on another printing:   on Quietus Spike|BRR|109z|foil -> BRR|109z|foil|English|doublerainbow+serialized+retroframe | 400
Inspiring Statuary [179/500] (Schematic) (Serial Numbered) [The Brothers' War Retro Artifacts] Foil | Near Mint Foil |  | landed on another printing:   on Inspiring Statuary|BRR|85z|foil -> BRR|85z|foil|English|doublerainbow+serialized+retroframe | 450
Staff of Domination [462/500] (Schematic) (Serial Numbered) [The Brothers' War Retro Artifacts] Foil | Near Mint Foil |  | landed on another printing:   on Staff of Domination|BRR|119z|foil -> BRR|119z|foil|English|doublerainbow+serialized+retroframe | 699.99
The Seventh Doctor [191/507] (Serial Numbered) (Showcase) (Borderless) [Doctor Who] Foil | Near Mint Foil |  | landed on another printing:   on The Seventh Doctor|WHO|558z|foil -> WHO|558z|foil|English|boosterfun+doublerainbow+serialized+universesbeyond+borderless+showcase | 400
The Eighth Doctor [345/508] (Serial Numbered) (Showcase) (Borderless) [Doctor Who] Foil | Near Mint Foil |  | landed on another printing:   on The Eighth Doctor|WHO|559z|foil -> WHO|559z|foil|English|boosterfun+doublerainbow+serialized+universesbeyond+borderless+showcase | 350
Rakdos, Lord of Riots (Retro Frame) [493/500] (Serial Numbered) [Ravnica Remastered] Foil | Near Mint Foil |  | landed on another printing:   on Rakdos, Lord of Riots|RVR|379z|foil -> RVR|379z|foil|English|boosterfun+doublerainbow+serialized+retroframe | 700
Tetsuko Umezawa, Fugitive [287/500] (Serial Numbered) (Showcase) [Multiverse Legends] Foil | Near Mint Foil |  | landed on another printing:   on Tetsuko Umezawa, Fugitive|MUL|142z|fo -> MUL|142z|foil|English|doublerainbow+serialized+showcase | 450
Trostani, Three Whispers [147/250] (Serial Numbered) [Murders at Karlov Manor] Foil | Near Mint Foil |  | landed on another printing:   on Trostani, Three Whispers|MKM|322z|foi -> MKM|322z|foil|English|doublerainbow+serialized | 700
Nyota Uhura, Communications Officer (Borderless) [Star Trek] | Near Mint | MTG-TRK-358-PKND13E5KI-1 | unknown card name -> TRK|358|nonfoil|English|universesbeyond+borderless | 1.1
Zephram Cochrane, Warp Pioneer [Star Trek] | Near Mint | MTG-TRK-090-TLZLEHXFNT-1 | unknown card name -> TRK|90|nonfoil|English|universesbeyond | 0.2
Zephram Cochrane, Warp Pioneer [Star Trek] Foil | Near Mint | MTG-TRK-090-F-TLZLEHXFNT | unknown card name -> TRK|90|foil|English|universesbeyond | 0.4
Crystal Ball (Retro Frame) [WPN & Gateway Promos] Foil | Near Mint | MTG-WPN-002-F-CCHXXAO7DR | landed on another printing: WPN 2 on Crystal Ball|PW26|21|foil -> PW26|21|foil|English|commanderparty+playpromo+wizardsplaynetwork+retroframe | 5
Crystal Ball (Retro Frame) [WPN & Gateway Promos] | Near Mint | MTG-WPN-002-CCHXXAO7DR-1 | landed on another printing: WPN 2 on Crystal Ball|PW26|21|nonfoil -> PW26|21|nonfoil|English|commanderparty+playpromo+wizardsplaynetwork+retroframe | 0.3
Khaaaaaaaaaaaaaannn! [Star Trek] | Near Mint | MTG-TRK-154-JGSHHIBVAP-1 | unknown card name -> TRK|154|nonfoil|English|universesbeyond | 0.2
Khaaaaaaaaaaaaaannn! [Star Trek] Foil | Near Mint | MTG-TRK-154-F-JGSHHIBVAP | unknown card name -> TRK|154|foil|English|universesbeyond | 0.4
Hellcat, Undying Vigilante [Standard Showdown Promos] Foil | Near Mint | MTG-SSP-006-F-U53MM6PVDN | aliasing detected ~ Hellcat, Undying Vigilante|MSH|170|foil|English|un -> PW26|13|foil|English|universesbeyond+wizardsplaynetwork | 5
Echo, Perceptive Prodigy [Standard Showdown Promos] Foil | Near Mint | MTG-SSP-001-F-WKNHLHBYXG | aliasing detected ~ Echo, Perceptive Prodigy|MSH|51|foil|English|unive -> PW26|11|foil|English|commanderparty+universesbeyond+wizardsplaynetwork | 7.8
Dark Deed [Standard Showdown Promos] Foil | Near Mint | MTG-SSP-003-F-TT9BOVA7DY | aliasing detected ~ Dark Deed|MSH|93|foil|English|universesbeyond|unco -> PW26|12|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 14.2
Dark Deed [Standard Showdown Promos] | Near Mint | MTG-SSP-003-TT9BOVA7DY-1 | aliasing detected ~ Dark Deed|MSH|93|nonfoil|English|universesbeyond|u -> PW26|12|nonfoil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 0.7
Encounter the Unknown (Extended Art) [MagicFest Cards] | Near Mint | MTG-MFP-005-QPFM9JUWHP-1 | landed on another printing: MFP 5 on Encounter the Unknown|PF26|18|non -> PF26|18|nonfoil|English|universesbeyond+extendedart | 20.6
Solemn Simulacrum (Extended Art) [Standard Showdown Promos] | Near Mint | MTG-SSP-007-SRYKOTPSXA-1 | aliasing detected ~ Solemn Simulacrum|MSC|453|nonfoil|English|universe -> PW26|19|nonfoil|English|playpromo+universesbeyond+wizardsplaynetwork+extendedart | 2.8
Villainous Hideout [Unique and Miscellaneous Promos] Foil | Near Mint | MTG-UMP-003-F-QHXUBVWPCJ | landed on another printing: UMP 3 on Villainous Hideout|PMEI|2026-29|f -> PMEI|2026-29|foil|English|mediainsert+resale+universesbeyond | 0.8
Doctor Doom, King of Latveria (Borderless) (0003) [Unique and Miscellaneous Promos] Foil | Near Mint | MTG-UMP-003-F-DFW3NZGPUM | unknown variant -> LMAR|7|foil|English|universesbeyond+borderless | 66.6
Venom, Eddie Brock [Unique and Miscellaneous Promos] Foil | Near Mint | MTG-UMP-005-F-KU4EUYAHKM | landed on another printing: UMP 5 on Venom, Eddie Brock|PMEI|2026-28|f -> PMEI|2026-28|foil|English|mediainsert+resale+universesbeyond | 5.1
Preordain [MagicFest Cards] | Near Mint | MTG-MFP-002-2FHGNECXTJ-1 | landed on another printing: MFP 2 on Preordain|PF26|7|nonfoil -> PF26|7|nonfoil|English| | 11.6
Explore (Extended Art) [MagicFest Cards] Foil | Near Mint | MTG-MFP-008-F-VYBF8ALKQK | landed on another printing: MFP 8 on Explore|PF26|13|foil -> PF26|13|foil|English|universesbeyond+extendedart | 9.5
Fact or Fiction (Extended Art) [MagicFest Cards] Foil | Near Mint | MTG-MFP-002-F-CPSMGRQTNV | landed on another printing: MFP 2 on Fact or Fiction|PF26|12|foil -> PF26|12|foil|English|universesbeyond+extendedart | 6.4
```

stompinggrounds

```
Eowyn, Shieldmaiden (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | Lightly Played Foil | LTC-81-EN-FO-2 | landed on another printing: LTC 81 -> LTC|81|etched|English|thick+universesbeyond | 2
Galadriel, Elven-Queen (Display Commander) [The Lord of the Rings: Tales of Middle-Earth Commander] | Lightly Played Foil | LTC-83-EN-FO-2 | landed on another printing: LTC 83 -> LTC|83|etched|English|thick+universesbeyond | 2
Huntmaster of the Fells // Ravager of the Fells (Sketch) [Secret Lair Drop Promos] | Lightly Played Foil | PSLD-700//700-EN-FO-2 | aliasing detected ~ Huntmaster of the Fells // Ravager of the Fells|SL -> SLD|700|foil|English|sldbonus | 3
Plains // Battlefield Forge [Secret Lair Drop Promos] | Lightly Played Foil | PSLD-670//669-EN-FO-2 | unknown card name -> SLD|670|foil|English|glossy+sldbonus | 31.5
Blue Elemental Blast [Media Promos] | Lightly Played | PMEI-5-EN-NF-2 | landed on another printing: PMEI 5 on Blue Elemental Blast|PMEI|1995-2 -> PMEI|1995-2|nonfoil|English|mediainsert | 3.5
Kaust, Eyes of the Glade (Display Commander) [Murders at Karlov Manor Commander] | Near Mint Foil | MKC-49-EN-FO-1 | landed on another printing: MKC 49 -> MKC|49|etched|English|thick | 2
Disa the Restless (Display Commander) [Modern Horizons 3 Commander] | Near Mint Foil | M3C-144-EN-FO-1 | landed on another printing: M3C 144 -> M3C|144|etched|English|thick | 2
Omo, Queen of Vesuva (Display Commander) [Modern Horizons 3 Commander] | Near Mint Foil | M3C-145-EN-FO-1 | landed on another printing: M3C 145 -> M3C|145|etched|English|thick | 2
Ulalek, Fused Atrocity (Display Commander) (Ripple Foil) [Modern Horizons 3 Commander] | Near Mint Foil | M3C-147-RIPPLE-EN-FO-1 | landed on another printing: M3C 147 -> M3C|151|etched|English|ripplefoil+thick | 2
Shock (Graphic Novel Insert) [Media Promos] | Lightly Played Foil | PMEI-8-EN-FO-2 | landed on another printing: PMEI 8 on Shock|PMEI|2024-9|foil -> PMEI|2024-9|foil|English|mediainsert | 2.5
Darkness (Showcase) [Edge of Eternities Special Guests] | Lightly Played | EOSG-124-EN-NF-2 | aliasing detected ~ Darkness|40K|197|nonfoil|English|universesbeyond|c -> SPG|124|nonfoil|English|boosterfun+poster+borderless | 13.5
Darkness (Showcase) [Edge of Eternities Special Guests] | Lightly Played Foil | EOSG-124-EN-FO-2 | aliasing detected ~ Darkness|LEG|94|nonfoil|English||common||3839|53b0 -> SPG|124|foil|English|boosterfun+poster+borderless | 19
Katara, the Fearless (Extended Art) [Media Promos] | Lightly Played Foil | PURL-3-KATARA-EN-FO-2 | landed on another printing: PURL 3 on Katara, the Fearless|PURL|2025-3 -> PURL|2025-3|foil|English|convention+universesbeyond+extendedart | 125
Ultimate Green Goblin [Wizards Play Network 2025] | Lightly Played | PW25-5-UGG-EN-NF-2 | landed on another printing: PW25 5 on Ultimate Green Goblin|PW25|12|no -> PW25|12|nonfoil|English|playpromo+universesbeyond+wizardsplaynetwork | 2
Ultimate Green Goblin [Wizards Play Network 2025] | Lightly Played Foil | PW25-5-UGG-EN-FO-2 | landed on another printing: PW25 5 on Ultimate Green Goblin|PW25|12|fo -> PW25|12|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 4
Zada, Hedron Grinder (Display Commander) - Thick Stock (SLD-2423) - Secret Lair Drop Series Foil | Lightly Played | MTG-SLD-2423-F-O3TOGUKVU | landed on another printing: SLD 2423 -> SLD|2423|foil|English|thick+borderless | 11
```

totalcards

```
Magic The Gathering - Unfinity - Main Event Horizon (Galaxy Foil) - 305/244 | Default Title | MTGSC-UNF-305 | landed on another printing: UNF 305 -> UNF|305|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Now You See Me . . . (Galaxy Foil) - 306/244 | Default Title | MTGSC-UNF-306 | landed on another printing: UNF 306 -> UNF|306|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Leading Performance (Galaxy Foil) - 304/244 | Default Title | MTGSC-UNF-304 | landed on another printing: UNF 304 -> UNF|304|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Park Re-Entry (Galaxy Foil) - 308/244 | Default Title | MTGSC-UNF-308 | landed on another printing: UNF 308 -> UNF|308|foil|English|boosterfun+galaxyfoil | 0.45
Magic The Gathering - Unfinity - Sanguine Sipper (Galaxy Foil) - 312/244 | Default Title | MTGSC-UNF-312 | landed on another printing: UNF 312 -> UNF|312|foil|English|boosterfun+galaxyfoil | 0.28
Magic The Gathering - Unfinity - Solaflora, Intergalactic Icon (Galaxy Foil) - 313/244 | Default Title | MTGSC-UNF-313 | landed on another printing: UNF 313 -> UNF|313|foil|English|boosterfun+galaxyfoil | 1.95
Magic The Gathering - Unfinity - Animate Object (Galaxy Foil) - 319/244 | Default Title | MTGSC-UNF-319 | landed on another printing: UNF 319 -> UNF|319|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Fluros of Myra's Marvels (Galaxy Foil) - 332/244 | Default Title | MTGSC-UNF-332 | landed on another printing: UNF 332 -> UNF|332|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Glitterflitter (Galaxy Foil) - 334/244 | Default Title | MTGSC-UNF-334 | landed on another printing: UNF 334 -> UNF|334|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Black Hole (Galaxy Foil) - 353/244 | Default Title | MTGSC-UNF-353 | landed on another printing: UNF 353 -> UNF|353|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Haberthrasher (Galaxy Foil) - 362/244 | Default Title | MTGSC-UNF-362 | landed on another printing: UNF 362 -> UNF|362|foil|English|boosterfun+galaxyfoil | 0.45
Magic The Gathering - Unfinity - Photo Op (Galaxy Foil) - 369/244 | Default Title | MTGSC-UNF-369 | landed on another printing: UNF 369 -> UNF|369|foil|English|boosterfun+galaxyfoil | 2.95
Magic The Gathering - Unfinity - Rat in the Hat (Galaxy Foil) - 372/244 | Default Title | MTGSC-UNF-372 | landed on another printing: UNF 372 -> UNF|372|foil|English|boosterfun+galaxyfoil | 0.28
Magic The Gathering - Unfinity - Nocturno of Myra's Marvels (Galaxy Foil) - 368/244 | Default Title | MTGSC-UNF-368 | landed on another printing: UNF 368 -> UNF|368|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - A Real Handful (Galaxy Foil) - 373/244 | Default Title | MTGSC-UNF-373 | landed on another printing: UNF 373 -> UNF|373|foil|English|boosterfun+galaxyfoil | 0.28
Magic The Gathering - Unfinity - Scared Stiff (Galaxy Foil) - 376/244 | Default Title | MTGSC-UNF-376 | landed on another printing: UNF 376 -> UNF|376|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Knife and Death (Galaxy Foil) - 363/244 | Default Title | MTGSC-UNF-363 | landed on another printing: UNF 363 -> UNF|363|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Carnival Barker (Galaxy Foil) - 388/244 | Default Title | MTGSC-UNF-388 | landed on another printing: UNF 388 -> UNF|388|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Wolf in _____ Clothing (Galaxy Foil) - 381/244 | Default Title | MTGSC-UNF-381 | landed on another printing: UNF 381 -> UNF|381|foil|English|boosterfun+galaxyfoil | 0.18
Magic The Gathering - Unfinity - Devil K. Nevil (Galaxy Foil) - 390/244 | Default Title | MTGSC-UNF-390 | landed on another printing: UNF 390 -> UNF|390|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - _____ Balls of Fire (Galaxy Foil) - 386/244 | Default Title | MTGSC-UNF-386 | landed on another printing: UNF 386 -> UNF|386|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Don't Try This at Home (Galaxy Foil) - 391/244 | Default Title | MTGSC-UNF-391 | landed on another printing: UNF 391 -> UNF|391|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Goblin Cruciverbalist (Galaxy Foil) - 396/244 | Default Title | MTGSC-UNF-396 | landed on another printing: UNF 396 -> UNF|396|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Omniclown Colossus // Pie-roclasm (Galaxy Foil) - 402/244 | Default Title | MTGSC-UNF-402 | landed on another printing: UNF 402 -> UNF|402|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Opening Ceremony (Galaxy Foil) - 404/244 | Default Title | MTGSC-UNF-404 | landed on another printing: UNF 404 -> UNF|404|foil|English|boosterfun+galaxyfoil | 3.95
Magic The Gathering - Unfinity - Rock Star (Galaxy Foil) - 408/244 | Default Title | MTGSC-UNF-408 | landed on another printing: UNF 408 -> UNF|408|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Atomwheel Acrobats (Galaxy Foil) - 416/244 | Default Title | MTGSC-UNF-416 | landed on another printing: UNF 416 -> UNF|416|foil|English|boosterfun+galaxyfoil | 0.18
Magic The Gathering - Unfinity - Centaur of Attention (Galaxy Foil) - 418/244 | Default Title | MTGSC-UNF-418 | landed on another printing: UNF 418 -> UNF|418|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Hardy of Myra's Marvels (Galaxy Foil) - 427/244 | Default Title | MTGSC-UNF-427 | landed on another printing: UNF 427 -> UNF|427|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Tug of War (Galaxy Foil) - 445/244 | Default Title | MTGSC-UNF-445 | landed on another printing: UNF 445 -> UNF|445|foil|English|boosterfun+galaxyfoil | 2.95
Magic The Gathering - Unfinity - Captain Rex Nebula (Galaxy Foil) - 450/244 | Default Title | MTGSC-UNF-450 | landed on another printing: UNF 450 -> UNF|450|foil|English|boosterfun+galaxyfoil | 1.95
Magic The Gathering - Unfinity - Tchotchke Elemental (Galaxy Foil) - 444/244 | Default Title | MTGSC-UNF-444 | landed on another printing: UNF 444 -> UNF|444|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Claire D'Loon, Joy Sculptor (Galaxy Foil) - 451/244 | Default Title | MTGSC-UNF-451 | landed on another printing: UNF 451 -> UNF|451|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - The Space Family Goblinson (Galaxy Foil) - 465/244 | Default Title | MTGSC-UNF-465 | landed on another printing: UNF 465 -> UNF|465|foil|English|boosterfun+galaxyfoil | 0.45
Magic The Gathering - Unfinity - D00-DL, Caricaturist (Galaxy Foil) - 473/244 | Default Title | MTGSC-UNF-473 | landed on another printing: UNF 473 -> UNF|473|foil|English|boosterfun+galaxyfoil | 1.95
Magic The Gathering - Unfinity - Swamp (Galaxy Foil) - 488/244 | Default Title | MTGSC-UNF-488 | landed on another printing: UNF 488 -> UNF|488|foil|English|boosterfun+galaxyfoil | 7.95
Magic The Gathering - Unfinity - Urza's Fun House (Galaxy Foil) - 485/244 | Default Title | MTGSC-UNF-485 | landed on another printing: UNF 485 -> UNF|485|foil|English|boosterfun+galaxyfoil | 0.95
Magic The Gathering - Unfinity - Plains (Galaxy Foil) - 486/244 | Default Title | MTGSC-UNF-486 | landed on another printing: UNF 486 -> UNF|486|foil|English|boosterfun+galaxyfoil | 1.95
Magic The Gathering - Unfinity - Katerina of Myra's Marvels (Galaxy Foil) - 496/244 | Default Title | MTGSC-UNF-496 | landed on another printing: UNF 496 -> UNF|496|foil|English|boosterfun+galaxyfoil+showcase | 0.95
Magic The Gathering - Unfinity - Nocturno of Myra's Marvels (Galaxy Foil) - 499/244 | Default Title | MTGSC-UNF-499 | landed on another printing: UNF 499 -> UNF|499|foil|English|boosterfun+galaxyfoil+showcase | 0.95
Magic The Gathering - Unfinity - Fluros of Myra's Marvels (Galaxy Foil) - 498/244 | Default Title | MTGSC-UNF-498 | landed on another printing: UNF 498 -> UNF|498|foil|English|boosterfun+galaxyfoil+showcase | 0.95
Magic The Gathering - Unfinity - Jermane, Pride of the Circus (Galaxy Foil) - 504/244 | Default Title | MTGSC-UNF-504 | landed on another printing: UNF 504 -> UNF|504|foil|English|boosterfun+galaxyfoil+showcase | 1.95
Magic The Gathering - Unfinity - Angelic Harold (Galaxy Foil) - 506/244 | Default Title | MTGSC-UNF-506 | landed on another printing: UNF 506 -> UNF|506|foil|English|boosterfun+galaxyfoil+showcase | 0.28
Magic The Gathering - Unfinity - Captain Rex Nebula (Galaxy Foil) - 508/244 | Default Title | MTGSC-UNF-508 | landed on another printing: UNF 508 -> UNF|508|foil|English|boosterfun+galaxyfoil+showcase | 1.95
Magic The Gathering - Unfinity - Dee Kay, Finder of the Lost (Galaxy Foil) - 510/244 | Default Title | MTGSC-UNF-510 | landed on another printing: UNF 510 -> UNF|510|foil|English|boosterfun+galaxyfoil+showcase | 0.28
Magic The Gathering - Unfinity - Pietra, Crafter of Clowns (Galaxy Foil) - 519/244 | Default Title | MTGSC-UNF-519 | landed on another printing: UNF 519 -> UNF|519|foil|English|boosterfun+galaxyfoil+showcase | 0.28
Magic The Gathering - Unfinity - Lila, Hospitality Hostess (Galaxy Foil) - 513/244 | Default Title | MTGSC-UNF-513 | landed on another printing: UNF 513 -> UNF|513|foil|English|boosterfun+galaxyfoil+showcase | 2.95
Magic The Gathering - Unfinity - Roxi, Publicist to the Stars (Galaxy Foil) - 520/244 | Default Title | MTGSC-UNF-520 | landed on another printing: UNF 520 -> UNF|520|foil|English|boosterfun+galaxyfoil+showcase | 0.28
Magic The Gathering - Unfinity - Truss, Chief Engineer (Galaxy Foil) - 523/244 | Default Title | MTGSC-UNF-523 | landed on another printing: UNF 523 -> UNF|523|foil|English|boosterfun+galaxyfoil+showcase | 0.95
Magic The Gathering - Unfinity - Tusk and Whiskers (Galaxy Foil) - 524/244 | Default Title | MTGSC-UNF-524 | landed on another printing: UNF 524 -> UNF|524|foil|English|boosterfun+galaxyfoil+showcase | 0.28
Magic The Gathering - Unfinity - D00-DL, Caricaturist (Galaxy Foil) - 525/244 | Default Title | MTGSC-UNF-525 | landed on another printing: UNF 525 -> UNF|525|foil|English|boosterfun+galaxyfoil+showcase | 1.95
Magic The Gathering - Multiverse Legends - Renata, Called to the Hunt (Etched Foil Card) - 0093 | Default Title | MTGSC-MUL-0093 | landed on another printing: MUL 93 -> MUL|93|etched|English| | 0.45
Magic The Gathering - Multiverse Legends - Raff, Weatherlight Stalwart (Etched Foil Card) - 0121 | Default Title | MTGSC-MUL-0121 | landed on another printing: MUL 121 -> MUL|121|etched|English| | 0.45
Magic The Gathering - March of the Machine - The Aftermath - Tolarian Contempt (Halo Foil Card)  - 0192 | Default Title | MTGSC-MAT-0192 | landed on another printing: MAT 192 -> MAT|192|foil|English|boosterfun+halofoil+showcase | 0.45
Magic The Gathering - Commander Masters - Karador, Ghost Chieftain (Etched Foil) - 0581 | Default Title | MTGSC-CMM-0581 | landed on another printing: CMM 581 -> CMM|581|etched|English|boosterfun | 1.45
Magic The Gathering - Universes Beyond - Doctor Who - The Thirteenth Doctor (Surge Foil) - 0609 | Default Title | MTGSC-WHO-0609 | landed on another printing: WHO 609 -> WHO|609|foil|English|boosterfun+surgefoil+universesbeyond | 2.95
Magic The Gathering - Universes Beyond - Doctor Who - Atraxi Warden (Surge Foil) - 0617 | NM | MTGSC-WHO-0617-NM | landed on another printing: WHO 617 -> WHO|617|foil|English|boosterfun+surgefoil+universesbeyond | 1.95
Magic The Gathering - Universes Beyond - Doctor Who - An Unearthly Child (Surge Foil) - 0640 | EX | MTGSC-WHO-0640-EX | landed on another printing: WHO 640 -> WHO|640|foil|English|boosterfun+surgefoil+universesbeyond | 1.75
Magic The Gathering - Universes Beyond - Doctor Who - Seaside Citadel (Surge Foil) - 0893 | Default Title | MTGSC-WHO-0893 | landed on another printing: WHO 893 -> WHO|893|foil|English|boosterfun+surgefoil+universesbeyond | 4.95
Magic The Gathering - Universes Beyond - Doctor Who - Idris, Soul of the TARDIS (Surge Foil) - 1010 | EX | MTGSC-WHO-1010-EX | landed on another printing: WHO 1010 -> WHO|1010|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 3.75
Magic The Gathering - Universes Beyond - Doctor Who - Rassilon, the War President (Surge Foil) - 1025 | Default Title | MTGSC-WHO-1025 | landed on another printing: WHO 1025 -> WHO|1025|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 0.95
Magic The Gathering - Universes Beyond - Doctor Who - Regenerations Restored (Surge Foil) - 1026 | Default Title | MTGSC-WHO-1026 | landed on another printing: WHO 1026 -> WHO|1026|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 1.95
Magic The Gathering - Universes Beyond - Doctor Who - Trenzalore Clocktower (Surge Foil) - 1054 | Default Title | MTGSC-WHO-1054 | landed on another printing: WHO 1054 -> WHO|1054|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 1.95
Magic The Gathering - Universes Beyond - Doctor Who - Furycalm Snarl (Surge Foil) - 1090 | Default Title | MTGSC-WHO-1090 | landed on another printing: WHO 1090 -> WHO|1090|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 2.95
Magic The Gathering - Universes Beyond - Doctor Who - Horizon Canopy (Surge Foil) - 1094 | Default Title | MTGSC-WHO-1094 | landed on another printing: WHO 1094 -> WHO|1094|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 3.95
Magic The Gathering - Universes Beyond - Doctor Who - Shadowblood Ridge (Surge Foil) - 1104 | Default Title | MTGSC-WHO-1104 | landed on another printing: WHO 1104 -> WHO|1104|foil|English|boosterfun+surgefoil+universesbeyond+extendedart | 2.95
Magic The Gathering - Universes Beyond - Doctor Who - K-9, Mark I (Surge Foil) - 1128 | NM | MTGSC-WHO-1128-NM | landed on another printing: WHO 1128 -> WHO|1128|foil|English|boosterfun+surgefoil+universesbeyond+borderless+showcase | 25.95
Magic The Gathering - Universes Beyond - Doctor Who - Plains (Surge Foil) - 1157 | Default Title | MTGSC-WHO-1157 | landed on another printing: WHO 1157 -> WHO|1157|foil|English|boosterfun+surgefoil+universesbeyond | 2.45
Magic The Gathering - Universes Beyond - Doctor Who - Island (Surge Foil) - 1159 | Default Title | MTGSC-WHO-1159 | landed on another printing: WHO 1159 -> WHO|1159|foil|English|boosterfun+surgefoil+universesbeyond | 0.95
Magic The Gathering - Aetherdrift - Bulwark Ox (First Place Foil) - 0428 | Default Title | MTGSC-DFT-0428 | landed on another printing: DFT 428 -> DFT|428|foil|English|boxtopper+firstplacefoil | 4.75
Magic The Gathering - Aetherdrift - Guardian Sunmare (First Place Foil) - 0429 | Default Title | MTGSC-DFT-0429 | landed on another printing: DFT 429 -> DFT|429|foil|English|boxtopper+firstplacefoil | 13.95
Magic The Gathering - Aetherdrift - Mindspring Merfolk (First Place Foil) - 0436 | Default Title | MTGSC-DFT-0436 | landed on another printing: DFT 436 -> DFT|436|foil|English|boxtopper+firstplacefoil | 7.45
Magic The Gathering - Aetherdrift - Vnwxt, Verbose Host (First Place Foil) - 0443 | Default Title | MTGSC-DFT-0443 | landed on another printing: DFT 443 -> DFT|443|foil|English|boxtopper+firstplacefoil | 13.95
Magic The Gathering - Aetherdrift - The Speed Demon (First Place Foil) - 0453 | Default Title | MTGSC-DFT-0453 | landed on another printing: DFT 453 -> DFT|453|foil|English|boxtopper+firstplacefoil | 23.95
Magic The Gathering - Aetherdrift - Boommobile (First Place Foil) - 0454 | Default Title | MTGSC-DFT-0454 | landed on another printing: DFT 454 -> DFT|454|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Plains (First Place Foil) - 0507 | Default Title | MTGSC-DFT-0507 | landed on another printing: DFT 507 -> DFT|507|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Island (First Place Foil) - 0508 | Default Title | MTGSC-DFT-0508 | landed on another printing: DFT 508 -> DFT|508|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Swamp (First Place Foil) - 0509 | Default Title | MTGSC-DFT-0509 | landed on another printing: DFT 509 -> DFT|509|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Mountain (First Place Foil) - 0510 | Default Title | MTGSC-DFT-0510 | landed on another printing: DFT 510 -> DFT|510|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Forest (First Place Foil) - 0511 | Default Title | MTGSC-DFT-0511 | landed on another printing: DFT 511 -> DFT|511|foil|English|boxtopper+firstplacefoil | 5.45
Magic The Gathering - Aetherdrift - Boommobile (Borderless First Place Foil) - 0526 | Default Title | MTGSC-DFT-0526 | landed on another printing: DFT 526 -> DFT|526|foil|English|boxtopper+firstplacefoil+borderless | 14.95
Magic The Gathering - The Hobbit Eternal - Orcish Bowmasters (Classic Artist Surge Foil Card) - 0059 | Default Title | MTGSC-HOC-0059 | landed on another printing: HOC 59 -> HOC|59|foil|English|surgefoil+universesbeyond+borderless | 199.95
Magic The Gathering - The Hobbit Eternal - Tom Bombadil (Classic Artist Surge Foil Card) - 0078 | Default Title | MTGSC-HOC-0078 | landed on another printing: HOC 78 -> HOC|78|foil|English|surgefoil+universesbeyond+borderless | 99.95
```

wizardtower

```
Zealous Persecution (TMD1) | NM - Near Mint | MTG-546-AA-0029-1 | landed on another printing: TMD1 on Zealous Persecution|MD1|9|nonfoil -> MD1|9|nonfoil|English| | 0.65
Arlinn Kord Emblem (018) (TSOI) | SP - Slightly Played | MTG-227-AA-0014-2 | unknown card name -> TSOI|18|nonfoil|English|setpromo+token | 0.57
Static Orb (056) (MPS) - Foil | NM - Near Mint | MTG-225-F0-0042-1 | landed on another printing: MPS 56 on Static Orb|MPS|26|foil -> MPS|26|foil|English| | 160
Elspeth, Knight-Errant Emblem (004) (TMED) | NM - Near Mint | MTG-216-AA-0007-1 | landed on another printing: TMED 4 on Elspeth, Knight-Errant Emblem|TM -> TMED|G4|nonfoil|English|token | 30
Construct Token (003) (TMED) | NM - Near Mint | MTG-216-AA-0003-1 | aliasing detected ~ Construct|TMED|G3|nonfoil|English|token|token||177 -> TMED|G3|nonfoil|English|token | 3.75
Soldier Token (001) (TMED) | SP - Slightly Played | MTG-216-AA-0012-2 | landed on another printing: TMED 1 on Soldier|TMED|G1|nonfoil -> TMED|G1|nonfoil|English|token | 6.89
Ral, Izzet Viceroy Emblem (006) (TMED) | NM - Near Mint | MTG-216-AA-0011-1 | landed on another printing: TMED 6 on Ral, Izzet Viceroy Emblem|TMED|G -> TMED|G6|nonfoil|English|token | 2
Vraska, Golgari Queen Emblem (008) (TMED) | NM - Near Mint | MTG-216-AA-0015-1 | landed on another printing: TMED 8 on Vraska, Golgari Queen Emblem|TME -> TMED|G8|nonfoil|English|token | 15.5
Teferi, Hero of Dominaria Emblem (007) (TMED) | NM - Near Mint | MTG-216-AA-0014-1 | landed on another printing: TMED 7 on Teferi, Hero of Dominaria Emblem -> TMED|G7|nonfoil|English|token | 18.5
Forest (076) (GK) | MP - Moderately Played | MTG-526-AA-0083-3 | aliasing detected ~ Forest|GK1|127|nonfoil|English||common||176712|3a1 -> GK1|76|nonfoil|English| | 0.9
Forest (127) (GK) | NM - Near Mint | MTG-526-AA-0085-1 | aliasing detected ~ Forest|GK1|127|nonfoil|English||common||176712|3a1 -> GK1|127|nonfoil|English| | 0.6
Plains (100) (GK) | MP - Moderately Played | MTG-526-AA-0168-3 | aliasing detected ~ Plains|GK1|100|nonfoil|English||common||177584|936 -> GK1|100|nonfoil|English| | 0.72
Mountain (049) (GK) | SP - Slightly Played | MTG-526-AA-0149-2 | aliasing detected ~ Mountain|GK1|101|nonfoil|English||common||176716|9 -> GK1|49|nonfoil|English| | 0.67
Plains (126) (GK) | NM - Near Mint | MTG-526-AA-0169-1 | aliasing detected ~ Plains|GK1|100|nonfoil|English||common||177584|936 -> GK1|126|nonfoil|English| | 0.65
Swamp (078) (GK) | NM - Near Mint | MTG-526-AA-0238-1 | aliasing detected ~ Swamp|GK1|25|nonfoil|English||common||176719|55fce -> GK2|78|nonfoil|English| | 1.25
Dack Fayden Emblem (002) (TMED) | NM - Near Mint | MTG-216-AA-0004-1 | landed on another printing: TMED 2 on Dack Fayden Emblem|TMED|R2|nonfo -> TMED|R2|nonfoil|English|token | 4.25
Jaya Ballard Emblem (004) (TMED) | NM - Near Mint | MTG-216-AA-0009-1 | landed on another printing: TMED 4 on Jaya Ballard Emblem|TMED|R4|nonf -> TMED|R4|nonfoil|English|token | 3.25
Tamiyo, the Moon Sage Emblem (005) (TMED) | NM - Near Mint | MTG-216-AA-0013-1 | landed on another printing: TMED 5 on Tamiyo, the Moon Sage Emblem|TME -> TMED|R5|nonfoil|English|token | 32
Mountain (079) (GK) | NM - Near Mint | MTG-526-AA-0150-1 | aliasing detected ~ Mountain|GK1|101|nonfoil|English||common||176716|9 -> GK2|79|nonfoil|English| | 0.6
Island (027) (GK) | SP - Slightly Played | MTG-526-AA-0119-2 | aliasing detected ~ Island|GK1|24|nonfoil|English||common||176715|2330 -> GK2|27|nonfoil|English| | 0.62
Forest (133) (GK) | NM - Near Mint | MTG-526-AA-0086-1 | aliasing detected ~ Forest|GK1|127|nonfoil|English||common||176712|3a1 -> GK2|133|nonfoil|English| | 0.6
Plains (050) (GK) | NM - Near Mint | MTG-526-AA-0167-1 | aliasing detected ~ Plains|GK1|100|nonfoil|English||common||177584|936 -> GK2|50|nonfoil|English| | 0.75
Mountain (105) (GK) | NM - Near Mint | MTG-526-AA-0152-1 | aliasing detected ~ Mountain|GK1|101|nonfoil|English||common||176716|9 -> GK2|105|nonfoil|English| | 0.55
Island (132) (GK) | NM - Near Mint | MTG-526-AA-0121-1 | aliasing detected ~ Island|GK1|24|nonfoil|English||common||176715|2330 -> GK2|132|nonfoil|English| | 0.6
Forest (106) (GK) | NM - Near Mint | MTG-526-AA-0084-1 | aliasing detected ~ Forest|GK1|127|nonfoil|English||common||176712|3a1 -> GK2|106|nonfoil|English| | 0.55
Plains (026) (GK) | SP - Slightly Played | MTG-526-AA-0166-2 | aliasing detected ~ Plains|GK1|100|nonfoil|English||common||177584|936 -> GK2|26|nonfoil|English| | 0.67
Swamp (075) (GK) | SP - Slightly Played | MTG-526-AA-0239-2 | aliasing detected ~ Swamp|GK1|25|nonfoil|English||common||176719|55fce -> GK1|75|nonfoil|English| | 0.48
Swamp (051) (GK) | NM - Near Mint | MTG-526-AA-0237-1 | aliasing detected ~ Swamp|GK1|25|nonfoil|English||common||176719|55fce -> GK2|51|nonfoil|English| | 1.25
Dragon Token (002) (TMED) | NM - Near Mint | MTG-216-AA-0006-1 | landed on another printing: TMED 2 on Dragon|TMED|W2|nonfoil -> TMED|W2|nonfoil|English|token | 4
Beast Token (001) (TMED) | NM - Near Mint | MTG-216-AA-0001-1 | landed on another printing: TMED 1 on Beast|TMED|W1|nonfoil -> TMED|W1|nonfoil|English|token | 2.25
Garruk, Apex Predator Emblem (003) (TMED) | NM - Near Mint | MTG-216-AA-0008-1 | landed on another printing: TMED 3 on Garruk, Apex Predator Emblem|TME -> TMED|W3|nonfoil|English|token | 7.25
Snapping Drake (TM20) | NM - Near Mint | MTG-351-AA-0277-1 | landed on another printing: TM20 on Snapping Drake|M20|318|nonfoil -> M20|318|nonfoil|English|starterdeck | 0.55
Sprite Dragon (269) (Promo Pack) (PIKO) - Foil | NM - Near Mint | MTG-820-F0-07921 | landed on another printing: PIKO 269 on Sprite Dragon|IKO|369|foil -> IKO|369|foil|English|promopack | 8.5
Llanowar Visionary (193) (Promo Pack) (PM21) - Foil | SP - Slightly Played | MTG-820-F0-04894 | landed on another printing: PM21 193 on Llanowar Visionary|M21|397|foi -> M21|397|foil|English|promopack | 2.61
Heartfire Immolator (150) (Promo Pack) (PM21) - Foil | NM - Near Mint | MTG-820-F0-03665 | landed on another printing: PM21 150 on Heartfire Immolator|M21|396|fo -> M21|396|foil|English|promopack | 0.5
Heartfire Immolator (150) (Promo Pack) (PM21) | NM - Near Mint | MTG-840-AA-03537 | landed on another printing: PM21 150 on Heartfire Immolator|M21|396|no -> M21|396|nonfoil|English|promopack | 0.6
Frantic Inventory (050) (Promo Pack) (PM21) | NM - Near Mint | MTG-840-AA-02921 | landed on another printing: PM21 50 on Frantic Inventory|M21|394|nonfo -> M21|394|nonfoil|English|promopack | 0.7
Selfless Savior (036) (Promo Pack) (PM21) | NM - Near Mint | MTG-840-AA-07049 | landed on another printing: PM21 36 on Selfless Savior|M21|393|nonfoil -> M21|393|nonfoil|English|promopack | 3.75
Relic Robber (156) (Promo Pack) (PZNR) | NM - Near Mint | MTG-840-AA-06489 | landed on another printing: PZNR 156 on Relic Robber|PZNR|153p|nonfoil -> PZNR|153p|nonfoil|English|planeswalkerstamped+promopack+stamped | 0.85
Rally the Ranks (366) (Extended Art) (KHM) - Foil | NM - Near Mint | MTG-197-F0-0060-1 | landed on another printing: KHM 366 on Rally the Ranks|KHM|336|foil -> KHM|336|foil|English|boosterfun+extendedart | 1.25
Magma Opus (345) (Extended Art) (STX) | NM - Near Mint | MTG-192-AA-0048-1 | landed on another printing: STX 345 on Magma Opus|STX|346|nonfoil -> STX|346|nonfoil|English|boosterfun+extendedart | 5.25
Osgir, the Reconstructor (008) (Display Commander) (Thick Stock) (OC21) - Foil Etched | NM - Near Mint | MTG-465-FE-0003-1 | landed on another printing: OC21 8 -> OC21|8|etched|English|thick | 0.45
Willowdusk, Essence Seer (006) (Display Commander) (Thick Stock) (OC21) - Foil Etched | NM - Near Mint | MTG-465-FE-0004-1 | landed on another printing: OC21 6 -> OC21|6|etched|English|thick | 0.5
Zaffai, Thunder Conductor (004) (Display Commander) (Thick Stock) (OC21) - Foil Etched | NM - Near Mint | MTG-465-FE-0005-1 | landed on another printing: OC21 4 -> OC21|4|etched|English|thick | 0.45
Floodhound (355) (Showcase) (MH2) | NM - Near Mint | MTG-553-AA-0053-1 | landed on another printing: MH2 355 on Floodhound|MH2|335|nonfoil -> MH2|335|nonfoil|English|boosterfun+showcase | 0.25
Floodhound (355) (Showcase) (MH2) - Foil | NM - Near Mint | MTG-553-F0-0053-1 | landed on another printing: MH2 355 on Floodhound|MH2|335|foil -> MH2|335|foil|English|boosterfun+showcase | 0.35
Galea, Kindler of Hope (001) (Display Commander) (Thick Stock) (OAFC) - Foil Etched | NM - Near Mint | MTG-189-FE-0001-1 | landed on another printing: OAFC 1 -> OAFC|1|etched|English|thick | 0.5
Sefris of the Hidden Ways (003) (Display Commander) (Thick Stock) (OAFC) - Foil Etched | NM - Near Mint | MTG-189-FE-0003-1 | landed on another printing: OAFC 3 -> OAFC|3|etched|English|thick | 0.55
Drizzt Do'Urden (225) (Promo Pack) (PAFR) | NM - Near Mint | MTG-840-AA-02189 | landed on another printing: PAFR 225 on Drizzt Do'Urden|PAFR|220p|nonf -> PAFR|220p|nonfoil|English|planeswalkerstamped+promopack+stamped | 11.5
Leinore, Autumn Sovereign (001) (Display Commander) (Thick Stock) (OMIC) - Foil Etched | NM - Near Mint | MTG-185-FE-0001-1 | landed on another printing: OMIC 1 -> OMIC|1|etched|English|thick | 0.45
Strefan, Maurer Progenitor (002) (Display Commander) (Thick Stock) (OVOC) - Foil Etched | NM - Near Mint | MTG-180-FE-0002-1 | landed on another printing: OVOC 2 -> OVOC|2|etched|English|thick | 0.6
Millicent, Restless Revenant (001) (Display Commander) (Thick Stock) (OVOC) - Foil Etched | NM - Near Mint | MTG-180-FE-0001-1 | landed on another printing: OVOC 1 -> OVOC|1|etched|English|thick | 0.5
Kotori, Pilot Prodigy (078) (Display Commander) (Thick Stock) (NEC) - Foil Etched | NM - Near Mint | MTG-174-FE-0002-1 | landed on another printing: NEC 78 -> NEC|78|etched|English|boosterfun+thick | 0.35
Chishiro, the Shattered Blade (077) (Display Commander) (Thick Stock) (NEC) - Foil Etched | NM - Near Mint | MTG-174-FE-0001-1 | landed on another printing: NEC 77 -> NEC|77|etched|English|boosterfun+thick | 0.7
Anhelo, the Painter (186) (Display Commander) (Thick Stock) (NCC) - Foil Etched | NM - Near Mint | MTG-170-FE-0001-1 | landed on another printing: NCC 186 -> NCC|186|etched|English|thick | 0.65
Kitt Kanto, Mayhem Diva (189) (Display Commander) (Thick Stock) (NCC) - Foil Etched | NM - Near Mint | MTG-170-FE-0004-1 | landed on another printing: NCC 189 -> NCC|189|etched|English|thick | 0.5
Kamiz, Obscura Oculus (188) (Display Commander) (Thick Stock) (NCC) - Foil Etched | NM - Near Mint | MTG-170-FE-0003-1 | landed on another printing: NCC 188 -> NCC|188|etched|English|thick | 0.5
Henzie "Toolbox" Torre (187) (Display Commander) (Thick Stock) (NCC) - Foil Etched | NM - Near Mint | MTG-170-FE-0002-1 | landed on another printing: NCC 187 -> NCC|187|etched|English|thick | 0.75
Perrie, the Pulverizer (190) (Display Commander) (Thick Stock) (NCC) - Foil Etched | NM - Near Mint | MTG-170-FE-0005-1 | landed on another printing: NCC 190 -> NCC|190|etched|English|thick | 0.35
Nalia de'Arnise (934) (Display Commander) (Thick Stock) (CLB) - Foil Etched | NM - Near Mint | MTG-449-FE-0056-1 | landed on another printing: CLB 934 -> CLB|934|etched|English|thick | 0.45
Jared Carthalion (050) (Display Commander) (Thick Stock) (DMC) - Foil Etched | NM - Near Mint | MTG-166-FE-0005-1 | landed on another printing: DMC 50 -> DMC|50|etched|English|thick | 0.95
Abaddon the Despoiler (319) (Display Commander) (Thick Stock) (40K) - Foil Etched | NM - Near Mint | MTG-691-FE-0001-1 | landed on another printing: 40K 319 -> 40K|319|etched|English|thick+universesbeyond | 0.85
Inquisitor Greyfax (320) (Display Commander) (Thick Stock) (40K) - Foil Etched | NM - Near Mint | MTG-691-FE-0002-1 | landed on another printing: 40K 320 -> 40K|320|etched|English|thick+universesbeyond | 0.6
Szarekh, the Silent King (318) (Display Commander) (Thick Stock) (40K) - Foil Etched | NM - Near Mint | MTG-691-FE-0003-1 | landed on another printing: 40K 318 -> 40K|318|etched|English|thick+universesbeyond | 0.55
The Swarmlord (321) (Display Commander) (Thick Stock) (40K) - Foil Etched | NM - Near Mint | MTG-691-FE-0004-1 | landed on another printing: 40K 321 -> 40K|321|etched|English|thick+universesbeyond | 0.65
Mishra, Eminent One (039) (Display Commander) (Thick Stock) (BRC) - Foil | NM - Near Mint | MTG-161-F0-0006-1 | landed on another printing: BRC 39 -> BRC|39|etched|English|thick+retroframe | 0.4
Mesmeric Sliver (282) (Extended Art) (SLD) - Foil | SP - Slightly Played | MTG-607-F0-3878 | landed on another printing: SLD 282 on Mesmeric Sliver|SLD|620|foil -> SLD|620|foil|English|sldbonus+extendedart | 0.95
Diabolic Intent (084) (Promo Pack) (PBRO) | NM - Near Mint | MTG-840-AA-01905 | landed on another printing: PBRO 84 on Diabolic Intent|PBRO|89p|nonfoi -> PBRO|89p|nonfoil|English|planeswalkerstamped+promopack+stamped | 27
Ixhel, Scion of Atraxa (029) (Display Commander) (Thick Stock) (ONC) - Foil Etched | NM - Near Mint | MTG-156-FE-0001-1 | landed on another printing: ONC 29 -> ONC|29|etched|English|thick | 0.95
Brimaz, Blight of Oreskos (0135) (Display Commander) (Thick Stock) (MOC) - Foil Etched | NM - Near Mint | MTG-151-FE-0002-1 | landed on another printing: MOC 135 -> MOC|135|etched|English|thick | 0.55
Kasla, the Broken Halo (0137) (Display Commander) (Thick Stock) (MOC) - Foil Etched | NM - Near Mint | MTG-151-FE-0004-1 | landed on another printing: MOC 137 -> MOC|137|etched|English|thick | 0.55
Gimbal, Gremlin Prodigy (0136) (Display Commander) (Thick Stock) (MOC) - Foil Etched | NM - Near Mint | MTG-151-FE-0003-1 | landed on another printing: MOC 136 -> MOC|136|etched|English|thick | 0.45
Bright-Palm, Soul Awakener (0134) (Display Commander) (Thick Stock) (MOC) - Foil Etched | NM - Near Mint | MTG-151-FE-0001-1 | landed on another printing: MOC 134 -> MOC|134|etched|English|thick | 0.45
Sidar Jabari of Zhalfir (0138) (Display Commander) (Thick Stock) (MOC) - Foil Etched | NM - Near Mint | MTG-151-FE-0005-1 | landed on another printing: MOC 138 -> MOC|138|etched|English|thick | 0.6
Sauron, Lord of the Rings (0084) (Display Commander) (Thick Stock) (LTC) - Foil Etched | NM - Near Mint | MTG-684-FE-0004-1 | landed on another printing: LTC 84 -> LTC|84|etched|English|thick+universesbeyond | 0.65
Eowyn, Shieldmaiden (0081) (Display Commander) (Thick Stock) (LTC) - Foil Etched | NM - Near Mint | MTG-684-FE-0001-1 | landed on another printing: LTC 81 -> LTC|81|etched|English|thick+universesbeyond | 0.4
Galadriel, Elven-Queen (0083) (Display Commander) (Thick Stock) (LTC) - Foil Etched | NM - Near Mint | MTG-684-FE-0003-1 | landed on another printing: LTC 83 -> LTC|83|etched|English|thick+universesbeyond | 0.35
Frodo, Adventurous Hobbit (0082) (Display Commander) (Thick Stock) (LTC) - Foil Etched | NM - Near Mint | MTG-684-FE-0002-1 | landed on another printing: LTC 82 -> LTC|82|etched|English|thick+universesbeyond | 0.45
Commodore Guff (0781) (Display Commander) (Thick Stock) (CMM) - Foil Etched | NM - Near Mint | MTG-454-FE-0024-1 | landed on another printing: CMM 781 -> CMM|781|etched|English|thick | 1
Zhulodok, Void Gorger (0779) (Display Commander) (Thick Stock) (CMM) - Foil Etched | NM - Near Mint | MTG-454-FE-0173-1 | landed on another printing: CMM 779 -> CMM|779|etched|English|thick | 29
Esika, God of the Tree // The Prismatic Bridge (1208) (Display Commander) (Thick Stock) (SLD) | NM - Near Mint | MTG-607-AA-1941 | landed on another printing: SLD 1208 -> SLD|1208|nonfoil|English|thick+borderless | 33
Bloodline Keeper // Lord of Lineage (1210) (Display Commander) (Thick Stock) (SLD) | NM - Near Mint | MTG-607-AA-0689 | landed on another printing: SLD 1210 -> SLD|1210|nonfoil|English|thick+borderless | 13.5
Gisela, the Broken Blade // Brisela, Voice of Nightmares (1387) (Display Commander) (Thick Stock) (SLD) | NM - Near Mint | MTG-607-AA-2489 | landed on another printing: SLD 1387 -> SLD|1387|nonfoil|English|thick+borderless | 51
Bruna, the Fading Light // Brisela, Voice of Nightmares (1388) (Display Commander) (Thick Stock) (SLD) | NM - Near Mint | MTG-607-AA-0829 | landed on another printing: SLD 1388 -> SLD|1388|nonfoil|English|thick+borderless | 32
Westvale Abbey // Ormendahl, Profane Prince (1212) (Display Commander) (Thick Stock) (SLD) | NM - Near Mint | MTG-607-AA-7069 | landed on another printing: SLD 1212 -> SLD|1212|nonfoil|English|thick+borderless | 9.25
Ellivere of the Wild Court (0057) (Display Commander) (Thick Stock) (WOC) - Foil Etched | NM - Near Mint | MTG-144-FE-0001-1 | landed on another printing: WOC 57 -> WOC|57|etched|English|thick | 0.45
Tegwyll, Duke of Splendor (0058) (Display Commander) (Thick Stock) (WOC) - Foil Etched | NM - Near Mint | MTG-144-FE-0002-1 | landed on another printing: WOC 58 -> WOC|58|etched|English|thick | 1.25
Davros, Dalek Creator (0192) (Display Commander) (Thick Stock) (WHO) - Foil Etched | SP - Slightly Played | MTG-671-FE-0001-2 | landed on another printing: WHO 192 -> WHO|192|etched|English|thick+universesbeyond | 0.43
The Thirteenth Doctor (0195) (Display Commander) (Thick Stock) (WHO) - Foil Etched | NM - Near Mint | MTG-671-FE-0004-1 | landed on another printing: WHO 195 -> WHO|195|etched|English|thick+universesbeyond | 0.35
The Fourth Doctor (0193) (Display Commander) (Thick Stock) (WHO) - Foil Etched | NM - Near Mint | MTG-671-FE-0002-1 | landed on another printing: WHO 193 -> WHO|193|etched|English|thick+universesbeyond | 0.4
Admiral Brass, Unsinkable (0121) (Display Commander) (Thick Stock) (LCC) - Foil Etched | NM - Near Mint | MTG-139-FE-0001-1 | landed on another printing: LCC 121 -> LCC|121|etched|English|thick | 0.4
Clavileno, First of the Blessed (0122) (Display Commander) (Thick Stock) (LCC) - Foil Etched | NM - Near Mint | MTG-139-FE-0002-1 | landed on another printing: LCC 122 -> LCC|122|etched|English|thick | 0.4
Admiral Beckett Brass (1140) (Showcase) (SLD) | NM - Near Mint | MTG-607-AA-0049 | landed on another printing: SLD 1140 on Admiral Beckett Brass|SLD|1410 -> SLD|1410|nonfoil|English|showcase | 11
Mirko, Obsessive Theorist (0050) (Display Commander) (Thick Stock) (MKC) - Foil Etched | NM - Near Mint | MTG-134-FE-0002-1 | landed on another printing: MKC 50 -> MKC|50|etched|English|thick | 0.5
Nelly Borca, Impulsive Accuser (0052) (Display Commander) (Thick Stock) (MKC) - Foil Etched | NM - Near Mint | MTG-134-FE-0004-1 | landed on another printing: MKC 52 -> MKC|52|etched|English|thick | 0.4
Morska, Undersea Sleuth (0051) (Display Commander) (Thick Stock) (MKC) - Foil Etched | NM - Near Mint | MTG-134-FE-0003-1 | landed on another printing: MKC 51 -> MKC|51|etched|English|thick | 0.35
Kaust, Eyes of the Glade (0049) (Display Commander) (Thick Stock) (MKC) - Foil Etched | NM - Near Mint | MTG-134-FE-0001-1 | landed on another printing: MKC 49 -> MKC|49|etched|English|thick | 0.35
Dogmeat, Ever Loyal (1065) (Display Commander) (Thick Stock) (PIP) - Foil Etched | NM - Near Mint | MTG-677-FE-0002-1 | landed on another printing: PIP 1065 -> PIP|1065|etched|English|thick+universesbeyond | 0.45
Dr. Madison Li (1066) (Display Commander) (Thick Stock) (PIP) - Foil Etched | NM - Near Mint | MTG-677-FE-0003-1 | landed on another printing: PIP 1066 -> PIP|1066|etched|English|thick+universesbeyond | 0.3
The Wise Mothman (1067) (Display Commander) (Thick Stock) (PIP) - Foil Etched | NM - Near Mint | MTG-677-FE-0004-1 | landed on another printing: PIP 1067 -> PIP|1067|etched|English|thick+universesbeyond | 0.55
Omo, Queen of Vesuva (0145) (Display Commander) (Thick Stock) (M3C) - Foil Etched | NM - Near Mint | MTG-558-FE-0008-1 | landed on another printing: M3C 145 -> M3C|145|etched|English|thick | 0.4
Disa the Restless (0144) (Display Commander) (Thick Stock) (M3C) - Foil Etched | NM - Near Mint | MTG-558-FE-0005-1 | landed on another printing: M3C 144 -> M3C|144|etched|English|thick | 0.3
Satya, Aetherflux Genius (0146) (Display Commander) (Thick Stock) (M3C) - Foil Etched | NM - Near Mint | MTG-558-FE-0010-1 | landed on another printing: M3C 146 -> M3C|146|etched|English|thick | 0.35
Omo, Queen of Vesuva (0149) (Display Commander) (Thick Stock) (M3C) - Ripple Foil | NM - Near Mint | MTG-558-RP-0225-1 | landed on another printing: M3C 149 -> M3C|149|etched|English|ripplefoil+thick | 0.25
Satya, Aetherflux Genius (0150) (Display Commander) (Thick Stock) (M3C) - Ripple Foil | NM - Near Mint | MTG-558-RP-0263-1 | landed on another printing: M3C 150 -> M3C|150|etched|English|ripplefoil+thick | 0.25
Disa the Restless (0148) (Display Commander) (Thick Stock) (M3C) - Ripple Foil | NM - Near Mint | MTG-558-RP-0094-1 | landed on another printing: M3C 148 -> M3C|148|etched|English|ripplefoil+thick | 0.3
Full Throttle (0127) (PDFT) - Foil | NM - Near Mint | MTG-820-F0-03077 | landed on another printing: PDFT 127 -> PDFT|127p|foil|English|planeswalkerstamped+promopack+stamped | 7.25
Forest (291) (PLST) | NM - Near Mint | MTG-567-AA-1708-1 | aliasing detected ~ Forest|PLST|AKH-268|nonfoil|English||common||49630 -> PLST|NEO-292|nonfoil|English| | 0.25
Morophon, the Boundless (1944) (Display Commander) (Thick Stock) (SLD) - Foil | SP - Slightly Played | MTG-607-F0-4042 | landed on another printing: SLD 1944 -> SLD|1944|foil|English|thick+borderless | 33.25
Island (0899) (Showcase) (SLD) - Foil | NM - Near Mint | MTG-607-F0-2985 | aliasing detected ~ Island|SLD|1479★|foil|English||rare||614249|730142 -> SLD|889|foil|English|poster+sldbonus+borderless | 15
Faerie Conclave (351) (Release) (P10E) - Foil | SP - Slightly Played | MTG-800-F0-05934 | unknown edition -> P10E|1|foil|English|setpromo+tourney | 7.84
Kamahl, Pit Fighter (214) (15th Anniversary) (P15A) - Foil | MP - Moderately Played | MTG-800-F0-09783 | landed on another printing: P15A 214 on Kamahl, Pit Fighter|P15A|2|foi -> P15A|2|foil|English| | 2.03
Treetop Village (361) (Release) (P10E) - Foil | SP - Slightly Played | MTG-800-F0-19878 | unknown edition -> P10E|2|foil|English|setpromo+tourney | 7.6
B.F.M. (Big Furry Monster) (28) (UGL) | NM - Near Mint | MTG-629-AA-0002-1 | aliasing detected ~ B.F.M. (Big Furry Monster)|UGL|28|nonfoil|English| -> UGL|28|nonfoil|English| | 31
Pillage (198) (Arena League 2000) (PAL00) - Foil | MP - Moderately Played | MTG-800-F0-13903 | landed on another printing: PAL00 198 on Pillage|PAL00|5|foil -> PAL00|5|foil|English|arenaleague | 32.4
Chill (060) (Arena League 2000) (PAL00) - Foil | MP - Moderately Played | MTG-800-F0-02947 | landed on another printing: PAL00 60 on Chill|PAL00|4|foil -> PAL00|4|foil|English|arenaleague | 46.8
Plains (334) (Arena League 1999) (PAL99) - Foil | SP - Slightly Played | MTG-800-F0-14054 | landed on another printing: PAL99 334 on Plains|PAL99|7|foil -> PAL99|7|foil|English|arenaleague | 114
Swamp (341) (Arena League 1999) (PAL99) - Foil | SP - Slightly Played | MTG-800-F0-18086 | landed on another printing: PAL99 341 on Swamp|PAL99|9|foil -> PAL99|9|foil|English|arenaleague | 61.75
Curse of the Bloody Tome (050) (Gateway) (PW11) - Foil | NM - Near Mint | MTG-800-F0-03685 | landed on another printing: PW11 50 on Curse of the Bloody Tome|PW11|8 -> PW11|80|foil|English|wizardsplaynetwork | 1.25
Bloodcrazed Neonate (131) (Gateway) (PW11) - Foil | NM - Near Mint | MTG-800-F0-01921 | landed on another printing: PW11 131 on Bloodcrazed Neonate|PW11|83|fo -> PW11|83|foil|English|wizardsplaynetwork | 0.75
Gather the Townsfolk (008) (Gateway) (PW12) - Foil | NM - Near Mint | MTG-800-F0-07025 | landed on another printing: PW12 8 on Gather the Townsfolk|PW12|79|foi -> PW12|79|foil|English|wizardsplaynetwork | 0.95
Curse of Thirst (057) (Gateway) (PW12) - Foil | SP - Slightly Played | MTG-800-F0-03690 | landed on another printing: PW12 57 on Curse of Thirst|PW12|81|foil -> PW12|81|foil|English|wizardsplaynetwork | 5.23
Nearheath Stalker (100) (Gateway) (PW12) - Foil | NM - Near Mint | MTG-800-F0-12609 | landed on another printing: PW12 100 on Nearheath Stalker|PW12|82|foil -> PW12|82|foil|English|wizardsplaynetwork | 0.75
Elemental Token (001) (TDD1) | NM - Near Mint | MTG-491-AA-0005-1 | landed on another printing: TDD1 1 on Elemental|TDD1|T1|nonfoil -> TDD1|T1|nonfoil|English|token | 1.25
Goblin Token (003) (TDD1) | NM - Near Mint | MTG-491-AA-0026-1 | landed on another printing: TDD1 3 on Goblin|TDD1|T3|nonfoil -> TDD1|T3|nonfoil|English|token | 0.25
Elephant Guide (TDDD) | NM - Near Mint | MTG-493-AA-0012-1 | landed on another printing: TDDD on Elephant Guide|DDD|18|nonfoil -> DDD|18|nonfoil|English| | 6
Golem Token (001) (Judge) (J13) | NM - Near Mint | MTG-810-AA-0625 | landed on another printing: J13 1 on Golem|J13|9|nonfoil -> J13|9|nonfoil|English|judgegift+token | 1.75
Startled Awake // Persistent Nightmare (080) (Prerelease) (PSOI) - Foil | MP - Moderately Played | MTG-800-F0-17535 | landed on another printing: PSOI 80 on Startled Awake // Persistent Ni -> PSOI|88s|foil|English|datestamped+prerelease+setpromo | 3.83
Sanctifier of Souls (030) (Intro Pack) (PEMN) - Foil | NM - Near Mint | MTG-800-F0-15673 | landed on another printing: PEMN 30 on Sanctifier of Souls|PEMN|39|foi -> PEMN|39|foil|English|intropack+setpromo | 0.75
Skyship Stalker (110) (Prerelease) (PKLD) - Foil | NM - Near Mint | MTG-800-F0-16793 | landed on another printing: PKLD 110 on Skyship Stalker|PKLD|130s|foil -> PKLD|130s|foil|English|datestamped+prerelease+setpromo | 1
Progenitus (001) (Grand Prix 2017) (PGPX) - Foil | SP - Slightly Played | MTG-800-F0-14346 | landed on another printing: PGPX 1 on Progenitus|PGPX|2017|foil -> PGPX|2017|foil|English|tourney | 4.28
Inkmoth Nexus (001) (WMC Qualifier) (WMC) - Foil | NM - Near Mint | MTG-800-F0-08985 | landed on another printing: WMC 1 on Inkmoth Nexus|WMC|2017|foil -> WMC|2017|foil|English|tourney | 34
Surging Flame (006) (DCI) (PAL06) - Foil | NM - Near Mint | MTG-800-F0-17965 | aliasing detected ~ Surging Flame|CSP|99|foil|English||common||14129|9 -> PAL06|9|foil|English|arenaleague | 1
Giant Growth (001) (DCI) (PSUS) - Foil | SP - Slightly Played | MTG-800-F0-07218 | aliasing detected ~ Giant Growth|2ED|198|nonfoil|English||common||9071 -> PSUS|8|foil|English|tourney | 5.94
Two-Headed Dragon (002) (DCI) (PSUS) - Foil | NM - Near Mint | MTG-800-F0-19973 | aliasing detected ~ Two-Headed Dragon|8ED|229★|foil|English||rare||111 -> PSUS|9|foil|English|tourney | 21
Soltari Priest (001) (DCI) (PSUS) - Foil | MP - Moderately Played | MTG-800-F0-17043 | aliasing detected ~ Soltari Priest|F02|1|foil|English|fnm+tourney|rare -> PSUS|14|foil|English|tourney | 7.43
Lightning Hounds (201a) (Media) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-10737 | aliasing detected ~ Lightning Hounds|MMQ|201|foil|English||common||659 -> PMEI|2000-1|foil|English|mediainsert | 1
Scent of Cinder (96a) (Media) (PMEI) | SP - Slightly Played | MTG-810-AA-1318 | aliasing detected ~ Scent of Cinder|PMEI|1999-1|nonfoil|English|mediai -> PMEI|1999-1|nonfoil|English|mediainsert | 10.93
Josu Vess, Lich Knight (093) (Prerelease) (PDOM) - Foil | NM - Near Mint | MTG-800-F0-09681 | landed on another printing: PDOM 93 on Josu Vess, Lich Knight|PDOM|95s -> PDOM|95s|foil|English|datestamped+prerelease+setpromo | 7.25
Island (002) (Grand Prix 2018) (PGPX) - Foil | NM - Near Mint | MTG-800-F0-09261 | landed on another printing: PGPX 2 on Island|PF19|3|foil -> PGPX|2018b|foil|English|tourney | 5.5
Mountain (004) (Grand Prix 2018) (PGPX) - Foil | NM - Near Mint | MTG-800-F0-12213 | landed on another printing: PGPX 4 on Mountain|PF19|5|foil -> PGPX|2018d|foil|English|tourney | 4.25
Plains (001) (Grand Prix 2018) (PGPX) - Foil | NM - Near Mint | MTG-800-F0-13985 | landed on another printing: PGPX 1 on Plains|PF19|2|foil -> PGPX|2018a|foil|English|tourney | 6.25
Forest (005) (Grand Prix 2018) (PGPX) - Foil | NM - Near Mint | MTG-800-F0-06545 | landed on another printing: PGPX 5 on Forest|PF19|6|foil -> PGPX|2018f|foil|English|tourney | 6
Swamp (003) (Grand Prix 2018) (PGPX) - Foil | NM - Near Mint | MTG-800-F0-18017 | landed on another printing: PGPX 3 on Swamp|PF19|4|foil -> PGPX|2018c|foil|English|tourney | 8.25
Arcbound Ravager (001) (MC Qualifier) (PPRO) - Foil | NM - Near Mint | MTG-800-F0-00821 | landed on another printing: PPRO 1 on Arcbound Ravager|PPRO|2019|foil -> PPRO|2019|foil|English|tourney | 23
Thunderkin Awakener (062) (Prerelease) (PM20) - Foil | NM - Near Mint | MTG-800-F0-19469 | landed on another printing: PM20 62 on Thunderkin Awakener|PM20|162s|f -> PM20|162s|foil|English|datestamped+prerelease | 1
Sol Ring (001) (MagicFest 2019) (PF19) | SP - Slightly Played | MTG-810-AA-1394 | landed on another printing: PF19 1 on Sol Ring|PF19|7|nonfoil -> PF19|7|nonfoil|English| | 7.13
Mechagodzilla, Battle Fortress [Hangarback Walker] (001) (Welcome Back) (Borderless) (PLG20) - Foil | NM - Near Mint | MTG-800-F0-11617 | landed on another printing: PLG20 1 on Hangarback Walker|PLG20|2|foil -> PLG20|2|foil|English|godzillaseries+borderless | 25
Sengir, the Dark Baron (722) (Preview) (CMR) - Foil | NM - Near Mint | MTG-800-F0-16121 | landed on another printing: CMR 722 -> CMR|722|foil|English|prerelease | 0.75
Plains (001) (Prerelease) (PDGM) - Foil | SP - Slightly Played | MTG-800-F0-14018 | landed on another printing: PDGM 1 on Plains|PDGM|157★|foil -> PDGM|157★|foil|English|datestamped+prerelease+setpromo | 0.76
Centaur Token (001) (Judge) (J12) | NM - Near Mint | MTG-810-AA-0197 | landed on another printing: J12 1 on Centaur|J12|9|nonfoil -> J12|9|nonfoil|English|judgegift+token | 1.75
Path of Ancestry (001) (Commander) (PLG21) - Foil | NM - Near Mint | MTG-800-F0-13685 | aliasing detected ~ Path of Ancestry|AFC|254|nonfoil|English||common|| -> PLG21|C3|foil|English| | 11.5
Path of Ancestry (001) (Commander) (PLG21) | NM - Near Mint | MTG-810-AA-1089 | aliasing detected ~ Path of Ancestry|40K|287|nonfoil|English|universes -> PLG21|C3|nonfoil|English| | 7
Arcane Signet (001) (Festival) (P30M) - Foil Etched | SP - Slightly Played | MTG-800-FE-0001-2 | aliasing detected ~ Arcane Signet|AFC|197|nonfoil|English||common||243 -> P30M|1F★|etched|English| | 47.5
Lava Spike (001) (Premier Play) (PPRO) | NM - Near Mint | MTG-810-AA-0861 | landed on another printing: PPRO 1 on Lava Spike|PPRO|2022-1|nonfoil -> PPRO|2022-1|nonfoil|English|tourney | 1
Nykthos, Shrine to Nyx (003) (Premier Play) (PPRO) - Foil | NM - Near Mint | MTG-800-F0-13017 | landed on another printing: PPRO 3 on Nykthos, Shrine to Nyx|PPRO|2022 -> PPRO|2022-3|foil|English|tourney | 455
Nykthos, Shrine to Nyx (003) (Premier Play) (PPRO) | NM - Near Mint | MTG-810-AA-1069 | landed on another printing: PPRO 3 on Nykthos, Shrine to Nyx|PPRO|2022 -> PPRO|2022-3|nonfoil|English|tourney | 120
Arcane Signet (001) (Festival) (P30M) | NM - Near Mint | MTG-810-AA-0061 | aliasing detected ~ Arcane Signet|40K|227|nonfoil|English|universesbey -> P30M|1F|nonfoil|English| | 14.5
Sliver Construct (TM14) | NM - Near Mint | MTG-355-AA-0208-1 | landed on another printing: TM14 on Sliver Construct|M14|218|nonfoil -> M14|218|nonfoil|English| | 2
Beast Within (0001) (Commander Party) (Phyrexian) (PW23) - Foil | NM - Near Mint | MTG-800-F0-01621 | landed on another printing: PW23 1 on Beast Within|PW23|3|foil -> PW23|3|foil|Phyrexian|wizardsplaynetwork | 7.25
Lava Spike (001) (Premier Play) (PPRO) - Foil | SP - Slightly Played | MTG-800-F0-10498 | landed on another printing: PPRO 1 on Lava Spike|PPRO|2022-1|foil -> PPRO|2022-1|foil|English|tourney | 6.18
Cultivate (0001) (Bring-a-Friend) (PW23) - Foil | NM - Near Mint | MTG-800-F0-03625 | landed on another printing: PW23 1 on Cultivate|PW23|6|foil -> PW23|6|foil|English|bringafriend+wizardsplaynetwork | 0.8
Reliquary Tower (0001) (Commander) (Borderless) (PF23) | NM - Near Mint | MTG-810-AA-1269 | aliasing detected ~ Reliquary Tower|CMM|663|nonfoil|English|boosterfun -> PF23|3|nonfoil|English|playpromo | 14
Unclaimed Territory (001) (Commander Party) (Retro Frame) (PW23) - Foil | NM - Near Mint | MTG-800-F0-20125 | landed on another printing: PW23 1 on Unclaimed Territory|PW23|11|foil -> PW23|11|foil|English|commanderparty+wizardsplaynetwork+retroframe | 6
Ember Swallower (129) (Prerelease) (PTHS) - Foil | NM - Near Mint | MTG-800-F0-05373 | landed on another printing: PTHS 129 on Ember Swallower|PTHS|120★|foil -> PTHS|120★|foil|English|datestamped+prerelease+setpromo | 0.75
Dragon's Hoard (001) (WPN 2025) (Retro Frame) (PW25) - Foil | NM - Near Mint | MTG-800-F0-04717 | landed on another printing: PW25 1 on Dragon's Hoard|PW25|18|foil -> PW25|18|foil|English|wizardsplaynetwork+retroframe | 1.5
Batterskull (001) (Grand Prix 2014) (PGPX) - Foil | SP - Slightly Played | MTG-800-F0-01570 | landed on another printing: PGPX 1 on Batterskull|PGPX|2014|foil -> PGPX|2014|foil|English|tourney | 8.55
Transmutation Font (0001) (WPN 2024) (PW24) - Foil | NM - Near Mint | MTG-800-F0-19789 | landed on another printing: PW24 1 on Transmutation Font|PW24|11|foil -> PW24|11|foil|English|bringafriend+wizardsplaynetwork | 3.25
Rogue's Passage (001) (Commander Party) (Retro Frame) (PW24) | NM - Near Mint | MTG-810-AA-1289 | landed on another printing: PW24 1 on Rogue's Passage|PW24|10|nonfoil -> PW24|10|nonfoil|English|commanderparty+wizardsplaynetwork+retroframe | 2.75
Ravenous Squirrel (001) (WPN 2024) (Retro Frame) (PW24) - Foil | SP - Slightly Played | MTG-800-F0-14818 | landed on another printing: PW24 1 on Ravenous Squirrel|PW24|15|foil -> PW24|15|foil|English|boosterfun+wizardsplaynetwork+retroframe | 0.71
Heirloom Blade (001) (Commander Party) (Retro Frame) (PW24) | NM - Near Mint | MTG-810-AA-0681 | landed on another printing: PW24 1 on Heirloom Blade|PW24|16|nonfoil -> PW24|16|nonfoil|English|commanderparty+wizardsplaynetwork+retroframe | 0.5
Pyroblast (0002) (WPN) (Borderless) (PW23) | NM - Near Mint | MTG-810-AA-1225 | landed on another printing: PW23 2 on Pyroblast|PW23|8|nonfoil -> PW23|8|nonfoil|English|wizardsplaynetwork+borderless | 27
Arcane Signet (0001) (Commander) (PF25) | NM - Near Mint | MTG-810-AA-0057 | aliasing detected ~ Arcane Signet|40K|227|nonfoil|English|universesbey -> PF25|10|nonfoil|English|commanderpromo | 6.75
Arcane Signet (0001) (Commander) (PF25) - Foil | NM - Near Mint | MTG-800-F0-00801 | aliasing detected ~ Arcane Signet|AFC|197|nonfoil|English||common||243 -> PF25|10|foil|English|commanderpromo | 40
Culling Ritual (0001) (WPN 2025) (Borderless) (PW25) - Foil | SP - Slightly Played | MTG-800-F0-03610 | landed on another printing: PW25 1 on Culling Ritual|PW25|4|foil -> PW25|4|foil|English|commanderparty+ffiv+universesbeyond+wizardsplaynetwork+borderless | 28.5
Zidane, Tantalus Thief (0005) (WPN 2025) (PW25) - Foil | MP - Moderately Played | MTG-800-F0-21823 | unknown edition -> PMEI|2025-26|foil|English|ffix+mediainsert+resale+universesbeyond | 0.68
Monstrous Rage (002) (Retro Frame) (PW25) - Foil | SP - Slightly Played | MTG-800-F0-12102 | aliasing detected ~ Monstrous Rage|PW25|9|foil|English|standardshowdow -> PW25|9|foil|English|standardshowdown+wizardsplaynetwork+retroframe | 0.86
Doomwake Giant (165) (Prerelease) (PJOU) - Foil | NM - Near Mint | MTG-800-F0-04529 | landed on another printing: PJOU 165 on Doomwake Giant|PJOU|66★|foil -> PJOU|66★|foil|English|datestamped+prerelease+setpromo | 3.75
Soul of Ravnica (078) (Media) (PDP15) - Foil | NM - Near Mint | MTG-800-F0-17125 | aliasing detected ~ Soul of Ravnica|M15|78|foil|English||mythic||90846 -> PDP15|1|foil|English|duels | 1
Soul of Zendikar (001) (Media) (PDP15) - Foil | NM - Near Mint | MTG-800-F0-17133 | aliasing detected ~ Soul of Zendikar|C19|182|nonfoil|English||mythic|| -> PDP15|2|foil|English|duels | 1
Geist of Saint Traft (001) (WMCQ) (WMC) - Foil | NM - Near Mint | MTG-800-F0-07037 | landed on another printing: WMC 1 on Geist of Saint Traft|WMC|2014|foi -> WMC|2014|foil|English|tourney | 8.5
Garruk the Slayer (Oversized) (Challenge) (PPC1) | NM - Near Mint | MTG-856-AA-0193-1 | landed on another printing: PPC1  on Garruk the Slayer|PPC1|1|nonfoil -> PPC1|1|nonfoil|English| | 4
Silumgar's Command (252) (Prerelease) (PDTK) - Foil | NM - Near Mint | MTG-800-F0-16613 | landed on another printing: PDTK 252 on Silumgar's Command|PDTK|232s|f -> PDTK|232s|foil|English|datestamped+prerelease+setpromo | 1.25
The Ur-Dragon (003) (MagicFest 2025) (Showcase) (PF25) - Foil | NM - Near Mint | MTG-800-F0-19245 | landed on another printing: PF25 3 on The Ur-Dragon|PF25|15|foil -> PF25|15|foil|English| | 56
Kytheon's Irregulars (PORI) - Foil | NM - Near Mint | MTG-800-F0-10401 | aliasing detected ~ Kytheon's Irregulars|GN2|8|nonfoil|English||rare|| -> PORI|24s|foil|English|datestamped+prerelease+setpromo | 0.95
Desolation Twin (004) (Prerelease) (PBFZ) - Foil | NM - Near Mint | MTG-800-F0-04249 | landed on another printing: PBFZ 4 on Desolation Twin|PBFZ|6s|foil -> PBFZ|6s|foil|English|datestamped+prerelease+setpromo | 17
Painful Truths (012) (Prerelease) (PBFZ) - Foil | SP - Slightly Played | MTG-800-F0-13594 | landed on another printing: PBFZ 12 on Painful Truths|PBFZ|120s|foil -> PBFZ|120s|foil|English|datestamped+prerelease+setpromo | 2.85
Thalia, Guardian of Thraben (001) (WMC Qualifier) (WMC) - Foil | SP - Slightly Played | MTG-800-F0-18742 | landed on another printing: WMC 1 on Thalia, Guardian of Thraben|WMC|2 -> WMC|2015|foil|English|tourney | 26.6
Gran-Gran (0001) (PW25) - Foil | NM - Near Mint | MTG-800-F0-07741 | landed on another printing: PW25 1 on Gran-Gran|TLA|54|foil -> PW25|14|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 5
Kaalia of the Vast (0013) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-09717 | aliasing detected ~ Kaalia of the Vast|2X2|235|foil|English||mythic||2 -> PMEI|2025-19|foil|English|mediainsert+resale | 5.5
Lightning, Security Sergeant (0002) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-10757 | aliasing detected ~ Lightning, Security Sergeant|FIN|560|nonfoil|Engli -> PMEI|2025-12|foil|English|ffxiii+mediainsert+resale+universesbeyond | 1.25
Mary Jane Watson (0004) (Play Promo) (PW25) - Foil | NM - Near Mint | MTG-800-F0-11493 | landed on another printing: PW25 4 on Mary Jane Watson|PW25|11|foil -> PW25|11|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 4.75
Jace, Memory Adept (0002) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-09429 | aliasing detected ~ Jace, Memory Adept|M12|58|foil|English||mythic||47 -> PMEI|2024-2|foil|English|mediainsert+resale | 1.75
Nicol Bolas, Planeswalker (0010) (PMEI) - Foil | SP - Slightly Played | MTG-800-F0-12770 | aliasing detected ~ Nicol Bolas, Planeswalker|CON|120|foil|English||my -> PMEI|2025-10|foil|English|mediainsert | 3.09
Cloud, Planet's Champion (0003) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-03117 | aliasing detected ~ Cloud, Planet's Champion|FIN|552|foil|English|ffvi -> PMEI|2025-13|foil|English|ffvii+mediainsert+resale+universesbeyond | 3.25
Cloud, Midgar Mercenary (0001) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-03105 | aliasing detected ~ Cloud, Midgar Mercenary|FIN|10|foil|English|ffvii+ -> PMEI|2025-21|foil|English|ffvii+mediainsert+universesbeyond | 70
Ajani, Mentor of Heroes (0009) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-00305 | aliasing detected ~ Ajani, Mentor of Heroes|JOU|145|foil|English||myth -> PMEI|2024-3|foil|English|mediainsert+resale | 1.5
Carnage, Crimson Chaos (0003) (Play Promo) (PW25) - Foil | SP - Slightly Played | MTG-800-F0-02542 | landed on another printing: PW25 3 on Carnage, Crimson Chaos|PW25|13|f -> PW25|13|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 8.79
Sephiroth, Planet's Heir (0004) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-16141 | aliasing detected ~ Sephiroth, Planet's Heir|FIN|553|foil|English|ffvi -> PMEI|2025-14|foil|English|ffvii+mediainsert+resale+universesbeyond | 1.5
Shock (0008) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-16469 | aliasing detected ~ Shock|6ED|206|nonfoil|English||common||2733|68a68d -> PMEI|2024-9|foil|English|mediainsert | 3
Spider-Ham, Peter Porker (0002) (Play Promo) (PW25) - Foil | NM - Near Mint | MTG-800-F0-17333 | landed on another printing: PW25 2 on Spider-Ham, Peter Porker|PW25|10 -> PW25|10|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 1.75
Ultimecia, Temporal Threat (0001) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-20089 | aliasing detected ~ Ultimecia, Temporal Threat|FIN|556|nonfoil|English -> PMEI|2025-11|foil|English|ffviii+mediainsert+resale+universesbeyond | 1.75
Ultimate Green Goblin (0005) (Play Promo) (PW25) - Foil | NM - Near Mint | MTG-800-F0-20077 | landed on another printing: PW25 5 on Ultimate Green Goblin|PW25|12|fo -> PW25|12|foil|English|playpromo+universesbeyond+wizardsplaynetwork | 3
Unlucky Cabbage Merchant (0003) (Play Promo) (PW25) - Foil | NM - Near Mint | MTG-800-F0-20217 | landed on another printing: PW25 3 on Unlucky Cabbage Merchant|PW25|15 -> PW25|15|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 2
Spider-Ham, Peter Porker (0002) (Play Promo) (PW25) | NM - Near Mint | MTG-810-AA-1445 | landed on another printing: PW25 2 on Spider-Ham, Peter Porker|PW25|10 -> PW25|10|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 0.5
Gran-Gran (0001) (PW25) | NM - Near Mint | MTG-810-AA-0645 | landed on another printing: PW25 1 on Gran-Gran|TLA|54|nonfoil -> PW25|14|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork | 0.5
Mary Jane Watson (0004) (Play Promo) (PW25) | NM - Near Mint | MTG-810-AA-0913 | landed on another printing: PW25 4 on Mary Jane Watson|PW25|11|nonfoil -> PW25|11|nonfoil|English|playpromo+universesbeyond+wizardsplaynetwork | 0.5
Unlucky Cabbage Merchant (0003) (Play Promo) (PW25) | NM - Near Mint | MTG-810-AA-1753 | landed on another printing: PW25 3 on Unlucky Cabbage Merchant|PW25|15 -> PW25|15|nonfoil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 0.5
Ultimate Green Goblin (0005) (Play Promo) (PW25) | NM - Near Mint | MTG-810-AA-1741 | landed on another printing: PW25 5 on Ultimate Green Goblin|PW25|12|no -> PW25|12|nonfoil|English|playpromo+universesbeyond+wizardsplaynetwork | 0.5
Vendilion Clique (0002) (Full Art) (PSPL) - Foil | NM - Near Mint | MTG-800-F0-20501 | aliasing detected ~ Vendilion Clique|A25|76|foil|English||mythic||1614 -> PSPL|8|foil|English| | 1200
Spider-Man, Miles Morales (0008) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-17345 | aliasing detected ~ Spider-Man, Miles Morales|PMEI|2025-23|foil|Englis -> PMEI|2025-23|foil|English|mediainsert+resale+universesbeyond | 12.5
Vendilion Clique (0002) (Full Art) (PSPL) | NM - Near Mint | MTG-810-AA-1773 | aliasing detected ~ Vendilion Clique|A25|76|nonfoil|English||mythic||1 -> PSPL|8|nonfoil|English| | 120
Aerith Gainsborough (0001) (Borderless) (PPRO) | NM - Near Mint | MTG-810-AA-0009 | aliasing detected ~ Aerith Gainsborough|FIN|374|nonfoil|English|booste -> PPRO|2025-3|nonfoil|English|ffvii+tourney+universesbeyond+borderless | 655
Zack Fair (0001) (PMEI) - Foil | SP - Slightly Played | MTG-800-F0-21714 | landed on another printing: PMEI 1 on Zack Fair|FIN|45|foil -> PMEI|2026-3|foil|English|ffvii+mediainsert+universesbeyond+borderless | 49.4
Courier of Comestibles (0004) (Borderless) (PW26) - Foil | NM - Near Mint | MTG-800-F0-03437 | landed on another printing: PW26 4 on Courier of Comestibles|PW26|6|fo -> PW26|6|foil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+borderless | 2.75
Courier of Comestibles (0004) (Borderless) (PW26) | NM - Near Mint | MTG-810-AA-0265 | landed on another printing: PW26 4 on Courier of Comestibles|PW26|6|no -> PW26|6|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+borderless | 0.5
Spicy Oatmeal Pizza (0003) (Borderless) (PW26) - Foil | NM - Near Mint | MTG-800-F0-17329 | landed on another printing: PW26 3 on Spicy Oatmeal Pizza|PW26|7|foil -> PW26|7|foil|English|universesbeyond+wizardsplaynetwork+borderless | 2.5
Gishath, Sun's Avatar (0011) (PMEI) - Foil | NM - Near Mint | MTG-800-F0-07317 | aliasing detected ~ Gishath, Sun's Avatar|LCI|229|foil|English||mythic -> PMEI|2026-5|foil|English|mediainsert+resale | 7
Spicy Oatmeal Pizza (0003) (Borderless) (PW26) | NM - Near Mint | MTG-810-AA-1441 | landed on another printing: PW26 3 on Spicy Oatmeal Pizza|PW26|7|nonfo -> PW26|7|nonfoil|English|universesbeyond+wizardsplaynetwork+borderless | 0.5
Lightning Bolt (0002) (Borderless) (PW26) - Foil | NM - Near Mint | MTG-800-F0-10709 | aliasing detected ~ Lightning Bolt|2X2|361|foil|English|boosterfun+bor -> PW26|5|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork+borderless | 16
Bilbo, Luckwearer // Burglar's Plot (0002) (Extended Art) (Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 2 on Bilbo, Luckwearer // Burglar's P -> PW26|15|foil|English|commanderparty+universesbeyond+wizardsplaynetwork+extendedart | 4
An Unexpected Party // At the Door (0001) (Extended Art) (Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 1 on An Unexpected Party // At the Do -> PW26|14|foil|English|universesbeyond+wizardsplaynetwork+extendedart | 2
Access Tunnel (0002) (Promo) (Retro Frame) (PW26) - Foil | NM - Near Mint |  | aliasing detected ~ Access Tunnel|LTC|294|nonfoil|English|universesbey -> PW26|9|foil|English|commanderparty+wizardsplaynetwork+retroframe | 1.75
Into the Flood Maw (0001) (Promo) (Retro Frame) (PW26) - Foil | NM - Near Mint |  | aliasing detected ~ Into the Flood Maw|BLB|52|foil|English||uncommon|| -> PW26|8|foil|English|standardshowdown+wizardsplaynetwork+retroframe | 92
Turtle Lair (0001) (Promo) (PMEI) - Foil | NM - Near Mint |  | landed on another printing: PMEI 1 on Turtle Lair|PMEI|2026-12|foil -> PMEI|2026-12|foil|English|mediainsert+resale+universesbeyond | 2.75
Wood Elves (0004) (Extended Art) (Promo) (PW26) - Foil | NM - Near Mint |  | aliasing detected ~ Wood Elves|DCI|1|foil|English||rare||38212|de62160 -> PW26|16|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork+extendedart | 34
Wood Elves (0004) (Extended Art) (Promo) (PW26) | NM - Near Mint |  | aliasing detected ~ Wood Elves|DCI|1|foil|English||rare||38212|de62160 -> PW26|16|nonfoil|English|standardshowdown+universesbeyond+wizardsplaynetwork+extendedart | 1.25
Command Tower (0233) - Surge Foil | NM - Near Mint |  | aliasing detected ~ Command Tower|MSC|233★|foil|English|surgefoil+univ -> MSC|233★|foil|English|surgefoil+universesbeyond | 4
Command Tower (0234) - Surge Foil | NM - Near Mint |  | aliasing detected ~ Command Tower|MSC|233★|foil|English|surgefoil+univ -> MSC|234★|foil|English|surgefoil+universesbeyond | 4
Command Tower (0236) - Surge Foil | NM - Near Mint |  | aliasing detected ~ Command Tower|MSC|233★|foil|English|surgefoil+univ -> MSC|236★|foil|English|surgefoil+universesbeyond | 4
Atraxa, Praetors' Voice (0003) (Borderless) (PF26) - Foil | NM - Near Mint |  | landed on another printing: PF26 3 on Atraxa, Praetors' Voice|2XM|353| -> PF26|10|foil|English| | 44
Dark Deed (0003) (Play Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 3 on Dark Deed|PW26|12|foil -> PW26|12|foil|English|standardshowdown+universesbeyond+wizardsplaynetwork | 5.75
Mister Fantastic, Reed Richards (0002) (Play Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 2 on Mister Fantastic, Reed Richards| -> PW26|10|foil|English|commanderparty+universesbeyond+wizardsplaynetwork | 4.25
Echo, Perceptive Prodigy (0001) (Play Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 1 on Echo, Perceptive Prodigy|PW26|11 -> PW26|11|foil|English|commanderparty+universesbeyond+wizardsplaynetwork | 12.5
Hellcat, Undying Vigilante (0006) (Play Promo) (PW26) - Foil | NM - Near Mint |  | landed on another printing: PW26 6 on Hellcat, Undying Vigilante|PW26| -> PW26|13|foil|English|universesbeyond+wizardsplaynetwork | 5
Elektra, Daughter of the Hand (0004) (Play Promo) (PSPL) | NM - Near Mint |  | landed on another printing: PSPL 4 on Elektra, Daughter of the Hand|PS -> PSPL|11|nonfoil|English|universesbeyond | 22
Mister Fantastic, Reed Richards (0002) (Play Promo) (PW26) | NM - Near Mint |  | landed on another printing: PW26 2 on Mister Fantastic, Reed Richards| -> PW26|10|nonfoil|English|commanderparty+universesbeyond+wizardsplaynetwork | 0.5
Munitions Enthusiast (0006) (Extended Art) (Play Promo) (PW26) | NM - Near Mint |  | landed on another printing: PW26 6 on Munitions Enthusiast|PW26|18|non -> PW26|18|nonfoil|English|commanderparty+playpromo+universesbeyond+wizardsplaynetwork+extendedart | 5
Valley Farstead [Yavimaya, Cradle of Growth] (2813) (Borderless) (SLD) - Foil | NM - Near Mint |  | unknown card name -> SLD|2813|foil|English|universesbeyond+borderless | 40
Avengers Tower (0002) (Promo) (PMEI) - Foil | NM - Near Mint |  | landed on another printing: PMEI 2 on Avengers Tower|PMEI|2026-19|foil -> PMEI|2026-19|foil|English|mediainsert+resale+universesbeyond | 0.75
Hellcat, Undying Vigilante (0006) (Play Promo) (PW26) | NM - Near Mint |  | landed on another printing: PW26 6 on Hellcat, Undying Vigilante|PW26| -> PW26|13|nonfoil|English|universesbeyond+wizardsplaynetwork | 0.5
Forest (0289) | NM - Near Mint |  | aliasing detected ~ Forest|FRA|289|nonfoil|English||common||718618|613 -> FRA|289|nonfoil|English| | 0.25
Crystal Ball (0002) (Retro Frame) (PW26) - Foil | NM - Near Mint |  | aliasing detected ~ Crystal Ball|C18|201|nonfoil|English||uncommon||17 -> PW26|21|foil|English|commanderparty+playpromo+wizardsplaynetwork+retroframe | 8.25
```

### Foreign to landed (printings made in Japanese alone) (311)

astralgames

```
Triumph of the Hordes (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SLD-189-JA-FO-1 |  -> SOA|189|foil|Japanese|silverscroll+borderless+showcase | 50.9
Brain Freeze (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Lightly Played Foil | SOA-143-JA-FO-2 |  -> SOA|143|foil|Japanese|silverscroll+borderless+showcase | 40
Spell Pierce (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-88-JA-NF-1 |  -> SOA|88|nonfoil|Japanese|borderless+showcase | 1.9
Winds of Abandon (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-77-JA-NF-1 |  -> SOA|77|nonfoil|Japanese|borderless+showcase | 9.3
Pyretic Ritual (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SOA-176-JA-FO-1 |  -> SOA|176|foil|Japanese|silverscroll+borderless+showcase | 60.6
Prismatic Ending (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-72-JA-NF-1 |  -> SOA|72|nonfoil|Japanese|borderless+showcase | 2.7
Preordain (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SOA-151-JA-FO-1 |  -> SOA|151|foil|Japanese|silverscroll+borderless+showcase | 53.9
Culling the Weak (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SOA-157-JA-FO-1 |  -> SOA|157|foil|Japanese|silverscroll+borderless+showcase | 51.6
Crop Rotation (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-116-JA-NF-1 |  -> SOA|116|nonfoil|Japanese|borderless+showcase | 18.7
Bulk Up (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-105-JA-NF-1 |  -> SOA|105|nonfoil|Japanese|borderless+showcase | 0.9
Bitter Triumph (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SOA-156-JA-FO-1 |  -> SOA|156|foil|Japanese|silverscroll+borderless+showcase | 10.1
Big Score (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-103-JA-NF-1 |  -> SOA|103|nonfoil|Japanese|borderless+showcase | 2.8
Vampiric Tutor (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-100-JA-NF-1 |  -> SOA|100|nonfoil|Japanese|borderless+showcase | 104.7
Reprieve (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | Near Mint Foil | SOA-139-JA-FO-1 |  -> SOA|139|foil|Japanese|silverscroll+borderless+showcase | 25
Force of Will (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-84-JA-NF-1 |  -> SOA|84|nonfoil|Japanese|borderless+showcase | 183.8
Windbrisk Heights [Secret Lair Drop Series] | Near Mint Foil | SLD-436-JA-FO-1 |  -> SLD|436|foil|Japanese| | 8.6
Mosswort Bridge [Secret Lair Drop Series] | Near Mint Foil | SLD-440-JA-FO-1 |  -> SLD|440|foil|Japanese| | 21.6
Swamp (297) [Kamigawa: Neon Dynasty] | Near Mint | NEO-297-JA-NF-1 |  -> NEO|297|nonfoil|Japanese| | 4.6
Plains (293) [Kamigawa: Neon Dynasty] | Near Mint | NEO-293-JA-NF-1 |  -> NEO|293|nonfoil|Japanese| | 3.4
Plains (293) [Kamigawa: Neon Dynasty] | Near Mint Foil | NEO-293-JA-FO-1 |  -> NEO|293|foil|Japanese| | 4.7
Mountain (300) [Kamigawa: Neon Dynasty] | Near Mint | NEO-300-JA-NF-1 |  -> NEO|300|nonfoil|Japanese| | 1.9
Mountain (300) [Kamigawa: Neon Dynasty] | Near Mint Foil | NEO-300-JA-FO-1 |  -> NEO|300|foil|Japanese| | 2.6
Plains (294) [Kamigawa: Neon Dynasty] | Near Mint | NEO-294-JA-NF-1 |  -> NEO|294|nonfoil|Japanese| | 1.7
Plains (294) [Kamigawa: Neon Dynasty] | Near Mint Foil | NEO-294-JA-FO-1 |  -> NEO|294|foil|Japanese| | 4.3
Mountain (299) [Kamigawa: Neon Dynasty] | Near Mint | NEO-299-JA-NF-1 |  -> NEO|299|nonfoil|Japanese| | 3.4
Island (295) [Kamigawa: Neon Dynasty] | Near Mint | NEO-295-JA-NF-1 |  -> NEO|295|nonfoil|Japanese| | 2.4
Island (295) [Kamigawa: Neon Dynasty] | Near Mint Foil | NEO-295-JA-FO-1 |  -> NEO|295|foil|Japanese| | 3.5
Island (296) [Kamigawa: Neon Dynasty] | Near Mint | NEO-296-JA-NF-1 |  -> NEO|296|nonfoil|Japanese| | 3
Island (296) [Kamigawa: Neon Dynasty] | Lightly Played Foil | NEO-296-JA-FO-2 |  -> NEO|296|foil|Japanese| | 3.8
Forest (302) [Kamigawa: Neon Dynasty] | Near Mint | NEO-302-JA-NF-1 |  -> NEO|302|nonfoil|Japanese| | 2.1
Forest (301) [Kamigawa: Neon Dynasty] | Near Mint | NEO-301-JA-NF-1 |  -> NEO|301|nonfoil|Japanese| | 2.6
Tainted Pact (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-96-ETCH-JA-FO-1 |  -> STA|96|etched|Japanese| | 57.6
Krosan Grip (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-116-ETCH-JA-FO-1 |  -> STA|116|etched|Japanese| | 5.4
Gift of Estates (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-69-ETCH-JA-FO-1 |  -> STA|69|etched|Japanese| | 3.2
Electrolyze (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-123-ETCH-JA-FO-1 |  -> STA|123|etched|Japanese| | 2.7
Dark Ritual (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-89-ETCH-JA-FO-1 |  -> STA|89|etched|Japanese| | 51.1
Channel (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-113-ETCH-JA-FO-1 |  -> STA|113|etched|Japanese| | 10.3
Ephemerate (Japanese) [Strixhaven: Mystical Archive] | Lightly Played | STA-68-JA-NF-2 |  -> STA|68|nonfoil|Japanese| | 23.7
Ephemerate (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-68-JA-FO-1 |  -> STA|68|foil|Japanese| | 49
Teferi's Protection (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-74-JA-FO-1 |  -> STA|74|foil|Japanese| | 103.2
Counterspell (Japanese) [Strixhaven: Mystical Archive] | Lightly Played | STA-78-JA-NF-2 |  -> STA|78|nonfoil|Japanese| | 19.6
Doom Blade (Japanese) [Strixhaven: Mystical Archive] | Lightly Played Foil | STA-91-JA-FO-2 |  -> STA|91|foil|Japanese| | 5.6
Inquisition of Kozilek (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-94-JA-FO-1 |  -> STA|94|foil|Japanese| | 4.6
Tainted Pact (Japanese) [Strixhaven: Mystical Archive] | Near Mint | STA-96-JA-NF-1 |  -> STA|96|nonfoil|Japanese| | 42.3
Abundant Harvest (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-111-JA-FO-1 |  -> STA|111|foil|Japanese| | 2.4
Channel (Japanese) [Strixhaven: Mystical Archive] | Near Mint | STA-113-JA-NF-1 |  -> STA|113|nonfoil|Japanese| | 9.6
Primal Command (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-118-JA-FO-1 |  -> STA|118|foil|Japanese| | 7
Despark (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-122-JA-FO-1 |  -> STA|122|foil|Japanese| | 6.1
Time Warp (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-85-JA-FO-1 |  -> STA|85|foil|Japanese| | 55.4
Ashiok, Dream Render (Japanese Alternate Art) [War of the Spark] | Lightly Played | WAR-228-JA-NF-2 |  -> WAR|228★|nonfoil|Japanese|jpwalker | 3.7
Tamiyo, Collector of Tales (Japanese Alternate Art) [War of the Spark] | Lightly Played | WAR-220-JA-NF-2 |  -> WAR|220★|nonfoil|Japanese|jpwalker | 5.3
Ugin, the Ineffable (Japanese Alternate Art) [War of the Spark] | Lightly Played | WAR-2-JA-NF-2 |  -> WAR|2★|nonfoil|Japanese|jpwalker | 5
```

gametheory

```
Gideon Blackblade (Japanese Alternate Art) [War of the Spark] | NM-Mint | WAR-13-JA-NF-1 |  -> WAR|13★|nonfoil|Japanese|jpwalker | 7.4
Angrath, Captain of Chaos (Japanese Alternate Art) [War of the Spark] | NM-Mint Foil | WAR-227-JA-FO-1 |  -> WAR|227★|foil|Japanese|jpwalker | 4
```

gamezilla

```
Domri, Anarch of Bolas (Japanese Alternate Art) [War of the Spark] | NM Saint John | WAR-191-JA-NF-3 |  -> WAR|191★|nonfoil|Japanese|jpwalker | 3.7
Kiora, Behemoth Beckoner (Japanese Alternate Art) [War of the Spark] | NM Saint John | WAR-232-JA-NF-3 |  -> WAR|232★|nonfoil|Japanese|jpwalker | 2.2
Mysterious Egg - Mothra's Giant Cocoon (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John | IKO-385-JA-NF-3 |  -> IKO|385|nonfoil|Japanese|boosterfun+godzillaseries+borderless | 0.5
Mysterious Egg - Mothra's Giant Cocoon (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John Foil | IKO-385-JA-FO-3 |  -> IKO|385|foil|Japanese|boosterfun+godzillaseries+borderless | 2.3
Dirge Bat - Battra, Dark Destroyer (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John | IKO-386-JA-NF-3 |  -> IKO|386|nonfoil|Japanese|boosterfun+godzillaseries+borderless | 7.4
Dirge Bat - Battra, Dark Destroyer (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John Foil | IKO-386-JA-FO-3 |  -> IKO|386|foil|Japanese|boosterfun+godzillaseries+borderless | 21.7
Crystalline Giant - Mechagodzilla (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John | IKO-387-JA-NF-3 |  -> IKO|387|nonfoil|Japanese|boosterfun+godzillaseries+borderless | 12
Crystalline Giant - Mechagodzilla (Japanese Alternate Art) [Ikoria: Lair of Behemoths] | NM Saint John Foil | IKO-387-JA-FO-3 |  -> IKO|387|foil|Japanese|boosterfun+godzillaseries+borderless | 29.4
Time Warp (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-85-JA-FO-1 |  -> STA|85|foil|Japanese| | 92.7
Putrefy (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-126-JA-FO-1 |  -> STA|126|foil|Japanese| | 4.7
Growth Spiral (Japanese) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-124-JA-FO-3 |  -> STA|124|foil|Japanese| | 18.1
Channel (Japanese) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-113-JA-FO-3 |  -> STA|113|foil|Japanese| | 28.5
Adventurous Impulse (Japanese) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-112-JA-FO-3 |  -> STA|112|foil|Japanese| | 0.9
Urza's Rage (Japanese) [Strixhaven: Mystical Archive] | LP Saint John Foil | STA-110-JA-FO-5 |  -> STA|110|foil|Japanese| | 2.6
Grapeshot (Japanese) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-102-JA-FO-3 |  -> STA|102|foil|Japanese| | 62.5
Faithless Looting (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton | STA-101-JA-NF-1 |  -> STA|101|nonfoil|Japanese| | 29.9
Claim the Firstborn (Japanese) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-100-JA-FO-3 |  -> STA|100|foil|Japanese| | 1
Tainted Pact (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton | STA-96-JA-NF-1 |  -> STA|96|nonfoil|Japanese| | 67.8
Doom Blade (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-91-JA-FO-1 |  -> STA|91|foil|Japanese| | 8.5
Agonizing Remorse (Japanese) [Strixhaven: Mystical Archive] | LP Saint John Foil | STA-87-JA-FO-5 |  -> STA|87|foil|Japanese| | 0.81
Sign in Blood (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton | STA-95-JA-NF-1 |  -> STA|95|nonfoil|Japanese| | 12.7
Counterspell (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-78-JA-FO-1 |  -> STA|78|foil|Japanese| | 60.8
Ephemerate (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-68-JA-FO-1 |  -> STA|68|foil|Japanese| | 73.5
Defiant Strike (Japanese) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-66-JA-FO-1 |  -> STA|66|foil|Japanese| | 1.1
Crux of Fate (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-88-ETCH-JA-FO-3 |  -> STA|88|etched|Japanese| | 29
Divine Gambit (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-67-ETCH-JA-FO-3 |  -> STA|67|etched|Japanese| | 1.3
Doom Blade (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-91-ETCH-JA-FO-3 |  -> STA|91|etched|Japanese| | 6.9
Inquisition of Kozilek (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-94-ETCH-JA-FO-3 |  -> STA|94|etched|Japanese| | 5.2
Krosan Grip (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-116-ETCH-JA-FO-3 |  -> STA|116|etched|Japanese| | 8
Lightning Helix (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-125-ETCH-JA-FO-3 |  -> STA|125|etched|Japanese| | 11.7
Mizzix's Mastery (Japanese Foil Etched) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-106-ETCH-JA-FO-1 |  -> STA|106|etched|Japanese| | 16.6
Natural Order (Japanese Foil Etched) [Strixhaven: Mystical Archive] | LP+ Moncton Foil | STA-117-ETCH-JA-FO-1 |  -> STA|117|etched|Japanese| | 49.9
Negate (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-81-ETCH-JA-FO-3 |  -> STA|81|etched|Japanese| | 4.8
Primal Command (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-118-ETCH-JA-FO-3 |  -> STA|118|etched|Japanese| | 8.4
Stone Rain (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-108-ETCH-JA-FO-3 |  -> STA|108|etched|Japanese| | 3.7
Tendrils of Agony (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-97-ETCH-JA-FO-3 |  -> STA|97|etched|Japanese| | 7.4
Urza's Rage (Japanese Foil Etched) [Strixhaven: Mystical Archive] | NM Saint John Foil | STA-110-ETCH-JA-FO-3 |  -> STA|110|etched|Japanese| | 1.99
Forest (302) [Kamigawa: Neon Dynasty] | NM Saint John | NEO-302-JA-NF-3 |  -> NEO|302|nonfoil|Japanese| | 3.3
Forest (302) [Kamigawa: Neon Dynasty] | LP+ Fredericton Foil | NEO-302-JA-FO-4 |  -> NEO|302|foil|Japanese| | 4.6
Forest (301) [Kamigawa: Neon Dynasty] | LP+ Fredericton | NEO-301-JA-NF-4 |  -> NEO|301|nonfoil|Japanese| | 3.6
Forest (301) [Kamigawa: Neon Dynasty] | LP+ Fredericton Foil | NEO-301-JA-FO-4 |  -> NEO|301|foil|Japanese| | 3.9
Island (296) [Kamigawa: Neon Dynasty] | LP+ Fredericton | NEO-296-JA-NF-4 |  -> NEO|296|nonfoil|Japanese| | 4.4
Mountain (300) [Kamigawa: Neon Dynasty] | LP+ Fredericton | NEO-300-JA-NF-4 |  -> NEO|300|nonfoil|Japanese| | 3
Mountain (300) [Kamigawa: Neon Dynasty] | LP+ Fredericton Foil | NEO-300-JA-FO-4 |  -> NEO|300|foil|Japanese| | 4.5
Mountain (299) [Kamigawa: Neon Dynasty] | NM Saint John | NEO-299-JA-NF-3 |  -> NEO|299|nonfoil|Japanese| | 4.9
Plains (293) [Kamigawa: Neon Dynasty] | NM Saint John | NEO-293-JA-NF-3 |  -> NEO|293|nonfoil|Japanese| | 5
Plains (293) [Kamigawa: Neon Dynasty] | NM Saint John Foil | NEO-293-JA-FO-3 |  -> NEO|293|foil|Japanese| | 7.4
Swamp (298) [Kamigawa: Neon Dynasty] | NM Saint John | NEO-298-JA-NF-3 |  -> NEO|298|nonfoil|Japanese| | 6.9
Swamp (298) [Kamigawa: Neon Dynasty] | LP+ Moncton Foil | NEO-298-JA-FO-1 |  -> NEO|298|foil|Japanese| | 10.2
Swamp (297) [Kamigawa: Neon Dynasty] | NM Saint John | NEO-297-JA-NF-3 |  -> NEO|297|nonfoil|Japanese| | 7
Swamp (297) [Kamigawa: Neon Dynasty] | LP+ Moncton Foil | NEO-297-JA-FO-1 |  -> NEO|297|foil|Japanese| | 9.4
Plains (294) [Kamigawa: Neon Dynasty] | LP+ Fredericton | NEO-294-JA-NF-4 |  -> NEO|294|nonfoil|Japanese| | 3
Plains (294) [Kamigawa: Neon Dynasty] | LP+ Fredericton Foil | NEO-294-JA-FO-4 |  -> NEO|294|foil|Japanese| | 5.9
Zombify (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton Foil | SOA-166-JA-FO-1 |  -> SOA|166|foil|Japanese|silverscroll+borderless+showcase | 13.4
Winds of Abandon (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-77-JA-NF-3 |  -> SOA|77|nonfoil|Japanese|borderless+showcase | 14.3
Winds of Abandon (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-142-JA-FO-3 |  -> SOA|142|foil|Japanese|silverscroll+borderless+showcase | 94.8
Shamanic Revelation (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-187-JA-FO-3 |  -> SOA|187|foil|Japanese|silverscroll+borderless+showcase | 22.1
Royal Treatment (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-186-JA-FO-3 |  -> SOA|186|foil|Japanese|silverscroll+borderless+showcase | 9.7
Return to the Ranks (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton Foil | SOA-141-JA-FO-1 |  -> SOA|141|foil|Japanese|silverscroll+borderless+showcase | 10.4
Return the Favor (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-177-JA-FO-3 |  -> SOA|177|foil|Japanese|silverscroll+borderless+showcase | 19.3
Requisition Raid (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-75-JA-NF-3 |  -> SOA|75|nonfoil|Japanese|borderless+showcase | 0.9
Royal Treatment (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton | SOA-121-JA-NF-4 |  -> SOA|121|nonfoil|Japanese|borderless+showcase | 0.9
Pyretic Ritual (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-111-JA-NF-1 |  -> SOA|111|nonfoil|Japanese|borderless+showcase | 15
Prismatic Ending (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-72-JA-NF-1 |  -> SOA|72|nonfoil|Japanese|borderless+showcase | 4.2
Pongify (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-150-JA-FO-4 |  -> SOA|150|foil|Japanese|silverscroll+borderless+showcase | 55.8
Pongify (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton | SOA-85-JA-NF-4 |  -> SOA|85|nonfoil|Japanese|borderless+showcase | 11
Locust Spray (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-161-JA-FO-4 |  -> SOA|161|foil|Japanese|silverscroll+borderless+showcase | 6.4
Knockout Maneuver (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton | SOA-119-JA-NF-4 |  -> SOA|119|nonfoil|Japanese|borderless+showcase | 0.9
Hop to It (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-136-JA-FO-3 |  -> SOA|136|foil|Japanese|silverscroll+borderless+showcase | 16.3
Empty the Warrens (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-173-JA-FO-3 |  -> SOA|173|foil|Japanese|silverscroll+borderless+showcase | 19.2
Dismember (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton Foil | SOA-158-JA-FO-1 |  -> SOA|158|foil|Japanese|silverscroll+borderless+showcase | 62
Daze (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-145-JA-FO-4 |  -> SOA|145|foil|Japanese|silverscroll+borderless+showcase | 59.5
Crop Rotation (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-181-JA-FO-3 |  -> SOA|181|foil|Japanese|silverscroll+borderless+showcase | 241.1
Brotherhood's End (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-169-JA-FO-3 |  -> SOA|169|foil|Japanese|silverscroll+borderless+showcase | 17.4
Bitter Triumph (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton | SOA-91-JA-NF-4 |  -> SOA|91|nonfoil|Japanese|borderless+showcase | 2
Monstrous Rage (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-175-JA-FO-4 |  -> SOA|175|foil|Japanese|silverscroll+borderless+showcase | 9.4
Ad Nauseam (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-90-JA-NF-3 |  -> SOA|90|nonfoil|Japanese|borderless+showcase | 52
Vampiric Tutor (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton Foil | SOA-165-JA-FO-1 |  -> SOA|165|foil|Japanese|silverscroll+borderless+showcase | 1500
Giant Growth (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-182-JA-FO-4 |  -> SOA|182|foil|Japanese|silverscroll+borderless+showcase | 16.1
Giant Growth (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-117-JA-NF-3 |  -> SOA|117|nonfoil|Japanese|borderless+showcase | 0.9
Smallpox (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-98-JA-NF-1 |  -> SOA|98|nonfoil|Japanese|borderless+showcase | 2.5
Reprieve (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-139-JA-FO-3 |  -> SOA|139|foil|Japanese|silverscroll+borderless+showcase | 40.5
Reprieve (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-74-JA-NF-3 |  -> SOA|74|nonfoil|Japanese|borderless+showcase | 6.5
Living End (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-95-JA-NF-1 |  -> SOA|95|nonfoil|Japanese|borderless+showcase | 8.9
Force of Will (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-149-JA-FO-4 |  -> SOA|149|foil|Japanese|silverscroll+borderless+showcase | 1603
Force of Will (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-84-JA-NF-3 |  -> SOA|84|nonfoil|Japanese|borderless+showcase | 324
Disdainful Stroke (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-147-JA-FO-3 |  -> SOA|147|foil|Japanese|silverscroll+borderless+showcase | 9.8
Daze (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-80-JA-NF-3 |  -> SOA|80|nonfoil|Japanese|borderless+showcase | 6.3
Berserk (Japanese) [Secrets of Strixhaven: Mystical Archive] | NM Saint John | SOA-115-JA-NF-3 |  -> SOA|115|nonfoil|Japanese|borderless+showcase | 10.7
Awaken the Woods (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-179-JA-FO-3 |  -> SOA|179|foil|Japanese|silverscroll+borderless+showcase | 188.4
Smallpox (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton Foil | SOA-163-JA-FO-4 |  -> SOA|163|foil|Japanese|silverscroll+borderless+showcase | 22.6
Crop Rotation (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-116-JA-NF-1 |  -> SOA|116|nonfoil|Japanese|borderless+showcase | 30
Stargaze (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Fredericton | SOA-99-JA-NF-4 |  -> SOA|99|nonfoil|Japanese|borderless+showcase | 0.9
Spell Pierce (Japanese Silver Scroll Foil) [Secrets of Strixhaven: Mystical Archive] | NM Saint John Foil | SOA-153-JA-FO-3 |  -> SOA|153|foil|Japanese|silverscroll+borderless+showcase | 42
Brain Freeze (Japanese) [Secrets of Strixhaven: Mystical Archive] | LP+ Moncton | SOA-78-JA-NF-1 |  -> SOA|78|nonfoil|Japanese|borderless+showcase | 7.5
```

hairyt

```
Ugin, the Ineffable (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-2-JA-NF-1 |  -> WAR|2★|nonfoil|Japanese|jpwalker | 3
Gideon Blackblade (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-13-JA-NF-1 |  -> WAR|13★|nonfoil|Japanese|jpwalker | 10.2
Narset, Parter of Veils (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-61-JA-NF-1 |  -> WAR|61★|nonfoil|Japanese|jpwalker | 17.9
Nissa, Who Shakes the World (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-169-JA-NF-1 |  -> WAR|169★|nonfoil|Japanese|jpwalker | 21.6
Sarkhan the Masterless (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-143-JA-NF-1 |  -> WAR|143★|nonfoil|Japanese|jpwalker | 1.5
Tibalt, Rakish Instigator (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-146-JA-NF-1 |  -> WAR|146★|nonfoil|Japanese|jpwalker | 0.75
Tamiyo, Collector of Tales (Japanese Alternate Art) [War of the Spark] | Near Mint | WAR-220-JA-NF-1 |  -> WAR|220★|nonfoil|Japanese|jpwalker | 3
Morale [Fourth Edition (Foreign Black Border)] (Japanese) | Near Mint | 4BB-36-PT-NF-1 |  -> 4BB|36|nonfoil|Japanese| | 0.14
Swords to Plowshares (Japanese Alternate Art) [Strixhaven: Mystical Archive] | Near Mint | STA-73-ALT-JA-NF-1 |  -> STA|73|nonfoil|Japanese| | 38.9
Time Warp (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-85-JA-FO-1 |  -> STA|85|foil|Japanese| | 77
Opt (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-82-JA-FO-1 |  -> STA|82|foil|Japanese| | 4.6
Krosan Grip (Japanese) [Strixhaven: Mystical Archive] | Moderately Played | STA-116-JA-NF-3 |  -> STA|116|nonfoil|Japanese| | 4.7
Harmonize (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-115-JA-FO-1 |  -> STA|115|foil|Japanese| | 5
Adventurous Impulse (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-112-JA-FO-1 |  -> STA|112|foil|Japanese| | 0.6
Thrill of Possibility (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-109-JA-FO-1 |  -> STA|109|foil|Japanese| | 1.1
Shock (Japanese) [Strixhaven: Mystical Archive] | Near Mint | STA-107-JA-NF-1 |  -> STA|107|nonfoil|Japanese| | 1.3
Grapeshot (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-102-JA-FO-1 |  -> STA|102|foil|Japanese| | 45.6
Claim the Firstborn (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-100-JA-FO-1 |  -> STA|100|foil|Japanese| | 0.8
Tainted Pact (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-96-JA-FO-1 |  -> STA|96|foil|Japanese| | 215
Sign in Blood (Japanese) [Strixhaven: Mystical Archive] | Lightly Played | STA-95-JA-NF-2 |  -> STA|95|nonfoil|Japanese| | 10
Sign in Blood (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-95-JA-FO-1 |  -> STA|95|foil|Japanese| | 18.9
Agonizing Remorse (Japanese) [Strixhaven: Mystical Archive] | Near Mint | STA-87-JA-NF-1 |  -> STA|87|nonfoil|Japanese| | 0.5
Agonizing Remorse (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-87-JA-FO-1 |  -> STA|87|foil|Japanese| | 0.7
Mind's Desire (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-80-JA-FO-1 |  -> STA|80|foil|Japanese| | 22.8
Brainstorm (Japanese) [Strixhaven: Mystical Archive] | Moderately Played | STA-76-JA-NF-3 |  -> STA|76|nonfoil|Japanese| | 21.5
Blue Sun's Zenith (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-75-JA-FO-1 |  -> STA|75|foil|Japanese| | 23.1
Revitalize (Japanese) [Strixhaven: Mystical Archive] | Near Mint | STA-72-JA-NF-1 |  -> STA|72|nonfoil|Japanese| | 0.8
Approach of the Second Sun (Japanese) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-64-JA-FO-1 |  -> STA|64|foil|Japanese| | 34.9
Channel (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-113-ETCH-JA-FO-1 |  -> STA|113|etched|Japanese| | 14.3
Compulsive Research (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-77-ETCH-JA-FO-1 |  -> STA|77|etched|Japanese| | 1.4
Crux of Fate (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-88-ETCH-JA-FO-1 |  -> STA|88|etched|Japanese| | 25.6
Demonic Tutor (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-90-ETCH-JA-FO-1 |  -> STA|90|etched|Japanese| | 312.2
Despark (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-122-ETCH-JA-FO-1 |  -> STA|122|etched|Japanese| | 7
Dark Ritual (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-89-ETCH-JA-FO-1 |  -> STA|89|etched|Japanese| | 70.9
Faithless Looting (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-101-ETCH-JA-FO-1 |  -> STA|101|etched|Japanese| | 27
Gift of Estates (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-69-ETCH-JA-FO-1 |  -> STA|69|etched|Japanese| | 4.5
Increasing Vengeance (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-103-ETCH-JA-FO-1 |  -> STA|103|etched|Japanese| | 12.9
Lightning Helix (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-125-ETCH-JA-FO-1 |  -> STA|125|etched|Japanese| | 9.4
Thrill of Possibility (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-109-ETCH-JA-FO-1 |  -> STA|109|etched|Japanese| | 2.4
Mana Tithe (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-71-ETCH-JA-FO-1 |  -> STA|71|etched|Japanese| | 6.8
Teferi's Protection (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-74-ETCH-JA-FO-1 |  -> STA|74|etched|Japanese| | 130
Strategic Planning (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-83-ETCH-JA-FO-1 |  -> STA|83|etched|Japanese| | 1.1
Putrefy (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-126-ETCH-JA-FO-1 |  -> STA|126|etched|Japanese| | 3.3
Urza's Rage (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-110-ETCH-JA-FO-1 |  -> STA|110|etched|Japanese| | 1.5
Snakeskin Veil (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-120-ETCH-JA-FO-1 |  -> STA|120|etched|Japanese| | 4.8
Gods Willing (Japanese Foil Etched) [Strixhaven: Mystical Archive] | Near Mint Foil | STA-70-ETCH-JA-FO-1 |  -> STA|70|etched|Japanese| | 3.1
Swamp (298) [Kamigawa: Neon Dynasty] | Near Mint | NEO-298-JA-NF-1 |  -> NEO|298|nonfoil|Japanese| | 6.4
Pick Your Poison (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-120-JA-NF-1 |  -> SOA|120|nonfoil|Japanese|borderless+showcase | 0.6
Repel Calamity (Japanese) [Secrets of Strixhaven: Mystical Archive] | Near Mint | SOA-73-JA-NF-1 |  -> SOA|73|nonfoil|Japanese|borderless+showcase | 0.6
```

kingdomtitans

```
Snakeskin Veil (JP Alternate Art) (Foil Etched) [STA - 120] | Near Mint / Japanese / Foi | 20004885736 |  -> STA|120|etched|Japanese| | 4.99
Eliminate (JP Alternate Art) (Foil Etched) [STA - 93] | Lightly Played / Japanese  | 20004892796 |  -> STA|93|etched|Japanese| | 0.99
Sign in Blood (JP Alternate Art) (Foil Etched) [STA - 95] | Near Mint / Japanese / Foi | 20004885436 |  -> STA|95|etched|Japanese| | 11.99
Tendrils of Agony (JP Alternate Art) (Foil Etched) [STA - 97] | Near Mint / Japanese / Foi | 20004892936 |  -> STA|97|etched|Japanese| | 6.99
Village Rites (JP Alternate Art) (Foil Etched) [STA - 98] | Near Mint / Japanese / Foi | 20004888286 |  -> STA|98|etched|Japanese| | 6.99
Regrowth (JP Alternate Art) (Foil Etched) [STA - 119] | Lightly Played / Japanese  | 20004892196 |  -> STA|119|etched|Japanese| | 5.99
Thrill of Possibility (JP Alternate Art) [STA - 109] | Near Mint / Japanese / Foi | 20004890136 |  -> STA|109|foil|Japanese| | 1.49
Plains (294) - JP Full Art [NEO - 294] | Near Mint / Japanese / Nor | 20004926056 |  -> NEO|294|nonfoil|Japanese| | 2.49
Defiant Strike (JP Alternate Art) [STA - 66] | Near Mint / Japanese / Foi | 20004888636 |  -> STA|66|foil|Japanese| | 1.49
Shock (JP Alternate Art) [STA - 107] | Near Mint / Japanese / Foi | 20004885186 |  -> STA|107|foil|Japanese| | 1.49
Negate (JP Alternate Art) [STA - 81] | Near Mint / Japanese / Foi | 20004887586 |  -> STA|81|foil|Japanese| | 2.99
Village Rites (JP Alternate Art) [STA - 98] | Near Mint / Japanese / Foi | 20004888336 |  -> STA|98|foil|Japanese| | 3.99
Spell Pierce (JP Alternate Art) [SOA - 88] | Near Mint / Japanese / Nor | 20005346897 |  -> SOA|88|nonfoil|Japanese|borderless+showcase | 2.99
Disdainful Stroke (JP Alternate Art) [SOA - 82] | Near Mint / Japanese / Nor | 20005344672 |  -> SOA|82|nonfoil|Japanese|borderless+showcase | 0.99
Claim the Firstborn (JP Alternate Art) (Foil Etched) [STA - 100] | Near Mint / Japanese / Foi | 20004892486 |  -> STA|100|etched|Japanese| | 1.49
Defiant Strike (JP Alternate Art) (Foil Etched) [STA - 66] | Near Mint / Japanese / Foi | 20004888586 |  -> STA|66|etched|Japanese| | 1.49
Doom Blade (JP Alternate Art) (Foil Etched) [STA - 91] | Near Mint / Japanese / Foi | 20004887686 |  -> STA|91|etched|Japanese| | 6.99
Nissa, Who Shakes the World (JP Alternate Art) [WAR - 169] | Moderately Played / Japane | 4007675 |  -> WAR|169★|nonfoil|Japanese|jpwalker | 5.99
```

trolltrader

```
Forest (301) | Non-Foil / Near Mint / Jap | cc-neo-forest-301-nm-nf- |  -> NEO|301|nonfoil|Japanese| | 2.3
Forest (302) | Non-Foil / Near Mint / Jap | cc-neo-forest-302-nm-nf- |  -> NEO|302|nonfoil|Japanese| | 1.9
Island (295) | Foil / Near Mint / Japanes | cc-neo-island-295-nm-f-j |  -> NEO|295|foil|Japanese| | 4.67
Island (296) | Non-Foil / Near Mint / Jap | cc-neo-island-296-nm-nf- |  -> NEO|296|nonfoil|Japanese| | 2.77
Mountain (299) | Non-Foil / Near Mint / Jap | cc-neo-mountain-299-nm-n |  -> NEO|299|nonfoil|Japanese| | 2.79
Mountain (300) | Non-Foil / Near Mint / Jap | cc-neo-mountain-300-nm-n |  -> NEO|300|nonfoil|Japanese| | 1.65
Plains (293) | Non-Foil / Near Mint / Jap | cc-neo-plains-293-nm-nf- |  -> NEO|293|nonfoil|Japanese| | 3.55
Plains (294) | Non-Foil / Near Mint / Jap | cc-neo-plains-294-nm-nf- |  -> NEO|294|nonfoil|Japanese| | 1.76
Swamp (298) | Non-Foil / Near Mint / Jap | cc-neo-swamp-298-nm-nf-j |  -> NEO|298|nonfoil|Japanese| | 4.31
Forest (67) | Foil / Near Mint / Japanes | cc-sld-forest-67-nm-f-ja |  -> SLD|67|foil|Japanese| | 15.67
Howltooth Hollow (438) | Non-Foil / Near Mint / Jap | cc-sld-howltoothhollow-4 |  -> SLD|438|nonfoil|Japanese| | 1.52
Island (47) | Non-Foil / Near Mint / Jap | cc-sld-island-47-nm-nf-j |  -> SLD|47|nonfoil|Japanese| | 8.42
Mosswort Bridge (440) | Non-Foil / Near Mint / Jap | cc-sld-mosswortbridge-44 |  -> SLD|440|nonfoil|Japanese| | 15.2
Plains (46) | Non-Foil / Near Mint / Jap | cc-sld-plains-46-nm-nf-j |  -> SLD|46|nonfoil|Japanese| | 10.3
Plains (63) | Foil / Near Mint / Japanes | cc-sld-plains-63-nm-f-ja |  -> SLD|63|foil|Japanese| | 13.78
Swamp (48) | Non-Foil / Near Mint / Jap | cc-sld-swamp-48-nm-nf-ja |  -> SLD|48|nonfoil|Japanese| | 10.5
Windbrisk Heights (436) | Non-Foil / Near Mint / Jap | cc-sld-windbriskheights- |  -> SLD|436|nonfoil|Japanese| | 8.67
Abrade (167) | Foil / Near Mint / Japanes | cc-soa-abrade-167-nm-f-j |  -> SOA|167|foil|Japanese|silverscroll+borderless+showcase | 20.93
Ad Nauseam (90) | Non-Foil / Near Mint / Jap | cc-soa-adnauseam-90-nm-n |  -> SOA|90|nonfoil|Japanese|borderless+showcase | 29.28
Big Score (168) | Foil / Near Mint / Japanes | cc-soa-bigscore-168-nm-f |  -> SOA|168|foil|Japanese|silverscroll+borderless+showcase | 16.59
Brain Freeze (143) | Foil / Near Mint / Japanes | cc-soa-brainfreeze-143-n |  -> SOA|143|foil|Japanese|silverscroll+borderless+showcase | 40.77
Brotherhood's End (169) | Foil / Near Mint / Japanes | cc-soa-brotherhoodsend-1 |  -> SOA|169|foil|Japanese|silverscroll+borderless+showcase | 10.9
Bulk Up (170) | Foil / Near Mint / Japanes | cc-soa-bulkup-170-nm-f-j |  -> SOA|170|foil|Japanese|silverscroll+borderless+showcase | 8.61
Burst Lightning (171) | Foil / Near Mint / Japanes | cc-soa-burstlightning-17 |  -> SOA|171|foil|Japanese|silverscroll+borderless+showcase | 7.84
Crop Rotation (116) | Non-Foil / Near Mint / Jap | cc-soa-croprotation-116- |  -> SOA|116|nonfoil|Japanese|borderless+showcase | 17.32
Crop Rotation (181) | Foil / Near Mint / Japanes | cc-soa-croprotation-181- |  -> SOA|181|foil|Japanese|silverscroll+borderless+showcase | 99.33
Culling the Weak (157) | Foil / Near Mint / Japanes | cc-soa-cullingtheweak-15 |  -> SOA|157|foil|Japanese|silverscroll+borderless+showcase | 40.9
Culling the Weak (92) | Non-Foil / Near Mint / Jap | cc-soa-cullingtheweak-92 |  -> SOA|92|nonfoil|Japanese|borderless+showcase | 10.77
Cyclonic Rift (79) | Non-Foil / Near Mint / Jap | cc-soa-cyclonicrift-79-n |  -> SOA|79|nonfoil|Japanese|borderless+showcase | 62.35
Daze (145) | Foil / Near Mint / Japanes | cc-soa-daze-145-nm-f-ja |  -> SOA|145|foil|Japanese|silverscroll+borderless+showcase | 33.92
Daze (80) | Non-Foil / Near Mint / Jap | cc-soa-daze-80-nm-nf-ja |  -> SOA|80|nonfoil|Japanese|borderless+showcase | 5.11
Deduce (146) | Foil / Near Mint / Japanes | cc-soa-deduce-146-nm-f-j |  -> SOA|146|foil|Japanese|silverscroll+borderless+showcase | 5.59
Dismember (158) | Foil / Near Mint / Japanes | cc-soa-dismember-158-nm- |  -> SOA|158|foil|Japanese|silverscroll+borderless+showcase | 29.61
Duty Beyond Death (134) | Foil / Near Mint / Japanes | cc-soa-dutybeyonddeath-1 |  -> SOA|134|foil|Japanese|silverscroll+borderless+showcase | 4.83
Duty Beyond Death (69) | Non-Foil / Near Mint / Jap | cc-soa-dutybeyonddeath-6 |  -> SOA|69|nonfoil|Japanese|borderless+showcase | 0.6
Empty the Warrens (108) | Non-Foil / Near Mint / Jap | cc-soa-emptythewarrens-1 |  -> SOA|108|nonfoil|Japanese|borderless+showcase | 1.43
Expressive Iteration (194) | Foil / Near Mint / Japanes | cc-soa-expressiveiterati |  -> SOA|194|foil|Japanese|silverscroll+borderless+showcase | 15.84
Flusterstorm (83) | Non-Foil / Near Mint / Jap | cc-soa-flusterstorm-83-n |  -> SOA|83|nonfoil|Japanese|borderless+showcase | 21.63
Giant Growth (117) | Non-Foil / Near Mint / Jap | cc-soa-giantgrowth-117-n |  -> SOA|117|nonfoil|Japanese|borderless+showcase | 0.68
Giant Growth (182) | Foil / Near Mint / Japanes | cc-soa-giantgrowth-182-n |  -> SOA|182|foil|Japanese|silverscroll+borderless+showcase | 8.51
Glimpse of Nature (118) | Non-Foil / Near Mint / Jap | cc-soa-glimpseofnature-1 |  -> SOA|118|nonfoil|Japanese|borderless+showcase | 1.47
Glimpse of Nature (183) | Foil / Near Mint / Japanes | cc-soa-glimpseofnature-1 |  -> SOA|183|foil|Japanese|silverscroll+borderless+showcase | 6.95
Helping Hand (135) | Foil / Near Mint / Japanes | cc-soa-helpinghand-135-n |  -> SOA|135|foil|Japanese|silverscroll+borderless+showcase | 9.26
Living End (95) | Non-Foil / Near Mint / Jap | cc-soa-livingend-95-nm-n |  -> SOA|95|nonfoil|Japanese|borderless+showcase | 7.96
Monstrous Rage (110) | Non-Foil / Near Mint / Jap | cc-soa-monstrousrage-110 |  -> SOA|110|nonfoil|Japanese|borderless+showcase | 0.66
Monstrous Rage (175) | Foil / Near Mint / Japanes | cc-soa-monstrousrage-175 |  -> SOA|175|foil|Japanese|silverscroll+borderless+showcase | 6.03
Pongify (85) | Non-Foil / Near Mint / Jap | cc-soa-pongify-85-nm-nf- |  -> SOA|85|nonfoil|Japanese|borderless+showcase | 6.64
Repel Calamity (138) | Foil / Near Mint / Japanes | cc-soa-repelcalamity-138 |  -> SOA|138|foil|Japanese|silverscroll+borderless+showcase | 4.65
Requisition Raid (140) | Foil / Near Mint / Japanes | cc-soa-requisitionraid-1 |  -> SOA|140|foil|Japanese|silverscroll+borderless+showcase | 5.58
Return to the Ranks (76) | Non-Foil / Near Mint / Jap | cc-soa-returntotheranks- |  -> SOA|76|nonfoil|Japanese|borderless+showcase | 1.04
Spell Pierce (88) | Non-Foil / Near Mint / Jap | cc-soa-spellpierce-88-nm |  -> SOA|88|nonfoil|Japanese|borderless+showcase | 2.08
Stargaze (164) | Foil / Near Mint / Japanes | cc-soa-stargaze-164-nm-f |  -> SOA|164|foil|Japanese|silverscroll+borderless+showcase | 6.4
Stargaze (99) | Non-Foil / Near Mint / Jap | cc-soa-stargaze-99-nm-nf |  -> SOA|99|nonfoil|Japanese|borderless+showcase | 0.53
Triumph of the Hordes (124) | Non-Foil / Near Mint / Jap | cc-soa-triumphofthehorde |  -> SOA|124|nonfoil|Japanese|borderless+showcase | 11.88
Zombify (166) | Foil / Near Mint / Japanes | cc-soa-zombify-166-nm-f- |  -> SOA|166|foil|Japanese|silverscroll+borderless+showcase | 7.35
Abundant Harvest (111) | Foil / Near Mint / Japanes | cc-sta-abundantharvest-1 |  -> STA|111|foil|Japanese| | 4.53
Grapeshot (102) | Foil / Near Mint / Japanes | cc-sta-grapeshot-102-nm- |  -> STA|102|foil|Japanese| | 32.57
Increasing Vengeance (103) | Foil / Near Mint / Japanes | cc-sta-increasingvengean |  -> STA|103|foil|Japanese| | 14.03
Lightning Bolt (105) | Non-Foil / Near Mint / Jap | cc-sta-lightningbolt-105 |  -> STA|105|nonfoil|Japanese| | 14.54
Shock (107) | Non-Foil / Near Mint / Jap | cc-sta-shock-107-nm-nf-j |  -> STA|107|nonfoil|Japanese| | 1.09
Sign in Blood (95) | Foil / Light Played / Japa | cc-sta-signinblood-95-lp |  -> STA|95|foil|Japanese| | 11.82
Snakeskin Veil (120) | Foil / Played / Japanese | cc-sta-snakeskinveil-120 |  -> STA|120|foil|Japanese| | 1.26
Tainted Pact (96) | Foil / Near Mint / Japanes | cc-sta-taintedpact-96-nm |  -> STA|96|foil|Japanese| | 136.03
Ajani, the Greathearted (184★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-ajani-the-greathe |  -> WAR|184★|nonfoil|Japanese|jpwalker | 1.42
Angrath, Captain of Chaos (227★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-angrath-captain-o |  -> WAR|227★|nonfoil|Japanese|jpwalker | 0.53
Arlinn, Voice of the Pack (150★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-arlinn-voice-of-t |  -> WAR|150★|nonfoil|Japanese|jpwalker | 0.49
Chandra, Fire Artisan (119★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-chandra-fire-arti |  -> WAR|119★|foil|Japanese|jpwalker | 23.37
Davriel, Rogue Shadowmage (83★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-davriel-rogue-sha |  -> WAR|83★|foil|Japanese|jpwalker | 9.27
Domri, Anarch of Bolas (191★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-domri-anarch-of-b |  -> WAR|191★|nonfoil|Japanese|jpwalker | 1.56
Dovin, Hand of Control (229★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-dovin-hand-of-con |  -> WAR|229★|nonfoil|Japanese|jpwalker | 0.5
Gideon Blackblade (13★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-gideon-blackblade |  -> WAR|13★|nonfoil|Japanese|jpwalker | 2.49
Huatli, the Sun's Heart (230★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-huatli-the-sun-s- |  -> WAR|230★|nonfoil|Japanese|jpwalker | 0.99
Jaya, Venerated Firemage (135★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-jaya-venerated-fi |  -> WAR|135★|foil|Japanese|jpwalker | 2.88
Jiang Yanggu, Wildcrafter (164★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-jiang-yanggu-wild |  -> WAR|164★|nonfoil|Japanese|jpwalker | 0.59
Karn, the Great Creator (1★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-karn-the-great-cr |  -> WAR|1★|nonfoil|Japanese|jpwalker | 4.79
Kasmina, Enigmatic Mentor (56★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-kasmina-enigmatic |  -> WAR|56★|nonfoil|Japanese|jpwalker | 1.2
Kaya, Bane of the Dead (231★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-kaya-bane-of-the- |  -> WAR|231★|nonfoil|Japanese|jpwalker | 0.4
Kiora, Behemoth Beckoner (232★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-kiora-behemoth-be |  -> WAR|232★|foil|Japanese|jpwalker | 8.86
Nahiri, Storm of Stone (233★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-nahiri-storm-of-s |  -> WAR|233★|nonfoil|Japanese|jpwalker | 0.65
Narset, Parter of Veils (61★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-narset-parter-of- |  -> WAR|61★|nonfoil|Japanese|jpwalker | 6.49
Nicol Bolas, Dragon-God (207★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-nicol-bolas-drago |  -> WAR|207★|nonfoil|Japanese|jpwalker | 13.96
Nissa, Who Shakes the World (169★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-nissa-who-shakes- |  -> WAR|169★|foil|Japanese|jpwalker | 84.9
Ob Nixilis, the Hate-Twisted (100★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-ob-nixilis-the-ha |  -> WAR|100★|nonfoil|Japanese|jpwalker | 0.63
Ral, Storm Conduit (211★) - Japanese Version | Non-Foil / Light Played /  | cc-war-ral-storm-conduit |  -> WAR|211★|nonfoil|Japanese|jpwalker | 1.01
Saheeli, Sublime Artificer (234★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-saheeli-sublime-a |  -> WAR|234★|foil|Japanese|jpwalker | 14.23
Samut, Tyrant Smasher (235★) - Japanese Version | Foil / Light Played / Japa | cc-war-samut-tyrant-smas |  -> WAR|235★|foil|Japanese|jpwalker | 1.69
Sarkhan the Masterless (143★) - Japanese Version | Foil / Near Mint / Japanes | cc-war-sarkhan-the-maste |  -> WAR|143★|foil|Japanese|jpwalker | 11.06
Sorin, Vengeful Bloodlord (217★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-sorin-vengeful-bl |  -> WAR|217★|nonfoil|Japanese|jpwalker | 1.89
Tamiyo, Collector of Tales (220★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-tamiyo-collector- |  -> WAR|220★|nonfoil|Japanese|jpwalker | 1.97
Teyo, the Shieldmage (32★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-teyo-the-shieldma |  -> WAR|32★|nonfoil|Japanese|jpwalker | 0.49
The Wanderer (37★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-the-wanderer-37-e |  -> WAR|37★|nonfoil|Japanese|jpwalker | 0.61
Tibalt, Rakish Instigator (146★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-tibalt-rakish-ins |  -> WAR|146★|nonfoil|Japanese|jpwalker | 0.8
Ugin, the Ineffable (2★) - Japanese Version | Non-Foil / Light Played /  | cc-war-ugin-the-ineffabl |  -> WAR|2★|nonfoil|Japanese|jpwalker | 1.63
Vivien, Champion of the Wilds (180★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-vivien-champion-o |  -> WAR|180★|nonfoil|Japanese|jpwalker | 1.66
Vraska, Swarm's Eminence (236★) - Japanese Version | Non-Foil / Near Mint / Jap | cc-war-vraska-swarm-s-em |  -> WAR|236★|nonfoil|Japanese|jpwalker | 1.03
```

### Unread to landed (5)

kingdomtitans

```
Reality Shift [FRF_UGIN - 46] | Moderately Played / Englis | 1280058 |  -> UGIN|46|nonfoil|English|setpromo | 1.99
Maelstrom Pulse [UMA:BT - U24] | Near Mint / English / Foil | 3904574 |  -> PUMA|U24|foil|English|boxtopper+extendedart | 9.99
Glen Elendra Archmage [30A-P - 16] | Near Mint / English / Foil | 6723829 |  -> P30A|16|foil|English|datestamped+retroframe | 36.99
Emrakul, the Aeons Torn [UMA:BT - U01] | Near Mint / English / Foil | 3903704 |  -> PUMA|U1|foil|English|boxtopper+extendedart | 86.99
Raging Ravine [UMA:BT - U38] | Near Mint / English / Foil | 3904849 |  -> PUMA|U38|foil|English|boxtopper+extendedart | 4.99
```

### Unread grade to landed (9)

spankys

```
Black Lotus (MP/PL) [Unlimited Edition] [PICS] | MP/Played [pics] |  | MP/Played [pics] -> 2ED|233|nonfoil|English| | 15500
Time Walk (MP) [Unlimited Edition] [PICS] | [PIC] Time Walk (MP/Played | MTG-2ED-T84CG9DPFP | [PIC] Time Walk (MP/Played) -> 2ED|84|nonfoil|English| | 4000
Timetwister (LP #2) [Unlimited Edition] [PICS] | Lightly Played [Pics] |  | Lightly Played [Pics] -> 2ED|85|nonfoil|English| | 6200
Black Lotus (HP) [Unlimited Edition] [PICS] | Heavy Play [pics] |  | Heavy Play [pics] -> 2ED|233|nonfoil|English| | 13000
Black Lotus (LP) [Unlimited Edition] [PICS] | Lightly Played [pics] |  | Lightly Played [pics] -> 2ED|233|nonfoil|English| | 18500
Chaos Orb (NM) [Unlimited Edition] [PICS] | NM/Mint |  | NM/Mint -> 2ED|236|nonfoil|English| | 1500
Mox Jet (HP) [Unlimited Edition] [PICS] | Heavy Played |  | Heavy Played -> 2ED|263|nonfoil|English| | 3500
Timetwister (LP #1) [Unlimited Edition] [PICS] | Lightly Played [Pics] |  | Lightly Played [Pics] -> 2ED|85|nonfoil|English| | 6200
Chaos Orb (MP/PL #1) [Unlimited Edition] [PICS] | MP/Played |  | MP/Played -> 2ED|236|nonfoil|English| | 1100
```

### Refused to skipped quietly (art cards, minigames, blank cards) (73)

fusiongaming

```
1998 World Championship Blank Card [World Championship Decks 1998] | Lightly Played | Z0MTGWorldChmp-11998 Wor | unknown card name -> unsupported | 2.5
1999 World Championship Blank Card [World Championship Decks 1999] | Lightly Played | Z0MTGWorldChmp-11999 Wor | unknown card name -> unsupported | 2.2
2000 World Championship Blank Card [World Championship Decks 2000] | Near Mint | Z0MTGWorldChmp-02000 Wor | unknown card name -> unsupported | 2
2004 World Championship Blank Card [World Championship Decks 2004] | Damaged | Z0MTGWorldChmp-42004 Wor | unknown card name -> unsupported | 1.3
```

gamezilla

```
Mimic Match (Magic Minigame) [Commander Legends: Battle for Baldur's Gate Minigame] | NM Saint John | CLB-2-MINI-EN-NF-3 | unknown card name -> unsupported | 0.4
Roll for Initiative! (Magic Minigame) [Commander Legends: Battle for Baldur's Gate Minigame] | NM Saint John | CLB-1-MINI-EN-NF-3 | unknown card name -> unsupported | 0.4
Mini-Master (Magic Minigame) [Commander Legends: Battle for Baldur's Gate Minigame] | NM Saint John | CLB-3-MINI-EN-NF-3 | unknown card name -> unsupported | 0.4
Dominarioes (Magic Minigame) [Dominaria United Minigame] | NM Saint John | MDMU-1-EN-NF-3 | unknown card name -> unsupported | 0.4
Mini-Master (Magic Minigame) [Dominaria United Minigame] | NM Saint John | MDMU-2-EN-NF-3 | unknown card name -> unsupported | 0.4
Telepathic Transmission (Magic Minigame) [Dominaria United Minigame] | NM Saint John | MDMU-3-EN-NF-3 | unknown card name -> unsupported | 0.5
```

hairyt

```
Winchester Draft (Magic Minigame) [Wilds of Eldraine Minigame] | Near Mint | MWOE-1-EN-NF-1 | unknown card name -> unsupported | 0.25
Booster Blitz (Magic Minigame) [Wilds of Eldraine Minigame] | Near Mint | MWOE-2-EN-NF-1 | unknown card name -> unsupported | 0.25
Strictly Better (Magic Minigame) [Wilds of Eldraine Minigame] | Near Mint | MWOE-3-EN-NF-1 | unknown card name -> unsupported | 0.25
```

smokeandmirrors

```
Jon Irenicus, Shattered One Art Card (67/81) (Gold-Stamped) (67) (ASCLB) | Near Mint | 5673646 | unknown card name -> unsupported | 0.5
Ancient Silver Dragon Art Card (6/81) (6) (ASCLB) | Near Mint | 5680136 | unknown card name -> unsupported | 0.6
Sorin the Mirthless (2/81) Art Card (2) (ASVOW) | Near Mint | 5310406 | unknown variant -> unsupported | 1.2
Sawblade Slinger Art Card (Gold-Stamped Signature) (54) (ASVOW) | Near Mint | 5316121 | unknown card name -> unsupported | 0.5
Olivia, Crimson Bride Art Card (Gold-Stamped Signature) (65) (ASVOW) | Near Mint | 5317221 | unknown card name -> unsupported | 1.1
Lucid Dreams Art Card (Gold-Stamped Signature) (14) (ASMH2) | Near Mint | 5011381 | unknown card name -> unsupported | 0.6
A Little Chat Art Card (12) (ASSNC) | Near Mint | 5554743 | unknown card name -> unsupported | 0.5
Run Out of Town Art Card (13) (ASSNC) | Near Mint | 5554853 | unknown card name -> unsupported | 0.5
Rogues' Gallery Art Card (17) (ASSNC) | Near Mint | 5555413 | unknown card name -> unsupported | 0.5
Capenna Express Art Card (20) (ASSNC) | Near Mint | 5555848 | unknown card name -> unsupported | 0.5
Evelyn, the Covetous Art Card (24) (ASSNC) | Near Mint | 5556438 | unknown card name -> unsupported | 0.5
Lagrella, the Magpie Art Card (28) (ASSNC) | Near Mint | 5556878 | unknown card name -> unsupported | 0.5
Ob Nixilis, the Adversary Art Card (31/81) (Gold-Stamped Signature) (31) (ASSNC) | Near Mint | 5557308 | unknown card name -> unsupported | 6
Henzie Toolbox Torre Art Card (40) (ASSNC) | Near Mint | 5558448 | unknown card name -> unsupported | 0.5
Kamiz, Obscura Oculus Art Card (41) (ASSNC) | Near Mint | 5558503 | unknown card name -> unsupported | 0.5
Make an Example Art Card (56) (ASSNC) | Near Mint | 5560308 | unknown card name -> unsupported | 0.5
Obscura Ascendancy Art Card (72) (ASSNC) | Near Mint | 5563513 | unknown card name -> unsupported | 0.5
Jetmir's Garden Art Card (77/81) (77) (ASSNC) | Near Mint | 5564418 | unknown card name -> unsupported | 0.5
Nahiri, Heir of the Ancients Art Card (4/81) (Gold-Stamped Signature) (4) (ASZNR) | Near Mint | 4546813 | unknown card name -> unsupported | 3.6
Island Art Card (11/81) (11) (ASZNR) | Near Mint | 4598226 | unknown card name -> unsupported | 0.5
Canopy Baloth Art Card (Gold-Stamped Signature) (70) (ASZNR) | Near Mint | 4601181 | unknown card name -> unsupported | 0.7
```

spankys

```
1997 World Championship Blank Card [World Championship Decks 1997] | Near Mint | MTG-WCD-ZKTV62AWSO-1 | unknown card name -> unsupported | 3
2003 World Championship Blank Card [World Championship Decks 2003] | Near Mint | MTG-WCD-MAUCXP5CC0-1 | unknown card name -> unsupported | 1.3
```

wizardtower

```
Curse-Marred Demon (37/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Flickering Hound (45/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Vraska's Final Mercy (15/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Ajani's Anguish (48/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Tam, the Possibility (34/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Overwrite the Multiverse (13/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Face Yourself (50/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Draconic Visitor (49/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Ingris Stingerquill (42/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Omnipresence (21/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Shipwreck Marsh (31/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Extrapolate the Impossible (12/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Denzilore Fatehold (25/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Master of Barbs (41/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Flourishing Grapple (51/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Jace's Machinations (40/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Identity Echo (18/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
The Theorist, Jace Beleren (47/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Precise Redaction (46/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Flickering Hound (02/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Null Summoner (43/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Avatar of Burgeoning Echoes (24/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Proctor of Potential (44/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Craterclaw Colossus (16/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Sphinx of False Conclusions (07/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Repurposed Enforcer (04/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Cruel Calculations (39/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Deserted Beach (30/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Rise of the Deathbringer (36/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Verdant Kraken (53/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Return to the Light Realms (05/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Dark Matter Manipulator (11/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Hall of Echoes (54/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Tarmogoyf (52/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Return to the Light Realms (35/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Vindictive Triumph (29/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
Simulacrum Shaper (38/54) Art Card (FRA) | NM - Near Mint |  | several printings fit: FRA -> unsupported | 2.5
```

### Foreign to skipped (unpriced before and after) (494)

astralgames

```
Secluded Starforge (Showcase Fracture Foil) (Japanese) [Edge of Eternities] | Near Mint Foil | EOE-392-JA-FO-1 |  -> unsupported | 35
Clarion Conqueror (Showcase) (Japanese) [Tarkir: Dragonstorm] | Near Mint Foil | TDM-400-JA-FO-1 |  -> unsupported | 23.5
Sarkhan, Dragon Ascendant (0403) (Showcase) (Japanese) [Tarkir: Dragonstorm] | Near Mint Foil | TDM-403-JA-FO-1 |  -> unsupported | 6.1
Muldrotha, the Gravetide (Showcase) (Japanese) [Foundations] | Near Mint Foil | FDN-430-JA-FO-1 |  -> unsupported | 67.6
Tezzeret the Seeker (Japanese Borderless) [Secret Lair Drop Series] | Near Mint Foil | SLD-1111-JA-FO-1 |  -> unsupported | 48.8
Chandra Nalaar (Jace vs. Chandra) [Duel Decks Anthology] | Moderately Played Foil | DD2-34-JA-FO-3 |  -> unsupported | 24
```

axionnow

```
Overlord of the Floodpits (389) - DSK | Foil / Near Mint / Japanes | cc-dsk-overlordofthefloo |  -> unsupported | 12.24
Overlord of the Hauntwoods (395) - DSK | Foil / Near Mint / Japanes | cc-dsk-overlordofthehaun |  -> unsupported | 30.94
Bloodthirsty Conqueror (426) - FDN | Foil / Near Mint / Japanes | cc-fdn-bloodthirstyconqu |  -> unsupported | 114.83
Ugin, Eye of the Storms (399) - TDM | Foil / Near Mint / Japanes | cc-tdm-ugineyeofthestorm |  -> unsupported | 84.57
```

gametheory

```
Sarkhan, Dragon Ascendant (0403) (Showcase) (Japanese) [Tarkir: Dragonstorm] | NM-Mint Foil Non English | TDM-403-JA-FO-1 |  -> unsupported | 6.1
```

gamezilla

```
Jace Beleren (Jace vs. Chandra) [Duel Decks Anthology] | NM Saint John Foil | DD2-1-JA-FO-3 |  -> unsupported | 23.4
Overlord of the Mistmoors (Japan Showcase) (Japanese) [Duskmourn: House of Horror] | LP+ Moncton Foil | DSK-387-JA-FO-1 |  -> unsupported | 41.6
Overlord of the Boilerbilges (Japan Showcase) (Japanese) [Duskmourn: House of Horror] | LP+ Fredericton Foil | DSK-393-JA-FO-4 |  -> unsupported | 26.5
Overlord of the Balemurk (Japan Showcase) (Japanese) [Duskmourn: House of Horror] | LP+ Moncton Foil | DSK-391-JA-FO-1 |  -> unsupported | 114.2
Enduring Vitality (Japan Showcase Fracture Foil) (Japanese) [Duskmourn: House of Horror] | LP+ Moncton Foil | DSK-404-JA-FO-1 |  -> unsupported | 1082.6
Enduring Tenacity (Japan Showcase) (Japanese) [Duskmourn: House of Horror] | NM Saint John Foil | DSK-390-JA-FO-3 |  -> unsupported | 108
Enduring Courage (Japan Showcase) (Japanese) [Duskmourn: House of Horror] | LP+ Fredericton Foil | DSK-392-JA-FO-4 |  -> unsupported | 80.9
Llanowar Elves (Showcase) (Japanese) [Foundations] | LP+ Moncton Foil | FDN-429-SHOWCASE-JA-FO-1 |  -> unsupported | 322.4
Twinflame Tyrant (Showcase) (Japanese) [Foundations] | LP+ Moncton Foil | FDN-427-JA-FO-1 |  -> unsupported | 308.7
Twinflame Tyrant (Showcase) (Fracture Foil) (Japanese) [Foundations] | NM Saint John Foil | FDN-437-JA-FO-3 |  -> unsupported | 1176
Bloodthirsty Conqueror (Showcase) (Japanese) [Foundations] | LP+ Fredericton Foil | FDN-426-JA-FO-4 |  -> unsupported | 346.2
Day of Judgment (Showcase) (Japanese) [Foundations] | LP+ Fredericton Foil | FDN-422-JA-FO-4 |  -> unsupported | 24.9
Loot, the Pathfinder (Showcase) (Japanese) [Aetherdrift] | LP+ Fredericton Foil | DFT-404-JA-FO-4 |  -> unsupported | 26.2
Salvation Engine (Showcase Fracture Foil) (Japanese) [Aetherdrift] | NM Saint John Foil | DFT-407-JA-FO-3 |  -> unsupported | 97.1
All-Out Assault (Showcase Halo Foil) (Japanese) [Tarkir: Dragonstorm] | LP+ Moncton Foil | TDM-415-JA-FO-1 |  -> unsupported | 72.2
Narset, Jeskai Waymaster (Showcase Halo Foil) (Japanese) [Tarkir: Dragonstorm] | LP+ Moncton Foil | TDM-417-JA-FO-1 |  -> unsupported | 45.6
Ugin, Eye of the Storms (Showcase) (Japanese) [Tarkir: Dragonstorm] | LP+ Moncton Foil | TDM-399-JA-FO-1 |  -> unsupported | 169.1
Skirmish Rhino (0408) (Showcase) (Japanese) [Tarkir: Dragonstorm] | LP+ Fredericton Foil | TDM-408-JA-FO-4 |  -> unsupported | 4.1
All-Out Assault (Showcase) (Japanese) [Tarkir: Dragonstorm] | LP+ Moncton Foil | TDM-405-JA-FO-1 |  -> unsupported | 14.7
Craterhoof Behemoth (Showcase) (Japanese) [Tarkir: Dragonstorm] | LP+ Fredericton Foil | TDM-404-JA-FO-4 |  -> unsupported | 145.2
Starfield Vocalist (Showcase) (Japanese) [Edge of Eternities] | NM Saint John Foil | EOE-359-JA-FO-3 |  -> unsupported | 121.3
Secluded Starforge (Showcase Fracture Foil) (Japanese) [Edge of Eternities] | LP+ Fredericton Foil | EOE-392-JA-FO-4 |  -> unsupported | 61.8
Starfield Vocalist (Showcase Fracture Foil) (Japanese) [Edge of Eternities] | LP+ Moncton Foil | EOE-385-JA-FO-1 |  -> unsupported | 640.3
Exalted Sunborn (Showcase) (Japanese) [Edge of Eternities] | LP+ Fredericton Foil | EOE-358-JA-FO-4 |  -> unsupported | 187
Sothera, the Supervoid (Showcase) (Japanese) [Edge of Eternities] | LP+ Moncton Foil | EOE-360-JA-FO-1 |  -> unsupported | 49.3
The Dominion Bracelet (Showcase) (Japanese) [Edge of Eternities] | LP+ Fredericton Foil | EOE-364-JA-FO-4 |  -> unsupported | 5.8
```

hairyt

```
Chandra Nalaar (Jace vs. Chandra) [Duel Decks Anthology] | Near Mint Foil | DD2-34-JA-FO-1 |  -> unsupported | 39.2
Nalathni Dragon (Redemption Program) [Media Promos] | Moderately Played | PDRC-1-JA-NF-3 |  -> unsupported | 18.3
Borborygmos Enraged [Gatecrash] (Japanese) | Near Mint | GTC-147-EN-NF-0 |  -> unsupported | 1.7
Flayer of the Hatebound [Dark Ascension] (Japanese) | Lightly Played | DKA-89-EN-NF-1 |  -> unsupported | 0.5
Immerwolf [Dark Ascension] (Japanese) | Lightly Played | DKA-141-EN-NF-1 |  -> unsupported | 0.8
Evolving Wilds [Dark Ascension] (Japanese) | Near Mint |  |  -> unsupported | 0.3
Mentor of the Meek [Innistrad] (Japanese) | Lightly Played | ISD-21-EN-NF-1 |  -> unsupported | 1.2
Garruk Wildspeaker [Commander 2011] (Japanese) | Moderately Played |  |  -> unsupported | 5.8
Mephitic Ooze [Darksteel] (Japanese) | Near Mint |  |  -> unsupported | 0.47
Rattleclaw Mystic [Khans of Tarkir] (Japanese) | Near Mint |  |  -> unsupported | 0.8
New Frontiers [Odyssey] (Japanese) | Moderately Played | ODY-257-EN-NF-2 |  -> unsupported | 3.9
Tamiyo, the Moon Sage [Avacyn Restored] (Japanese) | Moderately Played |  |  -> unsupported | 20.7
Nissa, Worldwaker [Magic 2015] (Japanese) | Near Mint |  |  -> unsupported | 7.2
Lavaclaw Reaches [Worldwake] (Japanese) | Moderately Played |  |  -> unsupported | 1.3
Might of Old Krosa [Time Spiral] (Japanese) | Near Mint |  |  -> unsupported | 1.6
Burn at the Stake [Avacyn Restored] (Japanese) | Lightly Played |  |  -> unsupported | 1.2
Vault of the Archangel [Dark Ascension] (Japanese) | Lightly Played |  |  -> unsupported | 7
Invader Parasite [New Phyrexia] (Japanese) | Near Mint |  |  -> unsupported | 0.5
Archon of Redemption [Worldwake] (Japanese) | Lightly Played |  |  -> unsupported | 0.45
Wolfbriar Elemental [Worldwake] (Japanese) | Lightly Played |  |  -> unsupported | 0.55
Deathless Angel [Rise of the Eldrazi] (Japanese) | Lightly Played |  |  -> unsupported | 2.1
Evil Twin [Innistrad] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Stolen Goods [Avacyn Restored] (Japanese) | Near Mint |  |  -> unsupported | 0.5
Counterlash [Dark Ascension] (Japanese) | Near Mint |  |  -> unsupported | 0.47
Counterlash [Dark Ascension] (Japanese) | Lightly Played Foil |  |  -> unsupported | 0.8
Grand Melee [Onslaught] (Japanese) | Near Mint |  |  -> unsupported | 2.1
Pygmy Hippo [Visions] (Japanese) | Lightly Played |  |  -> unsupported | 12.4
Impending Disaster [Urza's Legacy] (Japanese) | Lightly Played |  |  -> unsupported | 1.9
Underworld Connections [Return to Ravnica] (Japanese) | Near Mint |  |  -> unsupported | 0.9
Moltensteel Dragon [New Phyrexia] (Japanese) | Near Mint |  |  -> unsupported | 1.2
Alesha, Who Smiles at Death [Fate Reforged] (Japanese) | Near Mint |  |  -> unsupported | 0.6
Martial Law [Return to Ravnica] (Japanese) | Near Mint | RTR-14-EN-NF-0 |  -> unsupported | 0.47
Security Blockade [Return to Ravnica] (Japanese) | Near Mint | RTR-20-EN-NF-0 |  -> unsupported | 0.3
Deadbridge Goliath [Return to Ravnica] (Japanese) | Near Mint | RTR-120-EN-NF-0 |  -> unsupported | 0.47
Mana Bloom [Return to Ravnica] (Japanese) | Lightly Played | RTR-130-EN-NF-1 |  -> unsupported | 0.6
Nivmagus Elemental [Return to Ravnica] (Japanese) | Near Mint | RTR-219-EN-NF-0 |  -> unsupported | 0.9
Azor's Elocutors [Return to Ravnica] (Japanese) | Near Mint | RTR-210-EN-NF-0 |  -> unsupported | 0.6
Wayfaring Temple [Return to Ravnica] (Japanese) | Lightly Played | RTR-209-EN-NF-1 |  -> unsupported | 0.5
Firemind's Foresight [Return to Ravnica] (Japanese) | Lightly Played | RTR-162-EN-NF-1 |  -> unsupported | 0.42
Hypersonic Dragon [Return to Ravnica] (Japanese) | Near Mint | RTR-170-EN-NF-0 |  -> unsupported | 0.6
Mercurial Chemister [Return to Ravnica] (Japanese) | Lightly Played | RTR-180-EN-NF-1 |  -> unsupported | 0.42
Skymark Roc [Return to Ravnica] (Japanese) | Near Mint | RTR-196-EN-NF-0 |  -> unsupported | 0.3
Nivix Guildmage [Return to Ravnica] (Japanese) | Near Mint | RTR-182-EN-NF-0 |  -> unsupported | 0.3
Selesnya Keyrune [Return to Ravnica] (Japanese) | Near Mint | RTR-233-EN-NF-0 |  -> unsupported | 0.3
Golgari Keyrune [Return to Ravnica] (Japanese) | Near Mint | RTR-229-EN-NF-0 |  -> unsupported | 0.3
Volatile Rig [Return to Ravnica] (Japanese) | Near Mint | RTR-236-EN-NF-0 |  -> unsupported | 0.5
Temple of Silence [Theros] (Japanese) | Near Mint | THS-227-EN-NF-0 |  -> unsupported | 1.4
Complicate [Onslaught] (Japanese) | Near Mint | ONS-76-EN-NF-0 |  -> unsupported | 3.3
Lu Bu, Master-at-Arms [Portal Three Kingdoms] (Japanese) | Moderately Played | PTK-115-EN-NF-3 |  -> unsupported | 29.99
Gideon, Ally of Zendikar [Battle for Zendikar] (Japanese) | Lightly Played | BFZ-29-EN-NF-2 |  -> unsupported | 4.7
Yuriko, the Tiger's Shadow (Japanese) [Year of the Tiger 2022] | Near Mint Foil | PL22-4-JA-FO-1 |  -> unsupported | 55
Karn Liberated [New Phyrexia] (Japanese) | Moderately Played | NPH-1-EN-NF-3 |  -> unsupported | 28.8
Elenda, the Dusk Rose [Rivals of Ixalan] (Japanese) | Near Mint | RIX-157-EN-NF-1 |  -> unsupported | 30
Captain of the Watch [Magic 2013] (Japanese) | Lightly Played | M13-8-EN-NF-2 |  -> unsupported | 0.7
Merrow Reejerey [Lorwyn] (Japanese) | Lightly Played Foil | LRW-74-EN-FO-2 |  -> unsupported | 23.4
Equipoise [Visions] (Japanese) | Heavily Played | VIS-3-EN-NF-4 |  -> unsupported | 4.4
Xenograft [New Phyrexia] (Japanese) | Moderately Played | NPH-51-EN-NF-3 |  -> unsupported | 1.8
Hydra Omnivore [Conspiracy] (Japanese) | Near Mint | CNS-169-EN-NF-1 |  -> unsupported | 4.4
Polymorphist's Jest [Magic 2015] (Japanese) | Lightly Played | M15-75-EN-NF-2 |  -> unsupported | 6.3
Garruk, Caller of Beasts [Magic 2014] (Japanese) | Moderately Played | M14-172-EN-NF-3 |  -> unsupported | 8.7
Slagstorm [Mirrodin Besieged] (Japanese) | Moderately Played | MBS-75-EN-NF-3 |  -> unsupported | 0.6
Bludgeon Brawl [New Phyrexia] (Japanese) | Moderately Played | NPH-80-EN-NF-3 |  -> unsupported | 0.5
Phyrexian Ingester [New Phyrexia] (Japanese) | Moderately Played | NPH-41-EN-NF-3 |  -> unsupported | 0.5
Deathrender [Conspiracy] (Japanese) | Lightly Played | CNS-197-EN-NF-2 |  -> unsupported | 4.5
Cemetery Reaper [Magic 2012] (Japanese) | Lightly Played | M12-86-EN-NF-2 |  -> unsupported | 3.8
Djinn Illuminatus [Duel Decks: Izzet vs. Golgari] (Japanese) | Lightly Played | DDJ-12-EN-NF-2 |  -> unsupported | 0.5
Commence the Endgame [War of the Spark] (Japanese) | Near Mint | WAR-45-EN-NF-1 |  -> unsupported | 0.5
Hedron-Field Purists [Rise of the Eldrazi] (Japanese) | Lightly Played | ROE-25-EN-NF-2 |  -> unsupported | 0.45
Hyena Umbra [Rise of the Eldrazi] (Japanese) | Lightly Played | ROE-26-EN-NF-2 |  -> unsupported | 0.6
Guard Duty [Rise of the Eldrazi] (Japanese) | Lightly Played Foil | ROE-23-EN-FO-2 |  -> unsupported | 0.4
Heat Stroke [Weatherlight] (Japanese) | Moderately Played | WTH-107-EN-NF-3 |  -> unsupported | 5.2
Inquisition of Kozilek [Rise of the Eldrazi] (Japanese) | Lightly Played | ROE-115-EN-NF-2 |  -> unsupported | 4.3
Quest for Ula's Temple [Worldwake] (Japanese) | Lightly Played | WWK-35-EN-NF-2 |  -> unsupported | 14.2
Moonveil Dragon [Dark Ascension] (Japanese) | Lightly Played | DKA-99-EN-NF-2 |  -> unsupported | 3.3
Chandra, the Firebrand [Magic 2013] (Japanese) | Near Mint | M13-123-EN-NF-1 |  -> unsupported | 2.5
Gideon Jura [Rise of the Eldrazi] (Japanese) | Near Mint | ROE-21-EN-NF-1 |  -> unsupported | 1.9
Condescend [Duel Decks: Jace vs. Chandra] (Japanese) | Heavily Played | DD2-28-EN-NF-4 |  -> unsupported | 0.5
Hound of Griselbrand [Avacyn Restored] (Japanese) | Moderately Played | AVR-141-EN-NF-3 |  -> unsupported | 0.5
Witchbane Orb [Innistrad] (Japanese) | Lightly Played | ISD-236-EN-NF-2 |  -> unsupported | 0.8
Stormtide Leviathan [Magic 2013] (Japanese) | Near Mint | M13-70-EN-NF-1 |  -> unsupported | 0.7
Magma Jet [Duel Decks: Jace vs. Chandra] (Japanese) | Lightly Played | DD2-52-EN-NF-2 |  -> unsupported | 0.6
Throne of Empires [Magic 2012] (Japanese) | Moderately Played | M12-221-EN-NF-3 |  -> unsupported | 0.5
Flameblast Dragon [Magic 2012] (Japanese) | Lightly Played | M12-133-EN-NF-2 |  -> unsupported | 0.6
Chancellor of the Spires [New Phyrexia] (Japanese) | Lightly Played | NPH-31-EN-NF-2 |  -> unsupported | 0.6
Instigator Gang // Wildblood Pack [Innistrad] (Japanese) | Lightly Played | ISD-149-EN-NF-2 |  -> unsupported | 2.9
Divine Deflection [Avacyn Restored] (Japanese) | Lightly Played | AVR-18-EN-NF-2 |  -> unsupported | 0.5
Sphinx of Uthuun [Magic 2012] (Japanese) | Lightly Played | M12-76-EN-NF-2 |  -> unsupported | 0.42
Gideon, Champion of Justice [Gatecrash] (Japanese) | Lightly Played | GTC-13-EN-NF-2 |  -> unsupported | 1.6
Riders of Gavony [Avacyn Restored] (Japanese) | Lightly Played | AVR-33-EN-NF-2 |  -> unsupported | 0.5
Keening Stone [Rise of the Eldrazi] (Japanese) | Lightly Played | ROE-219-EN-NF-2 |  -> unsupported | 3.3
Curse of Misfortunes [Dark Ascension] (Japanese) | Near Mint | DKA-56-EN-NF-1 |  -> unsupported | 3.2
Elder Druid [Classic Sixth Edition] (Japanese) | Lightly Played | 6ED-223-EN-NF-2 |  -> unsupported | 0.5
Sunblast Angel [Scars of Mirrodin] (Japanese) | Lightly Played | SOM-22-EN-NF-2 |  -> unsupported | 0.6
Sublime Archangel [Magic 2013] (Japanese) | Lightly Played | M13-36-EN-NF-2 |  -> unsupported | 4.4
Life's Finale [New Phyrexia] (Japanese) | Lightly Played | NPH-65-EN-NF-2 |  -> unsupported | 3
Skirk Fire Marshal [Onslaught] (Japanese) | Lightly Played | ONS-229-EN-NF-2 |  -> unsupported | 3.8
Ajani Goldmane [Magic 2010] (Japanese) | Lightly Played | M10-1-EN-NF-2 |  -> unsupported | 6.1
Traumatize [Magic 2011] (Japanese) | Lightly Played | M11-77-EN-NF-2 |  -> unsupported | 3.9
Increasing Devotion [Dark Ascension] (Japanese) | Lightly Played | DKA-11-EN-NF-2 |  -> unsupported | 0.5
Curse of Bloodletting [Dark Ascension] (Japanese) | Lightly Played | DKA-85-EN-NF-2 |  -> unsupported | 5
Volcano Imp [Planeshift] (Japanese) | Moderately Played Foil | PLS-56-EN-FO-3 |  -> unsupported | 0.5
Somberwald Sage [Avacyn Restored] (Japanese) | Lightly Played | AVR-194-EN-NF-2 |  -> unsupported | 2.3
Grimoire of the Dead [Innistrad] (Japanese) | Lightly Played | ISD-226-EN-NF-2 |  -> unsupported | 1.7
Drogskol Reaver [Dark Ascension] (Japanese) | Lightly Played | DKA-137-EN-NF-2 |  -> unsupported | 15.7
Wit's End [Magic 2013] (Japanese) | Lightly Played | M13-117-EN-NF-2 |  -> unsupported | 0.5
Planar Cleansing [Magic 2013] (Japanese) | Lightly Played | M13-26-EN-NF-2 |  -> unsupported | 0.6
Spelltwine [Magic 2013] (Japanese) | Near Mint | M13-68-EN-NF-1 |  -> unsupported | 0.6
Sylvan Advocate [Oath of the Gatewatch] (Japanese) | Near Mint | OGW-144-EN-NF-1 |  -> unsupported | 0.6
Beguiler of Wills [Dark Ascension] (Japanese) | Lightly Played | DKA-28-EN-NF-2 |  -> unsupported | 2.7
Polluted Bonds [Shadowmoor] (Japanese) | Moderately Played | SHM-74-EN-NF-3 |  -> unsupported | 5
Polluted Bonds [Shadowmoor] (Japanese) | Damaged Foil | SHM-74-EN-FO-5 |  -> unsupported | 11
Gravecrawler [Dark Ascension] (Japanese) | Lightly Played Foil |  |  -> unsupported | 31.6
Magmaquake [Magic 2013] (Japanese) | Lightly Played |  |  -> unsupported | 0.5
Syphon Sliver [Magic 2014] (Japanese) | Lightly Played | M14-117-EN-NF-2 |  -> unsupported | 11.6
Oversold Cemetery [Onslaught] (Japanese) | Near Mint |  |  -> unsupported | 21.2
Victory's Herald [Mirrodin Besieged] (Japanese) | Lightly Played | MBS-18-EN-NF-2 |  -> unsupported | 0.5
Angel of Flight Alabaster [Innistrad] (Japanese) | Moderately Played | ISD-2-EN-NF-3 |  -> unsupported | 0.4
Quest for the Holy Relic [Zendikar] (Japanese) | Heavily Played | ZEN-33-EN-NF-4 |  -> unsupported | 0.3
Runed Halo [Shadowmoor] (Japanese) | Lightly Played | SHM-21-EN-NF-2 |  -> unsupported | 0.75
Thraben Doomsayer [Dark Ascension] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
High Sentinels of Arashin [Khans of Tarkir] (Japanese) | Near Mint |  |  -> unsupported | 0.47
End Hostilities [Khans of Tarkir] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Spirit Bonds [Magic 2015] (Japanese) | Near Mint |  |  -> unsupported | 0.7
Vryn Wingmare [Magic Origins] (Japanese) | Lightly Played |  |  -> unsupported | 0.5
Custodi Soulbinders [Conspiracy] (Japanese) | Near Mint |  |  -> unsupported | 0.5
Seht's Tiger [Future Sight] (Japanese) | Lightly Played |  |  -> unsupported | 0.9
Aegis Angel [Magic 2012] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Archon of Justice [Magic 2012] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Timely Reinforcements [Magic 2012] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Celestial Archon [Theros] (Japanese) | Lightly Played |  |  -> unsupported | 0.42
Séance [Dark Ascension] (Japanese) | Near Mint |  |  -> unsupported | 0.6
Archangel's Light [Dark Ascension] (Japanese) | Lightly Played |  |  -> unsupported | 1
Sudden Disappearance [Dark Ascension] (Japanese) | Lightly Played |  |  -> unsupported | 0.42
Phantom General [Return to Ravnica] (Japanese) | Lightly Played Foil |  |  -> unsupported | 0.6
Dearly Departed [Innistrad] (Japanese) | Lightly Played |  |  -> unsupported | 0.42
Nomads' Assembly [Rise of the Eldrazi] (Japanese) | Lightly Played |  |  -> unsupported | 0.6
Chronosavant [Time Spiral] (Japanese) | Lightly Played |  |  -> unsupported | 0.42
Time of Heroes [Rise of the Eldrazi] (Japanese) | Near Mint |  |  -> unsupported | 0.4
Silvercoat Lion [Magic 2011] (Japanese) | Moderately Played |  |  -> unsupported | 0.2
Voice of the Provinces [Avacyn Restored] (Japanese) | Near Mint |  |  -> unsupported | 0.4
Goldnight Redeemer [Avacyn Restored] (Japanese) | Near Mint |  |  -> unsupported | 0.4
Safe Passage [Magic 2011] (Japanese) | Lightly Played |  |  -> unsupported | 0.3
Tireless Missionaries [Magic 2011] (Japanese) | Moderately Played |  |  -> unsupported | 0.3
Stormfront Pegasus [Magic 2011] (Japanese) | Heavily Played |  |  -> unsupported | 0.2
Roc Egg [Magic 2011] (Japanese) | Lightly Played | M11-25-EN-NF-2 |  -> unsupported | 0.3
Skillful Lunge [Dark Ascension] (Japanese) | Lightly Played | DKA-22-EN-NF-2 |  -> unsupported | 0.3
Griffin Protector [Magic 2013] (Japanese) | Near Mint | M13-16-EN-NF-1 |  -> unsupported | 0.3
Guardian Lions [Magic 2013] (Japanese) | Lightly Played | M13-17-EN-NF-2 |  -> unsupported | 0.3
Cursebreak [Avacyn Restored] (Japanese) | Moderately Played | AVR-14-EN-NF-3 |  -> unsupported | 0.2
Myr Turbine [Mirrodin Besieged] (Japanese) | Lightly Played |  |  -> unsupported | 12.3
Plague Myr [Mirrodin Besieged] (Japanese) | Lightly Played |  |  -> unsupported | 3
Len and Rin, Harmony Incarnate - The Royal Scions (Japanese) [Secret Lair Drop Series] | Near Mint | SLD-1600-JA-NF-1 |  -> unsupported | 2.5
MEIKO, Explosive Entertainer - Chandra, Flamecaller (Japanese) [Secret Lair Drop Series] | Near Mint | SLD-807-JA-NF-1 |  -> unsupported | 1.8
Kiln Fiend [Duel Decks: Izzet vs. Golgari] (Japanese) | Near Mint |  |  -> unsupported | 0.4
Hunted Wumpus [Mercadian Masques] (Japanese) | Lightly Played Foil |  |  -> unsupported | 14
Conquering Manticore [Rise of the Eldrazi] (Japanese) | Lightly Played | ROE-139-JP-NF-2 |  -> unsupported | 0.6
Stormtide Leviathan [Magic 2011] (Japanese) | Near Mint | M11-74-EN-NF-1 |  -> unsupported | 1
```

kingdomtitans

```
God-Eternal Rhonas [WAR - 163] | Moderately Played / Japane | 4021427 |  -> unsupported | 6.99
Esper Origins [FIN - 185] | Near Mint / Japanese / Foi | 8755980 |  -> unsupported | 2.99
Silence [M14 - 35] | Moderately Played / Japane | 1435062 |  -> unsupported | 13.99
Battle at the Big Bridge - Fatal Push (Showcase) [FCA - 9] | Near Mint / Japanese / Foi | 8728850 |  -> unsupported | 3.99
Dracogenesis (0402) (Showcase) [TDM - 402] | Near Mint / Japanese / Foi | 8620670 |  -> unsupported | 51.99
Firion, Wild Rose Warrior (Borderless) [FIN - 386] | Near Mint / Japanese / Nor | 8697085 |  -> unsupported | 3.99
Summon: Primal Odin (Borderless) [FIN - 365] | Near Mint / Japanese / Foi | 8696770 |  -> unsupported | 14.99
Vincent Valentine [FIN - 125] | Near Mint / Japanese / Foi | 8717913 |  -> unsupported | 3.99
Champions from Beyond (Extended Art) [FIC - 101] | Near Mint / Japanese / Foi | 8757702 |  -> unsupported | 5.99
Gogo, Master of Mimicry (Borderless) [FIN - 377] | Near Mint / Japanese / Nor | 8740865 |  -> unsupported | 13.99
Zenos yae Galvus (Borderless) (Surge Foil) [FIN - 529] | Near Mint / Japanese / Foi | 8697665 |  -> unsupported | 43.99
Sephiroth, Fabled SOLDIER (0382) (Borderless) [FIN - 382] | Near Mint / Japanese / Nor | 8696905 |  -> unsupported | 105.99
Starfield Vocalist (Showcase) [EOE - 359] | Lightly Played / Japanese  | 8803171 |  -> unsupported | 91.99
The Dominion Bracelet (Showcase) [EOE - 364] | Near Mint / Japanese / Foi | 8821783 |  -> unsupported | 5.99
Dreadhorde Invasion [MIC - 114] | Lightly Played / Japanese  | 5201999 |  -> unsupported | 0.99
Noctis, Prince of Lucis (Borderless) (Surge Foil) [FIN - 546] | Near Mint / Japanese / Foi | 8700785 |  -> unsupported | 60.99
Narset, Jeskai Waymaster (Showcase) [TDM - 407] | Near Mint / Japanese / Foi | 8652110 |  -> unsupported | 4.99
Salvation Engine (Showcase) [DFT - 397] | Near Mint / Japanese / Foi | 8548644 |  -> unsupported | 9.99
```

spankys

```
Tezzeret the Seeker (1111) (Borderless) JP [Secret Lair Drop] | Near Mint | MTG-SLD-1111-GK5U4VAMEH- |  -> unsupported | 45.7
Tezzeret the Seeker (1111) (Borderless) JP [Secret Lair Drop] | Near Mint Foil | MTG-SLD-1111-GK5U4VAMEH- |  -> unsupported | 48.8
Thespian's Stage (Borderless) JP [Secret Lair Drop] | Near Mint | MTG-SLD-1607-A6PHRLPTUL- |  -> unsupported | 6.2
Overlord of the Mistmoors (Showcase) JP [Duskmourn: House of Horror] Foil | Near Mint | MTG-DSK-387-F-29ND9QEQ2F |  -> unsupported | 7
Overlord of the Boilerbilges (Showcase) JP [Duskmourn: House of Horror] Foil | Near Mint | MTG-DSK-393-F-N57ATKA3FB |  -> unsupported | 4.5
Overlord of the Balemurk (Showcase) (Fracture Foil) JP [Duskmourn: House of Horror] Foil | Near Mint Foil | MTG-DSK-401-F-8SNFUPWXAC |  -> unsupported | 635
Enduring Curiosity (Showcase) JP [Duskmourn: House of Horror] Foil | Near Mint | MTG-DSK-388-F-SU0D1YNA0M |  -> unsupported | 25
Enduring Courage (Showcase) JP [Duskmourn: House of Horror] Foil | Near Mint Foil | MTG-DSK-392-F-EU2849TQE7 |  -> unsupported | 15
Progenitus (Showcase) JP [Foundations] Foil | Near Mint Foil | MTG-FDN-431-F-UZYCV3XHFE |  -> unsupported | 34.2
Herald of Eternal Dawn (Showcase) (Fracture Foil) JP [Foundations] Foil | Near Mint Foil | MTG-FDN-433-F-ZX82KMXYQW |  -> unsupported | 65
Llanowar Elves (Showcase) JP [Foundations] | Near Mint | MTG-FDN-429-F-OBBHWKNXE5 |  -> unsupported | 149.99
Miku, Divine Diva - Elspeth Tirel (Rainbow Foil) JP [Secret Lair Drop Series] Foil | Near Mint Foil | SLD-1585-RAINBOW-JA-FO-1 |  -> unsupported | 101.8
Miku, Divine Diva - Elspeth Tirel (Borderless) JP [Secret Lair Drop] | Near Mint | MTG-SLD-1585-36HGUS11BY- |  -> unsupported | 92.3
Radiant Lotus (Showcase) (Fracture Foil) JP [Aetherdrift] Foil | Near Mint Foil | MTG-DFT-416-F-GK28B215QC |  -> unsupported | 50
Anticausal Vestige (Showcase) (Fracture Foil) JP [Edge of Eternities] Foil | Near Mint | MTG-EOE-383-F-RYWNFFH6UB |  -> unsupported | 147
Sothera, the Supervoid (Showcase) JP [Edge of Eternities] Foil | Near Mint Foil | MTG-EOE-360-F-5N9MSREM1B |  -> unsupported | 31.3
```

stompinggrounds

```
Swiftfoot Boots [Year of the Rabbit 2023] | Moderately Played Foil Jap |  |  -> unsupported | 43.5
Ethereal Armor [Year of the Rabbit 2023] | Moderately Played Foil Jap |  |  -> unsupported | 18
Gauntlet of Power [Dominaria Remastered] | Japanese - Lightly Played |  |  -> unsupported | 5
Enlightened Tutor [Dominaria Remastered] | Near Mint Foil Japanese |  |  -> unsupported | 42.5
Archangel of Wrath [Dominaria United] | Lightly Played Foil Japane |  |  -> unsupported | 0.5
Kaito Shizuki (Borderless) [Kamigawa: Neon Dynasty] | Japanese - Lightly Played |  |  -> unsupported | 5
Velomachus Lorehold (Borderless Alternate Art) [Strixhaven: School of Mages] | Lightly Played Foil Japane |  |  -> unsupported | 8.5
Wandering Archaic // Explore the Vastlands [Strixhaven: School of Mages] | Lightly Played Japanese |  |  -> unsupported | 9.5
Wandering Archaic // Explore the Vastlands (Extended Art) [Strixhaven: School of Mages] | Lightly Played Japanese |  |  -> unsupported | 16
Summoner's Pact [Time Spiral Remastered] | NEar Mint Japanese |  |  -> unsupported | 3
Zilortha, Strength Incarnate - Godzilla, King of the Monsters (Buy-A-Box) [Ikoria: Lair of Behemoths Promos] | Lightly Played Japanese |  |  -> unsupported | 22.5
Ketria Triome [Ikoria: Lair of Behemoths] | Lightly Played Japanese Fo |  |  -> unsupported | 19
Raugrin Triome (Showcase) [Ikoria: Lair of Behemoths] | Lightly Played Japanese |  |  -> unsupported | 19
Indatha Triome (Showcase) [Ikoria: Lair of Behemoths] | Lightly Played Japanese Fo |  |  -> unsupported | 38
Zagoth Triome (Showcase) [Ikoria: Lair of Behemoths] | Lightly Played Japanese |  |  -> unsupported | 23
The Great Henge (Extended Art) [Throne of Eldraine] | Light Played Japanese |  |  -> unsupported | 88
Library of Leng [Foreign Black Border] | Japanese - Moderately Play |  |  -> unsupported | 18
Song of the Dryads [Commander Masters] | Near Mint Foil Japanese |  |  -> unsupported | 8.5
Ulamog, the Ceaseless Hunger (Foil Etched) [Commander Masters] | Near Mint Foil Japanese |  |  -> unsupported | 31
Spark Double [War of the Spark] | Near Mint Foil Japanese |  |  -> unsupported | 14
Spark Double [War of the Spark] | Near Mint Japanese |  |  -> unsupported | 12.5
Arboreal Grazer [War of the Spark] | Near Mint Foil Japanese |  |  -> unsupported | 3
Sarkhan the Masterless [War of the Spark] | Near Mint Foil Japanese |  |  -> unsupported | 2.5
Bolas's Citadel [War of the Spark] | Near Mint Japanese |  |  -> unsupported | 17
Duress [Iconic Masters] | Lightly Played Foil Japane |  |  -> unsupported | 2
Darkslick Shores [Scars of Mirrodin] | Lightly Played Japanese |  |  -> unsupported | 4
Batterskull [New Phyrexia] | Moderately Played Japanese |  |  -> unsupported | 5.5
Tamiyo, the Moon Sage [Avacyn Restored] | Lightly Played Japanese |  |  -> unsupported | 7.5
Skullclamp [Commander 2017] | Lightly Played Japanese |  |  -> unsupported | 5.5
Llawan, Cephalid Empress [Torment] | Lightly Played Foil Japane |  |  -> unsupported | 42
Snapcaster Mage [Innistrad] | Moderately Played Japanese |  |  -> unsupported | 14.5
Grim Monolith [Urza's Legacy] | Moderately Played Japanese |  |  -> unsupported | 400
Adarkar Wastes [Seventh Edition] | Lightly Played Japanese |  |  -> unsupported | 8.5
Reflecting Pool [Conspiracy] | Lightly Played Japanese |  |  -> unsupported | 13
Altar of the Brood [Khans of Tarkir] | Lightly Played Japanese |  |  -> unsupported | 8
Phyrexian Metamorph [New Phyrexia Prerelease Promos] | Lightly Played Foil Japane |  |  -> unsupported | 13
Aboshan, Cephalid Emperor [Odyssey] | Lightly Played Foil Japane |  |  -> unsupported | 25.5
Burgeoning [Commander 2016] | Light Played Japanese |  |  -> unsupported | 34
Extraplanar Lens [Mirrodin] | Lightly Played Japanese |  |  -> unsupported | 13.5
Oath of Nissa [Oath of the Gatewatch] | Light Played Foil Japanese |  |  -> unsupported | 1
Undiscovered Paradise [Visions] | Japanese - Moderately Play |  |  -> unsupported | 15
Yavimaya Hollow [Urza's Destiny] | Lightly Played Japanese |  |  -> unsupported | 75
Galerider Sliver [Magic 2014] | Lightly Played Japanese |  |  -> unsupported | 5.5
Xenagos, God of Revels [Born of the Gods] | Moderately Played Japanese |  |  -> unsupported | 9.5
Mox Diamond [Stronghold] | Japanese - Moderately Play |  |  -> unsupported | 1300
Ensnaring Bridge [Stronghold] | Moderately Played Japanese |  |  -> unsupported | 10
Oblivion Sower [Battle for Zendikar] | Light Played Japanese |  |  -> unsupported | 1
Stuffy Doll [Time Spiral] | Light Played Japanese |  |  -> unsupported | 8
Vampiric Tutor [Visions] | Lightly Played Japanese |  |  -> unsupported | 59.5
Burgeoning [Conspiracy: Take the Crown] | Lightly Played Japanese |  |  -> unsupported | 31.5
Parallel Lives [Innistrad] | Near Mint Japanese |  |  -> unsupported | 37.5
Mountain (0307) [Modern Horizons 3] | Lightly Played Foil Japane |  |  -> unsupported | 0.5
Forest (0308) [Modern Horizons 3] | Lightly Played Foil Japane |  |  -> unsupported | 0.5
Nashi, Searcher in the Dark [Duskmourn: House of Horror] | Lightly Played Foil Japane |  |  -> unsupported | 2
Korvold, Fae-Cursed King (Year of the Dragon 2024) [Standard Showdown Promos] | Japanese - Lightly Played  |  |  -> unsupported | 64
Plains (0283) [Foundations] | Lightly Played Foil Japane |  |  -> unsupported | 1.5
Think Twice (Showcase) [Foundations] | Near Mint Japanese |  |  -> unsupported | 23.5
Meteor Golem [Foundations] | Lightly Played Foil Japane |  |  -> unsupported | 0.5
Y'shtola, Night's Blessed (Extended Art) [FINAL FANTASY Commander] | Near Mint Japanese |  |  -> unsupported | 12
Cloud, Ex-SOLDIER (Borderless) [FINAL FANTASY Commander] | Near Mint Japanese Foil |  |  -> unsupported | 70
Y'shtola, Night's Blessed (Borderless) [FINAL FANTASY Commander] | Near Mint Japanese |  |  -> unsupported | 203
Yuffie Kisaragi - Yuriko, the Tiger's Shadow (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Foil Japanese |  |  -> unsupported | 28.5
Ugin, Eye of the Storms (Showcase) [Tarkir: Dragonstorm] | Near Mint Japanese |  |  -> unsupported | 118
Yuna, Hope of Spira (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 162
Yuna, Hope of Spira (Borderless) [FINAL FANTASY] | Japanese - Lightly Played |  |  -> unsupported | 19
Y'shtola Rhul (Borderless) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 27.5
Squall, SeeD Mercenary (Borderless) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 5.5
Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (Borderless) (Surge Foil) [FINAL FANTASY] | Lightly Played Foil Japane |  |  -> unsupported | 400
Secret Rendezvous (0218) [FINAL FANTASY Commander] | Japanese - Lightly Played |  |  -> unsupported | 7
Zodiark, Umbral God (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 5
Jidoor, Aristocratic Capital // Overture (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 4
Firion, Wild Rose Warrior (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 17
Cecil, Dark Knight // Cecil, Redeemed Paladin (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 28.5
Ardyn, the Usurper (Borderless) (0379) [FINAL FANTASY] | Light Played Foil Japanese |  |  -> unsupported | 2
Aerith Gainsborough (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 16.5
Kuja, Genome Sorcerer // Trance Kuja, Fate Defied (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 54
Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel [FINAL FANTASY] | Japanese - Lightly Played |  |  -> unsupported | 33
Yuna, Grand Summoner (Borderless) [FINAL FANTASY Commander] | Near Mint Foil Japanese |  |  -> unsupported | 62.5
Y'shtola, Night's Blessed (Borderless) (Surge Foil) [FINAL FANTASY Commander] | Near Mint Foil Japanese |  |  -> unsupported | 800
Tifa, Martial Artist (Borderless) (Surge Foil) [FINAL FANTASY Commander] | Near Mint Foil Japanese |  |  -> unsupported | 244
Nibelheim Aflame (Borderless) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 16.5
Summon: Knights of Round (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 38.5
Vana'diel Adventurers - Laboratory Maniac (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Japanese |  |  -> unsupported | 0.5
The Shadow Lord - Gix, Yawgmoth Praetor (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Foil Japanese |  |  -> unsupported | 44
Luka Stadium - Strixhaven Stadium (Showcase) [FINAL FANTASY : Through the Ages] | Lightly Played Japanese |  |  -> unsupported | 2
Hero of Light - Adeline, Resplendent Cathar (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Foil Japanese |  |  -> unsupported | 36
Battle at the Big Bridge - Fatal Push (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Japanese |  |  -> unsupported | 1
Seifer Almasy (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 2
Memories Returning (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 2
Hope Estheim (Borderless) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 3
Raubahn, Bull of Ala Mhigo (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 12
Dion, Bahamut's Dominant // Bahamut, Warden of Light (Borderless) [FINAL FANTASY] | Lightly Played Japanese |  |  -> unsupported | 5
Dion, Bahamut's Dominant // Bahamut, Warden of Light (Borderless) (Surge Foil) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 24
Vaan, Street Thief (Borderless) [FINAL FANTASY] | Near Mint Japanese |  |  -> unsupported | 2
Summon: Brynhildr (Borderless) [FINAL FANTASY] | Near Mint Foil Japanese |  |  -> unsupported | 2.5
The Wandering Minstrel [FINAL FANTASY] | Near Mint  Foil Japanese |  |  -> unsupported | 1
Edea Kramer - Teferi, Mage of Zhalfir (Showcase) [FINAL FANTASY : Through the Ages] | Near Mint Japanese |  |  -> unsupported | 3
Yuna's Holy Magic - Prismatic Ending (Rainbow Foil) [Secret Lair Drop Series] | Near Mint Foil Japanese |  |  -> unsupported | 3
Yojimbo - Solitude (Rainbow Foil) [Secret Lair Drop Series] | Near Mint Foil Japanese |  |  -> unsupported | 1239
Hope's Aero Magic - Cyclonic Rift [Secret Lair Drop Series] | Lightly Played Japanese |  |  -> unsupported | 30.5
Gilded Lotus (Rainbow Foil) (909) [Secret Lair Drop Series] | Lightly Played Foil Japane |  |  -> unsupported | 34
Xyris, the Writhing Storm (Year of the Snake 2025) [Standard Showdown Promos] | Japanese - Lightly Played  |  |  -> unsupported | 47.5
Sothera, the Supervoid (Showcase) [Edge of Eternities] | Near Mint Foil Japanese |  |  -> unsupported | 33
Ancient Tomb (0136) (Borderless) (Galaxy Foil) [Edge of Eternities: Stellar Sights] | Near Mint (Japanese) |  |  -> unsupported | 839
Icetill Explorer (Showcase) [Edge of Eternities] | Near Mint Foil Japanese |  |  -> unsupported | 107.5
Plains (Chocobo Track Foil) (FIC-478) - Commander: FINAL FANTASY Foil | Lightly Played Japanese |  |  -> unsupported | 5.5
Swamp (Chocobo Track Foil) (FIC-480) - Commander: FINAL FANTASY Foil | Lightly Played Japanese |  |  -> unsupported | 5
Paradise Chocobo - Birds of Paradise (Borderless) (FIC-483) - Commander: FINAL FANTASY Foil | Japanese - Lightly Played  |  |  -> unsupported | 19.5
Aerith, Last Ancient (Borderless) (Chocobo Track Foil) (FIC-471) - Commander: FINAL FANTASY Foil | Lightly Played Japanese Fo |  |  -> unsupported | 127.5
A Realm Reborn (Borderless) (Chocobo Track Foil) (FIN-566) - FINAL FANTASY Foil | Near Mint - Japanese |  |  -> unsupported | 31.5
Tifa Lockhart (Borderless) (Chocobo Track Foil) (FIN-567) - FINAL FANTASY Foil | Lightly Played Japanese Fo |  |  -> unsupported | 160
Traveling Chocobo (Borderless) (Chocobo Track Foil) (FIN-568) - FINAL FANTASY Foil | Lightly Played Japanese Fo |  |  -> unsupported | 105
Cyclonic Rift (SLD-1869) - Secret Lair Drop / Hope's Aero Magic (Borderless) Foil | Lightly Played Foil Japane |  |  -> unsupported | 30.5
Heroic Intervention (SLD-1872) - Secret Lair Drop / Aerith's Curaga Magic (Borderless) Foil | Japanese - Lightly Played  |  |  -> unsupported | 28
```

trolltrader

```
Chandra, Spark Hunter (401) | Foil / Near Mint / Japanes | cc-dft-chandrasparkhunte |  -> unsupported | 13.75
Cursecloth Wrappings (400) | Foil / Near Mint / Japanes | cc-dft-curseclothwrappin |  -> unsupported | 11.13
March of the World Ooze (402) | Foil / Near Mint / Japanes | cc-dft-marchoftheworldoo |  -> unsupported | 7.74
Sakiko, Mother of Summer (141) | Non-Foil / Light Played /  | cc-bok-sakikomotherofsum |  -> unsupported | 0.85
Enduring Curiosity (388) | Foil / Near Mint / Japanes | cc-dsk-enduringcuriosity |  -> unsupported | 46.09
Overlord of the Hauntwoods (395) | Foil / Near Mint / Japanes | cc-dsk-overlordofthehaun |  -> unsupported | 31.84
Overlord of the Hauntwoods (405) - Fracture-Foil | Foil / Near Mint / Japanes | cc-dsk-overlordofthehaun |  -> unsupported | 129.68
Icetill Explorer (362) | Foil / Near Mint / Japanes | cc-eoe-icetillexplorer-3 |  -> unsupported | 68.75
Secluded Starforge (366) | Foil / Near Mint / Japanes | cc-eoe-secludedstarforge |  -> unsupported | 3.02
Starfield Vocalist (385) - Fracture-Foil | Foil / Near Mint / Japanes | cc-eoe-starfieldvocalist |  -> unsupported | 172.69
Cecil, Dark Knight // Cecil, Redeemed Paladin (525) - Surge-Foil | Foil / Near Mint / Japanes | cc-fin-cecildarkknightce |  -> unsupported | 25.54
Dion, Bahamut's Dominant // Bahamut, Warden of Light (376) | Non-Foil / Near Mint / Jap | cc-fin-dionbahamutsdomin |  -> unsupported | 4.99
Prompto Argentum (532) - Surge-Foil | Foil / Near Mint / Japanes | cc-fin-promptoargentum-5 |  -> unsupported | 1.65
Vincent Valentine // Galian Beast (383) | Non-Foil / Near Mint / Jap | cc-fin-vincentvalentineg |  -> unsupported | 6.15
Summon: Good King Mog XII (194) | Non-Foil / Near Mint / Jap | cc-fic-summongoodkingmog |  -> unsupported | 4.72
Muldrotha, the Gravetide (440) - Fracture-Foil | Foil / Near Mint / Japanes | cc-fdn-muldrothathegrave |  -> unsupported | 184.36
Battra, Terror of the City - Dirge Bat - JP Alternate Art (386) | Non-Foil / Light Played /  | cc-iko-dirgebat-386-lp-n |  -> unsupported | 2.66
Ghidorah, King of the Cosmos - Illuna, Apex of Wishes(379) - Boxtopper | Non-Foil / Near Mint / Jap | cc-iko-illunaapexofwishe |  -> unsupported | 63.55
Godzilla, Doom Inevitable - Yidaro, Wandering Monster (375) - Boxtopper | Foil / Near Mint / Japanes | cc-iko-yidarowanderingmo |  -> unsupported | 27.53
Illuna, Apex of Wishes (190) | Non-Foil / Near Mint / Jap | cc-iko-illunaapexofwishe |  -> unsupported | 0.59
King Caesar, Awoken Titan - Snapdax, Apex of the Hunt (381) - Boxtopper | Non-Foil / Near Mint / Jap | cc-iko-snapdaxapexoftheh |  -> unsupported | 7.75
Mechagodzilla - Crystalline Giant - JP Alternate Art (387) | Non-Foil / Near Mint / Jap | cc-iko-crystallinegiant- |  -> unsupported | 8.83
Mothra's Giant Cocoon - Mysterious Egg - JP Alternate Art (385) | Foil / Light Played / Japa | cc-iko-mysteriousegg-385 |  -> unsupported | 1.13
Of One Mind (60) | Foil / Near Mint / Japanes | cc-iko-ofonemind-60-nm-f |  -> unsupported | 2.85
Rodan, Titan of Winged Fury - Vadrok, Apex of Thunder (383) - Boxtopper | Non-Foil / Near Mint / Jap | cc-iko-vadrokapexofthund |  -> unsupported | 12.54
Spacegodzilla, Death Corona - Void Beckoner (373) - Boxtopper | Non-Foil / Near Mint / Jap | cc-iko-voidbeckoner-373- |  -> unsupported | 3.34
Pitchburn Devils (156) | Foil / Near Mint / Japanes | cc-isd-pitchburndevils-1 |  -> unsupported | 0.35
Tribute to Horobi // Echo of Death's Wail (124) | Non-Foil / Near Mint / Jap | cc-neo-tributetohorobiec |  -> unsupported | 0.4
Bloodfire Expert (101) | Non-Foil / Near Mint / Jap | cc-ktk-bloodfireexpert-1 |  -> unsupported | 0.35
Butcher of the Horde (168) | Non-Foil / Light Played /  | cc-ktk-butcherofthehorde |  -> unsupported | 0.36
Ivorytusk Fortress (179) | Non-Foil / Light Played /  | cc-ktk-ivorytuskfortress |  -> unsupported | 0.36
Jungle Hollow (235) | Non-Foil / Near Mint / Jap | cc-ktk-junglehollow-235- |  -> unsupported | 0.35
Kheru Spellsnatcher (45) | Non-Foil / Near Mint / Jap | cc-ktk-kheruspellsnatche |  -> unsupported | 0.4
Savage Knuckleblade (197) | Non-Foil / Light Played /  | cc-ktk-savageknuckleblad |  -> unsupported | 0.36
Wingmate Roc (31) | Foil / Light Played / Japa | cc-ktk-wingmateroc-31-lp |  -> unsupported | 1.22
Timber Protector (238) | Non-Foil / Near Mint / Jap | cc-lrw-timberprotector-2 |  -> unsupported | 16.29
Flare of Duplication (416) | Foil / Near Mint / Japanes | cc-mh3-flareofduplicatio |  -> unsupported | 13.88
Cyclonic Rift (35) | Non-Foil / Near Mint / Jap | cc-mm3-cyclonicrift-35-n |  -> unsupported | 26.06
Psychic Surgery (44) | Non-Foil / Near Mint / Jap | cc-nph-psychicsurgery-44 |  -> unsupported | 0.77
Surgical Extraction (74★) - BaB Promo | Foil / Near Mint / Japanes | cc-pnph-surgicalextracti |  -> unsupported | 6.98
Joraga Treespeaker (190) | Foil / Near Mint / Japanes | cc-roe-joragatreespeaker |  -> unsupported | 17.68
Command Tower (806) | Non-Foil / Near Mint / Jap | cc-sld-commandtower-806- |  -> unsupported | 35
Counterspell (1589) | Non-Foil / Near Mint / Jap | cc-sld-counterspell-1589 |  -> unsupported | 12.8
Diabolic Tutor (1592) | Non-Foil / Near Mint / Jap | cc-sld-diabolictutor-159 |  -> unsupported | 6.86
Doomsday (1115e) | Etched / Near Mint / Japan | cc-sld-doomsday-1115e-nm |  -> unsupported | 22
Harmonize (1596) | Non-Foil / Near Mint / Jap | cc-sld-harmonize-1596-nm |  -> unsupported | 29.58
Harmonize (1596★) | Foil / Near Mint / Japanes | cc-sld-harmonize-1596★-n |  -> unsupported | 46.34
Inspiring Vantage (1605) | Non-Foil / Near Mint / Jap | cc-sld-inspiringvantage- |  -> unsupported | 10.78
Inspiring Vantage (1605★) | Foil / Near Mint / Japanes | cc-sld-inspiringvantage- |  -> unsupported | 18.38
Island (47e) | Etched / Near Mint / Japan | cc-sld-island-47e-nm-et- |  -> unsupported | 10.69
KAITO, Mysterious Maestro - Jace, Unraveler of Secrets (1590) | Foil / Near Mint / Japanes | cc-sld-jaceunravelerofse |  -> unsupported | 2.08
Len and Rin, Harmony Incarnate - The Royal Scions (1600) | Foil / Near Mint / Japanes | cc-sld-theroyalscions-16 |  -> unsupported | 1.97
Luka, the Traveling Sound - Liliana of the Dark Realms (1593) | Foil / Near Mint / Japanes | cc-sld-lilianaofthedarkr |  -> unsupported | 14.55
MEIKO, Explosive Entertainer - Chandra, Flamecaller (807) | Foil / Near Mint / Japanes | cc-sld-chandraflamecalle |  -> unsupported | 1.29
Miku, Divine Diva - Elspeth Tirel (1585) | Foil / Near Mint / Japanes | cc-sld-elspethtirel-1585 |  -> unsupported | 70.33
Miku, Lost but Singing - Azusa, Lost but Seeking (1597★) | Foil / Near Mint / Japanes | cc-sld-azusalostbutseeki |  -> unsupported | 37.61
Miku, the Renowned - Feather, the Redeemed (1602★) | Foil / Near Mint / Japanes | cc-sld-feathertheredeeme |  -> unsupported | 22.85
Miku, Voice of Power - Freyalise, Llanowar's Fury (1598) | Non-Foil / Near Mint / Jap | cc-sld-freyalisellanowar |  -> unsupported | 16.3
Mountain (49e) | Etched / Near Mint / Japan | cc-sld-mountain-49e-nm-e |  -> unsupported | 11.63
Plaguecrafter (1116e) | Etched / Near Mint / Japan | cc-sld-plaguecrafter-111 |  -> unsupported | 22.87
Plains (46e) | Etched / Near Mint / Japan | cc-sld-plains-46e-nm-et- |  -> unsupported | 18.13
Porom's Silence Magic - Silence (7003) | Foil / Near Mint / Japanes | cc-sld-silence-7003-nm-f |  -> unsupported | 11.77
Shelter (1587) | Non-Foil / Near Mint / Jap | cc-sld-shelter-1587-nm-n |  -> unsupported | 6.29
Shelter (1587★) | Foil / Near Mint / Japanes | cc-sld-shelter-1587★-nm- |  -> unsupported | 14.71
Solemn Simulacrum (1113) | Foil / Near Mint / Japanes | cc-sld-solemnsimulacrum- |  -> unsupported | 17.12
Song of Creation (1603) | Foil / Near Mint / Japanes | cc-sld-songofcreation-16 |  -> unsupported | 8.16
Swamp (48e) | Etched / Near Mint / Japan | cc-sld-swamp-48e-nm-et-n |  -> unsupported | 22.07
Tezzeret the Seeker (1111) | Foil / Near Mint / Japanes | cc-sld-tezzerettheseeker |  -> unsupported | 40.15
Thespian's Stage (1607) | Foil / Near Mint / Japanes | cc-sld-thespiansstage-16 |  -> unsupported | 7.25
Thoughtseize (1117) | Non-Foil / Near Mint / Jap | cc-sld-thoughtseize-1117 |  -> unsupported | 29.07
Youthful Valkyrie (1588) | Foil / Near Mint / Japanes | cc-sld-youthfulvalkyrie- |  -> unsupported | 5.56
Quandrix, the Proof (286) | Foil / Near Mint / Japanes | cc-sos-quandrixtheproof- |  -> unsupported | 6.64
Treasure Map // Treasure Cove (267) | Non-Foil / Near Mint / Jap | cc-lci-treasuremaptreasu |  -> unsupported | 0.6
Sarkhan, Dragon Ascendant (403) | Foil / Near Mint / Japanes | cc-tdm-sarkhandragonasce |  -> unsupported | 6.35
Craterhoof Behemoth (414) - Halo-Foil | Foil / Near Mint / Japanes | cc-tdm-craterhoofbehemot |  -> unsupported | 223.88
Elspeth, Storm Slayer (401) | Foil / Near Mint / Japanes | cc-tdm-elspethstormslaye |  -> unsupported | 91.52
Dark Ritual (89e) | Etched / Near Mint / Japan | cc-sta-darkritual-89e-nm |  -> unsupported | 40.53
Demonic Tutor (90e) | Etched / Near Mint / Japan | cc-sta-demonic-tutor-90e |  -> unsupported | 239.65
Divine Gambit (67e) | Etched / Near Mint / Japan | cc-sta-divinegambit-67e- |  -> unsupported | 0.83
Duress (92e) | Etched / Played / Japanese | cc-sta-duress-92e-nm-et- |  -> unsupported | 4.66
Gift of Estates (69e) | Etched / Near Mint / Japan | cc-sta-giftofestates-69e |  -> unsupported | 3.39
Infuriate (104e) | Etched / Near Mint / Japan | cc-sta-infuriate-104e-nm |  -> unsupported | 0.62
Negate (81e) | Etched / Near Mint / Japan | cc-sta-negate-81e-nm-et- |  -> unsupported | 3.74
Shock (107e) | Etched / Near Mint / Japan | cc-sta-shock-107e-nm-et- |  -> unsupported | 2.29
Strategic Planning (83e) | Etched / Near Mint / Japan | cc-sta-strategicplanning |  -> unsupported | 0.93
Tainted Pact (96e) | Etched / Near Mint / Japan | cc-sta-taintedpact-96e-n |  -> unsupported | 69.8
Callous Bloodmage (66) | Non-Foil / Near Mint / Jap | cc-stx-callousbloodmage- |  -> unsupported | 0.4
Firedrinker Satyr (122) | Non-Foil / Near Mint / Jap | cc-ths-firedrinkersatyr- |  -> unsupported | 0.4
Niv-Mizzet Reborn (208) | Non-Foil / Near Mint / Jap | cc-war-nivmizzetreborn-2 |  -> unsupported | 0.72
Soul Diviner (218) | Foil / Near Mint / Japanes | cc-war-souldiviner-218-n |  -> unsupported | 1.19
Rhystic Study (71) | Foil / Near Mint / Japanes | cc-wot-rhysticstudy-71-n |  -> unsupported | 416.59
Island (237) | Non-Foil / Light Played /  | cc-zen-island-237-lp-nf- |  -> unsupported | 0.43
```

unioncounty

```
Thoughtseize (1117) | Non-Foil / Near Mint / Jap | cc-sld-thoughtseize-1117 |  -> unsupported | 28.95
Hallowed Fountain (241) | Foil / Excellent / Japanes | cc-rtr-hallowedfountain- |  -> unsupported | 15.87
Chandra, Spark Hunter (401) | Foil / Near Mint / Japanes | cc-dft-chandrasparkhunte |  -> unsupported | 10.76
Radiant Lotus (406) | Foil / Excellent / Japanes | cc-dft-radiantlotus-406- |  -> unsupported | 7.48
Flooded Strand (233) | Non-Foil / Near Mint / Jap | cc-ktk-floodedstrand-233 |  -> unsupported | 14.09
Chord of Calling (1595) | Non-Foil / Near Mint / Jap | cc-sld-chordofcalling-15 |  -> unsupported | 16.15
Exalted Sunborn (358) | Foil / Near Mint / Japanes | cc-eoe-exaltedsunborn-35 |  -> unsupported | 54.52
Sothera, the Supervoid (360) | Foil / Near Mint / Japanes | cc-eoe-sotherathesupervo |  -> unsupported | 16.76
Azusa, Lost but Seeking (1597) | Non-Foil / Near Mint / Jap | cc-sld-azusalostbutseeki |  -> unsupported | 17.86
Harmonize (1596) | Non-Foil / Near Mint / Jap | cc-sld-harmonize-1596-nm |  -> unsupported | 21.09
Child of Alara (1599) | Non-Foil / Near Mint / Jap | cc-sld-childofalara-1599 |  -> unsupported | 16.38
Thespian's Stage (1607) | Non-Foil / Near Mint / Jap | cc-sld-thespiansstage-16 |  -> unsupported | 5.72
Song of Creation (1603) | Non-Foil / Near Mint / Jap | cc-sld-songofcreation-16 |  -> unsupported | 6.77
Inspiring Vantage (1605) | Non-Foil / Near Mint / Jap | cc-sld-inspiringvantage- |  -> unsupported | 9.07
Feather, the Redeemed (1602) | Non-Foil / Near Mint / Jap | cc-sld-feathertheredeeme |  -> unsupported | 11.03
Chandra's Ignition (1594) | Non-Foil / Near Mint / Jap | cc-sld-chandrasignition- |  -> unsupported | 15.84
Shelter (1587) | Non-Foil / Near Mint / Jap | cc-sld-shelter-1587-nm-n |  -> unsupported | 4.98
Wasteland (376) | Non-Foil / Near Mint / Jap | cc-ltc-wasteland-376-nm- |  -> unsupported | 31.06
Furnace of Rath (177) | Non-Foil / Near Mint / Jap | cc-tmp-furnaceofrath-177 |  -> unsupported | 4.34
```

wizardtower

```
Aethersnipe (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0001-1 |  -> unsupported | 0.55
Air Elemental (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0002-1 |  -> unsupported | 0.35
Bottle Gnomes (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0004-1 |  -> unsupported | 0.65
Chartooth Cougar (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0006-1 |  -> unsupported | 0.55
Cone of Flame (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0008-1 |  -> unsupported | 0.35
Brine Elemental (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0005-1 |  -> unsupported | 0.35
Demonfire (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0011-1 |  -> unsupported | 0.5
Errant Ephemeron (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0013-1 |  -> unsupported | 0.65
Elemental Shaman Token (001) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0012-1 |  -> unsupported | 0.25
Fathom Seer (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0015-1 |  -> unsupported | 0.25
Flame Javelin (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0020-1 |  -> unsupported | 0.35
Fledgling Mawcor (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0024-1 |  -> unsupported | 0.35
Guile (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0026-1 |  -> unsupported | 1.25
Gush (Japanese) (DD2) | MP - Moderately Played | MTG-530-AA-0027-3 |  -> unsupported | 4.28
Flamewave Invoker (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0023-1 |  -> unsupported | 0.55
Furnace Whelp (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0025-1 |  -> unsupported | 0.35
Incinerate (Japanese) (DD2) | SP - Slightly Played | MTG-530-AA-0029-2 |  -> unsupported | 0.71
Inner-Flame Acolyte (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0031-1 |  -> unsupported | 0.25
Flamekin Brawler (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0021-1 |  -> unsupported | 0.25
Ingot Chewer (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0030-1 |  -> unsupported | 0.25
Island (030) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0032-1 |  -> unsupported | 0.25
Keldon Megaliths (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0036-1 |  -> unsupported | 0.65
Man-o'-War (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0038-1 |  -> unsupported | 0.25
Magma Jet (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0037-1 |  -> unsupported | 0.35
Martyr of Frost (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0039-1 |  -> unsupported | 0.25
Mountain (059) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0041-1 |  -> unsupported | 0.25
Mountain (060) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0042-1 |  -> unsupported | 0.5
Mountain (061) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0043-1 |  -> unsupported | 0.25
Mountain (062) (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0044-1 |  -> unsupported | 0.5
Oxidda Golem (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0047-1 |  -> unsupported | 0.25
Ophidian (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0046-1 |  -> unsupported | 0.25
Quicksilver Dragon (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0049-1 |  -> unsupported | 0.5
Pyre Charger (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0048-1 |  -> unsupported | 0.35
Repulse (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0051-1 |  -> unsupported | 0.25
Rakdos Pit Dragon (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0050-1 |  -> unsupported | 0.5
Riftwing Cloudskate (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0052-1 |  -> unsupported | 0.35
Wall of Deceit (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0059-1 |  -> unsupported | 0.35
Spire Golem (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0056-1 |  -> unsupported | 0.25
Willbender (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0061-1 |  -> unsupported | 0.35
Slith Firewalker (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0054-1 |  -> unsupported | 0.35
Waterspout Djinn (Japanese) (DD2) | NM - Near Mint | MTG-530-AA-0060-1 |  -> unsupported | 0.35
```

### Foreign to unread grade (1)

trolltrader

```
Jace Beleren (DD2 - 1★) | Foil / Japanese / Light Pl | cc-dd2-jacebeleren-1★-lp |  -> Japanese | 4.56
```

## Pokemon

### Refused to landed (88)

fusiongaming

```
Iono (185/193) (Cosmo Foil) [Scarlet & Violet: Paldea Evolved] | Lightly Played Holofoil | 0PokeSCVPalE-F6Iono (185 | landed on another printing: "Scarlet & Violet: Paldea Evolved" 185/193 -> MCAP|185|holofoil|English|cosmosholo | 1.1
Fennekin (15/131) (Cosmos Holo) (Toys R' Us Promo) (Sun & Moon: Forbidden Light) [Promos] | Lightly Played Holofoil | 0PokeUNIQAlt-1Fennekin ( | landed on another printing: "Promos" 15/131 "Toys R' Us Promo Sun & Mo -> SMP|15|holofoil|English|toysrus | 70
Terapagos (161/191) (Stamped Promo) [Miscellaneous Cards] | Near Mint Reverse Holofoil | 0PokeUNIQAlt-0Terapagos  | unknown variant -> MCAP|161|reverseholofoil|English| | 0.8
Sylveon ex (041/131) (Prismatic Evolutions Stamp) [Scarlet & Violet: Prismatic Evolutions] | Lightly Played Holofoil | 0PokeSCVPris-F6Sylveon e | unknown variant -> MCAP|041|holofoil|English|stamped | 10.4
Flareon ex (014/131) (Prismatic Evolutions Stamp) [Scarlet & Violet: Prismatic Evolutions] | Near Mint Holofoil | 0PokeSCVPris-F5Flareon e | unknown variant -> MCAP|014|holofoil|English|stamped | 8.2
Ethan's Typhlosion (034/182) (Destined Rivals Stamp) [Scarlet & Violet: Destined Rivals] | Lightly Played Holofoil | 0PokeSCVDest-F6Ethan's T | unknown variant -> MCAP|034|holofoil|English|prerelease | 15
Bulbasaur (133/132) (Mega Evolution Stamp) [Promos] | Near Mint Holofoil | 0PokeUNIQAlt-0Bulbasaur  | landed on another printing: "Promos" 133/132 "" on Bulbasaur|MCAP|133| -> MCAP|133|holofoil|English|stamped | 21
Espeon ex (SVP 175) [Sword & Shield: Black Star Promos] | Near Mint Holofoil | 0PokeUNIQ1SWBSP-0Espeon  | no number in the title of "Espeon ex" -> SVP|175|holofoil|English| | 27.7
Mew (G/RGB) [Mega Evolution: 30th Celebration] | Near Mint Holofoil | 0PokeMA30-F5Mew (G/RGB)  | aliasing detected ~ Mew|30C|065|holofoil|English||rare||716464||065-12 -> 30C|G|holofoil|English| | 3799.99
```

gamezilla

```
Basic Grass Energy (001) (Cosmos Holo) [Scarlet & Violet: Base Set] | NM Saint John Holofoil | SV01-001-COSMOS-EN-HF-3 | aliasing detected ~ Basic Grass Energy|G22880|001|holofoil|English|cos -> SVE|001|holofoil|English|cosmosholo | 1.2
Basic Metal Energy (008) (Cosmos Holo) [Scarlet & Violet: Base Set] | NM Saint John Holofoil | SV01-008-COSMOS-EN-HF-3 | aliasing detected ~ Basic Metal Energy|G22880|008|holofoil|English|cos -> SVE|008|holofoil|English|cosmosholo | 0.8
Basic Psychic Energy (005) (Cosmos Holo) [Scarlet & Violet: Base Set] | NM Saint John Holofoil | SV01-005-COSMOS-EN-HF-3 | aliasing detected ~ Basic Psychic Energy|G22880|005|holofoil|English|c -> SVE|005|holofoil|English|cosmosholo | 1.1
Basic Fire Energy (002) (Cosmos Holo) [Scarlet & Violet: Base Set] | LP+ Fredericton Holofoil | SV01-002-COSMOS-EN-HF-4 | aliasing detected ~ Basic Fire Energy|G22880|002|holofoil|English|cosm -> SVE|002|holofoil|English|cosmosholo | 1.2
Basic Darkness Energy (007) (Cosmos Holo) [Scarlet & Violet: Base Set] | NM Saint John Holofoil | SV01-007-COSMOS-EN-HF-3 | aliasing detected ~ Basic Darkness Energy|G22880|007|holofoil|English| -> SVE|007|holofoil|English|cosmosholo | 1.4
Espathra (081/182) (Build & Battle Box) [Scarlet & Violet: Paradox Rift] | LP+ Fredericton | SV04-081/182-BUILD-BATTL | several printings fit: Espathra|PAR|081|holofoil in "Normal" -> PR-1840|081|nonfoil|English| | 1.99
Golisopod (049/182) (Build & Battle Box) [Scarlet & Violet: Paradox Rift] | LP+ Fredericton | SV04-049/182-BUILD-BATTL | several printings fit: Golisopod|PAR|049|holofoil in "Normal" -> PR-1840|049|nonfoil|English| | 1.99
Iron Moth (028/182) (Build & Battle Box) [Scarlet & Violet: Paradox Rift] | LP+ Fredericton | SV04-028/182-BUILD-BATTL | several printings fit: Iron Moth|PAR|028|holofoil in "Normal" -> PR-1840|028|nonfoil|English| | 1.99
Chi-Yu (029/182) (Build & Battle Box) [Scarlet & Violet: Paradox Rift] | LP+ Fredericton | SV04-029/182-BUILD-BATTL | several printings fit: Chi-Yu|PAR|029|holofoil in "Normal" -> PR-1840|029|nonfoil|English| | 1.99
N's Reshiram (167/159) (Journey Together Stamp) [Scarlet & Violet: Journey Together] | NM Saint John Holofoil | SV09-167/159-STAMP-EN-HF | unknown variant -> MCAP|167|holofoil|English|stamped | 24.7
Basic Darkness Energy (015)(Holo) [Scarlet & Violet: Stellar Crown] | LP+ Fredericton Holofoil | SV07-15-EN-HF-4 | aliasing detected ~ Basic Darkness Energy|G22880|015|nonfoil|English|| -> SVE|015|holofoil|English| | 0.4
```

hairyt

```
Basic Grass Energy (001) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-001-COSMOS-EN-HF-1 | aliasing detected ~ Basic Grass Energy|G22880|001|holofoil|English|cos -> SVE|001|holofoil|English|cosmosholo | 1.2
Basic Fire Energy (002) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-002-COSMOS-EN-HF-1 | aliasing detected ~ Basic Fire Energy|G22880|002|holofoil|English|cosm -> SVE|002|holofoil|English|cosmosholo | 1.2
Basic Psychic Energy (005) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-005-COSMOS-EN-HF-1 | aliasing detected ~ Basic Psychic Energy|G22880|005|holofoil|English|c -> SVE|005|holofoil|English|cosmosholo | 1.1
Basic Water Energy (003) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-003-COSMOS-EN-HF-1 | aliasing detected ~ Basic Water Energy|G22880|003|holofoil|English|cos -> SVE|003|holofoil|English|cosmosholo | 1
Basic Metal Energy (008) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-008-COSMOS-EN-HF-1 | aliasing detected ~ Basic Metal Energy|G22880|008|holofoil|English|cos -> SVE|008|holofoil|English|cosmosholo | 0.8
Basic Darkness Energy (007) (Cosmos Holo) [Scarlet & Violet: Base Set] | Near Mint Holofoil | SV01-007-COSMOS-EN-HF-1 | aliasing detected ~ Basic Darkness Energy|G22880|007|holofoil|English| -> SVE|007|holofoil|English|cosmosholo | 1.4
Xatu (072/182) (Build & Battle Box) [Scarlet & Violet: Paradox Rift] | Near Mint | SV04-072/182-BUILD-BATTL | several printings fit: Xatu|PAR|072|holofoil in "Normal" -> PR-1840|072|nonfoil|English| | 0.5
Flapple (022/192) (2024 League Promo) [League & Championship Cards] | Near Mint Reverse Holofoil | LCC-022-EN-RH-1 | landed on another printing: "League & Championship Cards" 022/192 "" o -> PR-1539|022|reverseholofoil|English|leaguepromo+organizedplay | 1.3
Bouffalant (119/142) [Scarlet & Violet: Black Star Promos] | Near Mint | SVP-119-EN-NH-1 | unknown variant -> PR-1840|119|nonfoil|English| | 0.5
Ethan's Typhlosion (034/182) (Destined Rivals Stamp) [Scarlet & Violet: Destined Rivals] | Near Mint Holofoil | SV10-034/182-DR-STAMP-EN | unknown variant -> MCAP|034|holofoil|English|prerelease | 15.8
Hearthflame Mask Ogerpon ex (040/167) (Jumbo Card) [Scarlet & Violet: Twilight Masquerade] | Near Mint Holofoil | PR-040/167-JUMBO-EN-HF-1 | landed on another printing: "Scarlet & Violet: Twilight Masquerade" 04 -> PR-1528|040|holofoil|English|stamped | 2.8
Basic Grass Energy (009)(Holo) [Scarlet & Violet: Stellar Crown] | Near Mint Holofoil | SV07-9-EN-HF-1 | aliasing detected ~ Basic Grass Energy|G22880|009|nonfoil|English||com -> SVE|009|holofoil|English| | 0.4
```

kingdomtitans

```
Ho-Oh GX - SM80 [SMP - 080] | Lightly Played / English / | 3524218 | unknown variant -> SMP|SM80|holofoil|English| | 22.99
Professor's Research [Professor Sada] - 240/198 [SVI] | Near Mint / English / Holo | 7041656 | aliasing detected ~ Professor's Research|SVI|189|holofoil|English||rar -> SVI|240|holofoil|English| | 3.99
Water Energy (2006-2007 League Promo) [PR] | Heavily Played / English / | 3253328 | no number in the title of "Water Energy" -> PR-1539||holofoil|English|20062007 | 12.99
Lightning Energy (2006-2007 League Promo) [PR] | Heavily Played / English / | 3253318 | no number in the title of "Lightning Energy" -> PR-1539||holofoil|English|20062007 | 8.99
Fighting Energy (2006-2007 League Promo) [PR] | Near Mint / English / Holo | 3253330 | no number in the title of "Fighting Energy" -> PR-1539||holofoil|English|20062007 | 8.99
Psychic Energy (2006-2007 League Promo) [PR] | Heavily Played / English / | 3253323 | no number in the title of "Psychic Energy" -> PR-1539||holofoil|English|20062007 | 29.99
Fire Energy (2006-2007 League Promo) [PR] | Heavily Played / English / | 3253308 | no number in the title of "Fire Energy" -> PR-1539||holofoil|English|20062007 | 18.99
Grass Energy (2006-2007 League Promo) [PR] | Heavily Played / English / | 3253313 | no number in the title of "Grass Energy" -> PR-1539||holofoil|English|20062007 | 19.99
```

smokeandmirrors

```
Pikachu - 42/146 (2014 Movie Promo) (042/146) (MCAP) | Near Mint - Holofoil | 2878561 | landed on another printing: "MCAP" 042/146 "" on Pikachu|MCAP|042|holo -> MCAP|042|holofoil|English|moviepromo | 17
Leafeon ex - 006/131 (Prismatic Evolutions Stamp) (006/131) (MCAP) | Near Mint - Holofoil | 8572917 | landed on another printing: "MCAP" 006/131 "" on Leafeon ex|MCAP|006|h -> MCAP|006|holofoil|English|stamped | 6.2
Iron Moth - 028/182 (Gamestop Promo) (028/182) (MCAP) | Near Mint - Reverse Holofo | 7571905 | aliasing detected ~ Iron Moth|MCAP|028|reverseholofoil|English|gamesto -> MCAP|028|reverseholofoil|English|gamestopexclusive | 2.9
Vaporeon ex - 023/131 (Prismatic Evolutions Stamp) (023/131) (MCAP) | Near Mint - Holofoil | 8572887 | landed on another printing: "MCAP" 023/131 "" on Vaporeon ex|MCAP|023| -> MCAP|023|holofoil|English|stamped | 6.1
Pikachu - 225 (World Championship 2025) (225) (SVP) | Lightly Played | 8881767 | landed on another printing: "SVP" 225 "" on Pikachu|SVP|225|nonfoil -> SVP|225|nonfoil|English|worldchampionships+organizedplay | 4.1
Umbreon ex - 060/131 (Prismatic Evolutions Stamp) (060/131) (MCAP) | Near Mint - Holofoil | 8572910 | landed on another printing: "MCAP" 060/131 "" on Umbreon ex|MCAP|060|h -> MCAP|060|holofoil|English|stamped | 13.6
Ampharos - 029/086 (Non-Holo) (029/086) (PR) | Near Mint | 9289693 | landed on another printing: "PR" 029/086 "" on Ampharos|PR-1840|029|no -> PR-1840|029|nonfoil|English| | 1.9
Gengar - 38/111 (Prerelease Kit Exclusive) (038/111) (PR) | Lightly Played | 3634111 | landed on another printing: "PR" 038/111 "" on Gengar|PR-1840|038|nonf -> PR-1840|038|nonfoil|English|prerelease | 18.8
Malamar - 51/131 (League Challenge) [1st Place] (051/131) (PR) | Lightly Played - Reverse H | 3772798 | unknown variant -> PR-1539|051|reverseholofoil|English|leaguechallenge+1stplace+organizedplay | 18.6
Volcarona - 15/114 (Pokemon League) [1st Place] (015/114) (PR) | Lightly Played - Reverse H | 3257301 | unknown variant -> PR-1539|015|reverseholofoil|English|pokemonleague+1stplace+organizedplay | 47.1
```

spankys

```
Lightning Energy (WotC 2002 League Promo) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-IWSRX6LL2E-1 | no number in the title of "Lightning Energy" -> PR-1539||holofoil|English|wotcleaguepromo+organizedplay | 119.96
Pikachu Libre - 14/30 (14 - Non-Holo) [XY Trainer Kit: Pikachu Libre & Suicune] | Near Mint | PKM-XTKPLS-014-N-IGQROTA | landed on another printing: "XY Trainer Kit: Pikachu Libre & Suicune"  -> PR-1796|14|nonfoil|English| | 27.34
Gardevoir - 7 [EX Battle Stadium] | Moderately Played | PKM-EBS-N-OG8KRETRMG-2 | aliasing detected ~ Gardevoir|BST|7|nonfoil|English||rare||125138||7_1 -> BST|7|nonfoil|English| | 6.74
Fire Energy (2011 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-88ECLFW8PX-1 | no number in the title of "Fire Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 3.1
Water Energy (2011 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-QPL4NDON0I-1 | no number in the title of "Water Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 2.72
Unown (A) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-QIO3MU3L5C-1 | aliasing detected ~ Unown A|DP|65|reverseholofoil|English||uncommon||9 -> UF|A|holofoil|English| | 58.99
Unown (B) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-QDJQ8CL4G1-1 | aliasing detected ~ Unown B|DP|66|reverseholofoil|English||uncommon||9 -> UF|B|holofoil|English| | 49.99
Unown (C) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-7WGRUSM6RM-1 | aliasing detected ~ Unown C|DP|67|reverseholofoil|English||uncommon||9 -> UF|C|holofoil|English| | 45.96
Unown (D) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-0PMHBGM93D-1 | aliasing detected ~ Unown D|DP|68|reverseholofoil|English||uncommon||9 -> UF|D|holofoil|English| | 53.02
Unown (F) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-TLHGPVCS9N-1 | aliasing detected ~ Unown F|GE|56|reverseholofoil|English||uncommon||9 -> UF|F|holofoil|English| | 35.02
Unown (G) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-DKWYRFLTSX-1 | aliasing detected ~ Unown G|GE|57|reverseholofoil|English||uncommon||9 -> UF|G|holofoil|English| | 63.58
Unown (H) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-ST7J6QUAAH-1 | aliasing detected ~ Unown H|GE|29|reverseholofoil|English||rare||90212 -> UF|H|holofoil|English| | 34.2
Unown (I) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-4KQZV1LIXL-1 | aliasing detected ~ Unown [I]|MT|37|reverseholofoil|English||rare||902 -> UF|I|holofoil|English| | 64.99
Unown (J) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-LCAGGFTIOL-1 | aliasing detected ~ Unown J|LA|76|reverseholofoil|English||uncommon||9 -> UF|J|holofoil|English| | 36.02
Unown (K) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-3SR2LJTK1S-1 | aliasing detected ~ Unown K|N3|58|unlimited|English||common||90217||58 -> UF|K|holofoil|English| | 100
Unown (L) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-BKXM2MOFJ4-1 | aliasing detected ~ Unown L|GE|91|reverseholofoil|English||common||902 -> UF|L|holofoil|English| | 60.69
Unown (M) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-SU7FJAUWSB-1 | aliasing detected ~ Unown M|MT|66|reverseholofoil|English||uncommon||9 -> UF|M|holofoil|English| | 85
Unown (N) [EX Unseen Forces] - Holofoil | Heavily Played Holofoil | PKM-UF-H-RE7US19IE9-3 | aliasing detected ~ Unown N|N2|50|unlimited|English||uncommon||90223|| -> UF|N|holofoil|English| | 18
Unown (O) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-LLDZ3SRZNN-1 | aliasing detected ~ Unown O|N2|69|unlimited|English||common||90225||69 -> UF|O|holofoil|English| | 36.64
Unown (T) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-H7OCTORNOV-1 | aliasing detected ~ Unown [T]|MT|67|reverseholofoil|English||uncommon| -> UF|T|holofoil|English| | 39.48
Unown (X) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-2UGQOQNL4D-1 | aliasing detected ~ Unown X|N4|030|unlimited|English||rare||90242||030 -> UF|X|holofoil|English| | 52.24
Unown (Y) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-U5MDEUEJBT-1 | aliasing detected ~ Unown Y|LA|81|reverseholofoil|English||uncommon||9 -> UF|Y|holofoil|English| | 61.64
Unown (Z) [EX Unseen Forces] - Holofoil | Near Mint Holofoil | PKM-UF-H-0MC7PK94ID-1 | aliasing detected ~ Unown Z|N4|060|unlimited|English||uncommon||90246| -> UF|Z|holofoil|English| | 49.66
Darkness Energy (2010 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-T7OF524MHD-1 | no number in the title of "Darkness Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 14.19
Fire Energy (2010 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-4ANBFAAFZI-1 | no number in the title of "Fire Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 8.02
Lightning Energy (2010 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-J0JOSBCTHI-1 | no number in the title of "Lightning Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 3.75
Water Energy (2010 Play! Pokemon) [League & Championship Cards] - Holofoil | Near Mint Holofoil | PKM-LCC-H-XZDQU4S6MJ-1 | no number in the title of "Water Energy" -> PR-1539||holofoil|English|playpokemon+organizedplay | 6.3
Greninja V - 073/264 (Non-Holo) [Deck Exclusives] | Near Mint | PKM-DE-N-4A1SGZLZBE-1 | landed on another printing: "Deck Exclusives" 073/264 "" on Greninja V -> PR-1840|073|nonfoil|English| | 4.58
Lucario V - 027/073 (Non-Holo) [Deck Exclusives] | Near Mint | PKM-DE-027-N-TXSFBDKUGQ- | landed on another printing: "Deck Exclusives" 027/073 "" on Lucario V| -> PR-1840|27|nonfoil|English| | 6.72
Mew ex - 205/165 (151 Metal Card) [SV: Scarlet & Violet 151] | Near Mint | PKM-SSV1-205-N-IW7ZT7ASG | landed on another printing: "SV: Scarlet & Violet 151" 205/165 "" on M -> MCAP|205|nonfoil|English|metalcard | 23
Jolteon ex - 030/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-030-H-OQRKQFJ0NZ | landed on another printing: "Miscellaneous Cards & Products" 030/131 " -> MCAP|030|holofoil|English|stamped | 5.54
Espeon ex - 034/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-034-H-XK8MWOE8WE | landed on another printing: "Miscellaneous Cards & Products" 034/131 " -> MCAP|034|holofoil|English|stamped | 6.04
Sylveon ex - 041/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-041-H-DGWOTLYAGJ | landed on another printing: "Miscellaneous Cards & Products" 041/131 " -> MCAP|041|holofoil|English|stamped | 6.55
Umbreon ex - 060/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-060-H-XB7UNWWKAS | landed on another printing: "Miscellaneous Cards & Products" 060/131 " -> MCAP|060|holofoil|English|stamped | 13.54
Eevee ex - 075/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-075-H-EZ2QYSVQUR | landed on another printing: "Miscellaneous Cards & Products" 075/131 " -> MCAP|075|holofoil|English|stamped | 7.46
Flareon ex - 014/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-014-H-O7AC2GRCE8 | landed on another printing: "Miscellaneous Cards & Products" 014/131 " -> MCAP|014|holofoil|English|stamped | 4.84
Leafeon ex - 006/131 (Prismatic Evolutions Stamp) [Miscellaneous Cards & Products] - Holofoil | Near Mint Holofoil | PKM-MCP-006-H-MRV3FCUJJQ | landed on another printing: "Miscellaneous Cards & Products" 006/131 " -> MCAP|006|holofoil|English|stamped | 6.16
Pikachu - 214 (Illustration Contest 2024) [SV: Scarlet & Violet Promo Cards] | Near Mint | PKM-SSVPC-214-N-0G40H9LD | landed on another printing: "SV: Scarlet & Violet Promo Cards" 214 ""  -> SVP|214|nonfoil|English|illustrationcontest | 10.49
```

## One Piece

### Moved to another printing (2)

kingdomtitans

```
Koala [OP09 - OP09-103] | Near Mint / English / Foil | 8375976 | OP09|OP09-103|foil|English|parallel -> OP09|OP09-103|foil|English| | 0.99
Cavendish [EB-01 - EB01-012] | Near Mint / English / Foil | 7843070 | EB01|EB01-012|foil|English|alternateart -> EB01|EB01-012|foil|English| | 2.99
```

### Refused to landed (54)

gamezilla

```
DON!! Card (Luffy) [Adventure on Kami's Island] | NM Saint John Foil | OP15-EB04-LUFFY-EN-FO-3 | no number in the title of "DON!! Card" -> OP15-EB04||foil|English|luffy | 0.5
Nezumi [Adventure on Kami's Island] | NM Saint John | OP15-EB04-EN-NF-3 | no number in the title of "Nezumi" -> OP15-EB04|OP15-010|nonfoil|English| | 0.2
DON!! Card (Dracule Mihawk) [The Azure Sea's Seven] | NM Saint John Foil | OP14-MIHAWK-EN-FO-3 | no number in the title of "DON!! Card" -> OP14-EB04||foil|English|draculemihawk | 0.8
DON!! Card (Chopper) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-CHOP-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|chopper | 4
DON!! Card (Chopper) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-CHOP-EN-FO-3 | no number in the title of "DON!! Card" -> PRB02||foil|English|chopper | 14.9
DON!! Card (Usopp) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-USOPP-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|usopp | 1.5
DON!! Card (Kyros) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-KYROS-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|kyros | 0.5
DON!! Card (Shirahoshi) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-SHIRA-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|shirahoshi | 1.8
DON!! Card (Caesar Clown) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-CAESAR-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|caesarclown | 0.6
DON!! Card (Lim) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-LIM-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|lim | 0.8
DON!! Card (Vegapunk) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-VEGAPUNK-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|vegapunk | 0.9
DON!! Card (Yamato) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-YAMA-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|yamato | 4
DON!! Card (Smoker) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-SMOKER-EN-FO-3 | no number in the title of "DON!! Card" -> PRB02||foil|English|smoker | 5
DON!! Card (Buggy) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-BUGGY-EN-FO-3 | no number in the title of "DON!! Card" -> PRB02||foil|English|buggy | 7.5
DON!! Card (Teach) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-TEACH-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|teach | 2
DON!! Card (Rob Lucci) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-LUCCI-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|roblucci | 0.9
DON!! Card (GEAR5 Luffy) (Gold) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-GEAR5-GOLD-EN-FO- | no number in the title of "DON!! Card" -> PRB02||foil|English|gold+gear5luffy | 195.2
DON!! Card (Bonney) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-BONNEY-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|bonney | 2.1
DON!! Card (Marco) [Premium Booster -The Best- Vol. 2] | NM Saint John | PRB-02-MARCO-EN-NF-3 | no number in the title of "DON!! Card" -> PRB02||nonfoil|English|marco | 1
DON!! Card (Marco) [Premium Booster -The Best- Vol. 2] | NM Saint John Foil | PRB-02-MARCO-EN-FO-3 | no number in the title of "DON!! Card" -> PRB02||foil|English|marco | 4.4
DON!! Card (Alternate Art) [Royal Blood] | NM Saint John Foil | OP10-NULL-AA-EN-FO-3 | no number in the title of "DON!! Card" -> OP10||foil|English|alternateart | 0.9
DON!! Card (Buggy) (Double Pack Set Vol. 6) [Emperors in the New World] | NM Saint John Foil | OP09-BUGGY-EN-FO-3 | no number in the title of "DON!! Card" -> OP09||foil|English|doublepackset+buggyvol6 | 9.2
DON!! Card (Alternate Art) [Emperors in the New World] | NM Saint John Foil | OP09-NULL-AA-EN-FO-3 | no number in the title of "DON!! Card" -> OP09||foil|English|alternateart | 0.8
DON!! Card (Zoro) [Premium Booster -The Best-] | NM Saint John | PRB-01-ZORO-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|zoro | 7.3
DON!! Card (Zoro) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-ZORO-EN-FO-3 | no number in the title of "DON!! Card" -> PRB01||foil|English|zoro | 27.1
DON!! Card (Trafalgar Law) [Premium Booster -The Best-] | NM Saint John | PRB-01-LAW-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|trafalgarlaw | 8.7
DON!! Card (Trafalgar Law) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-LAW-EN-FO-3 | no number in the title of "DON!! Card" -> PRB01||foil|English|trafalgarlaw | 25.6
DON!! Card (Sabo) [Premium Booster -The Best-] | NM Saint John | PRB-01-SABO-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|sabo | 4.8
DON!! Card (Reiju) [Premium Booster -The Best-] | NM Saint John | PRB-01-REIJU-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|reiju | 2
DON!! Card (Magellan) [Premium Booster -The Best-] | NM Saint John Foil | PRB-01-MAGELLAN-EN-FO-3 | no number in the title of "DON!! Card" -> PRB01||foil|English|magellan | 5.2
DON!! Card (Gecko Moria) [Premium Booster -The Best-] | NM Saint John | PRB-01-MORIA-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|geckomoria | 2.2
DON!! Card (Donquixote Doflamingo) [Premium Booster -The Best-] | NM Saint John | PRB-01-DOFLAMINGO-EN-NF- | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|donquixotedoflamingo | 2.3
DON!! Card (Ace) [Premium Booster -The Best-] | NM Saint John | PRB-01-ACE-EN-NF-3 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|ace | 6.6
DON!! Card (Alternate Art) [Two Legends] | NM Saint John Foil | OP08-NULL-AA-EN-FO-3 | no number in the title of "DON!! Card" -> OP08||foil|English|alternateart | 0.8
DON!! Card (Silhouette) (Double Pack Set Vol. 5) [Two Legends] | NM Saint John Foil | OP08-DON-SILHOUETTE-EN-F | no number in the title of "DON!! Card" -> OP08||foil|English|silhouette+doublepackset+vol5 | 5.9
DON!! Card (Alternate Art) [Wings of the Captain] | NM Saint John Foil | OP06-NULL-AA-EN-FO-3 | no number in the title of "DON!! Card" -> OP06||foil|English|alternateart | 1.1
DON!! Card (Special DON!! Card Pack) (Black & White) [Kingdoms of Intrigue] | NM Saint John Foil | OP04-NULL-BLACKWHITE-EN- | no number in the title of "DON!! Card" -> OP04||foil|English|blackwhite+specialdoncardpack | 11.8
DON!! Card (Alternate Art) [The Time of Battle] | NM Saint John | OP16-NULL-AA-EN-NF-3 | no number in the title of "DON!! Card" -> OP16||foil|English|alternateart | 0.5
DON!! Card (Alternate Art) (Gold) [The Time of Battle] | NM Saint John Foil | OP16-NULL-AA-GOLD-EN-FO- | no number in the title of "DON!! Card" -> OP16||foil|English|alternateart+gold | 5.9
DON!! Card (Double Pack Set Vol. 11) (Impel Down) [The Time of Battle] | NM Saint John Foil | OP16-IMPEL-EN-FO-3 | no number in the title of "DON!! Card" -> OP16||foil|English|doublepackset+impeldownvol11 | 1.3
DON!! Card (Alternate Art) (Luffy and Loki) [The World's Strongest Warriors] | NM Saint John | OP17-LOKIANDLUFFY-AA-EN- | no number in the title of "DON!! Card" -> OP17||nonfoil|English|alternateart+luffyandloki | 1.5
```

hairyt

```
Monkey.D.Luffy (Sealed Battle 2024 Vol. 2) [One Piece Promotion Cards] | Near Mint Foil | OP-PR-LUFFY-SEALED-BATTL | no number in the title of "Monkey.D.Luffy" -> OP-PR||foil|English|sealedbattle+vol2+2024 | 4.8
DON!! Card (Dragon) [Premium Booster -The Best- Vol. 2] | Near Mint Foil | PRB-02-DRAGON-EN-FO-1 | no number in the title of "DON!! Card" -> PRB02||foil|English|dragon | 2.1
```

smokeandmirrors

```
Monkey.D.Luffy (Sealed Battle 2024 Vol. 2) (OP-PR) | Near Mint - Foil | 7923273 | no number in the title of "Monkey.D.Luffy" -> OP-PR||foil|English|sealedbattle+vol2+2024 | 3.5
DON!! Card (Gol.D.Roger) (Gold) (OP13) | Near Mint - Foil | 8981532 | no number in the title of "DON!! Card" -> OP13||foil|English|gold+goldroger | 5.3
DON!! Card (Alternate Art) (OP12) | Near Mint - Foil | 8867127 | no number in the title of "DON!! Card" -> OP12||foil|English|alternateart | 0.5
DON!! Card (Nami) (EB-03) | Near Mint | 9135094 | no number in the title of "DON!! Card" -> EB03||nonfoil|English|nami | 2
DON!! Card (Luffy) (Gold) (OP15-EB04) | Near Mint - Foil | 9209362 | no number in the title of "DON!! Card" -> OP15-EB04||foil|English|gold+luffy | 3.4
DON!! Card (Whitebeard) (PRB-01) | Near Mint | 8357916 | no number in the title of "DON!! Card" -> PRB01||nonfoil|English|whitebeard | 1.2
DON!! Card (Alternate Art) (OP08) | Near Mint - Foil | 8189634 | no number in the title of "DON!! Card" -> OP08||foil|English|alternateart | 0.5
Monkey.D.Luffy (4th Anniversary Leader Card) (OP-PR) | Near Mint | 9467753 | no number in the title of "Monkey.D.Luffy" -> OP-PR||nonfoil|English|anniversaryleadercard+4th | 0.5
DON!! Card (Alternate Art) (OP17) | Near Mint | 9464469 | no number in the title of "DON!! Card" -> OP17||nonfoil|English|alternateart | 0.5
DON!! Card (Alternate Art) (Gold) (OP18) | Near Mint - Foil | 9679221 | no number in the title of "DON!! Card" -> OP18||foil|English|alternateart+gold | 3.9
DON!! Card (Double Pack Set Vol. 13) (Saint Gunko) (OP18) | Near Mint - Foil | 9679211 | no number in the title of "DON!! Card" -> OP18||foil|English|doublepackset+saintgunkovol13 | 4.6
```

## Riftbound

### Refused to landed (26)

spankys

```
Calm Rune (042b/298) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-042b/298-F-RGB | landed on another printing: "Riftbound Organized Play Promotional Card -> OGN|42b|foil|English|b | 3.7
Body Rune (126b/298) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-126b/298-F-EJB | landed on another printing: "Riftbound Organized Play Promotional Card -> OGN|126b|foil|English| | 2.62
Mind Rune (089b/298) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-089b/298-F-C0Y | landed on another printing: "Riftbound Organized Play Promotional Card -> OGN|89b|foil|English|b | 3.56
Chaos Rune (166b/298) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-166b/298-F-WSX | landed on another printing: "Riftbound Organized Play Promotional Card -> OGN|166b|foil|English|b | 4.91
Teemo - Swift Scout (Alternate Art) (263a/298) [Riftbound Promotional Cards] Foil | Near Mint | RIF-RPC-263a/298-F-MFHQ0 | aliasing detected ~ Teemo|OGN|197a|foil|English|alternateart|showcase| -> RWB|263a|foil|English| | 617.34
Fury Rune (R01b) (Spiritforged) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R01b-F-CET6WPS | landed on another printing: "Riftbound Organized Play Promotional Card -> SFD|R1b|foil|English| | 9.64
Calm Rune (R02b) (Spiritforged) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R02b-F-7XAXFY6 | landed on another printing: "Riftbound Organized Play Promotional Card -> SFD|R2b|foil|English| | 12.42
Order Rune (R06b) (Spiritforged) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R06b-F-54MIUIX | landed on another printing: "Riftbound Organized Play Promotional Card -> SFD|R6b|foil|English| | 6.04
Body Rune (R04b) (Spiritforged) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R04b-F-UX71PLX | landed on another printing: "Riftbound Organized Play Promotional Card -> SFD|R4b|foil|English| | 5.03
Mind Rune (R03b) (Spiritforged) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R03b-F-AMRNLEP | landed on another printing: "Riftbound Organized Play Promotional Card -> SFD|R3b|foil|English| | 10.99
Body Rune (R04c) (R04c) [Riftbound Organized Play Promotional Cards] | Near Mint | RIF-ROPPC-R04c-N-DR8PSFH | landed on another printing: "Riftbound Organized Play Promotional Card -> UNL|R4c|nonfoil|English| | 7.22
Chaos Rune (R05c) (R05c) [Riftbound Organized Play Promotional Cards] | Near Mint | RIF-ROPPC-R05c-N-B4SNOPN | landed on another printing: "Riftbound Organized Play Promotional Card -> UNL|R5c|nonfoil|English| | 3.91
Calm Rune (R02c) (R02c) [Riftbound Organized Play Promotional Cards] | Near Mint | RIF-ROPPC-R02c-N-VJFHUNS | landed on another printing: "Riftbound Organized Play Promotional Card -> UNL|R2c|nonfoil|English| | 5.92
Fury Rune (R01c) (R01c) [Riftbound Organized Play Promotional Cards] | Near Mint | RIF-ROPPC-R01c-N-5GBBDL6 | landed on another printing: "Riftbound Organized Play Promotional Card -> UNL|R1c|nonfoil|English| | 4.13
Order Rune (Vendetta) (R06b) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R06b-F-HOR63GZ | landed on another printing: "Riftbound Organized Play Promotional Card -> VEN|R6b|foil|English| | 4.49
Calm Rune (Vendetta) (R02b) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R02b-F-VUHTXB8 | landed on another printing: "Riftbound Organized Play Promotional Card -> VEN|R2b|foil|English| | 6.84
Mind Rune (Vendetta) (R03b) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R03b-F-PUBMD8B | landed on another printing: "Riftbound Organized Play Promotional Card -> VEN|R3b|foil|English| | 8.45
Fury Rune (Vendetta) (R01b) [Riftbound Organized Play Promotional Cards] Foil | Near Mint | RIF-ROPPC-R01b-F-4DIQPYB | landed on another printing: "Riftbound Organized Play Promotional Card -> VEN|R1b|foil|English| | 6.64
Xin Zhao, Vigilant (T1 Worlds Champion Signature Edition Bundle) (T1S 002/005) [Riftbound Promotional Cards] F | Near Mint | RIF-RPC-T1S 002/005-F-NL | no number in the title of "Xin Zhao, Vigilant" -> T12025|T1S002|foil|English|t1worldschampion+signatureeditionbundle | 422.66
Ambessa, The Wolf (T1 Worlds Champion Signature Edition Bundle) (T1S 001/005) [Riftbound Promotional Cards] Fo | Near Mint | RIF-RPC-T1S 001/005-F-1N | no number in the title of "Ambessa, The Wolf" -> T12025|T1S001|foil|English|t1worldschampion+signatureeditionbundle | 362
Miss Fortune, Buccaneer (T1 Worlds Champion Signature Edition Bundle) (T1S 004/005) [Riftbound Promotional Car | Near Mint | RIF-RPC-T1S 004/005-F-FI | no number in the title of "Miss Fortune, Buccaneer" -> T12025|T1S004|foil|English|t1worldschampion+signatureeditionbundle | 1201.66
Seraphine, Not Alone (T1 Worlds Champion Signature Edition Bundle) (T1S 005/005) [Riftbound Promotional Cards] | Near Mint | RIF-RPC-T1S 005/005-F-AY | no number in the title of "Seraphine, Not Alone" -> T12025|T1S005|foil|English|t1worldschampion+signatureeditionbundle | 897.36
Galio, Indefatigable (T1 Worlds Champion Signature Edition Bundle) (T1S 003/005) [Riftbound Promotional Cards] | Near Mint | RIF-RPC-T1S 003/005-F-3K | no number in the title of "Galio, Indefatigable" -> T12025|T1S003|foil|English|t1worldschampion+signatureeditionbundle | 1498
Akali, Rogue Assassin (004*/005) [Riftbound x KDA Couture Collection] Foil | Near Mint | RIF-RXKCC-004*/005-F-X5I | unknown variant -> RXK-DA|DA-4*|foil|English|signature | 39.02
Kai'Sa, Daughter of the Void (003*/005) [Riftbound x KDA Couture Collection] Foil | Near Mint | RIF-RXKCC-003*/005-F-EOU | unknown variant -> RXK-DA|DA-3*|foil|English|signature | 57.11
Ahri, Nine-Tailed Fox (001*/005) [Riftbound x KDA Couture Collection] Foil | Near Mint | RIF-RXKCC-001*/005-F-G06 | unknown variant -> RXK-DA|DA-1*|foil|English|signature | 53.86
```

## Lorcana

### Refused to landed (2)

hairyt

```
Minnie Mouse - Wide-Eyed Diver Puzzle Insert (Bottom Left) [Rise of the Floodborn] | Near Mint | ROTF-DIVER-BL-EN-N-1 | no number in the title of "Minnie Mouse - Wide-Eyed Diver Puzzle Inser -> 2||nonfoil|English| | 0.25
Minnie Mouse - Wide-Eyed Diver Puzzle Insert (Top Left) [Rise of the Floodborn] | Near Mint | ROTF-DIVER-TL-EN-N-1 | no number in the title of "Minnie Mouse - Wide-Eyed Diver Puzzle Inser -> 2||nonfoil|English| | 0.25
```

### Skipped to landed (1)

gamezilla

```
Winterspell Lore Card (7 of 9) [Winterspell] | NM Saint John | WINT-LC-7-EN-N-3 | unsupported -> 11||nonfoil|English| | 0.4
```
