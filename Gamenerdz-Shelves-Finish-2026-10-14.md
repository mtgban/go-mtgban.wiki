# Game Nerdz shelf, finish and wording fixes (2026-10-14)

_Evidence for [mtgban/go-mtgban#1255](https://github.com/mtgban/go-mtgban/pull/1255), measured in the 2026-10-14 sweep._


Branch sweep1014-I21, nine gamenerdz commits on origin/master 8a2069de1.
Replayed through the production path on today's datastores (Magic MTGJSON
5.3.0+20261013): Sept 6 Magic catalog (140,563 products), the Oct captures
(Magic, Pokemon, One Piece) and the 35,199-listing Pokemon corpus.

## Totals

- Sept Magic catalog: 56 refused -> 34. 20 gained, 8 moved, 25 lost, 2 silenced.
- Pokemon capture and corpus: 4 refused -> landed, 3 moved. One Piece: 1 refused -> landed.
- 0 unnamed moves. Magic golden testdata untouched (no mtgmatcher change).

## Known limitations

- magicPromoShelves names "MagicFest 2025"; next year's shelf needs a row.
- Great Furnace PHED-066 and Rhys the Redeemed PCTB-045 still alias between two List printings.
- foreignBody covers 90 of 140,563 products (a body that is a real set, named by neither the code, a leading body tag nor a List origin); storefront shelves never qualify.

## Per-listing diff
# base (origin/master 8a2069de1) -> tip, cap-magic
## landed->skipped 10
   (('buylist_products', '2OEBjM8HJy'), 'Skullwinder (M3C-247) - Modern Horizons 3 Commander Foil', 'Skullwinder|M3C|247★|foil|ripplefoil|02637df0-100e-509c-9100-84c94b8f59d1_f', '')
   (('buylist_products', '7xefMfVvkA'), 'Anger (M3C-208) - Modern Horizons 3 Commander Foil', 'Anger|M3C|208★|foil|ripplefoil|1afe5ed1-a7aa-54ee-abb7-d29ccd37ff67_f', '')
   (('buylist_products', 'OwTIeQkk5T'), 'Talon Gates of Madara (M3C-082) - Modern Horizons 3 Commander: (Extended Art) Foil', 'Talon Gates of Madara|M3C|82★|foil|boosterfun+ripplefoil+extendedart|9d648f31-1b88-5276-a9', '')
   (('buylist_products', 'bauuDQBeqd'), 'Spawning Bed (M3C-380) - Modern Horizons 3 Commander Foil', 'Spawning Bed|M3C|380★|foil|ripplefoil|835c0169-858b-5493-96b1-570a61432d9e_f', '')
   (('buylist_products', 'c3j9SzkaCW'), 'Sylvan Scrying (M3C-248) - Modern Horizons 3 Commander Foil', 'Sylvan Scrying|M3C|248★|foil|ripplefoil|1563d15a-76ea-5eb4-af36-efd319eb1639_f', '')
   (('buylist_products', 'cpRz6mvdBk'), 'Magus of the Candelabra (M3C-236) - Modern Horizons 3 Commander Foil', 'Magus of the Candelabra|M3C|236★|foil|ripplefoil|687581ad-62ca-58c7-937c-638f465dbeca_f', '')
   (('buylist_products', 'dBwtp0osXB'), 'Tendo Ice Bridge (M3C-393) - Modern Horizons 3 Commander Foil', 'Tendo Ice Bridge|M3C|393★|foil|ripplefoil|1bb01810-8927-5a05-bb9c-488616ee0338_f', '')
   (('buylist_products', 'ked72qOIxk'), 'Secluded Courtyard (M3C-372) - Modern Horizons 3 Commander Foil', 'Secluded Courtyard|M3C|372★|foil|ripplefoil|cbe7f515-ae2f-5069-8600-e8ed21f2e99d_f', '')
   (('buylist_products', 'n2p7X9Fst7'), 'Yavimaya Coast (M3C-410) - Modern Horizons 3 Commander Foil', 'Yavimaya Coast|M3C|410★|foil|ripplefoil|e8d6db20-8177-5e2c-b1dd-4c60f1ab0606_f', '')
   (('buylist_products', 'pWCfQ1oQI1'), 'Deathreap Ritual (M3C-259) - Modern Horizons 3 Commander Foil', 'Deathreap Ritual|M3C|259★|foil|ripplefoil|a7ac5c1b-b48a-5758-be51-d71d5c315a96_f', '')
## moved 3
   (('buylist_products', 'SoW2KjYaF2'), "Eddie Brock (0233) (Borderless) (SPM-224) - Marvel's Spider-Man Foil", 'Eddie Brock // Venom, Lethal Protector|SPM|224|foil|boosterfun+poster+universesbeyond+bord', 'Eddie Brock // Venom, Lethal Protector|SPM|233|foil|boosterfun+poster+universesbeyond+bord')
   (('buylist_products', 'kWrzE6rXcd'), 'Cemetery Desecrator (PLAY-100) - Play Promos Foil', 'Cemetery Desecrator|VOW|100|foil||ef1d3238-cdaa-58bb-a0cd-d20280b3a31d_f', 'Cemetery Desecrator|PVOW|100p|foil|planeswalkerstamped+promopack+stamped|77a790dc-2e91-59d')
   (('buylist_products', 'x7DM4eJxNm'), 'Cemetery Desecrator (PLAY-100) - Play Promos', 'Cemetery Desecrator|VOW|100|nonfoil||ef1d3238-cdaa-58bb-a0cd-d20280b3a31d', 'Cemetery Desecrator|PVOW|100p|nonfoil|planeswalkerstamped+promopack+stamped|77a790dc-2e91-')
## refused->landed 18
   (('buylist_products', '1vpuqArboc'), 'Yahenni, Undying Partisan (LIST-074/184) - The List Reprints', '[GN] unknown variant || [GN] 1vpuqArboc: "Yahenni, Undying Partisan (LIST-074/184) - The L', 'Yahenni, Undying Partisan|PLST|AER-74|nonfoil||1fe03b04-670d-5821-81da-d7dc41ee3c63')
   (('buylist_products', '7Kfm5YMYdO'), 'Katara, the Fearless (Extended Art) (MEDIA-003) - Media Promos Foil', '[GN] unknown variant || [GN] 7Kfm5YMYdO: "Katara, the Fearless (Extended Art) (MEDIA-003) ', 'Katara, the Fearless|PURL|2025-3|foil|convention+universesbeyond+extendedart|a5c936dd-badc')
   (('buylist_products', 'BQcx65nawp'), 'Embercleave (PHED-021) - Heads I Win, Tails You Lose', '[GN] unknown variant || [GN] BQcx65nawp: "Embercleave (PHED-021) - Heads I Win, Tails You ', 'Embercleave|PLST|ELD-120|nonfoil||7907d46d-6070-5060-8b5f-19e6b46d350b')
   (('buylist_products', 'G5jHwsWPej'), 'Spectacular Spider-Man (PLAY-001) - Play Promos', '[GN] unknown variant || [GN] G5jHwsWPej: "Spectacular Spider-Man (PLAY-001) - Play Promos"', 'Spectacular Spider-Man|PSPL|6|nonfoil|universesbeyond|3d9d4e71-bb39-5a7c-8e64-2089f8c01a2f')
   (('buylist_products', 'LeWMJCdlp3'), "Torgal, Clive's Companion - Yoshimaru, Ever Faithful (MFP-001) - MagicFest Cards", '[GN] unknown variant || [GN] LeWMJCdlp3: "Torgal, Clive\'s Companion - Yoshimaru, Ever Fait', 'Yoshimaru, Ever Faithful|PF25|5|nonfoil|ffxvi+universesbeyond+borderless|ddff2b7
   (('buylist_products', 'O8hAJ8w1Dd'), 'Spectacular Spider-Man (PLAY-001) - Play Promos Foil', '[GN] unknown variant || [GN] O8hAJ8w1Dd: "Spectacular Spider-Man (PLAY-001) - Play Promos ', 'Spectacular Spider-Man|PSPL|6|foil|universesbeyond|3d9d4e71-bb39-5a7c-8e64-2089f8c01a2f_f')
   (('buylist_products', 'WfaCG3wfS6'), 'Beast Whisperer (PCTB-025) - From Cute to Brute', '[GN] unknown variant || [GN] WfaCG3wfS6: "Beast Whisperer (PCTB-025) - From Cute to Brute"', 'Beast Whisperer|PLST|GRN-123|nonfoil||4cf23946-f0df-561f-a0c5-da6ba0844347')
   (('buylist_products', 'Z7pE95yYw7'), "Torgal, Clive's Companion - Yoshimaru, Ever Faithful (MagicCon: Las Vegas 2025) (UMP-001) - Unique and Miscellaneous Promos Foil", '[GN] unknown variant || [GN] Z7pE95yYw7: "Torgal, Clive\'s Companion - Yoshimaru, Ever Fait', 'Yoshimaru, Ever Faithful|PF25|5|
   (('buylist_products', 'iRanNnoVjd'), 'Vampire Nighthawk (LIST-112) - The List Reprints', '[GN] unknown variant || [GN] iRanNnoVjd: "Vampire Nighthawk (LIST-112) - The List Reprints', 'Vampire Nighthawk|PLST|M13-112|nonfoil||86b8e0e8-2d37-5587-83ce-14db6883e28e')
   (('buylist_products', 'knv0WrMwZx'), 'Mangara, the Diplomat (LIST-027/274) - The List Reprints', '[GN] unknown variant || [GN] knv0WrMwZx: "Mangara, the Diplomat (LIST-027/274) - The List ', 'Mangara, the Diplomat|PLST|M21-27|nonfoil||2d4f66dd-0221-5b75-8dcd-06c124c0a50d')
   (('buylist_products', 'le9szC0FWq'), 'Tifa Lockhart (Borderless) (MFP-002) - MagicFest Cards Foil', '[GN] unknown variant || [GN] le9szC0FWq: "Tifa Lockhart (Borderless) (MFP-002) - MagicFest', 'Tifa Lockhart|PF25|9|foil|ffvii+universesbeyond+borderless|afefdaac-f065-5b6d-9fcd-1bc0ab2')
   (('buylist_products', 'pGHVGxxPI4'), 'Joshua Rosfield - Rograkh, Son of Rohgahh (Borderless) (MFP-002) - MagicFest Cards', '[GN] unknown variant || [GN] pGHVGxxPI4: "Joshua Rosfield - Rograkh, Son of Rohgahh (Borde', 'Rograkh, Son of Rohgahh|PF25|11|nonfoil|ffxvi+universesbeyond+borderless|7618d6
   (('buylist_products', 'sF1OFAMw12'), 'Tifa Lockhart (Borderless) (MFP-002) - MagicFest Cards', '[GN] unknown variant || [GN] sF1OFAMw12: "Tifa Lockhart (Borderless) (MFP-002) - MagicFest', 'Tifa Lockhart|PF25|9|nonfoil|ffvii+universesbeyond+borderless|afefdaac-f065-5b6d-9fcd-1bc0')
   (('buylist_products', 'uhECOcGHpl'), 'Joshua Rosfield - Rograkh, Son of Rohgahh (Borderless) (MFP-002) - MagicFest Cards Foil', '[GN] unknown variant || [GN] uhECOcGHpl: "Joshua Rosfield - Rograkh, Son of Rohgahh (Borde', 'Rograkh, Son of Rohgahh|PF25|11|foil|ffxvi+universesbeyond+borderless|7618
   (('buylist_products', 'wPitB73hzc'), "Erase (Not the Urza's Legacy One) (UNH-010) - Unhinged Foil", '[GN] unknown variant || [GN] wPitB73hzc: "Erase (Not the Urza\'s Legacy One) (UNH-010) - Un', "Erase (Not the Urza's Legacy One)|UNH|10|foil||c98bf90b-e3b8-5a16-a797-73391ca6e4d6_f")
   (('buylist_products', 'xINPvhkRhx'), 'J. Jonah Jameson (Extended Art) (UMP-003) - Unique and Miscellaneous Promos', '[GN] unknown variant || [GN] xINPvhkRhx: "J. Jonah Jameson (Extended Art) (UMP-003) - Uniq', 'J. Jonah Jameson|PF25|17|nonfoil|universesbeyond+extendedart|07604a4b-adfb-506b-ab4b-5
   (('buylist_products', 'yxIcHmqXTQ'), 'Fiery Gambit (PHED-022) - Heads I Win, Tails You Lose Foil', '[GN] unknown variant || [GN] yxIcHmqXTQ: "Fiery Gambit (PHED-022) - Heads I Win, Tails You', 'Fiery Gambit|PLST|MRD-90|foil||47f1229d-f361-55f4-bd64-7de6b9d9ffe4')
   (('retail_products', 'yxIcHmqXTQ'), 'Fiery Gambit (PHED-022) - Heads I Win, Tails You Lose Foil', '[GN] unknown variant || [GN] yxIcHmqXTQ: "Fiery Gambit (PHED-022) - Heads I Win, Tails You', 'Fiery Gambit|PLST|MRD-90|foil||47f1229d-f361-55f4-bd64-7de6b9d9ffe4')
## refused->skipped 2
   (('buylist_products', '7QXF1PhSfF'), 'Personal Incarnation (LEA-031) - Limited Edition Alpha', '[GN] aliasing detected || [GN] 7QXF1PhSfF: "Personal Incarnation (LEA-031) - Limited Editi', '')
   (('buylist_products', 'iSLWiLgbrS'), 'Cockatrice (LEA-189) - Limited Edition Alpha', '[GN] aliasing detected || [GN] iSLWiLgbrS: "Cockatrice (LEA-189) - Limited Edition Alpha"', '')
# pokemon cap
## moved 6
   (('buylist_products', '3pZSv71xSv'), "Professor's Research [Professor Elm] (Poke Ball Pattern) 123 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|123|nonfoil||123-131_610478", "Professor's Research|PRE|123|holofoil|pokeballpattern|123-131_610631_holofoil")
   (('buylist_products', 'OnhRQ91bLj'), "Professor's Research [Professor Rowan] (Poke Ball Pattern) 124 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|124|nonfoil||124-131_610479", "Professor's Research|PRE|124|holofoil|pokeballpattern|124-131_610632_holofoil")
   (('buylist_products', 'Ui7AqCLdB0'), "Professor's Research [Professor Sycamore] (Poke Ball Pattern) 125 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|125|nonfoil||125-131_610480", "Professor's Research|PRE|125|holofoil|pokeballpattern|125-131_610633_holofoil")
   (('retail_products', '3pZSv71xSv'), "Professor's Research [Professor Elm] (Poke Ball Pattern) 123 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|123|nonfoil||123-131_610478", "Professor's Research|PRE|123|holofoil|pokeballpattern|123-131_610631_holofoil")
   (('retail_products', 'OnhRQ91bLj'), "Professor's Research [Professor Rowan] (Poke Ball Pattern) 124 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|124|nonfoil||124-131_610479", "Professor's Research|PRE|124|holofoil|pokeballpattern|124-131_610632_holofoil")
   (('retail_products', 'Ui7AqCLdB0'), "Professor's Research [Professor Sycamore] (Poke Ball Pattern) 125 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|125|nonfoil||125-131_610480", "Professor's Research|PRE|125|holofoil|pokeballpattern|125-131_610633_holofoil")
## refused->landed 4
   (('buylist_products', 'AvIaflhRFj'), 'Professor Burnet - SWSH167 (25th Anniversary Stamp) SWSH167 - SWSH Sword  Shield Promo Cards', '[GN] unknown variant || [GN] AvIaflhRFj: "Professor Burnet - SWSH167 (25th Anniversary Sta', 'Professor Burnet|SWSD|SWSH167|nonfoil|25thanniversary|swsh167_247300'
   (('buylist_products', 'DyBAguCMwC'), 'Deoxys (Normal Forme) - 16/107 (Movie Promo) 16 - Miscellaneous Cards  Products', '[GN] unknown variant || [GN] DyBAguCMwC: "Deoxys (Normal Forme) - 16/107 (Movie Promo) 16 ', 'Deoxys|MCAP|016|nonfoil|movie|016-107_167223')
   (('buylist_products', 'oHzaEzQ5eG'), 'Gardevoir RC10/RC25 - Legendary Treasures Holofoil', '[GN] unknown card name || [GN] oHzaEzQ5eG: "Gardevoir RC10/RC25 - Legendary Treasures Holo', 'Gardevoir|LTR-1465|RC10|holofoil||rc10-rc25_85639_holofoil')
   (('buylist_products', 'rISzC9H2ni'), 'ナッシー[Exeggutor] 109/108 - Evolutions', '[GN] unknown card name || [GN] rISzC9H2ni: "ナッシー[Exeggutor] 109/108 - Evolutions"', 'Exeggutor|EVO|109|nonfoil||109-108_124122')
# onepiece cap
## refused->landed 1
   (('buylist_products', 'q8DFkCc2Ey'), 'DON!! Card (Tournament Pack Vol. 2) [Winner]  One Piece Promotion Cards', '[GN] aliasing detected || [GN] q8DFkCc2Ey: "DON!! Card (Tournament Pack Vol. 2) [Winner]  ', 'DON!! Card|OP-PR|DON|nonfoil|tournamentpack+winner+vol2|don_483146')
# pokemon corpus 35199
## moved 3
   (('buylist_products', '3pZSv71xSv'), "Professor's Research [Professor Elm] (Poke Ball Pattern) 123 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|123|nonfoil||123-131_610478", "Professor's Research|PRE|123|holofoil|pokeballpattern|123-131_610631_holofoil")
   (('buylist_products', 'OnhRQ91bLj'), "Professor's Research [Professor Rowan] (Poke Ball Pattern) 124 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|124|nonfoil||124-131_610479", "Professor's Research|PRE|124|holofoil|pokeballpattern|124-131_610632_holofoil")
   (('buylist_products', 'Ui7AqCLdB0'), "Professor's Research [Professor Sycamore] (Poke Ball Pattern) 125 - SV Prismatic Evolutions Holofoil", "Professor's Research|PRE|125|nonfoil||125-131_610480", "Professor's Research|PRE|125|holofoil|pokeballpattern|125-131_610633_holofoil")
## refused->landed 4
   (('buylist_products', 'AvIaflhRFj'), 'Professor Burnet - SWSH167 (25th Anniversary Stamp) SWSH167 - SWSH Sword  Shield Promo Cards', '[GN] unknown variant || [GN] AvIaflhRFj: "Professor Burnet - SWSH167 (25th Anniversary Sta', 'Professor Burnet|SWSD|SWSH167|nonfoil|25thanniversary|swsh167_247300'
   (('buylist_products', 'DyBAguCMwC'), 'Deoxys (Normal Forme) - 16/107 (Movie Promo) 16 - Miscellaneous Cards  Products', '[GN] unknown variant || [GN] DyBAguCMwC: "Deoxys (Normal Forme) - 16/107 (Movie Promo) 16 ', 'Deoxys|MCAP|016|nonfoil|movie|016-107_167223')
   (('buylist_products', 'oHzaEzQ5eG'), 'Gardevoir RC10/RC25 - Legendary Treasures Holofoil', '[GN] unknown card name || [GN] oHzaEzQ5eG: "Gardevoir RC10/RC25 - Legendary Treasures Holo', 'Gardevoir|LTR-1465|RC10|holofoil||rc10-rc25_85639_holofoil')
   (('buylist_products', 'rISzC9H2ni'), 'ナッシー[Exeggutor] 109/108 - Evolutions', '[GN] unknown card name || [GN] rISzC9H2ni: "ナッシー[Exeggutor] 109/108 - Evolutions"', 'Exeggutor|EVO|109|nonfoil||109-108_124122')

## Sept catalog, first rule vs tip

## moved 8
   (('buylist_products', 'CllUGUyIBR'), 'Howling Mine (9ED-298) - 9th Edition', 'Howling Mine|9ED|298★|foil||aa17d18e-d47d-5bf7-a9f7-5afba64b9722', 'Howling Mine|9ED|298|nonfoil||f55193fc-9d18-579d-9252-da2ac50ce7aa')
   (('buylist_products', 'EJX8af4Pei'), 'Howling Mine (7ED-300) - 7th Edition', 'Howling Mine|7ED|300★|foil||aec010c6-09b5-54ea-af53-46490864c7bb', 'Howling Mine|7ED|300|nonfoil||e5c90bd6-5681-55c2-9064-92c014d47b14')
   (('buylist_products', 'ElloqbyFcg'), 'Booby Trap (9ED-289) - 9th Edition', 'Booby Trap|9ED|289★|foil||0e88e250-2d86-55d4-a9cd-747f62068101', 'Booby Trap|9ED|289|nonfoil||4d56b072-1d85-53d4-b14b-b942077ea5bc')
   (('buylist_products', 'SoW2KjYaF2'), "Eddie Brock (0233) (Borderless) (SPM-224) - Marvel's Spider-Man Foil", 'Eddie Brock // Venom, Lethal Protector|SPM|224|foil|boosterfun+poster+universesbeyond+bord', 'Eddie Brock // Venom, Lethal Protector|SPM|233|foil|b
   (('buylist_products', 'TGec79De0k'), 'Sea Drake (MH2-268) - Modern Horizons 2', 'Sea Drake|MH2|268|foil||19843d61-66b0-5839-b8d5-61513ad46fd9_f', 'Sea Drake|MH2|268|nonfoil||19843d61-66b0-5839-b8d5-61513ad46fd9')
   (('buylist_products', 'Uim8xlr8vq'), 'Coat of Arms (8ED-294) - 8th Edition', 'Coat of Arms|8ED|294★|foil||483a0465-c857-537e-b3dd-02024361e33f', 'Coat of Arms|8ED|294|nonfoil||fa068a36-bd6b-5037-ae96-ca785511b7ac')
   (('buylist_products', 'kWrzE6rXcd'), 'Cemetery Desecrator (PLAY-100) - Play Promos Foil', 'Cemetery Desecrator|VOW|100|foil||ef1d3238-cdaa-58bb-a0cd-d20280b3a31d_f', 'Cemetery Desecrator|PVOW|100p|foil|planeswalkerstamped+promopack+stamped|77a790dc-2e91-59d
   (('buylist_products', 'x7DM4eJxNm'), 'Cemetery Desecrator (PLAY-100) - Play Promos', 'Cemetery Desecrator|VOW|100|nonfoil||ef1d3238-cdaa-58bb-a0cd-d20280b3a31d', 'Cemetery Desecrator|PVOW|100p|nonfoil|planeswalkerstamped+promopack+stamped|77a790dc-2e91-')
## refused->landed 20
   (('buylist_products', '1vpuqArboc'), 'Yahenni, Undying Partisan (LIST-074/184) - The List Reprints', '[GN] unknown variant || [GN] 1vpuqArboc: "Yahenni, Undying Partisan (LIST-074/184) - The L', 'Yahenni, Undying Partisan|PLST|AER-74|nonfoil||1fe03b04-670d-
   (('buylist_products', '7Kfm5YMYdO'), 'Katara, the Fearless (Extended Art) (MEDIA-003) - Media Promos Foil', '[GN] unknown variant || [GN] 7Kfm5YMYdO: "Katara, the Fearless (Extended Art) (MEDIA-003) ', 'Katara, the Fearless|PURL|2025-3|foil|convention+unive
   (('buylist_products', 'BQcx65nawp'), 'Embercleave (PHED-021) - Heads I Win, Tails You Lose', '[GN] unknown variant || [GN] BQcx65nawp: "Embercleave (PHED-021) - Heads I Win, Tails You ', 'Embercleave|PLST|ELD-120|nonfoil||7907d46d-6070-5060-8b5f-19e6b46d350
   (('buylist_products', 'G5jHwsWPej'), 'Spectacular Spider-Man (PLAY-001) - Play Promos', '[GN] unknown variant || [GN] G5jHwsWPej: "Spectacular Spider-Man (PLAY-001) - Play Promos"', 'Spectacular Spider-Man|PSPL|6|nonfoil|universesbeyond|3d9d4e71-bb39-5a7c-8
   (('buylist_products', 'LeWMJCdlp3'), "Torgal, Clive's Companion - Yoshimaru, Ever Faithful (MFP-001) - MagicFest Cards", '[GN] unknown variant || [GN] LeWMJCdlp3: "Torgal, Clive\'s Companion - Yoshimaru, Ever Fait', 'Yoshimaru, Ever Faithful|PF25|5|nonfoil|
   (('buylist_products', 'O8hAJ8w1Dd'), 'Spectacular Spider-Man (PLAY-001) - Play Promos Foil', '[GN] unknown variant || [GN] O8hAJ8w1Dd: "Spectacular Spider-Man (PLAY-001) - Play Promos ', 'Spectacular Spider-Man|PSPL|6|foil|universesbeyond|3d9d4e71-bb39-5a7c
   (('buylist_products', 'WfaCG3wfS6'), 'Beast Whisperer (PCTB-025) - From Cute to Brute', '[GN] unknown variant || [GN] WfaCG3wfS6: "Beast Whisperer (PCTB-025) - From Cute to Brute"', 'Beast Whisperer|PLST|GRN-123|nonfoil||4cf23946-f0df-561f-a0c5-da6ba0844347
   (('buylist_products', 'Y4eeA3Bm2w'), "Sazh's Chocobo (UMP-001) - Unique and Miscellaneous Promos Foil", '[GN] unknown variant || [GN] Y4eeA3Bm2w: "Sazh\'s Chocobo (UMP-001) - Unique and Miscellane', "Sazh's Chocobo|PMEI|2026-17|foil|mediainsert+resale+unive
   (('buylist_products', 'Z7pE95yYw7'), "Torgal, Clive's Companion - Yoshimaru, Ever Faithful (MagicCon: Las Vegas 2025) (UMP-001) - Unique and Miscellaneous Promos Foil", '[GN] unknown variant || [GN] Z7pE95yYw7: "Torgal, Clive\'s Companion - Yoshimaru, Ever 
   (('buylist_products', 'iRanNnoVjd'), 'Vampire Nighthawk (LIST-112) - The List Reprints', '[GN] unknown variant || [GN] iRanNnoVjd: "Vampire Nighthawk (LIST-112) - The List Reprints', 'Vampire Nighthawk|PLST|M13-112|nonfoil||86b8e0e8-2d37-5587-83ce-14db6883e
   (('buylist_products', 'knv0WrMwZx'), 'Mangara, the Diplomat (LIST-027/274) - The List Reprints', '[GN] unknown variant || [GN] knv0WrMwZx: "Mangara, the Diplomat (LIST-027/274) - The List ', 'Mangara, the Diplomat|PLST|M21-27|nonfoil||2d4f66dd-0221-5b75-8dc
   (('buylist_products', 'le9szC0FWq'), 'Tifa Lockhart (Borderless) (MFP-002) - MagicFest Cards Foil', '[GN] unknown variant || [GN] le9szC0FWq: "Tifa Lockhart (Borderless) (MFP-002) - MagicFest', 'Tifa Lockhart|PF25|9|foil|ffvii+universesbeyond+borderless|afe
   (('buylist_products', 'pGHVGxxPI4'), 'Joshua Rosfield - Rograkh, Son of Rohgahh (Borderless) (MFP-002) - MagicFest Cards', '[GN] unknown variant || [GN] pGHVGxxPI4: "Joshua Rosfield - Rograkh, Son of Rohgahh (Borde', 'Rograkh, Son of Rohgahh|PF25|11|nonfoil
   (('buylist_products', 'sF1OFAMw12'), 'Tifa Lockhart (Borderless) (MFP-002) - MagicFest Cards', '[GN] unknown variant || [GN] sF1OFAMw12: "Tifa Lockhart (Borderless) (MFP-002) - MagicFest', 'Tifa Lockhart|PF25|9|nonfoil|ffvii+universesbeyond+borderless|afefd
   (('buylist_products', 'uhECOcGHpl'), 'Joshua Rosfield - Rograkh, Son of Rohgahh (Borderless) (MFP-002) - MagicFest Cards Foil', '[GN] unknown variant || [GN] uhECOcGHpl: "Joshua Rosfield - Rograkh, Son of Rohgahh (Borde', 'Rograkh, Son of Rohgahh|PF25|11|fo
   (('buylist_products', 'wPitB73hzc'), "Erase (Not the Urza's Legacy One) (UNH-010) - Unhinged Foil", '[GN] unknown variant || [GN] wPitB73hzc: "Erase (Not the Urza\'s Legacy One) (UNH-010) - Un', "Erase (Not the Urza's Legacy One)|UNH|10|foil||c98bf90b-e3b8-
   (('buylist_products', 'wuAG4o7crY'), 'Cloud, Midgar Mercenary (UMP-001) - Unique and Miscellaneous Promos Foil', '[GN] unknown variant || [GN] wuAG4o7crY: "Cloud, Midgar Mercenary (UMP-001) - Unique and M', 'Cloud, Midgar Mercenary|PMEI|2025-21|foil|ffvii+m
   (('buylist_products', 'xINPvhkRhx'), 'J. Jonah Jameson (Extended Art) (UMP-003) - Unique and Miscellaneous Promos', '[GN] unknown variant || [GN] xINPvhkRhx: "J. Jonah Jameson (Extended Art) (UMP-003) - Uniq', 'J. Jonah Jameson|PF25|17|nonfoil|universesbeyo
   (('buylist_products', 'yxIcHmqXTQ'), 'Fiery Gambit (PHED-022) - Heads I Win, Tails You Lose Foil', '[GN] unknown variant || [GN] yxIcHmqXTQ: "Fiery Gambit (PHED-022) - Heads I Win, Tails You', 'Fiery Gambit|PLST|MRD-90|foil||47f1229d-f361-55f4-bd64-7de6b9d9
   (('retail_products', 'yxIcHmqXTQ'), 'Fiery Gambit (PHED-022) - Heads I Win, Tails You Lose Foil', '[GN] unknown variant || [GN] yxIcHmqXTQ: "Fiery Gambit (PHED-022) - Heads I Win, Tails You', 'Fiery Gambit|PLST|MRD-90|foil||47f1229d-f361-55f4-bd64-7de6b9d9f
## refused->skipped 2
   (('buylist_products', '7QXF1PhSfF'), 'Personal Incarnation (LEA-031) - Limited Edition Alpha', '[GN] aliasing detected || [GN] 7QXF1PhSfF: "Personal Incarnation (LEA-031) - Limited Editi', '')
   (('buylist_products', 'iSLWiLgbrS'), 'Cockatrice (LEA-189) - Limited Edition Alpha', '[GN] aliasing detected || [GN] iSLWiLgbrS: "Cockatrice (LEA-189) - Limited Edition Alpha"', '')
