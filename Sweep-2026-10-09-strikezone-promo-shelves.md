# Strike Zone promo shelf fixes, per-listing diff

_Evidence for [mtgban/go-mtgban#1190](https://github.com/mtgban/go-mtgban/pull/1190), measured in the 2026-10-09 sweep._


Production-path replay of strikezone, origin/master 33bf5f0f9 against the branch. Each row is `kind side shelf|name|finish language | before => after`.

## Magic

```
GAINED buylist Mystery Booster|Aura Shards (Commander Art)|Normal English | match-quiet: aliasing detected PLST#CMD-182#nonfoil,PLST#INV-233#nonfoil => Aura Shards|PLST|CMD-182|nonfoil||99da3311-d83f-5a59-a824-c9d4de8502dc
GAINED buylist Mystery Booster|Demonic Tutor (Duel Deck Art)|Normal English | match-quiet: aliasing detected PLST#DDC-49#nonfoil,PLST#UMA-93#nonfoil => Demonic Tutor|PLST|DDC-49|nonfoil||8cec7c13-5117-56a4-b604-eac3f596ca46
GAINED buylist Phyrexia: All Will Be One|Elesh Norn, Mother of Machines (Borderless) (Step-and-Compleat Foil)|Foil English | aliasing detected ONE#419#foil,ONE#420#foil => Elesh Norn, Mother of Machines|ONE|419|foil|boosterfun+stepandcompleat+borderless+showcase|e71df342-78a6-5a1c-b430-48738185a820
GAINED buylist Phyrexia: All Will Be One|Elesh Norn, Mother of Machines (Showcase) (Step-and-Compleat Foil)|Foil English | aliasing detected ONE#419#foil,ONE#420#foil => Elesh Norn, Mother of Machines|ONE|420|foil|boosterfun+stepandcompleat+borderless+showcase|99925849-2d19-5c18-9a87-00f56b3bdf1b
GAINED buylist Promo Pack: Innistrad: Midnight Hunt|Rockfall Vale|Foil English | aliasing detected PFRA#186p#foil,PMID#266p#foil => Rockfall Vale|PMID|266p|foil|planeswalkerstamped+promopack+stamped|56235f45-8a1f-5020-9205-29e7fbe330ca_f
GAINED buylist Promo Pack: Innistrad: Midnight Hunt|Rockfall Vale|Normal English | aliasing detected PFRA#186p#nonfoil,PMID#266p#nonfoil => Rockfall Vale|PMID|266p|nonfoil|planeswalkerstamped+promopack+stamped|56235f45-8a1f-5020-9205-29e7fbe330ca
GAINED buylist Promo Pack: Innistrad: Midnight Hunt|Shipwreck Marsh|Foil English | aliasing detected PFRA#189p#foil,PMID#267p#foil => Shipwreck Marsh|PMID|267p|foil|planeswalkerstamped+promopack+stamped|88347176-05ff-5dd8-a5a8-72fa2262d990_f
GAINED buylist Promo Pack: Innistrad: Midnight Hunt|Shipwreck Marsh|Normal English | aliasing detected PFRA#189p#nonfoil,PMID#267p#nonfoil => Shipwreck Marsh|PMID|267p|nonfoil|planeswalkerstamped+promopack+stamped|88347176-05ff-5dd8-a5a8-72fa2262d990
GAINED buylist Promos: Judge|Vampiric Tutor|Foil English | aliasing detected G00#2#foil,J18#2#foil => Vampiric Tutor|G00|2|foil|judgegift|8efe97e2-ba14-5af4-aab4-24b8e9bfc056
GAINED buylist Promos: Magicfest|Counterspell (Retro Frame) (2)|Foil English | unknown variant => Counterspell|PF26|5|foil|retroframe|59aa0dc0-a1eb-5d8e-ae15-5d1f6d0a844b
GAINED buylist Promos: Media|Knight Exemplar|Foil English | aliasing detected DDG#14#nonfoil,M11#20#foil,MOC#192#nonfoil,PM11#A7#foil => Knight Exemplar|PM11|A7|foil|resale+setpromo|e25087ab-d17e-505a-a8b2-07e245b413b5
GAINED buylist Promos: Media|Lathliss, Dragon Queen|Foil English | aliasing detected FDN#627#nonfoil,GN2#41#nonfoil,J22#566#nonfoil,J25#74#nonfoil,JMP#340#nonfoil,M19#149#foil,PM19#149★#foil,TDC#219#nonfoil => Lathliss, Dragon Queen|PM19|149★|foil|resale+setpromo|d81d92c2-6954-5f8c-8ebb-8e4201a80593
MOVED buylist Promos: Media|Nyx Lotus|Foil English | Nyx Lotus|THB|235|foil||ad501554-c342-5e97-b139-790c879110a5_f => Nyx Lotus|PTHB|235★|foil|resale|a3a185f3-1cc9-5778-840b-86585d7f4eaf
GAINED buylist Promos: Media|Vito, Thorn of the Dusk Rose|Foil English | aliasing detected J22#487#nonfoil,J25#71#nonfoil,M21#127#foil,P30A#28#foil,SLZ#173#nonfoil,SLZ#294#nonfoil,SLZ#52#nonfoil => Vito, Thorn of the Dusk Rose|PM21|127★|foil|resale|f69513fc-79f7-50dc-9dc9-7e5dad6ea3fd
MOVED buylist Promos: Play|Gandalf, Friend of the Shire|Foil English | Gandalf, Friend of the Shire|PLTR|401s|foil|datestamped+prerelease+universesbeyond+borderless|7c59d0c7-b7e9-5a73-b7b9-39b177430a31 => Gandalf, Friend of the Shire|PF23|1|foil|playpromo+universesbeyond|a64de1f0-4dce-57c5-a095-ce8cef4e921f_f
GAINED buylist Promos: Play|Gandalf, Friend of the Shire|Normal English | guard: finishPrinted @Gandalf, Friend of the Shire|PLTR|401s|foil|datestamped+prerelease+universesbeyond+borderless|7c59d0c7-b7e9-5a73-b7b9-39b177430a => Gandalf, Friend of the Shire|PF23|1|nonfoil|playpromo+universesbeyond|a64de1f0-4dce-57c5-a095-ce8cef4e921f
GAINED buylist Promos: Pro Tour|Sauron, the Dark Lord|Foil English | aliasing detected LTR#224#foil,LTR#301#foil => Sauron, the Dark Lord|LTR|301|foil|tourney+universesbeyond|c7db2548-e49e-5cbb-b888-5b035f44402d
GAINED buylist Promos: Standard Showdown|Go for the Throat|Foil English | aliasing detected 2X2#76#foil,ACR#91#foil,BRO#102#foil,C17#114#nonfoil,F11#11#foil,FDC#100#nonfoil,J25#447#nonfoil,LTC#201#nonfoil,MBS#43#foil,MIC#119 => Go for the Throat|PCBB|3|foil|standardshowdown+borderless|ee47a756-5758-562e-a769-125bfb2813c4
MOVED buylist Promos: Standard Showdown|Ultima|Foil English | Ultima|FIN|38|foil|ffxiv+universesbeyond|959a2d46-35bf-5951-9252-dc2716968c0f_f => Ultima|PSS5|1|foil|ffxvi+instore+standardshowdown+universesbeyond+borderless|dd5045d5-b26a-5f30-adbe-d7003e468ea7
LOST buylist Promos: Standard Showdown|Ultima|Normal English | Ultima|FIN|38|nonfoil|ffxiv+universesbeyond|959a2d46-35bf-5951-9252-dc2716968c0f => guard: finishPrinted @Ultima|PSS5|1|foil|ffxvi+instore+standardshowdown+universesbeyond+borderless|dd5045d5-b26a-5f30-adbe-d7003e468ea7
GAINED buylist Secret Lair Commander: From Cute to Brute|Pongify|Normal English | aliasing detected PLST#OTC-106#nonfoil,PLST#PLC-44#nonfoil => Pongify|PLST|PLC-44|nonfoil||bdcd5477-ad62-503d-a0d0-0abde135b532
GAINED buylist Secret Lair Commander: From Cute to Brute|Rhys the Redeemed|Normal English | aliasing detected PLST#2XM-213#nonfoil,PLST#SHM-237#nonfoil => Rhys the Redeemed|PLST|SHM-237|nonfoil||6950dfc7-72f7-5053-ac25-6be8f634a83a
GAINED buylist Secret Lair Commander: Heads I Win|Arcane Signet|Normal English | aliasing detected PLST#C21-234#nonfoil,PLST#ELD-331#nonfoil,PLST#MIC-157#nonfoil,PLST#MKC-223#nonfoil,PLST#OTC-252#nonfoil => Arcane Signet|PLST|C21-234|nonfoil||96ba10a7-9856-5605-adf2-f6e0c22f666a
GAINED buylist Secret Lair Commander: Heads I Win|Reshape|Normal English | aliasing detected PLST#2XM-64#nonfoil,PLST#DST-31#nonfoil => Reshape|PLST|2XM-64|nonfoil||6e80d42b-64d2-5867-aaa9-9e25f897eded
GAINED buylist Secret Lair|Archangel of Tunes - Archangel of Thune (234)|Foil English | match-quiet: unknown variant => Archangel of Thune|SLD|2430|foil|universesbeyond+borderless|cffe879b-8ded-52c9-bb86-aa57a90e7773
MOVED buylist Secret Lair|Chaos Warp (Rainbow Foil)|Foil English | Chaos Warp|SLD|741★|foil|rainbowfoil+sldbonus+universesbeyond+borderless|06239993-414b-5bad-9217-85933e4c75a2 => Chaos Warp|SLD|823|foil|sldbonus|563203b8-dcfc-58dd-8124-acc69335f589
GAINED buylist Secret Lair|Lightning Bolt (042) (Pool Party Foil)|Foil English | match-quiet: unknown variant => Lightning Bolt|SLD|IFIYW-7|foil|dazzlefoil+universesbeyond|d0d3db4c-6c60-5625-b2ab-bfe8f4185f88
GAINED buylist Secret Lair|Lightning Bolt (042)|Foil English | match-quiet: unknown variant => Lightning Bolt|SLD|IFIYW-2|foil|universesbeyond|e5abdbe7-26fb-59dd-8260-9e45ecf3080a_f
GAINED buylist Secret Lair|Lightning Bolt (042)|Normal English | match-quiet: unknown variant => Lightning Bolt|SLD|IFIYW-2|nonfoil|universesbeyond|e5abdbe7-26fb-59dd-8260-9e45ecf3080a
GAINED buylist Secret Lair|Lightning Greaves (382)|Foil English | match-quiet: unknown variant => Lightning Greaves|SLD|IFIYW-4|foil|universesbeyond|12f284b3-e9d0-54c3-8d21-3abba9821803_f
GAINED buylist Secret Lair|Lightning Greaves (382)|Normal English | match-quiet: unknown variant => Lightning Greaves|SLD|IFIYW-4|nonfoil|universesbeyond|12f284b3-e9d0-54c3-8d21-3abba9821803
GAINED buylist Secret Lair|Nissa, Who Shakes the World (Retro Frame)|Foil English | guard: namesAbsentTreatment @Nissa, Who Shakes the World|SLD|518|foil|sldbonus|ff52648a-1ed8-59ed-a803-5af75f4fa303 => Nissa, Who Shakes the World|SLD|1042|foil|retroframe|b4f4e3c5-6df5-5387-95e7-91fa005696e0_f
GAINED buylist Secret Lair|Ponder (Future Sight) (002)|Foil English | match-quiet: unknown variant => Ponder|PF25|2|foil||0d239a5a-c6ad-54b5-b899-50ca15fdc6c9
GAINED buylist Secret Lair|Sliver Hive (Retro Frame)|Foil English | guard: namesAbsentTreatment @Sliver Hive|SLD|668|foil|sldbonus+extendedart|61f37adc-e59e-5100-914f-eb1f4352205e => Sliver Hive|PF25|7|foil|retroframe|52ac7e65-312b-5961-a2f4-5194f9e69fdc
GAINED buylist Secret Lair|Sol Ring (288) (Pool Party Foil)|Foil English | match-quiet: unknown variant => Sol Ring|SLD|IFIYW-10|foil|dazzlefoil+universesbeyond|fa94ce2b-024f-5706-bec7-bebecbe41afe
GAINED buylist Secret Lair|Sol Ring (288)|Foil English | match-quiet: unknown variant => Sol Ring|SLD|IFIYW-5|foil|universesbeyond|91ecc644-483d-5f30-95c1-67b0e564c539_f
GAINED buylist Secret Lair|Sol Ring (288)|Normal English | match-quiet: unknown variant => Sol Ring|SLD|IFIYW-5|nonfoil|universesbeyond|91ecc644-483d-5f30-95c1-67b0e564c539
GAINED buylist Secret Lair|Spell Pierce (61)|Normal English | match-quiet: unknown variant => Spell Pierce|SLD|41|nonfoil||2dfdcffa-746b-5273-8991-017bf506c418
GAINED buylist Secret Lair|Spira's Punishment - Day of Judgement (Rainbow Foil)|Foil English | match-quiet: unknown edition => Day of Judgment|SLD|1858★|foil|ffx+universesbeyond+borderless|f370256a-2f0b-5cc7-bacd-65f3934e887c_f
GAINED buylist Secret Lair|Spira's Punishment - Day of Judgement|Normal English | match-quiet: unknown edition => Day of Judgment|SLD|1858|nonfoil|ffx+universesbeyond+borderless|f370256a-2f0b-5cc7-bacd-65f3934e887c
GAINED buylist The List|Lightning Bolt (Magicfest Art)|Normal English | match-quiet: aliasing detected PLST#A25-141#nonfoil,PLST#CLB-187#nonfoil,PLST#E01-54#nonfoil,PLST#PF19-1#nonfoil => Lightning Bolt|PLST|PF19-1|nonfoil||1b602847-c240-594e-9c48-b939f5ebdadb
GAINED buylist Universes Beyond: The Lord of the Rings: Tales of Middle-earth|Sauron, the Dark Lord|Foil English | aliasing detected LTR#224#foil,LTR#301#foil => Sauron, the Dark Lord|LTR|224|foil|universesbeyond|090129f4-bf9c-5fb9-a592-288f1ed0c486_f
GAINED retail Promo Pack: Dominaria United|Shattered Sanctum|Normal| | aliasing detected PSOS#260p#nonfoil,PVOW#264p#nonfoil => Shattered Sanctum|PVOW|264p|nonfoil|planeswalkerstamped+promopack+stamped|1029c09a-4a83-5054-a6cb-e340b95c8fd2
GAINED retail Promo Pack: Innistrad: Midnight Hunt|Deserted Beach|Normal| | aliasing detected PFRA#176p#nonfoil,PMID#260p#nonfoil => Deserted Beach|PMID|260p|nonfoil|planeswalkerstamped+promopack+stamped|1e54b111-419e-53b3-b12b-9a14a46bfb93
GAINED retail Promo Pack: Innistrad: Midnight Hunt|Overgrown Farmland|Normal| | aliasing detected PFRA#185p#nonfoil,PMID#265p#nonfoil => Overgrown Farmland|PMID|265p|nonfoil|planeswalkerstamped+promopack+stamped|8c8bef69-9649-56be-9aba-a45ec866c29a
GAINED retail Promo Pack: Throne of Eldraine|Blood Crypt|Foil| | aliasing detected PECL#262p#foil,PRNA#245p#foil => Blood Crypt|PRNA|245p|foil|planeswalkerstamped+promopack+setpromo+stamped|6923d74a-40cb-55b2-800d-d77b0b733f2c_f
GAINED retail Promo Pack: Throne of Eldraine|Blood Crypt|Normal| | aliasing detected PECL#262p#nonfoil,PRNA#245p#nonfoil => Blood Crypt|PRNA|245p|nonfoil|planeswalkerstamped+promopack+setpromo+stamped|6923d74a-40cb-55b2-800d-d77b0b733f2c
GAINED retail Promo Pack: Throne of Eldraine|Hallowed Fountain|Foil| | aliasing detected PECL#265p#foil,PRNA#251p#foil => Hallowed Fountain|PRNA|251p|foil|planeswalkerstamped+promopack+setpromo+stamped|812b066e-1b0f-5f4a-bf2e-1f669d421cf0_f
GAINED retail Promo Pack: Throne of Eldraine|Hallowed Fountain|Normal| | aliasing detected PECL#265p#nonfoil,PRNA#251p#nonfoil => Hallowed Fountain|PRNA|251p|nonfoil|planeswalkerstamped+promopack+setpromo+stamped|812b066e-1b0f-5f4a-bf2e-1f669d421cf0
GAINED retail Promo Pack: Throne of Eldraine|Overgrown Tomb|Normal| | aliasing detected PECL#266p#nonfoil,PGRN#253p#nonfoil => Overgrown Tomb|PGRN|253p|nonfoil|planeswalkerstamped+promopack+setpromo+stamped|3ac36bf6-23f3-54bf-82e8-81a0288c2d47
GAINED retail Promo Pack: Throne of Eldraine|Steam Vents|Normal| | aliasing detected PECL#267p#nonfoil,PGRN#257p#nonfoil => Steam Vents|PGRN|257p|nonfoil|planeswalkerstamped+promopack+setpromo+stamped|3970c238-2733-534e-b0fc-ea4dedcae9b8
GAINED retail Promo Pack: Throne of Eldraine|Temple Garden|Normal| | aliasing detected PECL#268p#nonfoil,PGRN#258p#nonfoil => Temple Garden|PGRN|258p|nonfoil|planeswalkerstamped+promopack+setpromo+stamped|722eed39-e641-5726-ba6b-d22386596085
GAINED retail Promos: Judge|Vampiric Tutor|Foil| | aliasing detected G00#2#foil,J18#2#foil => Vampiric Tutor|G00|2|foil|judgegift|8efe97e2-ba14-5af4-aab4-24b8e9bfc056
GAINED retail Promos: Magicfest|Counterspell (Retro Frame) (2)|Foil| | unknown variant => Counterspell|PF26|5|foil|retroframe|59aa0dc0-a1eb-5d8e-ae15-5d1f6d0a844b
GAINED retail Promos: Media|Sokka, Bold Boomeranger (Extended Art)|Foil| | aliasing detected PF25#18#foil,TLA#383#foil => Sokka, Bold Boomeranger|PF25|18|foil|universesbeyond+extendedart|69a0e5b8-cf35-5449-81f2-eeea1bb91826
GAINED retail Promos: Standard Showdown|Go for the Throat|Foil| | aliasing detected 2X2#76#foil,ACR#91#foil,BRO#102#foil,C17#114#nonfoil,F11#11#foil,FDC#100#nonfoil,J25#447#nonfoil,LTC#201#nonfoil,MBS#43#foil,MIC#119 => Go for the Throat|PCBB|3|foil|standardshowdown+borderless|ee47a756-5758-562e-a769-125bfb2813c4
MOVED retail Promos: Standard Showdown|Squall, SeeD Mercenary|Foil| | Squall, SeeD Mercenary|FIN|243|foil|ffviii+universesbeyond|fb81101f-54ef-5f31-b5e5-3b949ebdd774_f => Squall, SeeD Mercenary|PSS5|2|foil|boosterfun+ffviii+instore+standardshowdown+universesbeyond+borderless|da23c714-06ea-58b3-9099-551a123a3788
MOVED retail Promos: Standard Showdown|Ultima|Foil| | Ultima|FIN|38|foil|ffxiv+universesbeyond|959a2d46-35bf-5951-9252-dc2716968c0f_f => Ultima|PSS5|1|foil|ffxvi+instore+standardshowdown+universesbeyond+borderless|dd5045d5-b26a-5f30-adbe-d7003e468ea7
GAINED retail Promos: Unique and Miscellaneous|J. Jonah Jameson (Extended Art)|Foil| | aliasing detected PF25#17#foil,SPM#261#foil => J. Jonah Jameson|PF25|17|foil|universesbeyond+extendedart|07604a4b-adfb-506b-ab4b-5856ff83f130_f
GAINED retail Secret Lair|Lightning Bolt (042) (Pool Party Foil)|Foil| | match-quiet: unknown variant => Lightning Bolt|SLD|IFIYW-7|foil|dazzlefoil+universesbeyond|d0d3db4c-6c60-5625-b2ab-bfe8f4185f88
GAINED retail Secret Lair|Lightning Greaves (382) (Pool Party Foil)|Foil| | match-quiet: unknown variant => Lightning Greaves|SLD|IFIYW-9|foil|dazzlefoil+universesbeyond|e756115f-b5e2-5ffb-939c-038445de41c1
GAINED retail Secret Lair|Ponder (Future Sight) (002)|Foil| | match-quiet: unknown variant => Ponder|PF25|2|foil||0d239a5a-c6ad-54b5-b899-50ca15fdc6c9
GAINED retail Secret Lair|Sliver Hive (Retro Frame)|Foil| | guard: namesAbsentTreatment @Sliver Hive|SLD|668|foil|sldbonus+extendedart|61f37adc-e59e-5100-914f-eb1f4352205e => Sliver Hive|PF25|7|foil|retroframe|52ac7e65-312b-5961-a2f4-5194f9e69fdc
GAINED retail Secret Lair|Sol Ring (288)|Foil| | match-quiet: unknown variant => Sol Ring|SLD|IFIYW-5|foil|universesbeyond|91ecc644-483d-5f30-95c1-67b0e564c539_f
GAINED retail Secret Lair|Spell Pierce (61)|Normal| | match-quiet: unknown variant => Spell Pierce|SLD|41|nonfoil||2dfdcffa-746b-5273-8991-017bf506c418
GAINED retail Secret Lair|Ugin, the Spirit Dragon (Retro Frame)|Foil| | match-quiet: unknown edition => Ugin, the Spirit Dragon|PF25|6|foil|retroframe|47e67179-b6f4-5928-911c-90e5672b2f9c
GAINED retail Universes Beyond: The Lord of the Rings: Tales of Middle-earth|Sauron, the Dark Lord|Foil| | aliasing detected LTR#224#foil,LTR#301#foil => Sauron, the Dark Lord|LTR|224|foil|universesbeyond|090129f4-bf9c-5fb9-a592-288f1ed0c486_f
gained 60 lost 1 moved/other 6
```

## Pokemon

```
MOVED buylist Gym Challenge|______'s Chansey|113A|Normal Unlimited English | unknown card name => preprocess: unsupported
gained 0 lost 0 moved/other 1
```
